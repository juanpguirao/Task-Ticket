# Task-Ticket — Esquema base

App sencilla para **leer**, **reconocer** y **calificar** tickets de incidentes por prioridad.

## 1. Alcance (v1)

| Incluye | No incluye (por ahora) |
|---|---|
| Bandeja de tickets ordenada por prioridad | Autenticación / roles |
| Lectura del detalle del ticket | Asignación a equipos |
| Reconocer ticket ("lo vi, me hago cargo") | SLA y notificaciones |
| Clasificar categoría + prioridad P1–P4 con sugerencia automática y auto-aprendizaje | Integraciones (correo, chat) |
| Marcar como resuelto | Reportes / métricas |
| Historial de acciones por ticket | |

## 2. Flujo de estados

```
 ┌───────┐  leer + reconocer  ┌────────────┐  calificar  ┌─────────────┐  resolver  ┌──────────┐
 │ NUEVO │ ─────────────────▶ │ RECONOCIDO │ ──────────▶ │ CLASIFICADO │ ─────────▶ │ RESUELTO │
 └───────┘                    └────────────┘             └─────────────┘            └──────────┘
                                                            ▲        │
                                                            └────────┘ recalificar
```

- Un ticket **no se puede calificar sin reconocerlo** primero (garantiza que alguien lo leyó).
- La prioridad puede cambiarse mientras no esté resuelto; cada cambio queda en el historial.

## 3. Clasificación: categoría + prioridad

Dataset de referencia: `data/tickets.csv` (20 tickets de soporte, columna `expected_category`).

| Categoría (`expected_category`) | Etiqueta en la app |
|---|---|
| `billing` | Facturación |
| `bug` | Error / Bug |
| `account_access` | Acceso a cuenta |
| `feature_request` | Solicitud de mejora |
| `other` | Otro |

Prioridad: **P1 Crítica · P2 Alta · P3 Media · P4 Baja**.

## 3.1 Modo de auto-aprendizaje

- Clasificador **Naive Bayes** sobre el texto (asunto + descripción), con dos modelos: categoría y prioridad.
  El modelo de prioridad también usa la categoría como señal.
- **Conocimiento inicial**: palabras clave por categoría y prioridad (en inglés y español), para tener sugerencias
  antes de que el usuario enseñe nada. Acierta 17 de 20 categorías del CSV.
- **El usuario enseña** con cada acción:
  - Guardar una clasificación (acepte o corrija la sugerencia).
  - **▲ Más importante / ▼ Menos importante**: sube o baja un nivel de prioridad.
- Cada decisión del usuario se guarda como ejemplo (uno por ticket; el último reemplaza al anterior) y pesa el doble
  que una palabra clave inicial.
- Panel **🧠 Aprendizaje**: muestra cuántas decisiones aprendió el sistema y qué tanto acierta frente al CSV. Para no
  hacer trampa, cada ticket se evalúa con un modelo que no aprendió de ese ticket. Permite reiniciar lo aprendido.

## 4. Modelo de datos

```ts
type Estado    = 'nuevo' | 'reconocido' | 'clasificado' | 'resuelto';
type Categoria = 'billing' | 'bug' | 'account_access' | 'feature_request' | 'other';
type Prioridad = 'P1' | 'P2' | 'P3' | 'P4';

interface Ticket {
  id: string;              // "T-1001"
  titulo: string;          // subject
  descripcion: string;     // body
  referencia?: Categoria;  // expected_category del CSV (sólo para medir aciertos)
  reportadoPor: string;
  creadoEn: string;        // ISO date
  estado: Estado;
  categoria?: Categoria;   // decidida por el usuario
  prioridad?: Prioridad;   // decidida por el usuario
  reconocidoPor?: string;
  reconocidoEn?: string;
  historial: Evento[];
}

interface Evento {
  fecha: string;
  usuario: string;
  accion: 'creado' | 'reconocido' | 'clasificado' | 'reclasificado'
        | 'más importante' | 'menos importante' | 'resuelto';
  detalle?: string;        // ej. "P3 → P2" o "Facturación, P2 · corrigió la sugerencia"
}

// Lo aprendido del usuario: un ejemplo por ticket
interface Ejemplo { texto: string; categoria: Categoria; prioridad: Prioridad; fecha: string; }
```

## 5. Orden de la bandeja

1. Los no calificados van **arriba** (ordenados por la prioridad que sugiere el sistema); luego P1 → P4.
2. Dentro de la misma prioridad: más antiguo primero.
3. Resueltos ocultos por defecto (filtro).

## 6. Pantallas

1. **Bandeja** — lista con filtros por estado y prioridad, contadores por nivel.
2. **Detalle** — descripción, *Reconocer*, sugerencia del sistema, selector de categoría y prioridad, ▲/▼, *Resolver*, historial.
3. **Nuevo ticket** — formulario mínimo (asunto, descripción, reportado por).
4. **Aprendizaje** — decisiones aprendidas, precisión vs. CSV, reiniciar.

El prototipo visual de estas pantallas está en `prototipo/index.html`.

## 7. Estructura del proyecto (propuesta)

```
Task-Ticket/
├── data/tickets.csv         ← tickets de referencia
├── docs/ESQUEMA.md          ← este documento
├── prototipo/index.html     ← esquema visual navegable (HTML + JS, sin dependencias)
├── frontend/                ← (fase 2) React + Vite
│   └── src/{components,pages,lib/prioridad.ts}
└── backend/                 ← (fase 2) API REST + SQLite
    └── src/{routes/tickets,db,models}
```

### API prevista (fase 2)

| Método | Ruta | Acción |
|---|---|---|
| GET    | `/tickets?estado=&prioridad=` | Listar (ya ordenado) |
| GET    | `/tickets/:id` | Detalle + historial |
| POST   | `/tickets` | Crear |
| POST   | `/tickets/:id/reconocer` | Reconocer |
| GET    | `/tickets/:id/sugerencia` | Categoría y prioridad sugeridas + confianza |
| POST   | `/tickets/:id/clasificar` | `{ categoria, prioridad }` → guarda y entrena |
| POST   | `/tickets/:id/votar` | `{ delta: 1 o -1 }` → más/menos importante, entrena |
| POST   | `/tickets/:id/resolver` | Resolver |
