# Task-Ticket — Esquema base

App sencilla para **leer**, **responder** y **priorizar** tickets de soporte. Cada ticket entra clasificado
automáticamente y el equipo corrige; el sistema aprende de esas correcciones.

- App publicada (datos compartidos): https://claude.ai/artifact/RWeAauqfBWed7L6yFuy55G
- Código: `prototipo/index.html` (un solo archivo, sin dependencias ni backend)

## 1. Alcance (v1)

| Incluye | No incluye (por ahora) |
|---|---|
| Clasificación automática al entrar: 5 prioridades + 5 categorías | Envío real de correos al cliente |
| Bandeja ordenada por prioridad (N1 → N5) | SLA y notificaciones |
| Conversación por ticket: respuestas, notas internas, mensajes del cliente | Asignación a equipos |
| Historial de acciones en la misma línea de tiempo | Reportes / métricas |
| Corregir prioridad/categoría, ▲ / ▼, confirmar → el sistema aprende | |
| Prioridades editables (nombre, cuándo usarla, palabras clave) | |
| Importar tickets desde CSV | |

## 2. Flujo de estados

```
 entra ─▶ clasificación automática ─▶ NUEVO ──tomar / responder──▶ EN ATENCIÓN ──resolver──▶ RESUELTO
                                                                       ▲                       │
                                                                       └── reabrir / el cliente vuelve a escribir
```

Aparte del estado, cada ticket tiene una marca **validado**: `false` mientras la clasificación es la automática,
`true` cuando alguien del equipo la confirma o la cambia.

## 3. Clasificación

### Prioridades (5, editables)

| ID | Nombre inicial | Cuándo usarla |
|---|---|---|
| N1 | Crítica | Servicio caído, muchos usuarios o dinero en riesgo |
| N2 | Alta | Un usuario bloqueado o una función clave rota |
| N3 | Media | Algo funciona mal pero hay alternativa |
| N4 | Baja | Consultas y gestiones sin impacto inmediato |
| N5 | Planificada | Ideas, mejoras y comentarios para el roadmap |

Los IDs son fijos (el modelo aprende sobre ellos); nombre, descripción y palabras clave se editan desde **Prioridades**.

### Categorías (fijas, del dataset `data/tickets.csv`)

`billing` Facturación · `bug` Error / Bug · `account_access` Acceso a cuenta · `feature_request` Solicitud de mejora · `other` Otro

### Auto-aprendizaje

- Clasificador **Naive Bayes** sobre asunto + mensaje: un modelo para categoría y otro para prioridad
  (este último usa también la categoría como señal).
- Punto de partida: palabras clave por categoría y las palabras clave editables de cada prioridad.
- Aprende de cada decisión del equipo: **Confirmar clasificación**, cambiar prioridad o categoría, **▲ / ▼**.
  Un ejemplo por ticket (el último reemplaza al anterior); pesa el doble que una palabra clave.
- Después de aprender (o de editar las prioridades), los tickets abiertos **sin validar** se reclasifican solos.
- Panel **Aprendizaje**: decisiones aprendidas, % de clasificaciones automáticas que el equipo dejó igual,
  y acierto de categoría frente al CSV (evaluado sin que el modelo haya visto ese ticket). Estado inicial: 17/20.

## 4. Almacenamiento (sin backend)

La página publicada usa la **base de datos compartida del Artifact**: todos los que abren el enlace ven y editan
los mismos datos en vivo. Abriendo `prototipo/index.html` directamente, funciona en **modo local** (localStorage
de ese navegador; se puede importar `data/tickets.csv`).

| Colección | Documento | Contenido |
|---|---|---|
| `tickets` | `T-1001`… | El ticket y su clasificación actual |
| `actividad` | id automático | Mensajes (`rol`: soporte / nota / cliente) y eventos, con `ticketId` |
| `ejemplos` | id del ticket | Lo aprendido de ese ticket |
| `config` | `niveles` | Las 5 prioridades editadas |

## 5. Modelo de datos

```ts
type Estado    = 'nuevo' | 'reconocido' | 'resuelto';
type Categoria = 'billing' | 'bug' | 'account_access' | 'feature_request' | 'other';
type NivelId   = 'N1' | 'N2' | 'N3' | 'N4' | 'N5';

interface Ticket {
  id: string;                 // "T-1001"
  titulo: string;             // subject
  descripcion: string;        // body: primer mensaje del cliente
  reportadoPor: string;
  referencia?: Categoria;     // expected_category del CSV (sólo para medir aciertos)
  creadoEn: string;
  estado: Estado;
  categoria: Categoria;       // actual
  nivel: NivelId;             // actual
  auto: { categoria: Categoria; nivel: NivelId; pc: number; pn: number; en: string }; // lo que propuso el sistema
  validado: boolean;
  validadoPor?: string;       // id de usuario
  reconocidoPor?: string;
  reconocidoEn?: string;
  actualizadoEn: string;
}

interface Actividad {
  ticketId: string;
  tipo: 'mensaje' | 'evento';
  rol?: 'soporte' | 'nota' | 'cliente';  // mensajes
  texto?: string;
  accion?: string;                       // eventos: "cambió la prioridad", "tomó el ticket"…
  detalle?: string;                      // "N3 → N1 Crítica"
  autorId: string | null;                // null = Sistema
  fecha: string;
}

interface Ejemplo { texto: string; categoria: Categoria; nivel: NivelId; acierto: boolean; autorId: string; fecha: string; }
interface Nivel   { id: NivelId; nombre: string; descripcion: string; palabras: string; }
```

## 6. Pantallas

1. **Bandeja** — contadores por prioridad (con "sin validar"), filtros por estado y categoría, búsqueda.
2. **Detalle** — conversación + historial en una línea de tiempo; editor con *Responder al cliente*,
   *Nota interna* y *Registrar mensaje del cliente*; ficha lateral con prioridad, ▲ / ▼, categoría, origen
   (automático con confianza, o validado) y estado.
3. **Nuevo ticket** e **Importar CSV** — se clasifican al crearse.
4. **Prioridades** — editar los 5 niveles; al guardar se reclasifican los tickets sin validar.
5. **Aprendizaje** — métricas, tabla contra la referencia y reinicio.
