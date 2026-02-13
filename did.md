# DID - Identidades descentralizadas

Una DID (Decentralized Identifier) es una forma de identidad digital que:

* No depende de una empresa (como Google o Microsoft).
* No depende de un gobierno.
* No necesita una base de datos central.
* La controla directamente el dueño de la identidad.

Está definida por el estándar del World Wide Web Consortium (W3C).

## La idea

Actualmente, para tener una identidad digital, normalmente dependemos de un tercero (Google, Microsoft, etc.) que nos da una cuenta. Esto tiene varias desventajas: 
* Si el tercero cierra tu cuenta, pierdes tu identidad digital.
* El tercero puede acceder a tus datos personales.
* No tienes control total sobre tu identidad.
* Si quieres usar tu identidad digital en diferentes servicios, a menudo tienes que crear cuentas separadas para cada uno.
* El control de la identidad está centralizado en manos de los proveedores.


Con las DIDs, cada persona o entidad puede crear y controlar su propia identidad sin necesidad de intermediarios. El control de la identidad está descentralizado, lo que significa que el dueño de la identidad tiene el control total sobre ella. Para ello, cada persona o entidad

* Tiene su par de claves criptográficas: una clave pública y una clave privada. 
* Decide qué información compartir y con quién, sin necesidad de intermediarios.
* Nadie puede modificar la identidad sin la clave privada, lo que garantiza la seguridad y la privacidad.

## Estructura de una DID

Una DID tiene esta forma:

```
did:metodo:identificador
```

Donde:
* `did` indica que es una DID.
* `metodo` es el método específico que define cómo se crean, resuelven y gestionan las DIDs (por ejemplo, `did:example`, `did:key`, `did:web`, `did:ethr`, etc.).
* `identificador` es un identificador único dentro del método específico.

Cada DID tiene un documento DID asociado que contiene información sobre la identidad, como
* claves públicas
* métodos de autenticación
* servicios asociados
* endpoints para interactuar con la identidad

Esto permite verificar que la identidad es legítima y es de quien dice ser.

## `did:web`

`did:web` es un método de DID que utiliza URLs para resolver la identidad. Por ejemplo, `did:web:midominio.com:usuarios:juan`.

Asociado a esta DID, habría un documento DID accesible en `https://midominio.com/.well-known/did.json` que contiene la información de la identidad de Juan. Ese archivo es el documento DID que describe la identidad de Juan. Cualquier persona o servicio puede acceder a ese documento para verificar la identidad de Juan y obtener la información que él ha decidido compartir.

## Utilidad de las DIDs

Con DIDs:

* No se necesita una cuenta en un servicio centralizado para tener una identidad digital.
* No se necesita blockchain para tener una identidad digital descentralizada.
* Es fácil de implementar y usar, ya que se basa en estándares web.
* Es ideal para empresas, organizaciones o individuos que quieren tener control total sobre su identidad digital sin depender de terceros. Un ejemplo de uso sería en el contexto de espacios de datos, donde cada entidad (empresa, organización, etc.) puede tener su propia DID para interactuar de forma segura y confiable con otras entidades en el espacio de datos, sin necesidad de intermediarios o bases de datos centralizadas.
* Se usa una infraestructura web estándar, lo que facilita su adopción y compatibilidad con otros sistemas.