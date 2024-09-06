Acá les dejo un compendio de las documentaciones principales de directus

## Global query parameters
Este es la vista general de los temas principales que pueden hacer cuando consulten datos
https://docs.directus.io/reference/query.html

Specs de los filtros: filtrar es algo muy común en apps, así que esto recomiendo probarlo en detalle. En el tiempo se lo sabrán de memoria si usan directus, además que son parecidos a los de otras apps. 
https://docs.directus.io/reference/filter-rules.html#filter-operators

## Endpoints de autenticación
Acá encontrarán el detalle de todos los endpoints de directus para hacer operaciones de inicio de sesión, registro, cierre de sesión, entre otros. 
https://docs.directus.io/reference/authentication.html

## Creación de extensiones
Desde la sesión 2 crearemos extensiones personalizadas, que es la forma de directus de permitirnos hacer ajustes al funcionamiento de su core. Acá están las instrucciones de cómo crear e instalar extensiones, que veremos en detalle una a una. Usaremos principalmente las bundle, que nos permiten hacer muchas coasas simultánemete, pero si ya saben node se pueden aventurar a probar cómo funcionan.
https://docs.directus.io/extensions/creating-extensions.html

Recuerden que su consola es el terminal de docker, así que les conviene correrlo en el terminal con `docker compose up`

## Hooks
Desde la sesión 2 utiliaremos código para interactuar con los hooks de directus, que son diferentes formas de gatillar acciones en base a diversos eventos y contextos que directus nos provee para hacer que nuestra API sea más interactiva

https://docs.directus.io/extensions/hooks.html

```js
export default ({ filter, action, schedule }, context) => {
  // Cronjob cada 3 segundos
  schedule('*/3 * * * * *', async()=> {})

  // Hook al crear un elemento de la colección objetivo mensajes
  action('mensajes.items.create', (e) => {
		const {event,payload,key,collection} = e
		const {meta,request,response,code} = payload
  })
}
```

## Endpoints
Los endpoints son puntos de entrada personalizados

https://docs.directus.io/extensions/endpoints.html
```js
export default (router, context) => {
    router.get('/', (req, res) => {
        return res.json({
            id: 'hola'
        })
    });


    router.post('/generate-mensaje-response', async(req, res) => {
        const {body} = req
        const cuerpo = body
        return res.json(true)
    });
}
```

## Servicios de items
También desde la sesión 2 interactuaremos con las mismas colecciones que tenemos desde la consola o la app misma, pero desde el código, para poder extenderlas con otros servicios de terceros, en este caso modelos de IA generativa

https://docs.directus.io/extensions/services/accessing-items.html


```js
        // Inicializar el servicio mensajes
        const { services, getSchema } = context
        const { ItemsService } = services
        const schema = await getSchema()
        const MensajesService = new ItemsService('mensajes', {
            schema
        })
```

La documentación es más orientada a usar la base de los servicios, pero la lista de métodos disponibles para poder hacer operaciones con los datos es muy extensa, que la pueden ver en el siguiente archivo que revisaremos en detalle desde la sesión 2.

https://github.com/directus/directus/blob/main/api/src/services/items.ts

