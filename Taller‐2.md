## Módulo estrangulado: Pagos

### Matriz de decisión

| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento con la BD | Decisión |
|---|---|---|---|---|
| Cuentas | Baja | Bajo | Muy alto | Mantener en Django |
| Catálogo | Media | Medio | Alto | Mantener en Django |
| Reservas y agenda | Media | Medio | Muy alto | Mantener en Django |
| **Pagos** | **Alta** | **Alto** | **Bajo** | **Estrangular (Flask)** |

### Justificación

**Cuentas, Catálogo y Reservas** están muy amarrados a la base de datos: casi todo apunta a `Usuario` y `Profesional`, `Servicio` lo usa `DetalleReserva`, y el Builder de reservas escribe en tres tablas en una sola transacción. Sacarlos sería partir justo lo que tiene que quedar junto.

**Pagos** es el mejor candidato:

- **Cambia mucho:** faltan los reembolsos y la liquidación al profesional, y es probable que toque agregar medios como Nequi o Daviplata.
- **Puede bloquear el monolito:** una pasarela real se demora (PSE manda al banco, la tarjeta puede pedir 3-D Secure). Django corre con 3 workers de gunicorn, así que tres pagos lentos al mismo tiempo dejan a los demás usuarios sin poder ni buscar un profesional.
- **Es el menos acoplado:** como vimos en la Entrega 1, ningún módulo depende de `pagos`. Solo tiene una FK a `Reserva` y la confirma cuando el pago se aprueba.

### Nueva arquitectura

```mermaid
flowchart LR
    U[Navegador] -->|":8080"| N[Nginx]
    N -->|"/api/v2/pagos/*"| F["Flask<br/>servicio de pagos"]
    N -->|"/api/v1/*, /admin/, /"| D["Django<br/>monolito"]
    F -->|"GET /api/v1/reservas/id<br/>JWT del cliente"| D
    F -->|"POST /interno/reservas/id/confirmacion/<br/>token de servicio"| D
    D --> DB1[("Postgres<br/>casalista")]
    F --> DB2[("Postgres<br/>casalista_pagos")]
```

Todo corre con `docker compose up --build`: `db`, `django`, `pagos` y `nginx`. Solo Nginx publica un puerto.

### Solución arquitectónica (Nginx)

```nginx
# Microservicio nuevo
location /api/v2/pagos/ {
    proxy_pass http://flask_pagos;   # pagos:5000
}

# Solo para llamadas entre servicios, desde afuera no existe
location /interno/ {
    return 404;
}

# Monolito legacy
location / {
    proxy_pass http://django_web;    # django:8000
}
```

### Cómo se logró la separación

- **Base de datos propia:** Flask usa `casalista_pagos` y no puede ver las tablas de Django. Por eso `reserva_id` quedó como un número y no como FK.
- **Consultar la reserva:** Flask llama a `GET /api/v1/reservas/{id}/` reenviando el JWT del cliente. Django responde 403 si la reserva es de otro o 404 si no existe, igual que antes.
- **Confirmar la reserva:** Flask llama a `POST /interno/reservas/{id}/confirmacion/` con un token de servicio y no con el JWT, para que un cliente no pueda confirmarse la reserva sin pagar.
- **Sin transacción compartida:** el pago se guarda antes de cobrar, y como `reserva_id` es único no se puede cobrar dos veces. Si se cobra pero Django no confirma, el pago no se borra: se responde `502 PAG-07` y queda para conciliar.
- **Mismo contrato:** `/api/v2/pagos/` responde los mismos campos que la v1 y los errores con el mismo formato (`{"error": {"codigo", "mensaje"}}`), así que el front solo cambió la URL. `/api/v1/pagos/` sigue funcionando mientras dura la migración.

### Impacto esperado

- Un pago lento ya no ocupa los workers de Django, así que el resto de la aplicación sigue respondiendo.
- Si Flask se cae, solo falla pagar. Lo probamos: Django siguió respondiendo y Nginx devolvió un 503 en JSON.
- Pagos se puede desplegar y escalar sin tocar el monolito.
- **Costo:** cada pago hace dos llamadas por red a Django, y puede quedar un pago cobrado sin la reserva confirmada, que hay que revisar a mano.
