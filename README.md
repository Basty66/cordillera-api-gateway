# Grupo Cordillera - API Gateway

API Gateway de la Plataforma de Monitoreo Inteligente. **Spring Cloud Gateway 2023.0.3** con Resilience4j.

Punto único de entrada con enrutamiento y circuit breaker.

## Tecnologías

- Spring Cloud Gateway 2023.0.3, Spring Boot 3.2.5
- Resilience4j (Circuit Breaker + TimeLimiter + Retry)
- Spring Boot Actuator, Swagger/OpenAPI
- JUnit 5 + Mockito + JaCoCo

## Cobertura de Pruebas

- **6 tests** — Cobertura: **89%** (instrucciones)

## Rutas

| Ruta | Destino | Circuit Breaker |
|---|---|---|
| /api/ventas/**, /api/productos/**, /api/sucursales/** | ms-ventas:8081 | ms-ventas-cb |
| /api/empleados/**, /api/departamentos/** | ms-datos-org:8082 | ms-datos-org-cb |
| /api/indicadores/** | ms-indicadores:8083 | ms-indicadores-cb |
| /api/auth/**, /api/tickets/**, /api/reportes/** | bff:8090 | bff-cb |

## Ejecución

`ash
# Tests
./mvnw clean test

# Ejecutar
./mvnw spring-boot:run
`

Puerto: **8084**
