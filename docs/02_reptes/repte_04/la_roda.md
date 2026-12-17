# Pràctica integral del Repte 4. API de La Roda

## L'encàrrec

La Roda és el banc del temps treballat en R3. Aina, Biel i Carla publiquen habilitats, sol·liciten servicis i transferixen tokens quan un intercanvi es completa.

Ara una aplicació externa necessita consumir estes funcionalitats. Has de publicar una API que permeta consultar el catàleg, gestionar els servicis propis, consultar els intercanvis relacionats amb la persona autenticada, sol·licitar un servici i completar l'intercanvi de manera segura.

Desenvolupa l'API en **Laravel o Django REST framework**, connectada a les dades reals de La Roda. El contracte funcional que trobaràs més avall és l'encàrrec del client: no has d'inventar rutes diferents, sinó implementar-lo, provar-lo i generar-ne la documentació a partir del codi amb l'eina del framework.

!!! warning "Continua el treball d'R3"
    Reutilitza models, regles, autenticació, policies i servicis de domini que ja funcionen. No dupliques la lògica de cost ni la transferència de tokens dins dels controladors de l'API. La versió docent de La Roda servix per consultar el domini, però l'entrega ha de ser pròpia i defensable.

## Organització del treball

La pràctica té un únic resultat final: una API completa, protegida, provada, consumida i documentada. No hi ha entregues parcials ni un ordre obligatori d'implementació. Organitza les tasques al teu ritme i fes commits menuts que permeten seguir el procés.

Pots començar per les rutes que et resulten més clares, però no dones una operació per acabada fins que funcione amb BBDD real, tinga proves i aparega correctament en Scramble o drf-spectacular. Revisa sovint la documentació generada; no la deixes per al final.

## Punt de partida i dades mínimes

L'API reutilitza estes entitats persistents d'R3:

| Entitat | Camps rellevants | Regla principal |
|---|---|---|
| Usuari | `id`, nom, email, contrasenya i `saldo_tokens` | La identitat sempre ix del token. |
| Servici | `id`, oferent, títol, descripció, categoria, duració, cost i `actiu` | El cost el calcula el servidor a partir de la duració. |
| Intercanvi | `id`, servici, sol·licitant, estat i data de finalització | Naix `pendent`; en completar-se transferix tokens de manera atòmica. |

Prepara migracions i dades demo reproduïbles. Com a mínim:

| Nom | Correu | Contrasenya local | Saldo inicial |
|---|---|---|---:|
| Aina | `aina@example.test` | `demo-password` | 3 |
| Biel | `biel@example.test` | `demo-password` | 2 |
| Carla | `carla@example.test` | `demo-password` | 1 |

Carrega també un servici actiu de cada persona. Les credencials són didàctiques i exclusives de l'entorn local. No versions cap contrasenya real, token generat ni fitxer `.env` amb secrets.

## Contracte obligatori de l'API

La URL base és:

```text
/api/v1
```

Totes les peticions envien `Accept: application/json`. Les peticions amb cos envien també `Content-Type: application/json`. Les operacions protegides reben:

```http
Authorization: Bearer <token>
```

### Mapa d'operacions

| Mètode i ruta | Accés | Èxit | Errors previstos |
|---|---|---|---|
| `POST /api/v1/login` | Públic | `200` i token dins de `data` | `401`, `422` |
| `POST /api/v1/logout` | Autenticat | `204`, sense cos, i token revocat | `401` |
| `GET /api/v1/me` | Autenticat | `200` amb identitat i saldo | `401` |
| `GET /api/v1/serveis` | Públic | `200` amb servicis actius dins de `data` | — |
| `GET /api/v1/serveis/{id}` | Públic | `200` amb un servici actiu | `404` |
| `POST /api/v1/serveis` | Autenticat | `201` amb el servici publicat | `401`, `422` |
| `PATCH /api/v1/serveis/{id}` | Oferent del servici | `200` amb el servici actualitzat | `401`, `403`, `404`, `422` |
| `DELETE /api/v1/serveis/{id}` | Oferent del servici | `204`, sense cos | `401`, `403`, `404`, `409` |
| `GET /api/v1/intercanvis` | Autenticat | `200` amb els intercanvis relacionats | `401` |
| `GET /api/v1/intercanvis/{id}` | Sol·licitant o oferent | `200` amb l'intercanvi | `401`, `403`, `404` |
| `POST /api/v1/serveis/{id}/intercanvis` | Autenticat, no oferent | `201` amb l'intercanvi pendent | `401`, `404`, `409` |
| `PATCH /api/v1/intercanvis/{id}/completar` | Oferent del servici | `200` amb l'intercanvi completat | `401`, `403`, `404`, `409` |

Les dotze operacions són el **mínim obligatori**. Escriu les rutes sense barra final. La taula fixa què ha de fer l'API, però no és la documentació que entregaràs: eixa documentació l'has de generar des de la implementació real amb Scramble en Laravel o drf-spectacular en Django.

## Ampliació opcional: paginació dels resultats

Quan el nucli obligatori estiga complet, pots paginar els dos endpoints de col·lecció:

- `GET /api/v1/serveis`;
- `GET /api/v1/intercanvis`.

Admet els paràmetres de consulta `page` i `per_page`. Usa `1` com a pàgina inicial, `15` elements per defecte i un màxim de `50` per pàgina. Un valor no enter, menor que `1` o superior al màxim obté `422`.

La resposta conserva els recursos dins de `data` i afig la informació necessària per recórrer les pàgines:

```json
{
  "data": [],
  "meta": {
    "current_page": 1,
    "per_page": 15,
    "last_page": 1,
    "total": 0
  },
  "links": {
    "first": "http://127.0.0.1:8000/api/v1/serveis?page=1",
    "last": "http://127.0.0.1:8000/api/v1/serveis?page=1",
    "prev": null,
    "next": null
  }
}
```

Mantín l'ordenació definida en el contracte perquè un mateix registre no salte entre pàgines. En els intercanvis, filtra primer els registres relacionats amb la persona autenticada i pagina després: la paginació no pot revelar intercanvis d'altres membres.

Perquè compte com a ampliació:

- documenta `page`, `per_page`, `meta` i `links` amb el generador del framework;
- prova la primera pàgina, una pàgina posterior, l'última pàgina i una pàgina buida;
- comprova el límit de `per_page` i almenys un `422`;
- afig al consumidor una petició que navegue entre dues pàgines;
- explica en el `README.md` els valors per defecte i el màxim admés.

La paginació no compensa cap endpoint, permís, prova o documentació pendent del nucli obligatori.

## Documentació generada des del codi

Tria una de les dues vies segons el framework de la teua implementació. No es pot substituir per un OpenAPI escrit manualment.

=== "Laravel · Scramble"

    Instal·la Scramble i mantín-lo com a dependència:

    ```bash
    composer require dedoc/scramble
    ```

    Amb l'aplicació arrancada, publica el visor en `/docs/api` i l'especificació en `/docs/api.json`. Abans d'entregar, exporta una còpia reproduïble:

    ```bash
    mkdir -p docs
    php artisan scramble:export --path=docs/openapi.json
    ```

    Si el resultat és incomplet, corregix rutes, Form Requests, API Resources, tipus de retorn, PHPDoc o atributs i torna a exportar-lo.

=== "Django REST framework · drf-spectacular"

    Instal·la drf-spectacular i mantín-lo en les dependències:

    ```bash
    python -m pip install drf-spectacular
    ```

    Afig `drf_spectacular` a `INSTALLED_APPS` i configura DRF:

    ```python
    REST_FRAMEWORK = {
        "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
    }
    ```

    Publica l'esquema i Swagger UI en l'`urls.py` principal:

    ```python
    from django.urls import path
    from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

    urlpatterns += [
        path("api/schema/", SpectacularAPIView.as_view(), name="api-schema"),
        path(
            "api/docs/",
            SpectacularSwaggerView.as_view(url_name="api-schema"),
            name="api-docs",
        ),
    ]
    ```

    Abans d'entregar, genera i valida una còpia reproduïble:

    ```bash
    mkdir -p docs
    python manage.py spectacular --file docs/openapi.yaml --validate
    ```

    Si el resultat és incomplet, corregix serializers, views, ViewSets, tipus i permisos. Usa `@extend_schema` només per descriure allò que no es puga inferir correctament i torna a generar el fitxer.

No escrigues ni retoques manualment `docs/openapi.json` o `docs/openapi.yaml`. En el visor corresponent han d'aparéixer les dotze operacions amb:

- mètode, ruta, resum i finalitat;
- paràmetres de ruta i cos JSON, amb camps, tipus i regles;
- resposta correcta amb el codi i l'esquema reals;
- errors `401`, `403`, `404`, `409` i `422` que corresponguen;
- autenticació Bearer en les operacions protegides i absència d'eixa exigència en les públiques;
- exemples suficients per entendre login, publicació i intercanvis.

Usa **Try it out** o un client equivalent per contrastar almenys una operació pública i una de protegida. Que una ruta aparega en el visor no demostra que funcione: la resposta observada, les proves i la BBDD han de coincidir amb el que mostra la documentació.

## Autenticació i perfil

Petició a `POST /api/v1/login`:

```json
{"email":"aina@example.test","password":"demo-password"}
```

Resposta `200 OK`:

```json
{"data":{"token":"token-generat","token_type":"Bearer"}}
```

Credencials incorrectes retornen `401`; camps absents o amb format invàlid, `422`. `POST /api/v1/logout` revoca només el token actual i retorna `204`. Reutilitzar-lo ha de produir `401`.

`GET /api/v1/me` permet comprovar la identitat i el saldo sense exposar l'email:

```json
{"data":{"id":1,"nom":"Aina","saldo_tokens":3}}
```

## Catàleg públic de servicis

`GET /api/v1/serveis` retorna només servicis actius, del més recent al més antic. Si dos tenen la mateixa data, usa l'`id` descendent. Un catàleg buit retorna `200` amb `{"data":[]}`.

```json
{
  "data": [
    {
      "id": 8,
      "titol": "Conversa en anglés",
      "descripcio": "Una sessió pràctica per parlar en situacions quotidianes.",
      "categoria": "idiomes",
      "duracio_minuts": 60,
      "cost_tokens": 1,
      "oferent": {"id": 2, "nom": "Biel"}
    }
  ]
}
```

`GET /api/v1/serveis/8` usa el mateix esquema. Un identificador absent o un servici inactiu retorna `404`. La resposta no publica l'email, el saldo ni altres dades internes de l'oferent.

## Publicació i manteniment de servicis

### Publicar

`POST /api/v1/serveis` rep:

```json
{
  "titol": "Ajuda amb fulls de càlcul",
  "descripcio": "Preparem fórmules i gràfics a partir d'un cas pràctic.",
  "categoria": "tecnologia",
  "duracio_minuts": 90
}
```

Regles de validació:

- `titol`: text obligatori, màxim 80 caràcters;
- `descripcio`: text obligatori, entre 20 i 500 caràcters;
- `categoria`: `reparacions`, `idiomes`, `artesania`, `tecnologia` o `benestar`;
- `duracio_minuts`: enter entre 15 i 240 i múltiple de 15.

El client no envia `oferent_id`, `cost_tokens` ni `actiu`. El servidor obté l'oferent del token, publica el servici com a actiu i calcula el cost:

| Duració | Cost |
|---:|---:|
| 15–60 minuts | 1 token |
| 75–120 minuts | 2 tokens |
| 135–240 minuts | 3 tokens |

La resposta `201 Created` usa el mateix esquema públic del servici i retorna l'`id` assignat per la BBDD.

### Actualitzar

`PATCH /api/v1/serveis/{id}` permet canviar un o més dels quatre camps d'entrada. Si canvia la duració, el servidor recalcula el cost. Un cos buit obté `422`. Només l'oferent pot actualitzar: una altra persona obté `403` i la fila queda intacta.

### Eliminar

`DELETE /api/v1/serveis/{id}` només està permés a l'oferent. Retorna `204` si el servici no té intercanvis. Si ja en té algun, retorna `409 Conflict` i conserva tant el servici com els intercanvis.

## Consulta d'intercanvis

`GET /api/v1/intercanvis` retorna només els intercanvis on la persona autenticada és sol·licitant o oferent del servici, del més recent al més antic. `GET /api/v1/intercanvis/{id}` està permés als mateixos dos participants; qualsevol altra persona rep `403`.

```json
{
  "data": {
    "id": 15,
    "servei": {"id": 8, "titol": "Conversa en anglés", "cost_tokens": 1},
    "sollicitant": {"id": 1, "nom": "Aina"},
    "estat": "pendent",
    "creat_el": "2026-12-17T09:30:00Z",
    "completat_el": null
  }
}
```

No exposes l'email ni el saldo dels participants dins d'un intercanvi.

## Sol·licitud i finalització d'un intercanvi

### Sol·licitar

`POST /api/v1/serveis/{id}/intercanvis` no rep cos. El servidor usa el servici de l'URL i la identitat del token. Retorna `201` amb l'intercanvi en estat `pendent` i **encara no mou tokens**.

Retorna `409 Conflict` i no crea cap fila quan:

- el servici està inactiu;
- l'usuari intenta sol·licitar el seu propi servici;
- no té saldo suficient;
- ja havia sol·licitat eixe servici.

Un servici inexistent retorna `404`.

### Completar

`PATCH /api/v1/intercanvis/{id}/completar` no rep cos. Només l'oferent del servici pot completar l'intercanvi; el sol·licitant i qualsevol altra persona reben `403`.

En una única transacció, el servidor ha de:

1. comprovar que l'intercanvi continua `pendent`;
2. comprovar de nou que el sol·licitant té saldo suficient;
3. restar el cost al sol·licitant;
4. sumar el mateix cost a l'oferent;
5. canviar l'estat a `completat` i guardar `completat_el`;
6. retornar `200` amb l'estat confirmat.

Si ja estava completat o el saldo ha deixat de ser suficient, retorna `409` i no aplica cap canvi parcial. El correu o esdeveniment d'R3 només s'emet després del `commit` correcte.

## Significat dels errors

| Estat | Ús en este contracte | Garantia |
|---|---|---|
| `401 Unauthorized` | Falta token, és invàlid o està revocat. | No executa l'operació protegida. |
| `403 Forbidden` | La identitat és vàlida, però no és propietària ni participant autoritzat. | No canvia cap fila ni saldo. |
| `404 Not Found` | El recurs de la ruta no existix o no és públic. | No crea recursos relacionats. |
| `409 Conflict` | L'estat actual contradiu la regla de negoci. | No deixa canvis parcials. |
| `422 Unprocessable Content` | El JSON és llegible, però els camps no passen la validació. | Retorna els errors per camp i no guarda. |

Els `422` inclouen un objecte `errors`, per exemple:

```json
{"errors":{"duracio_minuts":["La duració ha de ser múltiple de 15."]}}
```

Documenta també el codi real que retorna el teu framework per JSON mal format i `Content-Type` no admés.

## Requisits d'implementació

- Usa l'ORM, els models, les migracions i API Resources o serializers del framework.
- Reutilitza la calculadora de cost i el servici transaccional d'intercanvis d'R3.
- Centralitza validació i autorització en peces adequades del framework.
- Mantín el format `{"data": ...}` en totes les respostes correctes amb cos.
- No acceptes identificadors d'usuari, costos, saldos o estats decidits pel client.
- No retornes camps personals que no apareixen al contracte.
- Fes que `401`, `403`, `404`, `409` i `422` no deixen canvis persistents.
- Usa Sanctum en Laravel o un mecanisme Bearer compatible amb Django REST framework.
- Estructura el codi perquè Scramble o drf-spectacular puga deduir entrades i respostes; documenta explícitament només allò que no puga inferir correctament.

## Consum obligatori

Prepara un script, una col·lecció o un client configurable que execute, com a mínim:

1. catàleg i detall públics, inclòs un `404`;
2. login d'Aina i consulta de `/me`;
3. publicació i actualització d'un servici d'Aina;
4. intent de Carla d'actualitzar-lo amb `403`;
5. eliminació d'un servici sense intercanvis i conflicte `409` en un que en té;
6. login d'Aina i sol·licitud d'un servici de Biel amb `201`;
7. consulta de l'intercanvi per Aina i per Biel;
8. intent de completar-lo per Aina amb `403`;
9. finalització per Biel amb `200`;
10. comparació de `/me` abans i després per comprovar els dos saldos;
11. segon intent de completar amb `409` i saldos inalterats;
12. logout i reutilització del token revocat amb `401`.

El consumidor ha de comprovar codis i JSON i reutilitzar els identificadors retornats. No és suficient una col·lecció de captures. No publiques tokens en el repositori ni en les evidències.

## Proves mínimes

| Bloc | Casos que has de comprovar |
|---|---|
| Autenticació | Login correcte i incorrecte, `/me`, logout i token revocat. |
| Catàleg | Dades reals, només actius, ordre, llista buida, detall i `404`. |
| Publicació | `201`, oferent del token, cost calculat i `422` sense inserció. |
| Actualització | Canvi i recàlcul correctes; `403`, `404` i `422` sense modificar. |
| Eliminació | `204` sense intercanvis; `403`, `404` i `409` amb files conservades. |
| Llistat d'intercanvis | Només mostra els relacionats amb l'usuari autenticat. |
| Sol·licitud | `201` pendent sense moure tokens; servici propi, duplicat, inactiu o saldo insuficient amb `409`. |
| Detall d'intercanvi | Sol·licitant i oferent obtenen `200`; tercera persona, `403`; absent, `404`. |
| Finalització | Oferent autoritzat, transferència exacta i estat completat. |
| Atomicitat | Error de saldo o segon intent amb `409`, sense estat ni saldos parcials ni correu. |

Les proves d'escriptura han de comprovar resposta i BBDD. Prepara les seues pròpies dades o partix d'un estat reproduïble; no han de dependre de l'ordre d'execució.

## Documentació i entrega

| Element | Contingut mínim |
|---|---|
| `README.md` | Preparació, BBDD, dades demo, arrencada, proves i consumidor. |
| Documentació generada | Visor operatiu i `docs/openapi.json` amb Scramble o `docs/openapi.yaml` amb drf-spectacular, sense edició manual. |
| Codi de l'API | Rutes, tokens, serialització, validació, policies i reutilització del domini. |
| Proves automàtiques | Èxits, denegacions, conflictes, persistència i atomicitat. |
| Consumidor | Flux complet amb URL i credencials configurables. |
| Evidències | Eixida reproduïble de proves i consumidor, sense secrets. |
| Incidències | Resultat esperat, observat, canvi i segona comprovació. |
| Registre d'IA | Ajuda rebuda, decisió pròpia i verificació, si n'has usat. |

## Definició de fet

- [ ] una altra persona reconstruïx l'entorn només amb el `README.md`;
- [ ] Scramble o drf-spectacular mostra les dotze operacions amb cossos, respostes, errors i seguretat reals;
- [ ] el fitxer OpenAPI entregat es pot regenerar des del codi i no s'ha editat a mà;
- [ ] el catàleg i els intercanvis provenen de la BBDD;
- [ ] el token determina identitat, propietat i saldo;
- [ ] cost, oferent, sol·licitant, estat i saldos no depenen del client;
- [ ] només els participants consulten un intercanvi;
- [ ] només l'oferent modifica el servici i completa l'intercanvi;
- [ ] la transferència és atòmica i no es pot repetir;
- [ ] cap error modifica BBDD, saldos ni envia correu;
- [ ] consumidor i proves recorren èxits i errors de forma repetible;
- [ ] no hi ha tokens ni secrets reals versionats;
- [ ] pots explicar ruta → autenticació → policy → domini → transacció → resposta.

## Suport i criteris d'avaluació

- [Generar la documentació amb Scramble](../../04_materials/repte_04/documentar_api_openapi.md#laravel-amb-scramble)
- [Generar la documentació amb drf-spectacular](../../04_materials/repte_04/documentar_api_openapi.md#django-rest-framework-amb-drf-spectacular)
- [Orientació tècnica Laravel](../../04_materials/repte_04/api_laravel.md)
- [Orientació tècnica Django](../../04_materials/repte_04/api_django.md)

Es valorarà el resultat complet: correspondència amb el contracte, control d'accés, regles de negoci, proves, consum reproduïble, documentació generada des del codi i capacitat d'explicar les decisions.
