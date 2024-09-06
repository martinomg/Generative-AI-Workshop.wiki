El servicio gratuito para poder hacer consultas a IA generativa será el de **Google AI Studio** que permite usar sus diversos modelos de manera gratuita con un nivel bastante alto para generar algún tipo de prototipo.

Tiene ciertamente algunas limitantes basadas en el tipo de respuestas que da Gemini, pero ciertamente se pueden hacer muchas cosas experimentales. Después verán que según la tarea que estén haciendo eligirán diferentes modelos, algunos por su costo, algunos porque son "suficientes" para la tarea que están haciendo.

Algunos modelos populares de otros vendors para apps:
- gpt-4o-mini: MUY barato y de buena calidad, además de soportar objetos estructurados
- claude-3-haiku: Más barato que 3.5 turbo pero más caro que 4o-mini, pero bueno para tareas generales
- claude-3.5-sonnet: Muy bueno en casi todas las tareas que requieran retornar texto, y no tan caro como 4o. Para tareas de código ahora es el líder indiscutido.  
- llama-3: varios modelos que son bastante buenos para conocimiento general y el costo es muy bajo. Lo pueden usar vía Amazon Bedrock. 

## Documentaciones

### Modelos disponibles
https://ai.google.dev/gemini-api/docs/models/gemini?hl=es-419

### Sólo texto de un mensaje - generar o hacer un zero-shot
https://ai.google.dev/gemini-api/docs/get-started/tutorial?lang=rest&hl=es-419#text-only_input

### Conversación de varios turnos (chat)
https://ai.google.dev/gemini-api/docs/get-started/tutorial?lang=rest&hl=es-419#multi-turn_conversations_chat

```js
const mejores3candidatos = []
const payload = {
  "system_instruction": {
    "parts":
      { 
        "text": `
          Eres un agente que responde preguntas de turismo utilizando una base de referencia de destinos que te interesa recomendar.
          En base a la consulta del usuario se han encontrado las siguientes coincidencias:
          ${JSON.stringify(mejores3candidatos)}
      }
  },
  "contents":[
    {
      "parts":[
        {
          "text":mensaje
        }
      ]
    }
  ]
}
const {data} = await axios.post(`https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash-latest:generateContent?key=${nuestro_key}`, payload)
const respuesta_gemini = data.candidates[0].content.parts[0].text
```

### System prompt
https://ai.google.dev/gemini-api/docs/system-instructions?hl=es-419&lang=rest

### Embeddings
https://ai.google.dev/gemini-api/docs/embeddings?hl=es-419#curl

```js
const url_embedding_gemini = `https://generativelanguage.googleapis.com/v1beta/models/text-embedding-004:embedContent?key=${key_gemini}`
const nuestrabusqueda = "Algún texto para vectorizar" 
const {data} = await axios.post(url_embedding_gemini, {
  "model": "models/text-embedding-004",
  "content": {
    "parts":[
       {
         "text": nuestrabusqueda
       }
    ]
  }
})
const vector = data.embedding.values
```

### Json mode
https://github.com/google-gemini/cookbook/blob/main/quickstarts/rest/JSON_mode_REST.ipynb

### Obtener datos de modelo
https://ai.google.dev/gemini-api/docs/get-started/tutorial?lang=rest&hl=es-419#get_model

### Enumerar modelos
https://ai.google.dev/gemini-api/docs/get-started/tutorial?lang=rest&hl=es-419#list_models_2

### Trabajar con input de texto e imágenes
Las imágenes las tienen que convertir en base64
https://ai.google.dev/gemini-api/docs/get-started/tutorial?lang=rest&hl=es-419#text-and-image_input

