# Caso de uso: CU-03 Cambiar foto de mascota
## Descripción del escenario
Un usuario del sistema con una sesión abierta en el mismo desea cambiar la foto de su mascota.

## Actores
Usuario autenticado (CU-01).

## Secuencia de interacciones entre los actores y el sistema

    1. El usuario selecciona la mascota a la cual quiere cambiarle la foto.
    2. El usuario clickea sobre la foto actual de esa mascota, selecciona la foto por la cual desea cambiarla. 
    3. El usuario confirma la foto por la que va a reemplazar la actual.
    4. El sistema cargar la nueva foto y refresca la foto de la mascota por la nueva.
    5. El usuario ve en el perfil de su mascota, la foto nueva que seleccionó.

## Extensiones / Flujos secundarios

    * Si el usuario intenta subir una foto no válida, el sistema no le permite avanzar.

## Resumen

* **ID:** CU-03
* **Nombre:** Cambiar foto de una mascota.
* **Objetivo:** Cambiar la foto de una mascota en el sistema.
* **Actores:** Usuario autenticado (CU-01).
* **Condiciones iniciales:** El usuario debe estar autenticado y con una sesión abierta en el sistema.
* **Condiciones finales:** El usuario consigue cambiar la foto de su mascota en el sistema.
