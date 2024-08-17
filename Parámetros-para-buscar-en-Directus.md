Cuando están buscando información vía postman vía una solicitud GET todos los parámetros son representados a través de la url.

En la url los parámetros de búsqueda se llaman `query params` y estos se identifican después del separador `?`. 

Por ejemplo en google si buscan `chat gpt` se traduce en la siguiente url `https://www.google.cl/search?q=chat+gpt`. En este caso google asignó el parámetro `q` como notación para gestionar su query o consulta.


***

En el caso de Directus, este tiene una notación extensa para buscar información lo que les permitirá hacer prácticamente de todo en términos de búsqueda paramétrica. Acá va la documentación.

https://docs.directus.io/reference/query.html#filter

Acá les dejo una lista de queries que pueden copiar y pegar en postman para que lo prueben.

Recuerden que esto va después de `{{url}}` que es su variable para denominar su punto de acceso local a directus.

## Fields
`/items/mensajes?fields=id,mensaje`: listar los mensajes con los campos id y mensaje
`/items/mensajes?fields[]=id,mensaje&fields[]=date_created`: listar los mensajes con los campos id, mensaje y date_created. En este caso estoy usando una notación de array que soporta directus para su parámetro fields

## Sort
Con sort pueden organizar los datos por cualquier campo que no sea un objeto, es decir prácticamente todos los campos de directus. Esto también es anidable, por lo que pueden colocar múltiples condiciones, una resolviéndose después de la otra como por ejemplo `sort=status,date_created`, en este caso primero ordenando por el estado similar y posterior por la fecha de creación. Esta es una operación cara en sql, así que debe ser usada con cautela.

`/items/mensajes?sort=date_created`: mensajes organizados por date_created de forma ascendente, es decir de más antiguo a más reciente.
`/items/mensajes?sort=-date_created`: mensajes organizados por date_created de forma descendente, es decir de más reciente a más antiguo.

## Limit
`/items/mensajes?sort=-date_created&limit=1`: mensajes organizados por date_created de forma descentente y limitado a 1 registro. Es decir, el último mensaje registrado.

## Filter
`/items/mensajes?sort=-date_created&limit=1&filter[user_created][email][_eq]=admin@example.com`: idem el anterior, pero filtrado por el usuario con el email igual a admin@example.com, es decir el último mensaje que creó el administrador
`/items/mensajes?sort=-date_created&limit=2&page=1`: los 2 mensajes más recientes, en su página 1. Si cambian la página serían los siguientes 2 más recientes.


## Deep
Con deep pueden hacer ajustes a elementos que no son el objeto de origen, por ejemplo ajustar algo de una subcolección o de un campo relacional.
Esto es útil porque como se están usando uuids, los items de una colección no están ordenados por su fecha, sino por el uuid. Por esto siempre deben asegurarse de ordenarlo.

Deep acepta todos los parámetros de directus y una notación como `deep[campo_objetivo][hasta_donde_sea][_funcion_de_directus]`

`/items/chats?fields=nombre,mensajes.id,mensajes.mensaje,mensajes.date_created&deep[mensajes][_sort]=date_created`: por ejemplo acá quiero que los mensajes de un chat estén ordenados de forma ascendente, es decir desde lo más antiguo a lo más nuevo.
