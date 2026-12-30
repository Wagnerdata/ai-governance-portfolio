# 03 – HR screening agent

Last updated: 2026-12-30

Fictitious case study: an HR screening agent from a fictitious vendor, "TalentFlow". No real company or data.

- [HR screening agent](hr-screening-agent.md) — draft v0.3.3 (sources checked; folder-02 lessons and kernel v0.6.0 facts applied; author verifications for B19 parts 1–4)
- [AI risk register and Statement of Applicability](risk-register-soa.md) — draft v0.1.3 (deployer; 13 risks, 38 Annex A controls)
- [Impact assessment: DPIA and voluntary FRIA](impact-assessment.md) — draft v0.1.3
- [AI policy](ai-policy.md) — draft v0.1.3 (22 rules)
- [Datasheet for the screening model](datasheet.md) — draft v0.1.1 (provider declaration and employer review; accepted with conditions)
- [Human oversight procedure](human-oversight-procedure.md) — draft v0.1 (procedure per shortlist; four aggregated metrics)

Status: drafts complete; author verification of the open points pending (backlog B19)

---

## Resumen (ES)

Caso ficticio: un empleador grande en España (responsable del despliegue) usa el asistente de selección de TalentFlow (proveedor ficticio) para puntuar y ordenar candidaturas; un reclutador decide cada lista de preseleccionados. Los eventos se sellan en AuraComply. Ninguna empresa ni dato es real.

- **[Expediente del caso](hr-screening-agent.md)** (v0.3.3). Análisis del AI Act para este sistema y de lo que AuraComply puede evidenciar. Conclusión: alto riesgo, art. 6(2) y anexo III, punto 4(a) (verificados por el autor el 30.12.2026); el perfilado cierra la excepción del art. 6(3). Las obligaciones de alto riesgo se aplican desde el 2 de diciembre de 2027, pero el art. 22 y el art. 35 del RGPD y el art. 64.4.d del ET ya se aplican. El estado de cada afirmación está en la §7; muchos artículos del AI Act siguen ⚠️ TO VERIFY.
- **[Registro de riesgos y Declaración de aplicabilidad (SoA)](risk-register-soa.md)** (v0.1.3). 13 riesgos en una escala de 1–3 × 1–3, con criterios de aceptación (B.3). R02 (supervisión de trámite, sesgo de automatización) es el único riesgo residual alto: la puesta en marcha necesita la aprobación de la alta dirección, un control compensatorio (muestra mensual revisada por un segundo revisor) y un plan con fecha; esa aprobación no sustituye la consulta previa del art. 36 RGPD. La SoA cubre los 38 controles: 26 sí, 6 vía proveedor, 5 divididos (datos de entrada del empleador / datos de entrenamiento vía proveedor) y 1 no (A.10.4). Cada control vía proveedor nombra la evidencia que se pide a TalentFlow y cómo se comprueba (A.10.3).
- **[Evaluación de impacto](impact-assessment.md)** (v0.1.3). EIPD (evaluación de impacto relativa a la protección de datos) combinada con una evaluación de impacto en los derechos fundamentales (FRIA) voluntaria. La EIPD es obligatoria: el art. 35(3)(a) RGPD probablemente se aplica y se cumplen claramente tres criterios de WP248 (evaluación o puntuación, interesados vulnerables, tecnología innovadora). La FRIA es voluntaria porque el art. 27(1) no cubre a un empleador privado que no presta servicios públicos; el art. 27(4) permite que complemente la EIPD. Si, tras el control compensatorio, el DPD concluye que R02 sigue siendo alto, se consulta a la autoridad de control antes de la puesta en marcha (lectura del autor; confirmar con Legal). Base jurídica para los datos de candidatos: razonamiento del autor (art. 6(1)(b) y 6(1)(f) RGPD), a confirmar con Legal. La FRIA cita los arts. 7, 8, 15, 21, 27 y 47 de la Carta de los Derechos Fundamentales, verificados por el autor el 30.12.2026.
- **[Política de IA](ai-policy.md)** (v0.1.3). 22 reglas breves ("must / must not") con un anexo de trazabilidad (fuente legal, control y riesgo de cada regla). Entre otras: prohibido inferir emociones (art. 5(1)(f); según las directrices de la Comisión, no vinculantes (interpretación autorizada: TJUE), también cubre a los candidatos en la selección), rechazar a un candidato sin decisión del reclutador (art. 22 RGPD) y usar los registros para evaluar a los reclutadores. No se admiten excepciones a P-03, P-04 ni P-14.
- **[Ficha de datos del modelo](datasheet.md)** (v0.1.1). Declaración del proveedor según los elementos del art. 10 (⚠️ TO VERIFY), con cifras ilustrativas; datos de entrada del empleador y sus pruebas; revisión del empleador. Decisión: **aceptado con condiciones**. C1–C3 bloquean la puesta en marcha (versión del modelo, origen y periodo de la fuente S2, lectura de titulaciones extranjeras); C4 (resultados de sesgo pendientes y plan para los grupos no examinados) vence el 31.3.2027; C5 es una revisión de resultados a los tres meses de uso.
- **[Procedimiento de supervisión humana](human-oversight-procedure.md)** (v0.1). Siete pasos por lista, registrados como en el kernel v0.6.0, que no tiene pasos propios de escalado ni de parada. Cuatro métricas **solo agregadas**: tasa de anulación, tiempo hasta la decisión humana (mediana y percentil 10), proporción de decisiones más rápidas que el tiempo mínimo de revisión y desacuerdo en la muestra mensual. Hay un tamaño mínimo de agregación y las métricas nunca se usan para evaluar a los reclutadores. El kernel aún no calcula estas métricas: se obtienen de la exportación verificada de eventos, de modo que un auditor puede recalcularlas. Tras tres meses dentro de los umbrales, R02 puede revisarse según B.3.

**Puntos pendientes:** verificación por el autor de los artículos del AI Act marcados en la §7 del expediente (entre ellos el capítulo del art. 86), del considerando 26 RGPD contra EUR-Lex y de la guía de la AEPD sobre relaciones laborales (⚠️ TO VERIFY); anonimato tras borrar la clave, por despliegue (⚠️ TO VERIFY).

Interpretación técnica, no asesoramiento legal.
