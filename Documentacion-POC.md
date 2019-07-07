# Prueba de concepto
## Tarea
Un veterinario puede buscar una mascota dentro de la app y que al seleccionarla o apretar sobre su foto o su nombre, que te lleve a su historial clínico con las vacunas que ya tiene y las que le faltan. Estar parado sobre una vacuna que le falta y tildarla que ya la tiene.
## Pasos a seguir
### Primer paso
El veterinario ingresa en el input y ingresa el id de la mascota, el cual te lleva a la pantalla de información de la mascota.
### Segundo paso
El veterinario hace click en el toolbar vacunas y visualiza las vacunas
### Tercer paso
El veterinario filtra en por vacunas vencidas, proximas a vencer o dadas. 
### Cuarto paso
El vaterinario elije una vacuna y hace click en aplicar, la vacuna se aplica y se carga con la fecha y hora actual de aplicación

***

## Caso de uso
![](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/UML+-+Casos+de+uso+-+Pet+Heroes-POC_ver_a.png)

### Buscar mascota
El veterinario puede buscar una mascota ingresando su ID
### Ver Mascota
El veterinario puede ver datos de la mascota y sus aplicaciones(pendientes, por vencer y aplicadas)
### Aplicar vacuna
El veterinario puede aplicar una vacuna con la fecha la fecha actual de aplicación

***

## Arquitectura

![](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/DiagramaArquitectura-Prueba%2Bde%2Bconcepto1.png)

El proyecto esta dividido en Back-end y Front-end. 
Desde el back-end se uso node, express y una base de datos MongoDB. Desde el front-end se uso Type-Script y angular.


