# Arquitectura AndesStay (v2)

Alcance operativo: login Azure AD, JWT (Gateway + BFF), microservicios de dominio detrás del BFF, panel de auditoría alimentado por eventos Kafka, mensajería RabbitMQ (publicador en reservations, consumidores en notify y microservicio administrador), y un administrador REST interno de Kafka aparte del de Rabbit.

El navegador **solo** habla con Azure AD (login) y con el **API Gateway / BFF** (`/api`). Nunca llama directo a catálogo, reservas, audit, notify ni a los administradores de mensajería.

```mermaid
flowchart LR
  U[Usuario]
  FE[Angular + MSAL]
  AAD[Azure AD / Entra ID]
  GW[API Gateway]
  BFF[BFF]
  CAT[Catálogo]
  RES[Reservas]
  AUD[Audit]
  KFK[Kafka]
  RMQ[RabbitMQ]
  NTF[Notify]
  ADM[Rabbit admin]
  KADM[Kafka admin]

  U --> FE
  FE -->|login PKCE| AAD
  AAD -->|tokens| FE
  FE -->|HTTPS + Bearer JWT| GW
  GW -->|JWT + CORS| BFF
  BFF --> CAT
  BFF --> RES
  BFF --> AUD
  RES -->|reservations.events| KFK
  KFK -->|consumidor| AUD
  RES -.->|cmd.direct / cmd.topic| RMQ
  RMQ --> NTF
  ADM -.->|crea/elimina colas, exchanges, bindings| RMQ
  KADM -.->|describe topics / consumer groups| KFK
```

## Flujo JWT (resumen)

1. Usuario abre Angular (`http://localhost:4200`).
2. MSAL → Azure AD (Authorization Code + PKCE, **sin** client secret).
3. Access token v2 con `roles` y scope `access_as_user`.
4. Interceptor / llamadas con `Authorization: Bearer` a `apiUrl` (Gateway o BFF local).
5. Gateway: CORS + JWT → sin token **401**.
6. BFF: issuer, audience, firma, exp + **roles** → sin permiso **403**.
7. BFF proxea a catálogo, reservas y audit según ruta.
8. Dominio **no** se expone al browser.

## Flujo mensajería (EP3)

1. Caso de uso asíncrono (ej. reserva confirmada) → productor publica a exchange `cmd.direct` / `cmd.topic`.
2. Colas: `q.cmd.email`, `q.cmd.housekeeping`, `q.cmd.voucher` (+ `*.dlq`).
3. `andesstay-ms-notify` consume con `@RabbitListener` (un consumidor por dominio) y ACK manual.
4. Decisión ante un fallo (`ReliableDelivery`):

   | Resultado | Acción |
   | --- | --- |
   | Éxito | ACK |
   | Mensaje duplicado (mismo `eventId`) | ACK sin ejecutar el trabajo |
   | Error recuperable (`RecoverableDeliveryException`) | Reintenta hasta `andesstay.notify.retry.max-attempts` con `backoff-ms`, log `RETRY attempt=x/N`; si se agotan → NACK sin requeue → DLQ |
   | Cualquier otro error | NACK sin requeue → DLQ en el primer fallo |

   Cada NACK queda en el log (`reasonKind=exhausted` o `non-recoverable`) y en `GET /api/notify/metrics/dlq`.
5. `andesstay-ms-rabbit-admin` (puerto `8085`): API REST para crear, actualizar y eliminar colas, exchanges y bindings (`/api/queues`, `/api/exchanges`, `/api/bindings`). Responde 201, 200, 204, 400 por validación y 404 al borrar un recurso inexistente. Toda la lógica vive en `RabbitAdminService`. **No tiene autenticación propia:** no debe exponerse por el Gateway, solo por la red interna. Hoy se ejecuta aparte; **todavía no figura en `compose.yml`** de infra.

Detalle de nombres: [notify README](https://github.com/HeOlivares/andesstay-ms-notify) · [rabbit-admin README](https://github.com/HeOlivares/andesstay-ms-rabbit-admin).

## Flujo de auditoría (Kafka)

1. `andesstay-ms-reservations` publica cada evento de reserva (creada o cambio de estado) en el topic `reservations.events`.
2. `andesstay-ms-audit` lo consume (`ReservationEventListener`) y guarda un registro de auditoría con acción, recurso, actor y detalle (`PENDING -> CONFIRMED`, unidad, huéspedes).
3. El panel `/auditoria` lee `GET /api/audit/events` y `GET /api/audit/metrics` a través del BFF (solo roles Auditor y Admin).
4. Las métricas se calculan sobre la tabla `reservations` de la base compartida: `ms-audit` necesita que `ms-reservations` ya haya creado el esquema.

## Administrador Kafka (interno)

`andesstay-ms-kafka-admin` (puerto **8086**, Java 21 / Spring Boot 3.4.3, paquete `cl.duoc.andesstay.kafkaadmin`) es un microservicio **aparte** de `andesstay-ms-rabbit-admin`: un proceso administra un solo broker; Kafka caído no tumba la administración de Rabbit.

- **Sin autenticación propia.** No se publica en el host de la EC2, no entra a `gateway-net` y **no** tiene ruta en el API Gateway. Solo se usa desde `backend-net`.
- API: `POST/GET/DELETE /api/topics`, `GET /api/topics/{name}`, `GET /api/consumer-groups/{groupId}`, `GET /api/health`.
- `GET /api/topics/{name}`: `name`, `partitions`, `replicationFactor`, `retentionMs`, `cleanupPolicy`. Se pueden describir `reservations.events` y `reservations.activity`; esos nombres están **prohibidos solo** en `POST` y `DELETE`.
- `GET /api/consumer-groups/{groupId}`: `groupId`, `state`, `members` y `assignments` (`topic`, `partition`, `lag`). Lag = log-end − offset comprometido (si no hay offset, lag = log-end).
- Códigos: 400 nombre inválido; 404 recurso inexistente; 503 Kafka caído (`{"error":"kafka is unavailable"}`, sin mensaje del cliente).
- En `main`: revisión base [kafka-admin#1](https://github.com/HeOlivares/andesstay-ms-kafka-admin/pull/1) (`bce1836`) + H-05 describe [kafka-admin#2](https://github.com/HeOlivares/andesstay-ms-kafka-admin/pull/2) (`968dcbd`).
- **Pendiente de infra (Rolando):** agregar el servicio al `compose.yml` del equipo (imagen `andesstay/ms-kafka-admin:latest`, `KAFKA_BOOTSTRAP_SERVERS` a los brokers, solo `backend-net`, health en `:8086`). La comparación de grupos `audit-timeline` / `notify-activity` contra Kafka UI en EC2 queda para cuando el clúster y esos consumidores estén operativos.

## Repositorios

| Componente | Repo | Dueño |
| --- | --- | --- |
| Frontend | [andesstay-frontend](https://github.com/cristianmonsalve14/andesstay-frontend) | Cristian |
| Docs | [andesstay-docs](https://github.com/cristianmonsalve14/andesstay-docs) | Cristian |
| BFF | [andesstay-ms-bff](https://github.com/HeOlivares/andesstay-ms-bff) | Héctor |
| Catálogo | [andesstay-ms-catalog](https://github.com/HeOlivares/andesstay-ms-catalog) | Héctor |
| Notify | [andesstay-ms-notify](https://github.com/HeOlivares/andesstay-ms-notify) | Héctor |
| Rabbit admin | [andesstay-ms-rabbit-admin](https://github.com/HeOlivares/andesstay-ms-rabbit-admin) | Héctor |
| Kafka admin | [andesstay-ms-kafka-admin](https://github.com/HeOlivares/andesstay-ms-kafka-admin) | Héctor |
| Reservas | [andesstay-ms-reservations](https://github.com/RolandoLillo/andesstay-ms-reservations) | Rolando |
| Audit | [andesstay-ms-audit](https://github.com/RolandoLillo/andesstay-ms-audit) | Rolando |
| Infra / Gateway | [andesstay-infra](https://github.com/RolandoLillo/andesstay-infra) | Rolando |

Kanban: [AndesStay — Kanban](https://github.com/users/cristianmonsalve14/projects/3).

## URLs locales (lab)

| Servicio | URL típica |
| --- | --- |
| Frontend | `http://localhost:4200` |
| BFF (lab Windows; 8080 a veces ocupado) | `http://localhost:8083` |
| Frontend `apiUrl` | `http://localhost:8083/api` (local) o Gateway en nube |
| Catálogo | detrás del BFF (`/api/catalog/...`) |
| Reservas | detrás del BFF (`/api/reservations/...`) |
| Audit | detrás del BFF (`/api/audit/...`) |
| Notify health | `GET /api/notify/health` (puerto `8083` en compose; en el lab local puede chocar con el BFF si ambos usan `8083`) |
| RabbitMQ AMQP / UI | `5672` / `15672` (clúster `rabbitmq-1` + `rabbitmq-2` en `compose.yml`) |
| Rabbit admin | `http://localhost:8085/api/queues` (se ejecuta aparte; no está en `compose.yml`) |
| Kafka admin | `http://localhost:8086/api/topics` (compose local del repo; en EC2 solo `backend-net`, sin publicar puerto) |

En EC2/compose del equipo el BFF suele publicarse en **8080**. No commitear URLs de lab personales en `main` del frontend.

### Lab local en Windows (BFF en 8083)

En el PC de Cristian el puerto **8080** lo ocupa el servicio de Windows **Jenkins**, por eso el BFF local corre en **8083**. Esta configuración es solo local y **no se commitea**: en `main` y en EC2 el BFF sigue en 8080.

| Paso | Qué hacer |
| --- | --- |
| 1. Infra en Docker | `cd andesstay-infra/apps && docker compose up -d` (Postgres, Zookeeper, Kafka, RabbitMQ 1 y 2, reservations en 8082) |
| 2. Catálogo (8081) | En `andesstay-ms-catalog`: `mvn -q spring-boot:run` |
| 3. BFF (8083) | En `andesstay-ms-bff`: definir `SERVER_PORT=8083`, `SECURITY_MODE=azure`, `AZURE_ISSUER_URI`, `AZURE_AUDIENCE`, `MS_CATALOG_URL=http://localhost:8081`, `MS_RESERVATIONS_URL=http://localhost:8082` (los valores están en `scripts/run-azure.ps1`) y ejecutar `mvn -q spring-boot:run`. Si `mvnw` falla con «powershell no se reconoce», usar `mvn` directo |
| 4. Frontend `apiUrl` | En `andesstay-frontend/src/environments/environment.ts` poner `apiUrl: 'http://localhost:8083/api'` **sin commitear** (queda guardado como stash «local env» / «env local»; para volver a `main`: `git checkout -- src/environments/environment.ts`) |
| 5. Frontend | En `andesstay-frontend`: `npm start` → `http://localhost:4200` (redirect URI ya registrado en Entra ID) |

Comprobación rápida: `GET http://localhost:8083/api/health` → 200 y `GET http://localhost:8083/api/me` sin token → 401.

Avisos:

- `ms-notify` usa `8083` por defecto: si se levanta junto al BFF local, darle otro `SERVER_PORT`.
- `ms-audit` (8084), `ms-rabbit-admin` (8085) y `ms-kafka-admin` (8086) son opcionales para el login y el catálogo.
- El dominio de la EC2 (`https://54-211-241-28.sslip.io`) requiere registrar ese URI como **Single-page application** en Entra ID (ya hecho el 27-11-2026); la EC2 debe estar encendida.

## Roles → acceso (Caso 5 / producto)

| Rol | Catálogo | Reservas | Auditoría |
| --- | --- | --- | --- |
| Admin | ver + crear/editar | ver + crear + estado | sí |
| Operador | ver | ver + crear + estado | no |
| Cliente | ver (`GET`); crear/editar unidad → 403 | ver propias + crear | no (403) |
| Auditor | no opera (403) | no opera | sí |

## Matriz y evidencias

- [MATRIZ-FUNCIONALIDADES.md](MATRIZ-FUNCIONALIDADES.md)
- [evidencias/](evidencias/README.md)
- Identidad: [IDENTIDAD.md](IDENTIDAD.md)

## Fuera de este documento

- Client secret en App Registration (no aplica; PKCE).
- MS report / KPIs avanzados (parking lot semestre).
