# Guía de estudio — Kafka / RabbitMQ (preguntas del profe)

Material de estudio oral/escrito. Relacionado con EP3 AndesStay.

---

## 1. ¿Qué es un evento?

Hecho que **ya ocurrió** en el sistema y se comunica a otros componentes.

Ejemplos: “reserva creada”, “reserva confirmada”, “estado cambió a check-in”.

No es un comando (“haz X”); es un **hecho** (“pasó X”). Quien lo consume decide qué hacer.

---

## 2. Kafka vs RabbitMQ

| | **Kafka** | **RabbitMQ** |
|---|---|---|
| Modelo | Log de eventos / stream (pub-sub por **topic**) | Mensajería por **colas** (AMQP, exchanges) |
| Uso típico | Historial, auditoría, muchos consumidores del mismo flujo | Tareas / comandos: “envía email”, “prepara cabaña” |
| Retención | Guarda mensajes un tiempo (por defecto ~**7 días**) | Suele consumirse y **ack** → se borra de la cola |
| Consumo | Varios **consumer groups** leen el mismo topic de forma independiente | Un mensaje de una cola lo toma **un** consumidor (competencia) |
| Orden | Por **partición** | Por cola (con matices) |

**Frase corta:** Kafka = “diario de lo que pasó”. Rabbit = “bandeja de trabajo pendiente”.

---

## 3. ¿Qué es un broker?

Proceso/servidor de Kafka (o de Rabbit) que **guarda y reparte** mensajes.

En Kafka: recibe del productor, escribe en el log del topic, sirve a consumidores.

---

## 4. ¿Qué es un nodo?

Una **máquina/instancia** del clúster (física o contenedor) que corre un broker (u otro rol).

En la práctica: “nodo” ≈ “broker en ese host”. En Rabbit: `rabbitmq-1`, `rabbitmq-2` son nodos.

---

## 5. ¿Qué es un cluster?

Conjunto de nodos/brokers que trabajan **juntos** (alta disponibilidad, repartir carga, réplicas).

Si un nodo cae, otros pueden seguir atendiendo (si hay réplicas bien configuradas).

---

## 6. ¿Qué es una réplica?

Copia de los datos de una **partición** en otro broker.

- **Leader:** atiende lecturas/escrituras de esa partición.
- **Followers:** copian al leader.
- **Replication factor (RF):** cuántas copias (ej. RF=3 → 1 leader + 2 réplicas).

Sirve para no perder datos si un broker muere.

---

## 7. ¿Qué pasa si cambias una “variante” (variable/config) en Kafka?

Depende de **cuál**:

| Cambio | Efecto típico |
|---|---|
| `replication.factor` ↑ | Más durabilidad y disco/red; en cluster pequeño puede **fallar** crear topics si no hay brokers suficientes |
| `num.partitions` ↑ | Más paralelismo de consumidores; **no bajar** luego es trivial (hay que migrar) |
| `retention.ms` / hours | Cuánto tiempo se guarda el evento; más retención = más disco |
| `group.id` (consumidor) | Otro grupo = vuelve a leer el topic “desde su offset” (como un suscriptor nuevo) |
| Timeouts (`session.timeout`, etc.) | Cuándo Kafka considera muerto un consumidor y rebalancea |

**Importante:** cambiar RF o particiones en caliente puede exigir recrear topics o herramientas de reasignación; no es un “toggle” inocente (en AndesStay hay cuidado con RF en EC2).

---

## 8. ¿Qué pasa con muchas réplicas y menos grupos de consumidores?

- **Muchas réplicas (RF alto):** más seguridad ante fallos; más costo (disco, red, lag de réplica). Si RF > N° de brokers → **no se puede** (o topics unhealthy).
- **Menos consumer groups:** menos “suscriptores independientes” del mismo topic.
  - 1 grupo con 3 instancias = se **reparten** particiones (escala el procesamiento).
  - 3 grupos = **cada grupo** recibe todo el flujo (p. ej. audit + notify + analytics).

**Resumen oral:** más réplicas = más resiliencia; menos grupos = menos consumidores “en paralelo lógico” del mismo stream (no confundir con más instancias **dentro** de un mismo grupo).

---

## 9. “¿Cuánto tarda Kafka por defecto?”

Suele referirse a la **retención del log**, no a la latencia de un mensaje:

- Por defecto clásico: **`log.retention.hours = 168` → 7 días**.
- Un mensaje “tarda” milisegundos en publicarse/consumirse; lo que “dura” disponible son esos ~7 días (si no cambias la config).

Otros defaults que a veces preguntan:

- Consumer `session.timeout.ms` ~ **45 s** (versiones recientes; antes 10 s).
- Heartbeat ~ **3 s**.

Si el profe dice “latencia”, responde: **casi en tiempo real (ms)**; si dice “cuánto se guarda”, **7 días por defecto**.

---

## En AndesStay (para amarrar la respuesta)

- **Kafka — dos tópicos:**
  - `reservations.events` → lo consume **auditoría** (`ms-audit`). Retención **7 días** (`604800000`), `cleanup.policy=delete`.
  - `reservations.activity` → lo consume **notify** (grupo `notify-activity`). Retención **24 h** (`86400000`), `cleanup.policy=delete`.
- El productor del segundo tópico es el PR #18 de `andesstay-ms-reservations` (**aún sin merge**). Hasta entonces `NOTIFY_KAFKA_AUTO_STARTUP` sigue en **false**.
- **Clúster Kafka (compose del equipo):** 3 Zookeeper + 3 brokers.
- **RabbitMQ:** comandos asíncronos — email, housekeeping, voucher. **Cabaña lista** (`cabin.ready`) sigue en Rabbit: exchange `cmd.direct`, routing `cabin.ready`, cola `q.cmd.cabin.ready`. Clúster `rabbitmq-1` + `rabbitmq-2`.
- Entrega Kafka: **al menos una vez** → puede haber eventos duplicados en audit si reenvían (ver `GUION-PRESENTACION.md`).

---

## Mini ensayo oral (30–40 s)

> “En AndesStay usamos Rabbit para tareas: al confirmar una reserva se publican comandos a colas; cabin.ready también va por Rabbit. En Kafka hay dos tópicos: reservations.events lo consume auditoría (retención 7 días) y reservations.activity lo consume notify (retención 24 horas). El clúster de laboratorio tiene tres Zookeeper y tres brokers. Un broker es el servidor; las réplicas son copias de particiones. Si el factor de réplica supera el número de brokers, el topic no se sostiene. Hoy el listener Kafka de notify sigue apagado hasta que el productor de activity esté mergeado y desplegado.”

---

## Pendiente

- [ ] Flashcards (pregunta → respuesta de 1 línea), si se piden.
