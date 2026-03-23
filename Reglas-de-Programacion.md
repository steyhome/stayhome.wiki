** Estas reglas son obligatorias para todos los integrantes del equipo del proyecto StayHome.**

### Reglas para Modelos (models.py)

- Cada modelo debe representar una entidad del negocio:
  - Usuario
  - Propiedad
  - Reserva
- Todos los modelos deben:
  - Usar nombres claros y descriptivos
  - Definir correctamente relaciones (ForeignKey, OneToOne, etc.)

### Reglas para Vistas

- Cada vista debe tener una sola responsabilidad
- No mezclar lógica de negocio con la respuesta HTTP

### Reglas para Rutas

- Toda ruta debe estar asociada a una vista
- Usar nombres descriptivos para cada ruta

### Reglas para Autenticación

- Usar el sistema de autenticación de Django
- No manejar contraseñas manualmente
- Proteger rutas que requieran autenticación

