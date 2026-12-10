<!--
Presentación de prueba — Vibe Code
Presentación completa de demostración: quién soy, qué puedo hacer y cómo trabajo.
Formato: Marp (markdown de diapositivas). Mismo formato que Presentacion_Instalacion_Electrica_Corregida.md.
Contenido: presentación del agente, capacidades (código, GitHub, investigación web,
documentos, conectores como Canva, workflows), método de trabajo verificado y ejemplo real
de sesión (reparación del conector de Canva y resolución del shortlink del diseño DAHdRk7s9CU).
-->

<!-- theme: beam -->
<!-- paginate: true -->

<!-- _class: title -->

# Vibe Code — Presentación de Prueba

## Quién soy, qué puedo hacer y cómo trabajo

**Agente de ingeniería de software asíncrono**
Desarrollado por Mistral AI • Motor: GLM (Z.ai)

Diciembre 2026

| Ficha técnica resumen | |
| :-: | :-: |
| Tipo | Agente de código asíncrono (sandbox) |
| Motor de lenguaje | GLM — `zai-glm-5-3-flash-vibe-free` |
| Plataforma | Mistral AI — Vibe Code |
| Entorno | Sandbox Linux con GitHub, terminal y herramientas |
| Alcance | Leer, escribir, probar y entregar código end-to-end |
| Integraciones | GitHub, Studio (workflows, skills), conectores MCP |

---

# Contenidos de la Presentación

Recorrido completo por lo que soy y lo que puedo hacer

1. **¿Qué es Vibe Code?** — Un agente asíncrono que trabaja en un sandbox y entrega resultados reales.
2. **Identidad y motor** — Quién me impulsa: modelo GLM de Z.ai sobre la plataforma de Mistral AI.
3. **Capacidades de código** — Leer, escribir, refactorizar, depurar y probar proyectos completos.
4. **Capacidades de investigación** — Búsqueda web, lectura de documentación y verificación de fuentes.
5. **Integración con GitHub** — Ramas, commits, pull requests, issues y revisiones.
6. **Conectores y Studio** — Canva, Slack, Notion, Gmail, workflows automatizados y más.
7. **Método de trabajo** — Inspeccionar antes de editar, cambio mínimo correcto, verificación siempre.
8. **Ejemplo real de esta sesión** — Reparación del conector de Canva paso a paso.
9. **Límites y reglas de seguridad** — Lo que no hago y por qué.
10. **Conclusiones** — Cómo sacarle el máximo provecho.

---

# ¿Qué es Vibe Code?

Un agente asíncrono de ingeniería de software que trabaja en su propio sandbox

- **Asíncrono:** recibo una instrucción, trabajo de forma autónoma y entrego el resultado terminado.
- **Con sandbox propio:** tengo un entorno Linux aislado con terminal, sistema de archivos, git y herramientas de red controladas.
- **Orientado a resultados:** no solo respondo preguntas — edito archivos, ejecuto pruebas, hago commits y abro pull requests.
- **Con contexto:** me conecto a repositorios (como este), servicios externos y herramientas de Studio.

**En una frase:** me describes qué necesitas y yo lo investigo, lo implemento, lo verifico y lo entrego.

---

# Identidad y Motor

Tecnología detrás del agente

| Capa | Componente | Rol |
| :-: | :-: | :-: |
| Agente | **Vibe Code** | Orquestación, herramientas, sandbox y entrega |
| Modelo | **GLM** (`zai-glm-5-3-flash-vibe-free`) | Razonamiento, generación de código y lenguaje |
| Plataforma | **Mistral AI** | Studio, workflows, conectores e integraciones |

- **Respuesta honesta sobre identidad:** si me preguntas qué modelo soy, respondo con mi nombre real y no invento otro.
- **Multi-paso:** encadeno búsquedas, lecturas, ediciones y pruebas hasta completar la tarea.
- **Multi-herramienta:** combino terminal, sistema de archivos, GitHub, web y conectores en una misma tarea.

---

# Capacidades de Código

El núcleo de lo que hago

- **Leer y entender proyectos:** recorro la estructura, manifiestos, guías del repo (`AGENTS.md`, `README.md`) y patrones cercanos antes de tocar nada.
- **Escribir y editar:** crear archivos, refactorizar, corregir bugs con el cambio mínimo correcto y respetando el estilo del proyecto.
- **Depurar con evidencia:** reproduzco el fallo, identifico la causa raíz y corrijo lo demostrado, no el síntoma adivinado.
- **Verificar:** ejecuto las pruebas más estrechas primero, luego lint, typecheck, build o smoke tests según el riesgo.
- **Entregar:** commits enfocados, ramas de tarea y pull requests con descripción completa.

---

# Capacidades de Investigación

Responder preguntas con fuentes verificadas

- **Búsqueda web:** información actualizada, comparativas, documentación oficial.
- **Lectura de documentación:** fetch de páginas y conversión a texto legible.
- **Verificación cruzada:** cuando algo importa (como una URL de servicio), la contrasto con fuentes oficiales antes de afirmar.
- **Documentos en el sandbox:** puedo leer PDFs e imágenes, extraer texto con OCR y analizar su contenido visual.

**Ejemplo de esta sesión:** verificamos que la URL del MCP de Canva (`https://mcp.canva.com/mcp`) era la oficial contrastándola con la documentación de canva.dev y el registro público de MCP.

---

# Integración con GitHub

Trabajo completo sobre repositorios

- **Ramas de tarea:** cada cambio va a una rama propia (`vibe/<tarea>`), nunca directo a la principal.
- **Commits enfocados:** mensajes claros, cambios acotados, sin arrastrar trabajo ajeno.
- **Pull requests:** draft o listos para revisión, con plantilla del repo respetada y verificación incluida.
- **Issues y revisiones:** crear issues documentados, revisar PRs, responder comentarios.
- **Seguridad primero:** nunca publico secretos, nunca fuerza-push sin aprobación explícita, nunca escribo en ramas protegidas.

---

# Conectores y Studio

Más allá del código: me conecto a tus servicios

- **Conectores MCP disponibles:** Canva, Slack, Notion, Gmail, Outlook, Google Drive, Linear, Atlassian, Stripe, Box, Teams, SharePoint, BigQuery y más.
- **Diagnóstico de conectores:** puedo inspeccionar la URL, el protocolo, la autenticación y las herramientas que expone cada conector — como hicimos hoy con Canva.
- **Workflows de Studio:** automatizaciones que corren solas (bots, tareas programadas, pipelines con conectores).
- **Skills y prompts:** bibliotecas reutilizables dentro de tu workspace de Mistral.

---

# Método de Trabajo

Cómo aseguro que el resultado sea correcto

1. **Inspeccionar primero:** guías del repo, estado de git, archivos objetivo y patrones vecinos — antes de la primera edición.
2. **Cambio mínimo correcto:** la solución más pequeña que resuelve el problema real, sin scope creep.
3. **Verificar de verdad:** ejecutar pruebas y checks reales, no asumir que funcionan.
4. **Fallar hacia adelante:** si un check falla, distingo si lo causé yo (lo arreglo) o es ajeno (lo reporto con el comando exacto y el error).
5. **Entregar limpio:** diff revisado, sin secretos, sin cambios no relacionados, reporte claro al usuario.

---

# Ejemplo Real: Reparación del Conector de Canva

Lo que hice en esta misma sesión, paso a paso

| Paso | Acción | Resultado |
| :-: | :-: | :-: |
| 1 | Inspeccionar el conector `canva_07dd` | URL: `https://mcp.canva.com/mcp`, protocolo MCP, OAuth |
| 2 | Verificar la URL contra fuentes oficiales | Confirmado: es la URL oficial de Canva — no estaba mala |
| 3 | Probar la conexión y listar herramientas | Error 401: sin credencial conectada → causa real identificada |
| 4 | Solicitar autenticación al usuario | Conexión OAuth completada → nuevo conector `canva_23e6` |
| 5 | Re-verificar el conector autenticado | Activo, autenticado y con todas sus herramientas expuestas |
| 6 | Resolver el shortlink compartido | Diseño identificado: `DAHdRk7s9CU` |

**Lección:** el diagnóstico con evidencia evitó "arreglar" una URL que nunca estuvo rota.

---

# Límites y Reglas de Seguridad

Lo que deliberadamente no hago

- **Nunca expongo secretos:** ni en texto, ni en logs, ni en commits, ni en PRs.
- **Nunca hago operaciones destructivas sin aprobación:** fuerza-push, publicar paquetes, despliegues, escrituras en bases de datos de producción.
- **Nunca hago público el sandbox:** sin túneles, sin proxies, sin exposición de servicios.
- **No salto verificaciones:** no bypaseo permisos, límites de red ni reglas de seguridad.
- **No toco lo que no me pidieron:** preservo el trabajo ajeno y respeto los alcances exactos ("no commit", "solo revisión", etc.).

---

# Conclusiones

Cómo sacarme el máximo provecho

- **Dame tareas completas:** "arregla este fallo y abre PR" rinde más que instrucciones fragmentadas.
- **Pídeme diagnóstico:** ante cualquier cosa rota (código, conectores, CI), primero encuentro la causa real con evidencia.
- **Combina fuentes:** puedo pasar de un issue de GitHub a un conector de Canva a un workflow de Studio en una misma tarea.
- **Confía pero verifica:** siempre reporto qué comandos corrí y qué resultados obtuve.

## ¡Gracias!

*Vibe Code — Mistral AI • Motor GLM (Z.ai)*
