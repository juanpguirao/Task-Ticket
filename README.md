# Task-Ticket

Bandeja de tickets de soporte que **clasifica automáticamente** cada ticket en una categoría y una de
**5 prioridades**, permite **responder** al cliente dentro del ticket y **aprende** de las correcciones del equipo.

- **App publicada (datos compartidos):** https://claude.ai/artifact/RWeAauqfBWed7L6yFuy55G
- **Código:** `prototipo/index.html`, un solo archivo HTML + JS, sin dependencias ni backend.
- **Diseño técnico detallado:** [`docs/ESQUEMA.md`](docs/ESQUEMA.md)

---

## 1. Bases de la aplicación

| Principio | Qué significa |
|---|---|
| **Sencilla** | Leer, responder, priorizar y resolver. Nada más en esta versión. |
| **Automática** | Ningún ticket queda "sin calificar": entra ya con categoría y prioridad. |
| **El equipo manda** | La clasificación automática es una propuesta; cualquier persona del equipo la confirma o la corrige. |
| **Aprende** | Cada confirmación o corrección entrena el modelo y mejora las siguientes propuestas. |
| **Compartida sin backend** | Los datos viven en la base de datos del propio Artifact; todos ven lo mismo en vivo. |
| **Trazable** | Cada mensaje y cada cambio queda en la línea de tiempo del ticket, con autor y fecha. |

### Prioridades (5, editables)

| ID | Nombre inicial | Cuándo usarla |
|---|---|---|
| **N1** | Crítica | Servicio caído, muchos usuarios o dinero en riesgo. Atender ya. |
| **N2** | Alta | Un usuario bloqueado o una función clave rota. |
| **N3** | Media | Algo funciona mal pero hay alternativa. |
| **N4** | Baja | Consultas y gestiones sin impacto inmediato. |
| **N5** | Planificada | Ideas, mejoras y comentarios para el roadmap. |

Los IDs (N1–N5) son fijos; el nombre, la descripción y las palabras clave se pueden cambiar.

### Categorías

Facturación · Error / Bug · Acceso a cuenta · Solicitud de mejora · Otro

(Corresponden a `billing`, `bug`, `account_access`, `feature_request` y `other` del archivo `data/tickets.csv`.)

### Estados del ticket

```
entra ─▶ clasificación automática ─▶ NUEVO ──tomar / responder──▶ EN ATENCIÓN ──resolver──▶ RESUELTO
                                                                     ▲                         │
                                                                     └── reabrir / el cliente vuelve a escribir
```

Además, cada ticket está **sin validar** (clasificación automática) o **validado** (alguien la confirmó o la cambió).

---

## 2. Cómo usar el sistema

### Abrir la app

- **Compartida:** abre el enlace publicado. Es privado por defecto; para que el equipo entre, compártelo desde el
  menú **Compartir** del Artifact con acceso de **Colaborador** (quien sólo tenga acceso de lectura verá la app
  pero no podrá modificar nada).
- **Local (pruebas):** abre `prototipo/index.html` en el navegador. Funciona igual, pero los datos se guardan sólo
  en ese navegador y empieza vacío: usa **Importar CSV** con `data/tickets.csv`.

La cabecera indica el modo: **● Compartido en vivo** o **Modo local**.

### La bandeja

- Los **contadores** de arriba muestran cuántos tickets abiertos hay en cada prioridad y cuántos faltan por validar.
  Haz clic en uno para filtrar por esa prioridad.
- La lista está ordenada de **N1 a N5** y, dentro de cada prioridad, del más antiguo al más nuevo.
- Filtros: búsqueda por texto o ID, categoría y estado (*Abiertos*, *Sin validar*, *Nuevos*, *En atención*,
  *Resueltos*, *Todos*).
- Cada fila indica si la clasificación es **auto · %** (confianza del sistema) o **✓ validado**, y cuántos mensajes tiene.

### Trabajar un ticket

1. **Leer** la conversación en el centro: primero el mensaje del cliente, después la clasificación automática y
   todo lo que haya ocurrido.
2. **Revisar la clasificación** en la ficha de la derecha:
   - Si es correcta → **Confirmar clasificación**.
   - Si no → elige otra **prioridad** o **categoría**, o usa **▲ Más importante / ▼ Menos importante**.
   - Cualquiera de estas acciones marca el ticket como validado y **enseña al sistema**.
3. **Tomar el ticket** (pasa a *En atención*) o directamente responder.
4. **Escribir** en el editor de abajo, eligiendo el tipo:
   - **Responder al cliente** — respuesta del equipo. Si el ticket estaba *Nuevo*, pasa a *En atención*.
   - **Nota interna** — sólo para el equipo, se ve en amarillo.
   - **Registrar mensaje del cliente** — para anotar lo que el cliente contestó por otro canal.
     Si el ticket estaba resuelto, se reabre.
   - `Ctrl + Enter` envía.
5. **Marcar resuelto** cuando termine. Se puede **Reabrir** después.

> La app no envía correos: las respuestas quedan registradas en el ticket.

### Crear o importar tickets

- **+ Nuevo ticket:** asunto, quién lo reporta y el mensaje. Se clasifica al crearse.
- **Importar CSV:** columnas `id, subject, body, expected_category` (la última es opcional y sólo sirve para medir
  aciertos). Los IDs que ya existen se omiten. Cada ticket importado se clasifica automáticamente.

### Editar las prioridades

Botón **Prioridades**: para cada nivel puedes cambiar el **nombre**, el texto de **cuándo usarla** y sus
**palabras clave** (separadas por espacios; en inglés o español). Al pulsar **Guardar y reclasificar**, todos los
tickets abiertos sin validar se vuelven a clasificar con la nueva configuración.

### Ver qué aprendió el sistema

Botón **Aprendizaje**:

- **Decisiones aprendidas** del equipo.
- **% de clasificaciones automáticas que el equipo dejó igual** — sube a medida que el sistema aprende.
- **Categorías acertadas frente al CSV de referencia** — cada ticket se evalúa con un modelo que no aprendió de
  ese mismo ticket, para que el número sea honesto.
- **Reiniciar aprendizaje** (pide pulsar dos veces) borra lo aprendido; las clasificaciones ya validadas de los
  tickets se mantienen.

---

## 3. Cómo funciona por dentro

### Clasificador

- **Naive Bayes** sobre el texto del asunto + mensaje (sin acentos, sin palabras vacías, con una raíz simple de
  cada palabra). Funciona con tickets en inglés y en español.
- Dos modelos: uno para la **categoría** y otro para la **prioridad**. El de prioridad usa también la categoría
  como pista (por ejemplo, una *Solicitud de mejora* tiende a N5).
- **Conocimiento inicial:** palabras clave por categoría (en el código) y las palabras clave de cada prioridad
  (editables). Con eso, antes de aprender nada, acierta la categoría de 17 de los 20 tickets de referencia.

### Aprendizaje

- Cada decisión del equipo se guarda como **ejemplo** (uno por ticket; la última decisión reemplaza a la anterior).
- Un ejemplo del equipo pesa **el doble** que una palabra clave inicial (`PESO_USUARIO = 2` en el código).
- Después de aprender, los tickets **abiertos y sin validar** se reclasifican solos. Los validados nunca se tocan.
- Lo aprendido es **compartido**: las correcciones de una persona mejoran las propuestas para todo el equipo.

### Almacenamiento

| Colección | Documento | Contenido |
|---|---|---|
| `tickets` | `T-1001`, … | El ticket, su clasificación actual y la propuesta automática original |
| `actividad` | id automático | Mensajes (respuesta, nota, cliente) y eventos, enlazados por `ticketId` |
| `ejemplos` | id del ticket | Lo que el sistema aprendió de ese ticket |
| `config` | `niveles` | Las 5 prioridades con sus nombres y palabras clave |

En modo local, lo mismo se guarda en el `localStorage` del navegador.

---

## 4. Estructura del proyecto

```
Task-Ticket/
├── README.md              ← este archivo
├── data/tickets.csv       ← 20 tickets de referencia con su categoría esperada
├── docs/ESQUEMA.md        ← diseño técnico: modelo de datos, colecciones, flujos
└── prototipo/index.html   ← la aplicación completa
```

## 5. Publicar cambios

La app publicada se actualiza volviendo a publicar `prototipo/index.html` en el mismo Artifact (desde Claude Code).
Los datos compartidos (tickets, conversación, aprendizaje y prioridades) se conservan entre versiones.

## 6. Límites conocidos

- No envía correos ni recibe tickets por correo: los mensajes del cliente se registran a mano o por CSV.
- No hay asignación a personas ni SLA.
- Con pocos ejemplos, el aprendizaje es sensible: conviene validar varios tickets de cada tipo antes de confiar
  en la prioridad automática.
- La base compartida admite hasta 25.000 documentos (cada ticket, mensaje o evento cuenta uno).
