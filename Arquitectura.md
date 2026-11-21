# Arquitectura

La aplicación sigue una arquitectura en capas:

| Capa | Paquete | Responsabilidad |
|---|---|---|
| Presentación | `controller` | API REST |
| Negocio | `service` | Lógica del negocio |
| Acceso a datos | `repository` | Comunicación con PostgreSQL |
| Dominio | `model` | Entidades JPA |
| Transferencia | `dto`, `mapper` | Datos de entrada y salida |
| Soporte | `exception`, `config` | Errores y Swagger |