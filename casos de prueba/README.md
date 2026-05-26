# Casos de prueba para defensa (Postman)

Archivo principal:
- `defensa_estacionamiento_postman_collection.json`

## Cómo usar
1. Importar la colección en Postman.
2. Configurar variables:
   - `base_url` (por defecto `http://localhost:8000`)
   - `calle_id`, `espacio_id`, `ocupacion_id` según datos creados.
3. Ejecutar carpetas en orden:
   - `01 - Setup`
   - `02 - Flujos exitosos`
   - `03 - Superposición y borde`
   - `04 - Validaciones`
   - `05 - Disponibilidad e historial`

## Cobertura
- Alta/finalización de ocupaciones.
- Errores de validación y conflictos (400/409/422).
- Superposición parcial y frontera exacta.
- Disponibilidad por rango temporal.
- Historial por calle y por chapa.
