---
name: indice
description: "Índice de los 15 formularios de Contratos de trabajo y contratación laboral — Contratos y pactos IV. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Contratos de trabajo y contratación laboral — Contratos y pactos IV: índice de formularios

> Plugin `formularios-contratos-de-trabajo-contratos-4` · 15 formularios · normativa revisada el 25-11-2026.

## Qué es

Para contratar: contratos indefinidos, temporales y formativos tras la reforma de 2021, fijos discontinuos, relaciones laborales especiales (alta dirección, deportistas, artistas, representantes de comercio, hogar), periodo de prueba, pactos y cláusulas del contrato, ETT y cesión de trabajadores, y su información y comunicación.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-contratos-de-trabajo-contratos-4:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-contratos-de-trabajo`: Recursos, Escritos de trámite, Comunicaciones y cartas y Actas, estatutos y escrituras
- `formularios-contratos-de-trabajo-contratos-1`: Contratos y pactos I
- `formularios-contratos-de-trabajo-contratos-2`: Contratos y pactos II
- `formularios-contratos-de-trabajo-contratos-3`: Contratos y pactos III

### Contratos, pactos y cláusulas (15)

| Código | Formulario | Skill |
|---|---|---|
| LAB-0041 | Contrato temporal del Plan de Recuperación (en valenciano) | `contrato-temporal-plan-recuperacion-valenciano-lab-0041` |
| LAB-0042 | Contrato temporal del Plan de Recuperación (en gallego) | `contrato-temporal-plan-recuperacion-gallego-lab-0042` |
| LAB-0043 | Contrato temporal del Plan de Recuperación (en euskera) | `contrato-temporal-plan-recuperacion-euskera-lab-0043` |
| LAB-0044 | Contrato temporal del Plan de Recuperación (en catalán) | `contrato-temporal-plan-recuperacion-catalan-lab-0044` |
| LAB-0045 | Contrato temporal del Plan de Recuperación | `contrato-temporal-plan-recuperacion-lab-0045` |
| LAB-0054 | Contrato laboral temporal (en valenciano) | `contrato-laboral-temporal-valenciano-lab-0054` |
| LAB-0055 | Contrato laboral temporal (en gallego) | `contrato-laboral-temporal-gallego-lab-0055` |
| LAB-0056 | Contrato laboral temporal (en euskera) | `contrato-laboral-temporal-euskera-lab-0056` |
| LAB-0057 | Contrato laboral temporal (en catalán) | `contrato-laboral-temporal-catalan-lab-0057` |
| LAB-0060 | Contrato laboral indefinido (en valenciano) | `contrato-laboral-indefinido-valenciano-lab-0060` |
| LAB-0085 | Contrato laboral por tiempo indefinido | `contrato-laboral-tiempo-indefinido-lab-0085` |
| LAB-0129 | Contrato tipo del convenio colectivo para jugadores profesionales de baloncesto de la Liga ACB | `contrato-tipo-convenio-colectivo-jugadores-lab-0129` |
| LAB-0130 | Contrato tipo del convenio colectivo para jugadores profesionales de balonmano de la Liga ASOBAL | `contrato-tipo-convenio-colectivo-jugadores-lab-0130` |
| LAB-0131 | Contrato tipo del convenio colectivo para corredores ciclistas profesionales | `contrato-tipo-convenio-colectivo-corredores-ciclistas-lab-0131` |
| LAB-0132 | Contrato tipo del convenio colectivo para futbolistas profesionales | `contrato-tipo-convenio-colectivo-futbolistas-lab-0132` |
