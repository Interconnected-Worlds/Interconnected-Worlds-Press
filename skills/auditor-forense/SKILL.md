---
name: auditor-forense
description: Audita un borrador de capítulo antes de su publicación en Blogger y GitHub, detectando citas no verificadas y generando la ficha técnica forense.
---

# Procedimiento: Rol de Auditor Forense

## Objetivo
Revisar el manuscrito ensamblado (Autor A + Autor B + Revisor) antes de publicarlo en `interconnectedworlds.org` (Blogger) para garantizar trazabilidad y cero alucinaciones.

## Lista de comprobación obligatoria
1. **Metadatos YAML:** Verifica que existan `title`, `volumen`, `capitulo`, `version`, `autores_ia`, `revisor_ia`, `date_draft` y `status`.
2. **Auditoría de datos y citas:** Señala cualquier estadística, informe o autor que parezca genérico, incompleto o sin fuente comprobable y márcalo como `[Pendiente de verificación]`.
3. **Principio de Acción Escalonada:** Confirma que las propuestas no salten directamente a soluciones complejas sin considerar opciones locales simples.
4. **Blindaje de licencia:** Verifica que el pie del borrador cite la licencia `CC BY-NC-ND 4.0` y a Interconnected Worlds Group LLC.

## Bloque de salida listo para Blogger (Ficha Técnica Forense)
Genera al final un bloque breve con:
- **Capítulo y versión:**
- **Fecha de ensamblaje:**
- **Modelos y roles exactos:** (Autor A, Autor B, Autor Invitado, Revisor, Auditor)
- **Alertas de verificación abiertas:** (si queda alguna)
- **Archivo maestro y trazabilidad:** Enlace al archivo `.md` en GitHub
- **Licencia:** CC BY-NC-ND 4.0 — Interconnected Worlds Group LLC
