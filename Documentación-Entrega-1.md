# Entrega 1
En esta entrega se suman funcionalidades tanto en Front como en Backend.
Por empezar se diferencian dos roles en la app: VETERINARIO Y USUARIO. Se incorpora un login para determinar el rol y los permisos del usuario que va a hacer uso de la app.
* Para el rol de VETERINARIO se incorpora la capacidad de dar de alta nuevas atenciones médicas al historial clínico de una mascota, y también puede armar y agregar aplicaciones de vacunas al calendario de vacunación de la mascota.
* Para el rol de USUARIO se crea un layout desde cero, con funcionalidades acordes a los permisos de usuario. Puede ver el historial clínico de su mascota, las vacunas que tiene dadas, las que le faltan dar y su fecha optima de aplicación.

## Casos de Uso
![Caso de uso Entrega 1](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/UML+-+Casos+de+uso+-+Pet+Heroes-Spring+1+-+Rev+A.png)
### Ver historia clinica
El usuario puede ver historias clínicas.
### Ver Mascotas
El usuario puede ver sus mascotas y los datos asociados a ellas.
### Ver Vacunas
El usuario puede visualizar las vacunas pendientes, por vencer, vencidas y aplicadas de cada una de sus mascotas.
### Loguearse
El usuario y el veterinario debe loguearse ingresando su correo y contraseña para poder ingresar al sistema.
### Crear aplicaciones
El veterinario puede crear aplicaciones para diagramar el calendario académico de una mascota
### Buscar Mascota
Se mejora la búsqueda de las mascotas existente por parte del veterinario. El veterinario ingresa el mail del usuario que lo lleva a una pantalla donde elige la mascota de una lista donde se encuentran todas las mascotas del usuario ingresado
### Alta historia clinica
El veterinario puede crear historias clínicas de una mascota, donde se detalla un titulo y el diagnostica.

## Arquitectura
En Front-End se agregan librerías Bootstrap y Angular material para el diseño de la aplicación web. Se agrega integración continua con Travis y se sube a producción por medio de Heroku.
En Back-End Se agrega integración continua con Travis y Sube a producción en Heroku. Se sube a la nube la base de datos MongoDB
![](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/DiagramaArquitectura-Sprint+1.png)