# Prueba de concepto
## Tarea
Un veterinario puede buscar una mascota dentro de la app y que al seleccionarla o apretar sobre su foto o su nombre, que te lleve a su historial clínico con las vacunas que ya tiene y las que le faltan. Estar parado sobre una vacuna que le falta y tildarla que ya la tiene.
## Pasos a seguir
### Primer paso
El veterinario ingresa en el input el id del usuario el cual te lleva a la pantalla de información de la mascota
### Segundo paso
El veterinario hace click en el toolbar vacunas y visualiza las vacunas
### Tercer paso
El veterinario filtra en por vacunas vencidas, proximas a vencer o dadas. Puede en la masma pantalla aplicar la vacuna que se carga con la fecha y hora actual

***


## POC
Para la prueba de concepto se levantara una app local en un browser donde se pueda ingresar un codigo de mascota, y el sistema responda con las vacunas que tiene aplicadas y/o calendarizadas; con la posibilidad de marcar como aplicada alguna que no haya sido aplicada aún.

### Arquitectura
FrontEnd - BackEnd

![](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/DiagramaArquitectura-Prueba+de+concepto.png)

### Tecnologias utilizadas
**Frontend:** Se desarrollo una aplicación utilizando Angular 5, Bootstrap y Express para el servidor web.
**Backend:** Se desarrollo una aplicación utilizando Node.js. La misma otorga servicios via API en http://localhost:3000/
**Servicios API:**



|   Method   |    URL         |    Body      |  
|:----------:|:----------:    | :----------: | 
|    GET     | pets/{id}      |     --       | 
|    POST    | applications   |  { "application_id": _String_, "application_date": _Date_}          



**Persistencia:** Se persisten datos en MongoDB.


### Casos de uso
![Caso de uso POC](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/UML+-+Casos+de+uso+-+Pet+Heroes-POC.png)


