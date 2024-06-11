## Entorno de despliegue

Antes de describir los microservicios, describiremos el entorno en el que fueron desarrollados y posteriormente desplegados.
Cada microservicio fue integrado en un docker que genera un ambiente para python en este caso. Las imágenes fueron cargadas a minikube, que en este caso es protagonista dado que provee un clúster de contenedores capaz de ser orquestado, donde en todos los casos se expusieron puertos para probar el funcionamiento de los microservicios.
La base de datos se mantuvo en un cloud, los contenedores con cada microservicio accesan a la misma por medio de la autenticación y una IP pública.

## Microservicios desarrollados

En el ecosistema de recomendaciones tenemos un único microservicio:
* getMenu: Corresponde a un microservicio cuyo HTTP call es un GET, permite obtener el conjunto de sets de recomendaciones de la franquicia de restaurantes por si el usuario las solicita.

Ahora bien, para el usuario tenemos los siguientes microservicios:
* login: De forma simple valida en la base de datos las credenciales del usuario con un método POST.
* addUser: Permite agregar usuarios, ya sea administradores o clientes al sistema haciendo uso de una llamada POST con los datos del usuario.
* deleteUser: Por medio de un POST con el id como una key, borra el usuario asociado.

Por último, en el entorno de reservaciones, tenemos lo siguiente:
* addReservation: Por medio de un POST, permite agregar horas de reserva.
* editReservation: En este caso corresponde a un POST que permite hacer cambios en cualquier horario de reserva, lo que incluye la posibilidad de otorgarla a un usuario.
* getReservationUser: Con el id de un usuario, proporciona un método GET para ver las reservas que tiene disponibles.
* getReservationRest: Con el id de un restaurante, proporciona un método para obtener las horas disponibles o tomadas de un restaurante dado
* getReservation: Sin condición alguna, retorna todas las reservaciones

Con estos 8 métodos se genera el clúster de microservicios que posteriormente es desplegado en el frontend
