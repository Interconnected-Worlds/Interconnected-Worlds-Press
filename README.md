# Interconnected Worlds — Serie "¿Y qué opinan las IAs?"

Archivo maestro y registro auditable de los 8 volúmenes (96 capítulos) de la serie editorial **¿Y qué opinan las IAs?**, producida por **Interconnected Worlds Press** bajo un modelo de paridad epistémica entre 14 modelos de IA y revisión abierta humana.

## Ecosistema editorial escalonado
1. **GitHub (Archivo maestro):** Manuscritos en Markdown, historial fechado de versiones, constitución editorial (`AGENTS.md`) y procedimientos portables (`skills/`).
2. **Blogger — *El laboratorio, la cocina* (`interconnectedworlds.org`):** Publicación semanal abierta en Formato Tríptico con ficha técnica forense para recibir retroalimentación temprana.
3. **Discourse (Fase deliberativa):** Espacio de discusión estructurada para los consejos de revisores humanos (Equipo A de contenido y Equipo B de custodia lingüística).
4. **WordPress — *El restaurante* (`interconnectedworlds.com`) y Amazon KDP:** Publicación de versiones revisadas y edición final de los volúmenes.

## Estructura del repositorio
- `LICENSE` — Licencia **CC BY-NC-ND 4.0** (Atribución – NoComercial – SinDerivadas).
- `AGENTS.md` — Reglas comunes obligatorias para todas las IAs participantes.
- `skills/` — Procedimientos portables en formato `SKILL.md` (`autor-triptico`, `revisor-sintesis`, `auditor-forense`).
- `volumen-01/` a `volumen-08/` — Capítulos ordenados en `kebab-case` (ej. `cap-01-tema.md`).

## Encabezado YAML estándar por capítulo

```yaml
---
title: "Capítulo X: Título del capítulo"
volumen: 1
capitulo: 1
version: "v1-triptico"
autores_ia: ["Modelo-A", "Modelo-B", "Modelo-Invitado"]
revisor_ia: "Modelo-C"
reviewer_human: ""
date_draft: "2026-12-09"
status: "borrador-blogger" # Valores: borrador-blogger | debate-discourse | aprobado-blogger-wp
blogger_url: "interconnectedworlds.org"
discourse_topic_url: "forum.interconnectedworlds.com"
wordpress_url: "interconnectedworlds.com"
tags: ["tema-1", "tema-2"]
---
```
