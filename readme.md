# Prueba Técnica: Búsqueda de Estaciones de Combustible

## Objetivo
Desarrollar un script en Python que permita buscar estaciones de combustible basándose en ubicación geográfica y diferentes criterios de búsqueda, utilizando la API de [Bencina en Línea](https://www.bencinaenlinea.cl/#/busqueda_estaciones).

**Nota importante**: Una vez completado el código, súbelo a GitHub y envía un correo electrónico a apinochet@gestionelalto.cl informando que el código está listo.

## API a Utilizar
**Endpoint**: `https://integracion.copec.cl/stations?codEs=-1&company=-1&region=-1&comuna=-1`

**Nota**: Esta API retorna todas las estaciones disponibles. Deberás filtrar y procesar los datos según los criterios de búsqueda.

## Ejemplo de la Respuesta de la API
```json
{
    "CodCom": "2",
    "CodCop": "1",
    "CodEs": "10056",
    "CodJzo": "220",
    "CodReg": "2",
    "Compania": "COPEC",
    "Comuna": "Antofagasta",
    "Direccion": "San Martin Esq. Uribe",
    "Images": [],
    "Latitud": "-23.6491868026",
    "Longitud": "-70.4011811037",
    "Orientacion": "",
    "Prices": [
        {
            "CodPro": "3",
            "Fecha": "2025-08-27",
            "Precio": "1072",
            "Producto": "Diesel"
        },
        {
            "CodPro": "1",
            "Fecha": "2025-08-27",
            "Precio": "1328",
            "Producto": "Gasolina 93"
        },
        {
            "CodPro": "7",
            "Fecha": "2025-08-27",
            "Precio": "1347",
            "Producto": "Gasolina 95"
        },
        {
            "CodPro": "2",
            "Fecha": "2025-08-27",
            "Precio": "1366",
            "Producto": "Gasolina 97"
        },
        {
            "CodPro": "4",
            "Fecha": "2025-08-27",
            "Precio": "1225",
            "Producto": "Kerosene"
        }
    ],
    "Region": "ANTOFAGASTA",
    "Ruta": "",
    "Servicios": {
        "CodSer": [
            1, 4, 5, 7, 9, 12, 13, 17, 24, 31, 32, 37, 38, 39, 42, 48, 50, 52, 57, 65, 67, 68, 69, 74, 77, 78, 79, 80, 81, 83, 86, 89, 90, 92, 93
        ]
    },
    "StatusId": "1",
    "Tienda": {
        "CodigoTienda": "2510",
        "NombreTienda": "Pronto Antofagasta",
        "Tipo": "Pronto"
    },
    "Tipo": "ES-CIUDAD"
}
```

## Requisitos de la Prueba

### Desarrollo del Script:
- Utilizar Python como lenguaje de programación
- **Opcional (Desafío Extra)**: Implementar una API REST con FastAPI o Flask
- El script debe permitir búsquedas por coordenadas (latitud y longitud)
- Implementar 4 casos de búsqueda distintos

### Casos de Búsqueda a Implementar:
1. **Estación más cercana por producto**: Encuentra la estación más cercana a la ubicación dada
2. **Estación más cercana con menor precio por producto**: Encuentra la estación más cercana que tenga el menor precio de combustible
3. **Estación más cercana con tienda por producto**: Encuentra la estación más cercana que tenga tienda
4. **Estación más cercana con tienda y menor precio por producto**: Encuentra la estación más cercana que tenga tienda y el menor precio

### Estructura y Formato de los Datos:
- Los datos deben estructurarse en formato JSON
- Incluir información relevante como compañía, dirección, coordenadas, precios, etc.
- Asegurar que los datos estén limpios y sean precisos

### Documentación:
- README.md con instrucciones claras de instalación y ejecución
- Documentación del script

### Manejo de Errores y Excepciones:
- Implementar manejo adecuado de errores y excepciones
- Validación de parámetros de entrada
- Respuestas de error informativas

### Parámetros
- `lat`: Latitud (número decimal, requerido)
- `lng`: Longitud (número decimal, requerido)
- `product`: Tipo de combustible ("93", "95", "97", "diesel", "kerosene", requerido)
- `nearest`: Buscar la más cercana (opcional)
- `store`: Con tienda (opcional)
- `cheapest`: Con menor precio (opcional)

### Respuesta
```json
{
    "success": true,
    "data": {
        "id": "10056",
        "compania": "COPEC",
        "direccion": "San Martin Esq. Uribe",
        "comuna": "Antofagasta",
        "region": "ANTOFAGASTA",
        "latitud": -23.6491868026,
        "longitud": -70.4011811037,
        "distancia_lineal": 0.5,
        "precio_producto": 1328,
        "tienda": {
            "codigo": "2510",
            "nombre": "Pronto Antofagasta",
            "tipo": "Pronto"
        },
        "tiene_tienda": true
    }
}
```

## Desafío Extra (Opcional)

### Implementar API REST
Si quieres ir más allá y demostrar habilidades adicionales, puedes implementar una API REST completa:

- **Framework recomendado**: FastAPI
- **Endpoints**: Los mismos casos de búsqueda pero como endpoints HTTP
- **Documentación automática**: Swagger/OpenAPI
- **Validación**: Con Pydantic
- **Manejo de errores**: HTTP status codes apropiados

### Ejemplo de Endpoint API (Opcional)
```
GET /api/stations/search?lat={latitud}&lng={longitud}&product={producto}&nearest={bool}&store={bool}&cheapest={bool}
```

## Criterios de Evaluación
- **Calidad del Código**: Organización, claridad, uso de buenas prácticas
- **Funcionalidad**: El script debe funcionar correctamente para todos los casos de búsqueda
- **Manejo de Errores**: Capacidad de manejar situaciones inesperadas
- **Documentación**: Claridad y completitud de las instrucciones
- **Bonus (Opcional)**: Implementación de API REST completa

## Entrega
Una vez completado el proyecto:
1. Subir el código a un repositorio público en GitHub
2. Enviar un correo electrónico a apinochet@gestionelalto.cl
3. Incluir el enlace del repositorio en el correo
4. Mencionar que la prueba técnica está completa

**Nota**: La implementación de la API REST es completamente opcional y se considera un desafío extra para quienes quieran demostrar habilidades adicionales.
