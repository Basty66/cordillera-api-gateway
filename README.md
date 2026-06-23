# Grupo Cordillera - API Gateway

API Gateway de la Plataforma de Monitoreo Inteligente. Spring Cloud Gateway 2023.0.3 con Resilience4j.

Punto único de entrada con enrutamiento y circuit breaker.

## Maven

```bash
./mvnw clean test
./mvnw spring-boot:run
```

## Docker

```bash
docker build -t cordillera-api-gateway .
docker run -p 8084:8084 cordillera-api-gateway
```

## Puertos

| Entorno | Puerto |
|---|---|
| Desarrollo/Producción | 8084 |
