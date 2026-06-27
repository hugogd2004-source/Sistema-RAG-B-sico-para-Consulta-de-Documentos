# Sistema RAG Básico para Consulta de Documentos

Sistema de Retrieval-Augmented Generation (RAG) construido en n8n: permite hacer preguntas en lenguaje natural sobre el contenido de documentos PDF y recibir respuestas generadas por IA basadas en ese contenido.

## El problema

Cuando una empresa tiene documentos largos (políticas internas, contratos, manuales), encontrar información concreta implica leer el documento entero o usar Ctrl+F con suerte. No hay forma de "preguntarle" al documento.

## La solución

Un pipeline que:

1. **Descarga** el documento (PDF) desde Google Drive
2. **Extrae el texto** completo del PDF
3. **Limpia y normaliza** el texto extraído
4. **Divide el contenido en chunks** (fragmentos) indexables
5. **Genera embeddings** de cada fragmento y los almacena en una base de datos vectorial
6. **Responde preguntas** del usuario recuperando los fragmentos más relevantes y generando una respuesta con un modelo de lenguaje

El ejemplo incluido en este repositorio usa como documento de prueba la Política de Privacidad propia de Aurial.

## Stack técnico

- **n8n** — orquestación del pipeline completo
- **OpenAI API** — generación de embeddings y respuestas del modelo
- **Base de datos vectorial** — almacenamiento e indexación semántica de los fragmentos
- **Google Drive** — origen del documento fuente

## Nota sobre privacidad

Las referencias a cuentas, carpetas de Drive y credenciales han sido sustituidas por placeholders genéricos. El contenido de ejemplo (política de privacidad) es material propio, no contiene datos de terceros.

## Autor

Hugo Gallardo Douville — [LinkedIn](https://linkedin.com/in/hugogallardo-douville)

Proyecto desarrollado como parte de **Aurial**, iniciativa propia de automatización con IA para pequeñas empresas.
