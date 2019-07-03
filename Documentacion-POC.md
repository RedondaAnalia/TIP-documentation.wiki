## ¿Qué es Pet Heroes?
Pet Heroes es una aplicación que pretende digitalizar el cuidado medico de tu mascota. Con ella vas a poder llevar control de las atenciones médicas, las vacunas dadas y calendarizar futuras aplicaciones.

## Necesidad
Tener el control del estado medico de tu mascota a mano, libre de libretas y papeles innecesarios.

## Objetivo
Que los dueños de mascotas puedan tener el estado medico de su mascota en su celular y/o cualquier otro lugar con acceso a Internet.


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
![Caso de uso POC](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/DiagramaArquitectura-Prueba+de+concepto.png)


