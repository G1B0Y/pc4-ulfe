# PC4 — Trabajo grupal

Repositorio del trabajo grupal (4 integrantes). Cada integrante trabaja con su propio agente de IA;
todo el contexto compartido vive en este repositorio.

## Empieza aquí

| Si eres… | Lee |
|---|---|
| Integrante (humano) | Este README y `docs/ESTADO.md` |
| Agente de IA | `CLAUDE.md` (obligatorio) |

## Mapa del repositorio

```
CLAUDE.md            → protocolo para agentes (inicio, trabajo, cierre de sesión)
AGENTS.md            → apunta a CLAUDE.md (para otras herramientas de IA)
docs/
  MEMORIA.md         → qué es el trabajo, enunciado, criterios, decisiones, fuentes
  ESTADO.md          → tablero de tareas: hecho / en curso / pendiente, y preguntas abiertas
  EQUIPO.md          → integrantes, roles y reparto de secciones
  bitacora/          → una entrada por sesión de trabajo (quién, qué, qué falta)
entrada/             → archivos originales subidos (no se modifican)
secciones/           → texto del documento, un .md por sección
recursos/            → gráficos, tablas, cálculos y material de apoyo
entregables/         → documento final ensamblado (.docx / .pdf)
```

## Cómo pedirle algo a tu agente

Al abrir una sesión basta con decir, por ejemplo:

> Soy **Ana**. Revisa el estado del trabajo y sigue con mi sección.

El agente leerá `CLAUDE.md`, se pondrá al día con la memoria, el tablero y la bitácora,
reclamará la tarea y al final dejará registrado lo que hizo.
