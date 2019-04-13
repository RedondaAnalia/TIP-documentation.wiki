# PET HEROES

## Motivación
La idea nace con la necesidad de tener la documentación de una mascota en cualquier momento, de forma digital y de facil acceso para la consulta tanto de dueños como de veterinarios. Un buen seguimiento y la valoracion de meritos hace a la buena motivacion de los dueños de sus mascotas a saber si cuidan bien a sus mascotas.

## Objetivo
Centralizar información de una mascota para su mejor cuidado y atención.

## Circuito general
### Veterinarios
Un veterinario se registra en la aplicación bajo el rol de VETERINARIO, ello le da permisos para poder ver y cargar historias clínicas. Establece calendario de vacunación de la mascota.
### Usuario
Un usuario cualquiera entra a la aplicación(ya sea porque vio la publicación en una red social o porque el comentaron que esta pagina existía) en busca de una obra. Escribe el titulo de la obra en el buscador, la aplicación devuelve una serie de obras que son el resultado de su búsqueda, va a los detalles de la obra que buscaba y busca el contacto con el publicador(sea email, facebook o numero de teléfono). Una vez que tiene el contacto con el publicador se comunica para coordinar la entrega de la entrada.
El usuario después de ver la obra entra a la aplicación, busca la obra que ya vio y la califica de acuerdo a su gusto, al calificar la obra se genera un registro con todas la obras calificados/vistas por el usuario. Una vez que califico elige compartir su calificación en una red social para recomendar esa obra.
### Actor
Un actor entra a la aplicación y busca una clase para tomar en el buscador. La aplicación devuelve una cantidad de resultados posibles. El actor entra a los detalles de la clase y busca el contacto con el publicador(sea email, facebook o numero de telefono). Una vez que tiene el contacto con el publicador se comunica para coordinar cuando empieza la clase.
El mismo circuito para buscar un seminario.
## Circuito manual
La aplicación no se encarga de vender entrada para las obras, solo hace de comunicador entre teatro y espectador.
La aplicación no se encarga de inscribir a los actores a las clases, solo hace de comunicador entre teatro y actor.
La aplicación no se encarga de inscribir a los actores a los seminarios, solo hace de comunicador entre teatro y actor.
La aplicación no define los criterios de búsqueda.
La aplicación no publica en ninguna cuenta de una red social sin el consentimiento del usuario
El criterio de calificación lo define el usuario al calificar la obra.
## Casos de Uso principales
Publicar una obra de teatro
El usuario director del teatro se logea en la pagina
Hace click en el botón "publicar una obra"
Llena el formulario con fotos de la obra, precio, nombre de la obra, sinopsis, cantidad de espacios disponibles, día de la función, lugar donde se exhibe
Clickea en guardar
Se redirige a los detalles de la obra
Y se ven los datos de la obra con los datos de contacto del teatro. Los datos de contacto son email de teatro, numero de contacto, facebook o twitter
Buscar una obra
Un usuario espectador se logea en la pagina
Ingrego en el buscador el nombre de una obra
Se redirige a una pagina con los resultados de la búsqueda
Elijo una obra y entro a los detalles
Busco el numero de contacto o el email o el facebook y me comunico con el teatro para comprar la entrada. Aclaración: Si no esta logeado podes ver los detalles de la obra pero NO podes ver el contacto del teatro
Registrarse en la aplicación
Un usuario entra a la aplicación
Clickeo Login/registrarme
Lleno el formulario de registro con: username(único), email y password
Clickeo Registrarme
Y el usuario quedo registrado
Compartir una publicación en una red social
Un usuario se loggea en la pagina
Busca a una "publicación"
Entra a los detalles de la publicación
Clickea en el botón de la red social elegida
Se abre un dialogo para logearse en al red elegida
Se comprueba los datos para publicar
Se clickea el botón publicar
Y la publicación esta en tu perfil de esa red social