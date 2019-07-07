## Entrega 2
En esta entrega trabaja a la par con el back y el front.
* El usuario puede cargar nuevas mascotas
* El usuario obtiene logros y puntos por vacunar sus vacunas a tiempo
* El usuario puede cambiar su foto de usuario y la foto a sus mascotas registradas

## Casos de Uso
### Alta mascota
El usuario puede dar de alta una mascota.
### Ver logros
El usuario puede ver los logros, como por ejemplo el logro de aplicar una vacuna al día.
### Cambiar imagen de usuario
El usuario puede cambiar su foto de perfil por alguna que tenga en su ordenador
### Cambiar imagen de mascota
El usuario puede cambiar la foto de perfil de su mascota por alguna que tenga en su ordenador

![Caso de uso Entrega 2](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/UML+-+Casos+de+uso+-+Pet+Heroes-Spring+2.png)

## Arquitectura
En el Front-End se migro a una unica herramienta de diseño de aplicaciones, pasando de tener Bootstrap y Angular Material a solo tener Angular Material
En Back-End se agrego un servicio de almacenamiento el cual guarda las imagenes de usuario y mascotas en Amazon S3.
![](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/DiagramaArquitectura-Sprint+2.png)