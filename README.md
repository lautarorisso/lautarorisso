# Lautaro Risso

**Backend Engineer** · Java · Spring Boot · Certificado por Digital House

Construyo APIs y servicios con Java y Spring Boot. Me importa que el sistema siga siendo correcto cuando las cosas fallan: pagos que llegan dos veces, reservas que vencen, servicios que no responden. Cada proyecto se levanta con un solo `docker compose up` y viene con tests.

---

## Proyecto principal: una tienda online que cobra con mi propia billetera

Son dos proyectos independientes que se integran como lo harían un comercio y una billetera reales: la Tienda crea el cobro, el comprador lo confirma en la billetera y la billetera avisa a la Tienda con un webhook firmado.

| Tienda: línea de tiempo de un pedido | Billetera: pago de un pedido de la Tienda |
|---|---|
| ![Pedido de la Tienda con su línea de tiempo, del pago a la devolución](assets/tienda-pedido.png) | ![Pantalla de la billetera para confirmar el pago de un pedido](assets/billetera-pago.png) |

### [Tienda (eCommerce API)](https://github.com/lautarorisso/eCommerce-api)

API REST de e-commerce con su propia vitrina web, panel de administración y sandbox público.

- **Stock consistente:** cada producto separa unidades disponibles, reservadas y vendidas. Las reservas vencen y un job las libera; webhooks repetidos, cancelaciones o vencimientos nunca descuentan dos veces.
- **Pagos idempotentes:** antes de cambiar un pedido, la API vuelve a leer el pago desde la billetera. Un pago aprobado con la reserva vencida recupera el stock o se reembolsa.
- **Pedidos completos:** despacho con seguimiento automático, entrega, devoluciones con aprobación y reembolso, y una línea de tiempo para cliente y admin.
- **Seguridad:** JWT con roles, rate limiting por IP, errores RFC 7807, sin secretos por defecto.
- **~150 tests**, incluidos tests de integración con PostgreSQL en Testcontainers; OpenAPI con Scalar y colección de Postman generada en CI.

**Tech:** Java 21 · Spring Boot 4 · Spring Security · PostgreSQL · Flyway · Testcontainers · Docker · Astro

### [Digital Money House](https://github.com/lautarorisso/digital-money-house)

Billetera digital con arquitectura de microservicios e interfaz web propia.

- **Microservicios:** users-service, account-service, API Gateway y Eureka, con OpenFeign entre servicios.
- **Identidad con Keycloak:** usuarios, sesiones con refresh token y un cliente propio para cada comercio (client credentials).
- **Cuentas:** saldos, alias y CVU, tarjetas con validación Luhn y detección de marca, ingresos, transferencias y actividad con filtros.
- **Cobros para comercios:** el débito al comprador y el crédito al comercio van en una sola transacción; el webhook se firma con HMAC-SHA256 y se reintenta con espera creciente.
- **Sandbox:** cada visitante recibe una billetera de prueba con saldo, sin registrarse.

**Tech:** Java 21 · Spring Boot 3.5 · Spring Cloud (Gateway, Eureka, OpenFeign) · Keycloak · MySQL · Flyway · Docker · nginx

---

## Otros proyectos

### [Incident Management System](https://github.com/lautarorisso/incident-management-system)

Sistema de gestión de incidentes con microservicios y mensajería: transactional outbox, entrega at-least-once con deduplicación y dead-lettering, y resource servers JWT con token relay. Todo, incluido el realm de Keycloak, se levanta con Docker Compose.

**Tech:** Java 21 · Spring Boot 3.5 · Spring Cloud · PostgreSQL · MongoDB · RabbitMQ · Keycloak · Docker

### [Blogging Platform API](https://github.com/lautarorisso/blogging-platform-api)

API REST de blogging con JWT, roles, estados de publicación, rate limiting y caché. Java 21 · Spring Boot 3.5 · PostgreSQL.

---

## Stack

![Java](https://img.shields.io/badge/Java_21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?logo=springsecurity&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?logo=spring&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?logo=keycloak&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

También: JPA/Hibernate · MapStruct · Flyway · JUnit 5 · Mockito · Testcontainers · OpenAPI · Maven

---

## Contacto

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rissolautaro)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:lautarorisso77@gmail.com)
