# Instrucciones para agentes (Claude u otros) — LEER PRIMERO

Este repositorio es un **trabajo grupal de 4 personas**, cada una apoyada por su propio agente.
Varios agentes trabajan en paralelo sin verse entre sí: **el repositorio es la única memoria compartida**.
Si no queda escrito aquí, el siguiente agente no lo sabrá.

## 1. Al iniciar una sesión (obligatorio, en este orden)

1. `git pull` (o `git fetch` + merge de `main`) para tener lo último.
2. Leer:
   - `docs/MEMORIA.md` → qué es el trabajo, enunciado, criterios, decisiones y convenciones.
   - `docs/ESTADO.md` → tablero de tareas: qué está hecho, en curso, pendiente y de quién.
   - `docs/EQUIPO.md` → quién es quién y qué secciones le tocan.
   - Las **3 últimas entradas** de `docs/bitacora/` (`ls docs/bitacora | grep -v PLANTILLA | sort | tail -3`).
3. Preguntar al usuario **quién es** (nombre de integrante) si no lo dijo. Todo lo que hagas se registra a su nombre.
4. Resumirle al usuario en 3–5 líneas el estado actual y qué le toca o qué podría tomar.

## 2. Antes de trabajar en algo

- **Reclamar la tarea** en `docs/ESTADO.md` (estado `EN CURSO`, responsable, fecha) y hacer commit + push
  **de inmediato**, antes de empezar. Así otro agente no duplica el trabajo.
- No tocar secciones/archivos que estén `EN CURSO` por otra persona salvo que el usuario lo pida
  explícitamente; si pasa, anotarlo en la bitácora.

## 3. Dónde va cada cosa

| Carpeta / archivo | Contenido | Regla |
|---|---|---|
| `entrada/` | Archivos originales que suben los integrantes (enunciado, PDFs, datos, plantillas) | **Nunca modificar.** Solo agregar. Registrar cada archivo en `entrada/README.md` |
| `secciones/` | El texto del documento, **un archivo Markdown por sección** (`01-introduccion.md`, …) | Cada sección tiene un dueño (ver `EQUIPO.md`) |
| `recursos/` | Material de apoyo generado: tablas, gráficos, scripts, cálculos, notas de lectura | Nombrar con prefijo de sección: `03-grafico-ventas.png` |
| `entregables/` | Versiones finales ensambladas (`.docx`, `.pdf`, `.pptx`) | Solo se genera al integrar; nombre con fecha/versión |
| `docs/MEMORIA.md` | Conocimiento estable: enunciado resumido, criterios, decisiones, convenciones, fuentes | Actualizar cuando se decide algo |
| `docs/ESTADO.md` | Tablero vivo de tareas y preguntas abiertas | Actualizar al empezar y al terminar |
| `docs/bitacora/` | Registro de cada sesión de trabajo (un archivo por sesión) | Solo agregar, nunca editar entradas ajenas |

## 4. Al terminar una sesión (obligatorio)

1. Crear una entrada de bitácora nueva copiando `docs/bitacora/_PLANTILLA.md` a
   `docs/bitacora/AAAA-MM-DD_HHMM_<persona>_<tema-corto>.md` (hora en 24h, persona en minúsculas sin tildes).
   Ejemplo: `2026-12-11_1530_ana_introduccion.md`.
   Un archivo por sesión → no hay conflictos de git entre agentes.
2. Actualizar `docs/ESTADO.md` (marcar `HECHO`/`EN REVISIÓN`, agregar tareas nuevas que surgieron).
3. Si se tomó una decisión que afecta a todos (formato, enfoque, citas, terminología), agregarla a
   `docs/MEMORIA.md` → sección *Decisiones*.
4. `git add` + commit con mensaje `[persona] qué se hizo` + push.
5. Decirle al usuario qué quedó hecho y qué queda pendiente.

## 5. Reglas de convivencia

- **Escribir en español**, mismo registro y formato que lo definido en `MEMORIA.md`.
- No reescribir el trabajo de otro integrante sin que el usuario lo pida. Si ves un error en una sección ajena,
  anótalo en `ESTADO.md` → *Observaciones para otros* en lugar de corregirlo.
- No borrar información de `MEMORIA.md` ni de la bitácora; si algo cambió, tacharlo (`~~texto~~`) y explicar.
- Citas y fuentes: toda fuente usada se registra en `MEMORIA.md` → *Fuentes*.
- Si hay conflicto de git, resolverlo conservando el trabajo de ambos; nunca `push --force` a `main`.
- Cuando el usuario suba archivos en la conversación, copiarlos a `entrada/` (o `recursos/` si son
  generados) y registrarlos en `entrada/README.md` antes de usarlos.

## 6. Ramas y git

- `main` = versión integrada y aceptada por el grupo.
- Cada agente trabaja en su propia rama y la integra a `main` (merge o PR) al terminar la sesión.
  Si la herramienta asigna una rama automática (p. ej. `claude/...`), usar esa.
- Hacer commits pequeños y frecuentes. Hacer pull antes de push.

## 7. Documento final

El texto se escribe en Markdown por secciones (fácil de combinar en git; un `.docx` es binario y
no se puede fusionar entre 4 personas). Al final, un agente ensambla todas las secciones en
`entregables/` con el formato requerido (ver `MEMORIA.md` → *Formato de entrega*).
