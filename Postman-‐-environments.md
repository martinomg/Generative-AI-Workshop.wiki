Los environments son la forma de probar su API en diferentes entornos.

En el entorno global deben dejar configurados los valores que usarán transversalmente en todas sus solicitudes. Normalmente acá va la url, a veces el puerto, entre otros.

![image](https://github.com/user-attachments/assets/d313ccef-b7ac-4185-89d4-dcc4e5275b25)

Posteriormente deberán crear entornos fuera del global que se usan para probar perfiles o roles. En este caso en Directus nos interesa probar diferentes roles para verificar que nuestra experiencia como administrador es diferentes a la de otros perfiles, como el público u otro que hayamos creado.

![image](https://github.com/user-attachments/assets/5b1b6936-b3ea-4932-aa67-9c2599617e5b)

Recuerden siempre que el valor relevante es **current value** y siempre guardar las variables.

Para hacer uso de las variables deben usar 2 brackets de este tipo {{nombrevariable}} y en el caso que vimos la url va en la dirección y el token va en la pestaña de autorización

![image](https://github.com/user-attachments/assets/a9cdc548-2b32-4554-a750-25e5891c799b)

Un error cometí varias veces con postman es definir mal la url por un pequeño caracter. Esto porque http://127.0.0.1:8078 para usarlo como {{url}}/items/nombre_coleccion no es lo mismo que usar http://127.0.0.1:8078/ para usarlo como {{url}}/items/nombre_coleccion, dado que este ultimo equivaldría a http://127.0.0.1:8078//items/nombre_coleccion, que es inválido porque le sobra un /. Mi recomendación es que usen sin un / al final dado que creo que es más fácil de leer. 
