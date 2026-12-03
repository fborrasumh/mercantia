# MercantIA

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24801113.svg)](https://doi.org/10.5281/zenodo.24801113)

Aprende Derecho del Mercado y Concursal practicando: ruta adaptativa, expediente concursal y simulador de examen. Aplicación web de un solo fichero.

**Usar la app:** https://fborrasumh.github.io/mercantia/

**Idiomas:** español (por defecto), inglés, portugués; selector en la barra superior (o `?lang=en` / `?lang=pt` en la URL).

## Qué hace

Sistema de práctica de la asignatura **1427 Derecho del Mercado y Concursal** (4.º del Grado en Derecho, UMH), construido a partir de su Guía Docente 2026-2027.

- **Diagnóstico inicial**: 11 preguntas, una por tema, que siembran el modelo de dominio.
- **Práctica adaptativa** (67 preguntas en 11 temas): el código elige la siguiente pregunta con reglas deterministas y explica por qué (repaso pendiente, fallo reciente, tema más débil, tema nuevo). Repaso espaciado con cajas de Leitner (1, 3, 7, 16 y 35 días), práctica intercalada y dominio por tema con un modelo tipo Elo y olvido (semivida de 45 días). Teclas 1-4 e Intro.
- **Expediente concursal**: el caso ficticio de *Talleres Vinalopó, S.L.* se tramita en 9 pasos, desde la probabilidad de insolvencia hasta la calificación. Incluye un **ejercicio de reparto** con variantes generadas por semilla: el estudiante clasifica 9 créditos y calcula cuánto cobra cada uno. El código calcula la solución y reconoce errores típicos recalculando el reparto con el error (por ejemplo, tratar todo el IVA como privilegio general).
- **Casos**: 5 clasificadores (defensa de la competencia, actos desleales, registrabilidad de marcas, modalidades de propiedad industrial y clasificación de créditos), con 31 casos, y 2 ejercicios de ordenar procedimientos.
- **Simulador de examen** escrito u oral, con la estructura de la guía (pág. 14): un caso y dos preguntas teóricas. El código detecta las respuestas en blanco, cuenta los conceptos clave tratados y los términos técnicos usados. Con clave de IA, el estudiante puede pedir un comentario formativo: las citas de la IA se verifican contra la respuesta y las frases con notas se eliminan.
- **Progreso** por resultado de aprendizaje (RA1-RA5) y por tema, con actividad de 14 días, copia de seguridad, CSV y exportación anónima voluntaria.
- **Glosario** de 41 términos con tarjetas (RA4).
- **Panel del profesorado**: matriz de alineación RA-actividades-evaluación, avisos de la revisión de la guía (con su página), exportación del banco a Moodle (GIFT y XML) y Word, y analítica de ítems (dificultad, discriminación y distractores) a partir de los ficheros anónimos.

El ejemplo («Ver un ejemplo») funciona sin clave de IA y sin red.

## Cómo se usa la IA

Es opcional y solo sirve para el simulador de examen. Funciona con la clave propia de OpenAI, Google Gemini o Anthropic Claude; la clave se guarda solo en el navegador y no hace falta servidor. La IA comenta, pero no corrige ni pone nota. La práctica, la ruta, el reparto, los casos y la revisión de conceptos los hace el código, sin IA.

## Privacidad

Las respuestas, el progreso y los exámenes se guardan en IndexedDB, en el propio navegador. Solo si el estudiante pide un comentario de la IA salen hacia su proveedor las preguntas del examen y sus respuestas. Antes se enmascaran correos, DNI/NIE y teléfonos, y en el primer envío de la sesión se muestra lo que va a salir y se pide confirmación. La exportación para el profesorado es voluntaria y usa un seudónimo aleatorio. Contiene solo eventos de práctica (ítem, acierto, opción elegida y día), sin textos ni nombres.

**Investigación:** la app produce un conjunto de datos, pero no produce por sí sola evidencia publicable. Para investigar con ella hacen falta la aprobación del comité de ética (OEP de la UMH), el consentimiento informado, el cumplimiento del RGPD e, idealmente, un diseño preregistrado con grupo de comparación.

## Límites

- **El banco de preguntas, los casos y el expediente son un borrador** redactado para la app a partir de la guía y de la normativa vigente en diciembre de 2026: LDC, Ley 3/2013, LCD, LGP, Ley de Marcas, Ley de Patentes, Ley de Diseño y TRLC reformado por la Ley 16/2022. **Está pendiente de revisión por el profesorado de la asignatura antes de usarse con alumnado.** Algunas referencias se dan de forma genérica («TRLC, …») cuando no se ha podido confirmar el número de artículo.
- Los contenidos están en castellano, el idioma de la asignatura. La interfaz y los comentarios de la IA están en español, inglés y portugués.
- El reparto concursal está simplificado: el privilegio general no se desglosa por ordinales y las variantes se generan para que los subordinados no cobren.
- La revisión del examen comprueba si aparecen conceptos clave, no si están bien explicados.
- El dominio es una estimación orientativa, no una nota.
- El efecto de la app sobre el aprendizaje en esta asignatura no se ha medido.
- Pruebas hechas con IA simulada (OpenAI, Gemini y Claude), no con claves reales. axe-core no encontró ninguna infracción WCAG 2.2 AA en ninguna pantalla ni idioma, pero eso no equivale a una auditoría manual completa.

## Adoptarla en otra asignatura o universidad

Todo el contenido está en `src/curriculum.js`: resultados de aprendizaje, temas, ítems, casos, expediente, preguntas de examen y glosario. Cambiando ese fichero y ejecutando `python3 build.py` se obtiene otra app con el mismo motor.

## Autoría

Fernando Borrás Rocher (Universidad Miguel Hernández de Elche), José Carlos Espigares Huete (Universidad Miguel Hernández de Elche), Carlos Pérez Pomares (Universidad Miguel Hernández de Elche) y Mario Alberto Pomares Caballero (Universidad Miguel Hernández de Elche).

Basada en la Guía Docente 2026-2027 de la asignatura 1427 Derecho del Mercado y Concursal (Área de Derecho Mercantil, UMH), de la que es responsable José Carlos Espigares Huete.

ORCID: Fernando Borrás Rocher [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573)

## Contribuciones (CRediT)

- Fernando Borrás Rocher: conceptualización, software, metodología.
- José Carlos Espigares Huete, Carlos Pérez Pomares y Mario Alberto Pomares Caballero: recursos (Guía Docente de la asignatura) y revisión de contenidos (pendiente).

Los cuatro autores han dado su conformidad para publicar bajo la licencia MIT. Los coautores aún no tienen ORCID; se añadirá en una versión nueva cuando lo tengan.

## Cómo citar

Borrás Rocher, F., Espigares Huete, J. C., Pérez Pomares, C. y Pomares Caballero, M. A. (2026). *MercantIA* (v1.0.0) [Software]. https://doi.org/10.5281/zenodo.24801113

## Licencia

MIT. Véase [LICENSE](LICENSE).
