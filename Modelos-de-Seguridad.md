# Modelos de Seguridad
## Advanced Encryption Standard (AES)
El Advanced Encryption Standard es un algoritmo de cifrado de clave simétrica que es utiliza ampliamente para asegurar datos sensibles. AES fue establecido como un estándar de cifrado por el Instituto Nacional de Estándares y Tecnología de los Estados Unidos en 2001. AES se ha convertido en uno de los métodos de cifrado más utilizados para proteger datos sensibles en una amplia variedad de aplicaciones.

### Características de AES
* Clave Simétrica: AES utiliza una clave simétrica, lo que significa que la misma clave se emplea tanto para cifrar como para descifrar la información. Esto requiere un manejo seguro de las claves para asegurar que solo las partes autorizadas tengan acceso a la clave de cifrado.
* Longitud de Clave: Soporta claves de 128, 192 y 256 bits, siendo 256 bits la más segura.
* Eficiencia: Ofrece un alto rendimiento tanto en hardware como en software.
* Resistencia a Ataques: Es resistente a varios tipos de ataques criptográficos, incluyendo ataques de fuerza bruta.

La implementación de AES en nuestra aplicación asegura que la información almacenada esté protegida contra accesos no autorizados. Encripta el contenido adentro del JSON.

## Message-Level Encryption
El Message-Level Encryption es una técnica de cifrado que se utiliza para proteger la información a nivel de mensaje durante su transmisión. Esta metodología asegura que cada mensaje se cifre de manera individual, proporcionando una capa adicional de seguridad al garantizar que los datos sean ilegibles para cualquier parte no autorizada que intercepte la comunicación.

Cada mensaje cifrado asegura que el contenido solo puede ser leído por el destinatario autorizado, manteniendo la privacidad de la información. MLE no solo protege el contenido del mensaje, sino que también puede garantizar que el mensaje no haya sido alterado durante la transmisión. Los mecanismos de MLE pueden incluir autenticación del remitente, asegurando que el mensaje proviene de una fuente confiable.

Cada mensaje se cifra utilizando una clave única. Esta clave puede ser generada para cada sesión de comunicación o para cada mensaje individual, dependiendo del nivel de seguridad requerido. El mensaje original se cifra utilizando un algoritmo de cifrado robusto, en este caso el Advanced Encryption Standard (AES). El contenido cifrado es lo que se transmite, asegurando que cualquier parte interceptora no pueda acceder al contenido del mensaje. El mensaje cifrado se envía a través de la red. Debido a que el contenido está cifrado, no puede ser leído ni alterado por terceros durante su tránsito. El destinatario, que posee la clave de descifrado correspondiente, puede revertir el proceso de cifrado para acceder al contenido original del mensaje. Este proceso asegura que solo los destinatarios autorizados puedan leer la información. 

En nuestra aplicación, MLE se utiliza para cifrar el mensaje JSON en sí, mientras que el contenido interior es cifrado por AES. Al cifrar cada mensaje de manera individual, garantizamos que la información permanece segura y privada, incluso en caso de intercepción. Este enfoque es esencial para cumplir con los estándares de seguridad y privacidad en un entorno digital cada vez más interconectado.

# Seguridad de la Comunicación
## JSON Web Tokens (JWT)
Los JSON Web Tokens son un estándar abierto (RFC 7519) para la creación de tokens de acceso que permiten la autenticación y autorización seguras en aplicaciones web. Los JWT son compactos, auto-contenidos y pueden ser usados en varios contextos, especialmente en autenticación entre cliente y servidor. 

### Estructura de un JWT
Un JWT se compone de tres partes separadas por puntos (.):
* Header: Contiene información sobre el tipo de token y el algoritmo de cifrado utilizado.
* Payload: Contiene las declaraciones (claims) que se desean transmitir. Estas pueden ser información del usuario y metadatos relacionados.
* Signature: Se utiliza para verificar que el mensaje no ha sido alterado. Se crea combinando el encabezado y la carga útil con una clave secreta usando el algoritmo especificado en el encabezado.

### Ejemplo de Estructura
**xxxxx.yyyyy.zzzzz**

* **Header: { "alg": "HS256", "typ": "JWT" }**
* **Payload: { "sub": "1234567890", "name": "John Doe", "iat": 1516239022 }**
* **Signature**: Generada utilizando el algoritmo y la clave secreta.

### Ventajas de Usar JWT
* Compacto: Su tamaño reducido los hace ideales para ser enviados a través de URLs, headers HTTP o almacenamiento en HTML5 Web Storage.
* Auto-contenido: Incluye toda la información necesaria sobre el usuario, eliminando la necesidad de múltiples consultas a la base de datos.
* Seguro: La firma asegura la integridad de los datos y la autenticación de su origen.

El uso de JSON Web Tokens en nuestra aplicación proporciona un método eficiente y seguro para la autenticación y autorización de solicitudes API. 