# Documenta l’API mentre la desenvolupes

Programes les rutes i la lògica en Laravel o en Django REST framework. Per documentar-les, pots generar **OpenAPI** des del codi amb Scramble o drf-spectacular, o escriure el fitxer a mà. Tria una de les dues vies. El fitxer OpenAPI descriu el contracte en YAML o JSON i els visors el convertixen en pàgines consultables al navegador. [Especificació OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html)

!!! important "Requisit de la pràctica de La Roda"
    En esta pràctica la documentació s'ha de generar des del codi: **Scramble en Laravel** o **drf-spectacular en Django REST framework**. Un OpenAPI escrit o retocat manualment no substituïx el document generat pel projecte.

## Generació des del codi

Si l’API ja comença a funcionar, activa el generador del teu framework i consulta la documentació en el servidor local. En crear o modificar una ruta, torna a obrir la documentació i revisa què ha detectat.

La demo de l’hort inclou els dos generadors ja configurats. Pots arrancar-la per comparar els resultats i enviar peticions de prova. [Demo executable amb Scramble i Swagger UI](demo_api_hort_escolar.md)

### Laravel amb Scramble

En l’arrel del projecte Laravel, instal·la Scramble i arranca el servidor local. Scramble analitza el codi i les convencions de Laravel. Per defecte, documenta les rutes amb prefix `api` i mostra la documentació en l’entorn `local`. [Instal·lació de Scramble](https://scramble.dedoc.co/installation) · [Detecció de rutes](https://scramble.dedoc.co/usage/getting-started#routes-resolution)

```bash
composer require dedoc/scramble
php artisan serve
```

Obri `http://127.0.0.1:8000/docs/api` per llegir la documentació. En `/docs/api.json` tens l’OpenAPI generat en JSON. Si el servidor usa un altre port, adapta l’adreça. Per guardar una còpia del contracte en el repositori, executa `php artisan scramble:export --path=docs/openapi.json` amb el directori `docs/` creat. [Exportació amb Scramble](https://scramble.dedoc.co/usage/export)

El `POST` de l’hort permet veure d’on ix cada part de l’OpenAPI generat, des del paràmetre `id` en la ruta fins al camp `litres` i les respostes amb `#[Response(...)]`. [Lectura del controlador de Laravel amb Scramble](api_laravel.md#que-llig-scramble-en-el-controlador)

### Django REST framework amb drf-spectacular

Amb l’entorn virtual actiu, instal·la el paquet. En `settings.py`, afig `"drf_spectacular"` a `INSTALLED_APPS` i incorpora `DEFAULT_SCHEMA_CLASS` al diccionari `REST_FRAMEWORK`, conservant les opcions que ja tens. [Instal·lació de drf-spectacular](https://drf-spectacular.readthedocs.io/en/stable/readme.html#installation)

```bash
python -m pip install drf-spectacular
```

```python
REST_FRAMEWORK = {
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
}
```

En l’`urls.py` del projecte, importa les dues vistes i incorpora estes entrades a les rutes existents.

```python
from django.urls import path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns += [
    path("api/schema/", SpectacularAPIView.as_view(), name="api-schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="api-schema"), name="api-docs"),
]
```

Arranca amb `python manage.py runserver` i obri `http://127.0.0.1:8000/api/docs/` per veure Swagger UI. La ruta `/api/schema/` servix l’OpenAPI que llig el visor. També pots exportar i validar el fitxer amb `python manage.py spectacular --file docs/openapi.yaml --validate`, amb el directori `docs/` creat. [Generació i visualització amb drf-spectacular](https://drf-spectacular.readthedocs.io/en/stable/readme.html#usage)

### Què cal revisar en el resultat

Comprova si hi apareixen el cos JSON, els codis d’estat i el permís de cada operació. En la creació d’un reg, busca el camp `litres`, el `201` amb l’objecte creat i el `403` quan una altra persona intenta registrar-lo. Si la informació és incompleta, pots precisar-la amb els atributs de Scramble o, en DRF, amb `@extend_schema` indicant el serializer d’entrada i les respostes. Quan el codi genera el contracte, fes les correccions en el codi o en la configuració del generador i torna a exportar-lo. [Descripció de respostes en Scramble](https://scramble.dedoc.co/usage/response) · [Personalització del contracte en DRF](https://drf-spectacular.readthedocs.io/en/stable/customization.html)

## Edició i consulta d’un OpenAPI escrit a mà

**Swagger Editor** és un editor gratuït i de codi obert que permet editar i validar un fitxer. És opcional. Pots escriure el YAML en l’editor de codi que ja uses. **Swagger UI** també és gratuït i de codi obert i servix per consultar la documentació i provar les operacions si té accés al servidor. Pots usar els dos localment o obrir l’editor web públic per llegir un exemple. [Swagger Editor](https://swagger.io/open-source/swagger-editor/) · [Swagger UI](https://swagger.io/open-source/swagger-ui/)

Per veure ara l’exemple, descarrega el [YAML de l’hort escolar](openapi-hort-escolar.yaml) i importa’l o apega’l en [Swagger Editor](https://editor.swagger.io/). En la previsualització, desplega `GET /parcelles` i `POST /parcelles/{id}/regs`. El mateix fitxer inclou com a ampliació `PATCH` i `DELETE` sobre un reg concret. En el `POST` i el `PATCH` voràs el cos de la petició, les respostes previstes i la credencial requerida. Pots llegir-ho sense arrancar l’API. Per enviar peticions des de Swagger UI, arranca el servidor i revisa l’adreça base de l’API.

Si tries mantindre el contracte a mà, desa el fitxer com a `docs/openapi.yaml`, adapta les operacions al teu projecte i enllaça’l des del README. Actualitza’l junt amb el codi i les proves quan canvies un endpoint.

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

## Exemple d’un contracte escrit a mà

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

1. Valida l’especificació amb Swagger Editor, amb la validació del teu generador o amb l’ordre de Redocly indicada més avall.
2. Arranca l’API amb dades de prova i comprova que `servers.url` apunta al servidor correcte. Si uses Swagger UI servit des del mateix origen que l’API, pots executar les peticions amb **Try it out**. Obté primer el token amb `POST /login` i usa **Authorize** abans de les operacions protegides. També pots executar les mateixes peticions amb [curl](api_hort_escolar.md#consum-de-lapi).
3. Compara el codi d’estat i el cos real amb els que descriu el fitxer. Per al `POST`, comprova també que una petició acceptada crea la fila correcta i que un error no deixa cap reg nou.
4. Quan canvies el contracte, actualitza l’exemple de consum i la prova. Edita el fitxer si el mantens a mà o torna a exportar-lo si el generes des del codi. Si la interfície es publica, explica els canvis incompatibles abans d’actualitzar els clients.

La validació d’OpenAPI comprova el document. La prova HTTP comprova si el backend es comporta com diu el document. Per exemple, si el YAML promet un `422` amb `errors.litres`, envia `{"litres":0}` amb una credencial autoritzada i compara el resultat. Omet les credencials dels fitxers, exemples publicats i captures.

Si tens Node i vols repetir la validació des del terminal, executa esta ordre des de l’arrel del projecte. Canvia el camí si has guardat el fitxer en un altre lloc. [Ordre `lint` de Redocly CLI](https://redocly.com/docs/cli/commands/lint/)

```bash
npx --yes @redocly/cli lint --extends spec docs/openapi.yaml
```

Si uses un format equivalent, mantín juntes les mateixes peces del contracte. Una referència Markdown amb rutes, camps, accés i codis, acompanyada d’una col·lecció de peticions i de les respostes verificades, també permet reproduir el consum. L’OpenAPI facilita que les ferramentes puguen llegir i mostrar eixa informació.
