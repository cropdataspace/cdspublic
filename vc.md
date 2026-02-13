# VC - Credenciales verificables

Las Verifiable Credentials (VC) son un estándar abierto para representar información de manera segura y verificable. Según el World Wide Web Consortium (W3C), una VC es un conjunto de datos que representa información sobre una entidad (persona, organización, dispositivo, etc.) y que puede ser verificada por terceros de manera confiable. 

Relacionado con las DIDs, las VC permiten a los titulares de identidad (identidades representadas por DIDs) obtener y presentar credenciales que pueden ser verificadas por otros sin necesidad de intermediarios centralizados. Esto es especialmente útil en el contexto de espacios de datos, donde la confianza y la soberanía del dato son fundamentales.

## La idea

Actualmente, para obtener información verificable sobre una entidad, a menudo dependemos de terceros que emiten certificados o credenciales (por ejemplo, universidades que emiten títulos, gobiernos que emiten licencias, etc.). Esto tiene varias desventajas:
* Dependencia de terceros para la emisión y verificación de credenciales.
* Posibilidad de falsificación o manipulación de credenciales.
* Dificultad para compartir credenciales de manera segura y controlada.

Con las VC, cada entidad puede obtener credenciales de emisores confiables y presentarlas a verificadores sin necesidad de intermediarios centralizados. Las VC están firmadas digitalmente por los emisores, lo que permite a los verificadores confirmar su autenticidad de manera confiable. Esto se logra mediante criptografía de clave pública, donde el emisor firma la VC con su clave privada y los verificadores pueden usar la clave pública del emisor para verificar la firma.

* Una DID representa la identidad de una entidad. En el mundo físico podría ser un DNI, un pasaporte, etc.
* Una VC representa información o atributos asociados a esa identidad. En el mundo físico, podría ser un título universitario, una licencia de conducir, un certificado de vacunación, etc.
* Un verificador es quien necesita confirmar la validez de una VC. En el mundo físico, podría ser un empleador que quiere verificar un título universitario, un agente de policía que quiere verificar una licencia de conducir, etc. 
* Para verificar una VC, el verificador necesita la clave pública del emisor para confirmar que la VC fue emitida por una entidad confiable y que no ha sido manipulada. El verificador sigue este proceso:
 1. Recibe la VC del titular.
 2. Lee la información contenida en la VC, incluyendo el identificador del emisor (por ejemplo, su DID).
 3. Descarga su DID para obtener la clave pública del emisor (por ejemplo, a través de su DID).
 4. Obtiene la clave pública del emisor (por ejemplo, a través de su DID).
 5. Verifica la firma digital de la VC usando la clave pública del emisor. Esto lo realiza mediante algoritmos criptográficos que confirman que la VC fue firmada por el emisor y que no ha sido alterada desde su emisión.
 6. Si la firma es válida, el verificador puede confiar en la información contenida en la VC.

## Estructura de una VC

Una VC tiene esta estructura:

```
{
  "@context": "https://www.w3.org/2018/credentials/v1",
  "id": "http://example.edu/credentials/3732",
  "type": ["VerifiableCredential", "UniversityDegreeCredential"],
  "issuer": "did:example:123456789",
  "issuanceDate": "2020-03-10T04:24:12.164Z",
  "credentialSubject": {
    "id": "did:example:abcdefg",
    "degree": {
      "type": "BachelorDegree",
      "name": "Bachelor of Science in Computer Science"
    }
  },
  "proof": {
    "type": "RsaSignature2018",
    "created": "2020-03-10T04:24:12Z",
    "proofPurpose": "assertionMethod",
    "verificationMethod": "https://example.edu/keys/1",
    "jws": "<firma digital>"
  }
}
```

Donde:
* `@context`: Define el contexto de la VC, que es un estándar para describir la estructura de la VC.
* `id`: Un identificador único para la VC.
* `type`: Define el tipo de la VC, que puede incluir tipos específicos además de "VerifiableCredential".
* `issuer`: El identificador del emisor de la VC (por ejemplo, su DID).
* `issuanceDate`: La fecha en que se emitió la VC.
* `credentialSubject`: Contiene la información sobre el sujeto de la credencial (por ejemplo, la persona a la que se le ha emitido la credencial).
* `proof`: Contiene la información de la prueba que permite verificar la autenticidad de la VC, incluyendo el tipo de firma, la fecha de creación, el propósito de la prueba, el método de verificación y la firma digital en sí.

## Utilidad de las VC

Con las VC:
* No se necesita una autoridad central para emitir o verificar credenciales.
* Se puede compartir información de manera segura y controlada, ya que el titular de la VC tiene control total sobre qué información compartir y con quién.
* Se puede verificar la autenticidad de la VC de manera confiable, lo que es fundamental en el contexto de espacios de datos donde la confianza entre entidades es esencial. Por ejemplo, en un espacio de datos agrícola, una empresa podría emitir una VC que certifique que un lote de productos cumple con ciertos estándares de calidad, y los compradores podrían verificar esa VC antes de realizar una compra, sin necesidad de intermediarios centralizados.