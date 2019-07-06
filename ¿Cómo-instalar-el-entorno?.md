# PET-HEROES

## Requisitos

- [NodeJS](https://nodejs.org/es/)
- [MongoDb](https://www.mongodb.com/)
- [Neo4J](https://neo4j.com/)


## Documentacion del proyecto

[Github](https://github.com/RedondaAnalia/TIP-documentation.git)

### Front-End (Web)

El servicio web se instala haciendo: 
```
git clone https://github.com/RedondaAnalia/TIP-front.git
```
Y instalar las dependencias necesarias con:
```
npm install
```
Una vez instalado y configurado todo puedes levantar el servicio haciendo:
```
ng serve
```


### Back-End

Para descargarse el proyecto solo se debe...

```
git clone https://github.com/RedondaAnalia/TIP-core.git
```
Con esto tiene el proyecto back-end descargado, ingrese a la carpeta .
dentro de esa carpeta en la terminal correr las siguientes instrucciones

```
npm install
```
que instalara todas las dependencias necesarias.

NO TE OLVIDES DE ACTUALIZAR LAS VARIABLES DE ENTORNO

Una vez instalado y configurado todo puedes levantar el servicio haciendo:
```
npm start
```

### Micro-servicios

El back-end requiere un micro-servicio para el manejo de amistades, el cual se encuentra en otro repositorio.
Para descargarlo debemos hacer lo siguiente:

```
git clone https://github.com/wisaku/TIP-friendship.git
```
Y instalar las dependencias necesrias con:
```
npm install
```
Una vez instalado y configurado todo puedes levantar el servicio haciendo:
```
npm start
```
