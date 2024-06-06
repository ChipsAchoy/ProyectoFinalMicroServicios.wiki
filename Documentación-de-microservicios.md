## Entorno de despliegue

Antes de describir los microservicios, describiremos el entorno en el que fueron desarrollados y posteriormente desplegados.
Cada microservicio fue integrado en un docker que genera un ambiente para python en este caso. Las imágenes fueron cargadas a minikube, que en este caso es protagonista dado que provee un clúster de contenedores capaz de ser orquestado, donde en todos los casos se expusieron puertos para probar el funcionamiento de los microservicios.
La base de datos se mantuvo en un cloud, los contenedores con cada microservicio accesan a la misma por medio de la autenticación y una IP pública.

## Microservicios desarrollados

En el ecosistema de recomendaciones tenemos un único microservicio:

