# Documenta l’API mentre la desenvolupes

**OpenAPI** és un format estàndard per descriure el contracte d’una API HTTP en YAML o JSON. El mateix fitxer servix per a un backend Laravel o Django si els dos oferixen les mateixes operacions. **Swagger Editor** t’ajuda a editar i validar el fitxer. **Swagger UI** el convertix en documentació navegable i pot enviar peticions al servidor. [Especificació OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) · [Swagger Editor](https://swagger.io/open-source/swagger-editor/) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)

Tens el contracte de les dues operacions en el [fitxer OpenAPI de l’hort escolar](openapi-hort-escolar.yaml). Desa’l com a `docs/openapi.yaml` si vols usar-lo com a punt de partida i enllaça’l des del README. Adapta les rutes, els camps, la manera d’identificar-se i els errors al teu projecte.

## Com llig el document una persona consumidora

| Camp | Què descriu | En l’exemple |
|---|---|---|
| `openapi` | La versió del format del document. | `3.1.1`. |
| `info.version` | La versió del contracte documentat. | `1.0.0`. |
| `servers` | La URL base que ha d’usar el client. | `http://127.0.0.1:8000/api/v1`. |
| `paths` | Els camins relatius a la URL base i els seus mètodes. | `get` en `/parcelles`. |
| `parameters` | Paràmetres de ruta o de consulta, amb el tipus corresponent. | `id` és un enter i és obligatori en la ruta del `POST`. |
| `requestBody` | Format i estructura del cos que envia el client. | JSON amb `litres`. |
| `responses` | Codis d’estat, formats i esquemes d’eixida. | `200` per al catàleg i `201` per al reg creat. |
| `components.schemas` | Esquemes reutilitzables. | `EntradaReg` i `Reg`. |
| `security` | Credencial requerida per a una operació. | El `POST` usa `bearerAuth` i el `GET` és públic. |

Un **esquema** marca quins camps són obligatoris i quin tipus o rang admet cada camp. Un **exemple** ensenya una petició o resposta concreta. En el fitxer complet, `$ref` apunta a un esquema o component definit en un altre lloc del mateix document. Així una resposta pot usar el model `Parcella` sense repetir-ne tots els camps.

`securitySchemes` definix com presentar la credencial i `security` indica quina operació la demana. El requisit que només la persona responsable puga registrar un reg es documenta en la descripció de l’operació i s’aplica en el servidor amb la policy de Laravel o la comprovació de la vista Django. [Esquemes de seguretat d’OpenAPI](https://spec.openapis.org/oas/v3.1.1.html#security-scheme-object)

## Comença amb una sola operació

Pots escriure este primer contracte abans de programar. Després prova el catàleg amb dades reals i afegix al mateix fitxer els camps de cada parcel·la, l’exemple de llista buida i el `POST`. El fitxer complet mostra com queden els esquemes i les respostes.

```yaml
openapi: 3.1.1
info:
  title: API de l'hort escolar
  version: 1.0.0
servers:
  - url: http://127.0.0.1:8000/api/v1
paths:
  /parcelles:
    get:
      summary: Consulta el catàleg públic de parcel·les
      responses:
        '200':
          description: Catàleg de parcel·les.
          content:
            application/json:
              schema:
                type: object
                required: [data]
                properties:
                  data:
                    type: array
                    items:
                      type: object
              example:
                data:
                  - {id: 3, nom: Aromàtiques}
```

Quan incorpores el registre de regs, descriu primer el cas que crea un reg i els errors previsibles. Afig al `POST` el paràmetre `id`, l’esquema `EntradaReg`, la credencial Bearer i el `201`. Després documenta què passa sense credencial, sense permís, amb la parcel·la absent o amb uns litres invàlids. Comprova cada resposta en el framework que estàs usant.

L’exemple complet inclou els errors `400` i `415` que pot retornar el parser de Django REST framework. Quan publiques la documentació del teu projecte, ajusta els codis al teu backend. Si el format d’error és diferent entre implementacions, com `message` en Laravel i `detail` en DRF, descriu el format que rebrà el teu client. [Lectura de peticions i errors en Django REST framework](https://www.django-rest-framework.org/api-guide/requests/#request-parsing)

## Valida el fitxer i contrasta’l amb l’API

1. Obri el fitxer en [Swagger Editor](https://editor.swagger.io/) i revisa si la sintaxi YAML, les referències i l’estructura OpenAPI són vàlides.
2. Arranca l’API amb dades de prova i ajusta `servers.url` a l’adreça on escolta. Si uses Swagger UI servit des del mateix origen que l’API, pots executar les peticions amb **Try it out**. En el `POST` usa **Authorize** amb un token de prova. També pots executar les mateixes peticions amb [curl](api_hort_escolar.md#consum-de-lapi).
3. Compara el codi d’estat i el cos real amb els que descriu el fitxer. Per al `POST`, comprova també que una petició acceptada crea la fila correcta i que un error no deixa cap reg nou.
4. Quan canvies el contracte, actualitza el YAML, l’exemple de consum i la prova que comprova el canvi. Si la interfície es publica, explica els canvis incompatibles abans d’actualitzar els clients.

La validació d’OpenAPI comprova el document. La prova HTTP comprova si el backend es comporta com diu el document. Per exemple, si el YAML promet un `422` amb `errors.litres`, envia `{"litres":0}` amb una credencial autoritzada i compara el resultat. Omet les credencials dels fitxers, exemples publicats i captures.

Si tens Node i vols repetir la validació des del terminal, executa esta ordre des de l’arrel del projecte. Canvia el camí si has guardat el fitxer en un altre lloc. [Ordre `lint` de Redocly CLI](https://redocly.com/docs/cli/commands/lint/)

```bash
npx --yes @redocly/cli lint --extends spec docs/openapi.yaml
```

Si uses un format equivalent, mantín juntes les mateixes peces del contracte. Una referència Markdown amb rutes, camps, accés i codis, acompanyada d’una col·lecció de peticions i de les respostes verificades, també permet reproduir el consum. L’OpenAPI facilita que les ferramentes puguen llegir i mostrar eixa informació.
