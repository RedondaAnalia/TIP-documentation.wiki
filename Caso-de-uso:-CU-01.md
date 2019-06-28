# Caso de uso: CU-01 Autenticar usuario en app

## Descripción del escenario
Un usuario ingresado previamente en el sistema desea iniciar sesion en la aplicacion.

## Actores
Usuario autenticado (ACT-02).

## Secuencia de interacciones entre los actores y el sistema

1. El usuario ingresa al home y otorga usuario y contraseña.
2. El sistema comprueba que los datos ingresados coincidan con algun registro ingresado previamente.
3. El sistema comprueba los permisos del usuario.
4. El usuario obtiene la pagina que corresponde a sus permisos.

## Extensiones / Flujos secundarios
1. Si el usuario otorga credenciales invalidas, se le prohibe avanzar.

## Resumen
* **ID:** CU-01
* **Nombre:** Autenticar usuario en app.
* **Objetivo:** Autenticar un usuario en la app a partir de sus credenciales.
* **Actores:** Usuario a autenticar.
* **Condiciones iniciales:** El usuario debe estar registrado previamente en el sistema.
* **Condiciones finales:**	El usuario consigue autenticarse para hacer uso de los servicios.

![CU-01](https://pet-heroes.s3-sa-east-1.amazonaws.com/assets/cu1.jpg)

