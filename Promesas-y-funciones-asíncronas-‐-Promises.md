En programación hay muchos procesos que uno no sabe cuánto se demorarán en resolverse, siendo este uno de los motivos de la existencia de promesas, que son funciones que **se resuelven en algún momento**, siendo la promesa un contenedor que gatilla una acción cuando el resultado esperado asociado a esa promesa es cumplido o bien falla. Es decir uno está "prometiendo" que entregará algo.

Debido a su naturaleza incierta de resolución, este tipo de funciones son por defecto asíncronas y no restrictivas, es decir, por defecto no hacen que el código las espere. Tradicionalmente el código haría espera en muchos lenguajes como python, en node/javascript hay muchos proceso que no son así.

Esto lo explicaré a través de la ejecución normal de varias funciones encadenadas.

1. Función 1
2. Función 2
3. Función 3

Ejecución normal

* Función 1 se ejecuta
* Función 2 espera a que función 1 se termine
* Función 1 se completa
* Función 2 se ejecuta
* Función 3 espera a que función 2 se termine
* Función 2 se completa
* Función 3 se ejecuta
* Función 3 se completa
* Resultado

Con las promesas es un poco diferente:

1. Función 1
2. Función asíncrona 2
3. Función 3

Ejecución con promesas
* Función 1 se ejecuta
* Función 2 espera que función 1 termine\
* Función 1 se completa
* **Función asíncrona** 2 se empieza a ejecutar

Camino 1, forzamos a que la función asíncrona termine:
* Función 3 espera a que función 2 se termine (esto lo hacemos con await en javascript)
* Función 2 se termina de ejecutar
* Función 3 se ejecuta
* Función 3 se completa
* Resultado

Camino 2, no esperamos a que la función asíncrona termine:
* Función 2 se está ejecutando, pero pasa directo a la función 3. Esta en algún momento se completa y si escribimos algo para que esta haga cuando termine esto se gatilla
* Función 3 se ejecuta
* Función 3 se completa
* Resultado

Node por defecto trata algunas cosas de forma asíncrona (con promesas):
* Consultar datos de internet con solicitudes http: por ejemplo ya vieron que gemini se demora a veces menos de 1 segundo y a veces 12 o más segundos dependiendo de lo que uno le pida.
* En general cualquier tipo de conexión a bases de datos, a websockets, etc: las redes y e incluso drivers internos están sujetos a qué tanta holgura tiene el computador que están usando para estos fines.
* Consultas a bases de datos: por ejemplo a veces un servidor está muy saturado, entonces uno no sabe la verdad cuánto se demorará esa respuesta en llegar.
* La lectura de archivos (node tiene versiones síncronas y asíncronas): por ejemplo si uno quiere leer 1 millon de archivos, uno no sabe cuál es el tamaño de cada archivo, entonces tener funciones asícronas es práctico para estos fines. Para sistemas de muy alto rendimiento y paralelos uno casi siempre usa funciones async. 


## Código


### Forma antigua y primaria
nodejs/javascript tienen una notación bien simple para hacer que una función devuelva una promesa

**Una función normal**
```js
function funcionRapidaPredecible(a,b){
  return a + b
}
```

**Una función que retorna una promesa**
Supongamos que queremos aplicar algo a una base que podría ser entre 100.000 y 2 billones de elementos
```js
function funcionImpredecible(arr){
  return new Promise((resolve, reject) => {
    const resultado = arr.map(el=>{
      return {
        ...el,
        nueva_cuenta: el.cuenta + 1
      }
    })
    resolve(resultado);
  })
}
```
Acá en simple lo que hace el código es decir, "usaré el array y le aplicaré una operación a cada objeto interno. Una vez que termine (nuestro ejercicio incierto de entre 100k y 2B) te daré el resultado"

Ustedes después pueden hacer lo siguiente

```js
// llamarla en su código
const arr = [
 // ... muchos objetos con al menos un key "cuenta" en cada uno
]
funcionImpredecible(arr).then(res => {
  // Esto se ejecuta si ustedes hicieron resolve
}).catch(e => {
 // Esto se ejectua si ustedes gatillaron un reject
}).finally(()=>{
 // Esto siempre se ejecuta al final
})
```

Si ustedes llamaran a la función sin estos métodos then catch y finally se ejecutará la función, pero si tienen error su aplicación les dará error porque no lo capturaron con catch. Acá tienen 2 opciones comunes, que dependen de su diseño

Usan catch, y ven qué hacen con el error, si lo quieren ven en consola o si no. Un error en sí no para el código si es capturado así que sólo instanciando catch(e=>{}) es suficiente para que no pase nada.
```js
funcionQuePodriaFallar(argumento).catch(e=>{})
```
Capturan el error en su función y así se aseguran que nunca un error llega a su promesa. 
```js
function funcionQuePodriaFallar(arg) {
  return new Promise((resolve, reject) => {
    try {
      // Algo que podría fallar
      const resultado = algoFallable()
      resolve(resultado);
    } catch (e) {
      // manejan el error como quieran
      console.error("Error controlado:", error);

      // Lo resuelven intencionalmente a la fuerza
      resolve("valor por defecto");
    }
  });
}
funcionQuePodriaFallar(argumento)
```

Entonces en simple una función asíncrona es una función igual que una normal, siempre que la llamen correr, pero deben manejar cómo se resuelve y cómo interactúa con el resto de su código.


### Forma moderna
La forma clásica de las promesa es un poco verbosa, no hace escribir then para gatillar el siguiente paso y si se imaginan un proceso con múltiples dependencias terminaría apilando muchos then como algo así

```js
f1.then(r1=>{
  f2.then(r2=>{
    f3.then(r3=>{
      // y así sucesivamente dado que todos estos pasos necesitan del anterior
    })
  })
})
```
Esto aún se usa en algunos casos particulares, de hecho en hartos sistemas de alto paralelismo. 

Hace algunos años atrás javascript integró el keyword `async` que lo que hace es que cualquier función que se inicialice con ese keyword es por defecto una promesa. Es decir la misma función que hicimos inicialmente para hacer un proceso a una base de entre 100k y 2B de items, se escribiría de esta forma

```js
async function funcionImpredecible(arr){
    const resultado = arr.map(el=>{
      return {
        ...el,
        nueva_cuenta: el.cuenta + 1
      }
    })
}
```

Además dentro de las funciones `async` y **exclusivamente dentro de ellas**, se puede usar el keyword `await`, que espera a otras funciones asíncronas, para volverlas síncronas

```js
async function generar_texto_generativo(consulta){
  const resultado = await llamar_a_gemini(consulta) // con await espera
  return resultado // acá nos dará lo que generamos
}
```

Con el await nuestro código en este caso esperará la respuesta de gemini. De otro modo

```js
async function generar_texto_generativo(consulta){
  const resultado = llamar_a_gemini(consulta) // sin await esto se resuelve inmediatamente
  return resultado // acá nos dará acceso al <promise> lo que no es información sino un objeto primario de javascript, que les causará errores
}
```

Una notación común que verán para efectos de espacio y claridad es esta forma de definir funciones
```js
const generar_texto_generativo = async(consulta) => {
  const resultado = await llamar_a_gemini(consulta)
  return resultado
}
```

## Implicancias

Las funciones asíncronas no son ni mejores ni peores que las funciones normales. En un computador ambas 2 se traducen en que las pagan con ram y cpus.

Si eligen ejecutar un proceso restrictivo y síncrono, deberán pagar la memoria que ese proceso esté ocupando y el proceso será lento.
Si eligen ejecutar procesos de forma asíncrona, deberán pagar la memoria de todo lo que tengan esperando a ser eventualmente resuelto de forma dinámica, pero será extremadamente más rápido. 

### Cuándo elegirlos

Estos casos no están escritos en piedra, pero por ejemplo
* Si hacen un endpoint para gatillar un proceso, síncrono les ayudaría a que el resultado de ese endpoint signifique que el proceso se terminó
* Si hacen un endpoint para gatillar un proceso y el proceso es muy largo, asíncrono les ayudará a poner a andar el proceso y que el resultado del endpoint signifique que el proceso empezó
* Si quieren cargar una página y necesitan esperar algunos datos a que estén disponibles para que cargue correctamente, usarían carga síncrona
* Si quieren cargar algo complejo en una página, por ejemplo una respuesta de IA generativa, lo harían de forma asíncrona. De esta forma, gatillan de inmediato una animación que muestre que está cargando y posteriormente con .then() actualizan la respuesta


## Ejemplos

Por ejemplo si armáramos un endpoint que llame a una función que empiece un trabajo generativo pero que no nos dé el resultado esta sería la forma de hacerlo.

Acá generar_con_gemini e integrar son funciones async, una supongamos de google y otra de la api. En este caso no es necesario esperarlas y lo único que queremos es en caso de error verlo en el terminal.
```js
const generar_texto_generativo = (text) =>{
  generar_con_gemini(text).then(res=>{
    integrar(res).catch(e=>{console.error(e)})
  }).catch(e=>{console.error(e)})
  return true
}
```

Ahora bien si queremos ver la respuesta la forma sería bien diferente. Les mostraré 2 versiones levemente diferentes.

Versión 1: nos importa saber que la respuesta se integró
```js
const generar_texto_generativo = async(text) =>{
  try {
    const resultado = await generar_con_gemini(text)
    await integrar(resultado) // esperamos esto para estar seguros que se integró
    return resultado
  } catch (e) {
    console.error('@generar_texto_generativo error', e)
    return false
  }
}
```

Versión 2: no nos importa saber si se integró, porque supongamos que es muy lento (tal vez hace muchos procesos para integrar algo)
```js
const generar_texto_generativo = async(text) =>{
  try {
    const resultado = await generar_con_gemini(text)
    integrar(resultado).catch(e => { console.error('@generar_texto_generativo > integrar', e) }) // no esperamos pero nos damos info si falla
    return resultado
  } catch (e) {
    console.error('@generar_texto_generativo', e)
    return false
  }
}
```


En este último caso esperamos a ambos resultados y si alguno falla lo notificamos en la consola, además de retornar un valor falso. 

Este es un ejemplo simplificado ciertamente, dado que no muestra ni búsqueda de datos, ni manejo de errores para la ruta, entre otros.

## Documentación oficial

Pueden leer en mayor detalle de esto en la documentación de javascript

https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise

