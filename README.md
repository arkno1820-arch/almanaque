# Almanaque

**Plataforma local de estudio que unifica los ramos de mi carrera, para Windows y Android.**

Proyecto de **César Manriquez**, Ingeniería en Conectividad y Redes.

> Este repositorio es solo una presentación del proyecto. El código fuente, el material de estudio y los datos no se publican.

## Para qué se creó

Para unificar en un solo software los ramos cursados en Ingeniería en Conectividad y Redes y permitir:

- Estudiar con el material almacenado en el propio equipo.
- Acceder de primera mano a los recursos educativos.
- Ejercitarse con las mismas materias.

## Qué hace

- **Chat con citas:** responde sobre toda la carrera o sobre un ramo, citando documento, ramo y página.
- **Visor integrado:** al abrir una cita en un PDF, muestra la página con el texto resaltado.
- **Búsqueda híbrida:** combina significado y palabras exactas, para encontrar también siglas, comandos y direcciones IP.
- **Fichas de ramo:** resumen, objetivos, unidades, evaluaciones y conceptos clave generados con IA.
- **Mapas y diagramas:** mapas conceptuales, mentales y explicativos, y un mapa de temas compartidos entre ramos.
- **Modo estudio:** preguntas de alternativas y tarjetas de repaso creadas con el material, con repaso de lo que se falla.
- **Informes y presentaciones:** reúne respuestas y mapas y los exporta a Word o PowerPoint.
- **Organización automática:** clasifica los documentos por tipo (programa, apunte, evaluación, laboratorio, entre otros).
- **Lectura de imágenes:** reconoce el texto de diagramas y capturas dentro de los documentos.

## Capacidades técnicas

| Área | Tecnología |
|---|---|
| Interfaz | React, TypeScript, Vite, Mermaid |
| Servidor | Python, FastAPI, respuestas en streaming |
| Datos y búsqueda | SQLite (FTS5), NumPy |
| Búsqueda semántica | Embeddings locales `multilingual-e5-small` (sentence-transformers) |
| IA generativa | API de Gemini |
| Documentos | PyMuPDF, python-docx, python-pptx |
| OCR local | RapidOCR |
| Plataformas | Windows (lanzador en C# e instalador en PowerShell) y Android |

## En cifras (diciembre de 2026)

- 20 ramos con material cargado.
- Más de 1.000 documentos y cerca de 20.000 fragmentos indexados.
- Precisión de búsqueda mejorada de 66 % a 88 % en 24 consultas de prueba (medición propia).

## Competencias aplicadas

Desarrollo full stack, recuperación aumentada por generación (RAG), integración de modelos de IA, procesamiento de documentos y empaquetado de aplicaciones de escritorio.

## Privacidad

Los archivos y el índice se guardan en el propio equipo. Para generar respuestas y describir páginas escaneadas se usa la API de Gemini.
