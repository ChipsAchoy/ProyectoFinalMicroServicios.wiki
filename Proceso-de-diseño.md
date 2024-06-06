## Convertir una SOA en microservicios

Dado que los antiguos servicios que debieron implementarse en el proyecto anterior corresponden a funcionalidades completas que se componen de múltiples subdivisiones internas capaces de ofrecer un producto independiente tanto a nivel abstracto como funcional. Entre estos servicios, podemos mencionar los 3 que serán centrales en esta nueva fase de desarrollo:

* Servicio de recomendaciones: Otorgan al usuario la capacidad de obtener, a partir de un platillo dado, el set completo de recomendaciones propuesto por el restaurante.
* Servicio de usuario/login: Permiten al usuario obtener credenciales para ser verificado, además de definir su acceso a recursos (esto será clave más adelante).
* Servicio de reservaciones: Permiten tanto la administración y creación de las horas posibles en las que el restaurante puede otorgar reservaciones, como el uso de las mismas por los usuarios no administradores.

Ahora bien, conociendo estos conjuntos de funcionalidades, es necesario descomponerlas hasta el punto más básico posible, que en este caso será un http call para cada una, manteniéndolas sobre un marco de "conjuntos abstractos", que serían los servicios que en teoría representan como un conjunto.

## Consideraciones generales del diseño

Lo primero a destacar es que una aplicación de microservicios no requiere un bus de comunicaciones (equivalente a un servicio broker) para organizar las llamadas a cada servicio, debido a que prevalece aún más la independencia y modularidad.

Por otra parte de forma particular en el proyecto, en su línea evolutiva respecto al anterior, la cantidad de restaurantes aumenta, por lo que tanto el almacenamiento, el acceso y la visualización de la información cambia, dado que ahora la base de datos debe considerar estos nuevos datos (incluso una nueva tabla de restaurante), asociarlos tanto a los usuarios como a las reservaciones y ocultar lo que sea privado (por ejemplo, no todos los administradores deberían tener la capacidad de accesar a las reservaciones de otros restaurantes).

Por último, el proyecto tiene un amplia orientación hacia la seguridad, por lo que los siguientes protocolos serán tomados en cuenta:
 