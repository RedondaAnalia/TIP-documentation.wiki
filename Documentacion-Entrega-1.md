## ¿Qué es Pet Heroes?
Pet Heroes es una aplicación que pretende digitalizar el cuidado medico de tu mascota. Con ella vas a poder llevar control de las atenciones médicas, las vacunas dadas y calendarizar futuras aplicaciones.

## Necesidad
Tener el control del estado medico de tu mascota a mano, libre de libretas y papeles innecesarios.

## Objetivo
Que los dueños de mascotas puedan tener el estado medico de su mascota en su celular y/o cualquier otro lugar con acceso a Internet.


***

## Entrega 1
En esta entrega se suman funcionalidades tanto en Front como en Backend.
Por empezar se diferencian dos roles en la app: VETERINARIO Y USUARIO. Se incorpora un login para determinar el rol y los permisos del usuario que va a hacer uso de la app.
* Para el rol de VETERINARIO se incorpora la capacidad de dar de alta nuevas atenciones médicas al historial clinico de una mascota, y también puede calendarizar nuevas aplicaciones de vacunas.
* Para el rol de USUARIO se crea un layout desde cero, con funcionalidades acordes a los permisos de usuario. Puede ver el historial clínico de su mascota, las vacunas que tiene dadas, las que le faltan dar y su fecha optima de aplicación.

### Arquitectura:
Se utiliza arquitectura BackEnd-FrontEnd.

### Tecnologías utilizadas:
* **FrontEnd:** Se utiliza Express, Angular 5 con Bootstrap, Angular Material y ayuda de librerías como Sweet Alert para manejo de errores.
* **BackEnd:** Se utiliza Express, Node.js. Da servicio en http://localhost:3000.
* **Servicios API:** (completar)
* **Persistencia:** Se persisten los datos en MongoDB

### Diagrama de Casos de Uso

![Caso de uso Entrega 1](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/cu2.jpg)