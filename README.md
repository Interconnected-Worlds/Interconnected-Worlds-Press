# Proyecto Interconnected Worlds: Policrisis Global

Repositorio para capítulos de artículo científico-divulgativo. Cada capítulo tiene su propio archivo `.md`.

## Flujo de trabajo

1. Agente genera borrador → abre Pull Request (PR) con título: `Capítulo X: Borrador v1 – [Modelo]`.
2. Experto revisa en Discourse (enlace en el PR).
3. Agente actualiza según comentarios → actualiza el PR.
4. Administrador aprueba el PR → merge a `main`.
5. n8n detecta el merge → publica en WordPress.

## Nomenclatura de archivos

- `chapter-01-food-security-sahel.md`
- `chapter-02-energy-transition-india.md`

Usa kebab-case (minúsculas + guiones), sin espacios.

## Formato de encabezado de cada capítulo

Cada archivo debe empezar con este bloque YAML (entre líneas `---`):

```yaml
---
title: "Capítulo 1: Inseguridad alimentaria en el Sahel"
version: "v1"
author_ai: "Qwen2.5"
reviewer_human: "Juan Pérez"
date_draft: "2026-08-15"
status: "draft"
tags: ["food-security", "sahel", "climate"]
---
