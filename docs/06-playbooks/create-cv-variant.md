# Playbook: Cómo Crear una Variante del CV

Este playbook describe cómo generar una versión del CV adaptada a un puesto concreto (por ejemplo, detallar marcos de trabajo o resaltar experiencia en IA) sin alterar los hechos del perfil.

---

## 1. Contexto & Cuándo Usarlo

Úsalo cuando una oferta pida extender o reordenar la experiencia. El CV es un **documento derivado**: la verdad vive en el *perfil maestro* privado (`cv/perfil-maestro.md`, carpeta ignorada por git; ver [`01-product/04-content-model.md`](../01-product/04-content-model.md)). Una variante nunca crea hechos nuevos.

**Qué sí puede cambiar:** orden de logros y competencias, secciones nuevas que detallen experiencia real y el énfasis del resumen.
**Qué nunca cambia:** cargos, fechas, cifras y empresas. Ni se afirman certificaciones inexistentes: el maestro lista solo las verificables.

---

## 2. Checklist Previo

- [ ] El detalle nuevo es **experiencia real** del autor, con su nivel indicado (aplicada, formación o certificada). Si no lo sabes, **pregunta**: no lo inventes.
- [ ] Está (o se añadirá primero) en `cv/perfil-maestro.md`, §8 «Variantes».
- [ ] Sabes el destino: envío directo (con teléfono) o público (sin teléfono).

---

## 3. Paso a Paso

1. **Parte del canónico.** Copia `cv/CV_Samuel_Sarmientos.html` a `cv/variantes/CV_Samuel_Sarmientos_<Puesto>_<Foco>.html`. Nunca copies otra variante ni un archivo de `cv/archivo/` (histórico, con datos obsoletos).
2. **Edita solo el énfasis.** Añade o reordena secciones; reutiliza las clases CSS del canónico (`section-title`, `skills-table`, `role-block`).
3. **Marca el origen.** Cambia el comentario inicial del HTML para indicar que es una variante derivada y qué se añadió.
4. **Genera el PDF** desde el HTML (Chrome o Edge en modo headless con `--print-to-pdf` y `--no-pdf-header-footer`). Conserva el mismo número de páginas que el canónico (la página 1 y la 2 tienen saltos fijos).
5. **Regístrala** en el maestro, §8: puesto, fecha, qué cambia y archivos.

---

## 4. Verificación Obligatoria

- [ ] Compara cargos, fechas y cifras contra el maestro (por ejemplo, con `diff` contra el canónico: solo debe aparecer lo añadido).
- [ ] Ninguna afirmación de certificación que el maestro no tenga.
- [ ] El PDF público **no** contiene teléfono; el de envío directo sí.
- [ ] El PDF no desborda a una página extra.

---

## 5. Reglas

- Las variantes viven en `cv/variantes/` (ignorada por git). **Nunca** las subas al repositorio ni a `public/`.
- Solo `public/cv-samuel-sarmientos.pdf` es público, y sale del canónico, no de una variante.
- Si un hecho cambia (nuevo cargo, nueva cifra), se corrige primero en el maestro, luego en el canónico, el sitio y LinkedIn, y por último se regeneran las variantes.
