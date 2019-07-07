# Entrega 3

## Nuevas funcionalidades
* El usuario aumenta de nivel a medida que logra puntos de experiencia
* El usuario puede encontrar las veterinarias cercanas
* El veterinario puede obtener un pdf con todas las historias clinicas de una mascota

## Diagrama de Casos de Uso
### Ver experiencia y nivel
El usuario puede visualizar su experiencia y nivel en la pantalla principal de su perfil.
### Ver veterinarias cercanas
El usuario puede visualizar las veterinarias cercanas a su posición actual
### Descargar PDF historial clínico
El veterinario puede descargar en formato PDF todo el historial clínico de una mascota con solo un click

![](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/UML+-+Casos+de+uso+-+Pet+Heroes-Spring+3.png)

## Arquitectura
En Front-End se usaron las librerias de google map 
En Back-End se estableció un micro-servicio para el manejo de relaciones entre amigos([Pet Heroes - FriendShip](https://github.com/wisaku/TIP-friendship.git)), el cual maneja una base de datos Neo4J
![](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/DiagramaArquitectura-Sprint+3.png)

