# Caso de uso: CU-02 Dar de alta una mascota en la app

## Descripción del escenario
Un usuario del sistema con una sesión abierta en el mismo desea modificar los datos de una obra social.

## Actores
Usuario autenticado (CU-01).

## Secuencia de interacciones entre los actores y el sistema

1. El usuario solicita agregar una mascota al sistema.
2. El usuario ingresa el nombre de la mascota, la fecha de nacimiento, si esta castrado (o no) y el genero.
3. El sistema le muestra los datos que ingresó.
4. El usuario confirma los datos.
5. El sistema registra en su base la mascota y la vincula al usuario que la dio de alta.
6. El usuario ve en su lista de mascotas, la nueva mascota que añadió.

## Extensiones / Flujos secundarios
* Si el usuario no otorga todos los datos que el sistema solicita, se le prohibe avanzar.

## Resumen

* **ID:** CU-02
* **Nombre:** Dar de alta una mascota en la app.
* **Objetivo:** Registrar una nueva mascota en el sistema.
* **Actores:** Usuario autenticado (CU-01).
* **Condiciones iniciales:** El usuario debe estar autenticado y con una sesión abierta en el sistema.
* **Condiciones finales:** El usuario consigue registrar una mascota en el sistema.
