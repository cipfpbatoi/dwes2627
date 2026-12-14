# Repte 4. Apunts per desenvolupar una API amb Laravel o Django

En un hort escolar, qualsevol classe pot consultar les parcel·les que es cultiven. La persona responsable de cada parcel·la pot registrar un reg des del mòbil. L’API oferix estes dues operacions a qualsevol client HTTP que seguisca el contracte.

Els dos itineraris partixen d’un backend amb usuaris, parcel·les i regs en la base de dades. En el teu projecte, tria una funcionalitat que ja tinga sentit oferir a un altre programa. El resultat del repte és una sola API que es pot entendre, consumir i verificar en conjunt.

Pots anar directament al [contracte de l’hort](#el-contracte-de-lhort), a la [guia d’OpenAPI](documentar_api_openapi.md), a la implementació en [Laravel](api_laravel.md) o [Django](api_django.md), o als [exemples de consum](#consum-de-lapi).

Si vols veure les dues versions funcionant, pots arrancar-les amb Docker Compose i seguir el guió de classe. [Demo executable de l’API de l’hort](demo_api_hort_escolar.md)

## Què és una API HTTP

Una **API** és la interfície que un programa posa a disposició d’altres programes. En una API HTTP, el **client** envia una petició al servidor i el servidor respon amb un codi d’estat, capçaleres i, si escau, un cos. El client pot ser el navegador, una aplicació mòbil o un script. En este cas, el cos amb dades s’expressa en **JSON**.

Un **recurs** és una entitat o col·lecció del domini. Una parcel·la, el catàleg de parcel·les i els regs d’una parcel·la són exemples de recursos. Una **operació** queda identificada pel mètode i la ruta. Un `GET` consulta dades sense demanar cap canvi i un `POST` envia dades perquè el servidor les processe. En este exemple, el `POST` crea un reg. Un mateix camí pot admetre més d’un mètode i tindre una operació diferent per a cadascun. [Semàntica dels mètodes HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#name-methods)

En un disseny orientat a recursos, habitual en les API d’estil REST, la ruta identifica el recurs i el mètode expressa l’operació. `POST /parcelles/3/regs` crea un reg en eixa col·lecció. Si el producte permet editar-lo o eliminar-lo, podries documentar `PATCH` per al canvi parcial o `DELETE` per a l’eliminació sobre la ruta que identifique el reg concret. Afig les operacions que necessite el consumidor. Pots consultar els exemples opcionals en [Laravel](api_laravel.md#ampliacio-opcional-actualitzar-i-eliminar-un-reg) i [Django](api_django.md#ampliacio-opcional-actualitzar-i-eliminar-un-reg). [Mètode PATCH](https://www.rfc-editor.org/rfc/rfc5789.html#section-2)

| Part de la petició | Per a què servix | Exemple |
|---|---|---|
| Paràmetre de ruta | Identifica el recurs concret. | El `3` de `/parcelles/3/regs`. |
| Paràmetre de consulta | Modifica la lectura o l’ordenació d’una col·lecció. | `?pagina=2` si l’API oferix paginació. |
| Cos | Transporta les dades que el servidor ha de processar. | `{"litres":12}`. |
| Capçaleres | Indiquen el format o aporten la credencial. | `Content-Type: application/json` descriu el cos enviat. `Accept: application/json` indica el format de resposta desitjat. |

El **contracte** descriu allò que un client pot esperar de l’API. Inclou rutes, mètodes, camps obligatoris, tipus de dades, accés i respostes. Això permet basar la interfície del client en el contracte encara que canvie la implementació interna. Per exemple, si el client llig `data[0].nom`, canviar `nom` per `titol` pot trencar-lo. El prefix `/api/v1` identifica la versió de l’API i ajuda a mantindre operatives versions anteriors quan hi ha canvis incompatibles.

## El contracte de l’hort

Una **parcel·la** té un identificador, un nom i una persona responsable. Un **reg** pertany a una parcel·la i guarda els litres i la persona que l’ha registrat. El mòbil envia els litres i el servidor trau la parcel·la de l’URL i la identitat d’usuari de la credencial.

| Petició | Entrada | Accés | Resposta correcta | Errors previstos |
|---|---|---|---|---|
| `POST /api/v1/login` | JSON amb `email` i `password` | Públic | `200` amb el token Bearer dins de `data` | `401`, `422` |
| `POST /api/v1/logout` | Cap | Usuari autenticat | `204` sense cos; el token actual queda revocat | `401` |
| `GET /api/v1/parcelles` | Cap | Públic | `200` amb `data`, una llista de parcel·les ordenada per identificador | |
| `POST /api/v1/parcelles/{id}/regs` | Identificador a l’URL i JSON amb `litres`, enter de l’1 al 100 | Persona responsable de la parcel·la | `201` amb `data`, l’objecte creat | `401`, `403`, `404`, `422` |

La demo executable amplia este mínim amb dos endpoints opcionals. No es convertixen en requisit del repte: servixen per veure el cicle complet d’un recurs quan el producte necessita editar-lo o eliminar-lo.

| Petició opcional | Entrada | Accés | Resposta correcta | Errors previstos |
|---|---|---|---|---|
| `PATCH /api/v1/parcelles/{parcellaId}/regs/{regId}` | Identificadors a l’URL i JSON amb `litres`, enter de l’1 al 100 | Persona responsable de la parcel·la | `200` amb `data`, l’objecte actualitzat | `401`, `403`, `404`, `422` |
| `DELETE /api/v1/parcelles/{parcellaId}/regs/{regId}` | Identificadors a l’URL | Persona responsable de la parcel·la | `204` sense cos | `401`, `403`, `404` |

Escriu les rutes tal com apareixen a la taula, sense barra final. Envia `Accept: application/json` per demanar JSON. En els `POST` amb cos, envia també `Content-Type: application/json`; en les operacions protegides, afig `Authorization: Bearer <token>`.

**Petició d’inici de sessió, `POST /api/v1/login`**

```json
{"email":"responsable@example.test","password":"hort-demo-2026"}
```

En la demo, les dues implementacions retornen la mateixa forma. La contrasenya és una dada local coneguda, no un valor per a producció.

```json
{"data":{"token":"…","token_type":"Bearer"}}
```

En acabar, `POST /api/v1/logout` amb eixe token retorna `204` i el revoca. Qualsevol operació protegida posterior amb la mateixa credencial obté `401`.

**Resposta de catàleg, `200 OK`**

```json
{
  "data": [
    {"id": 3, "nom": "Aromàtiques"},
    {"id": 7, "nom": "Hortalisses d’hivern"}
  ]
}
```

Un catàleg buit retorna `200` amb `{"data":[]}`. El client pot recórrer la llista sense tractar l’absència de parcel·les com una fallada. El catàleg només publica l’identificador i el nom.

**Petició de creació, `POST /api/v1/parcelles/3/regs`**

```json
{"litres": 12}
```

**Resposta de creació, `201 Created`**

```json
{"data":{"id":21,"parcella_id":3,"litres":12}}
```

La resposta retorna l’identificador que ha assignat la base de dades. Els exemples usen el `3` com a identificador de parcel·la per il·lustrar el contracte.

| Estat | Què ha passat | Què pot fer el client |
|---|---|---|
| `401` | Falta una credencial vàlida. | Obtindre una credencial vàlida abans de repetir la petició. |
| `403` | La credencial és vàlida i l’usuari no és responsable d’eixa parcel·la. | Mostrar que l’operació queda denegada. |
| `404` | La parcel·la no existix i la petició està autenticada. | Actualitzar el catàleg o revisar l’identificador. |
| `422` | El JSON és llegible i el camp `litres` no passa la validació. | Mostrar els missatges d’`errors.litres` i corregir el valor. |

En un `422`, les dues implementacions retornen un objecte `errors` amb els errors per camp. Laravel també inclou `message`. En els altres casos, Laravel usa `message` i Django REST framework usa `detail`. El consumidor pot decidir què fer pel codi HTTP i consultar el detall quan el necessita. Els textos d’error depenen de l’idioma configurat.

Un `422` de DRF per als litres podria tindre este cos. En Laravel l’objecte `errors` té la mateixa funció.

```json
{"errors":{"litres":["Els litres han d’estar entre 1 i 100."]}}
```

Les famílies de codis resumixen el resultat. Els `2xx` indiquen èxit, els `4xx` descriuen un problema relacionat amb la petició i els `5xx` indiquen que el servidor no l’ha poguda resoldre. Un JSON mal format és una cosa diferent d’un JSON llegible amb un valor fora de rang. Prova’ls per separat i documenta el codi que retorna la teua implementació en cada cas. [Codis d’estat HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#name-status-codes)

Amb una mateixa petició de creació pots registrar més d’un reg si l’envies diverses vegades. Si hi ha un tall de connexió després d’enviar-la, comprova el resultat abans de repetir-la. Evita els reintents automàtics de la creació fins que el contracte contemple com evitar duplicats.

## Documentació del contracte amb OpenAPI

Descriu el catàleg en un fitxer `openapi.yaml` mentre dissenyes l’API. Quan incorpores el registre de regs, afegix el cos esperat, l’autenticació i els codis de resposta. Si fas l’ampliació, documenta també el `PATCH` i el `DELETE`. Actualitza l’especificació i les proves quan canvies una operació. La guia d’OpenAPI inclou el YAML de l’hort i explica com revisar-lo i usar-lo amb Swagger. [Documenta l’API amb OpenAPI](documentar_api_openapi.md)

## Del codi a la resposta JSON

El servidor associa la ruta amb un **controlador** en Laravel o una **vista** en Django. Esta peça coordina el cas d’ús i demana les dades a l’**ORM**, que treballa amb els models i la base de dades. La **serialització** transforma les dades internes en els camps JSON acordats. El catàleg publica `id` i `nom`, mentre que el model intern també guarda qui és la persona responsable. En l’itinerari Laravel esta responsabilitat queda en els *API Resources*; en Django, en els *serializers*.

En una operació d’escriptura, la **validació** comprova el tipus, el rang i els camps obligatoris abans de guardar res. Les **regles de negoci** decidixen si l’operació té sentit en l’estat actual del producte. Si en el teu projecte un servei d’R3 ja concentra estes regles, fes-lo servir tant des de la web com des de l’API.

## Identitat i permisos

L’**autenticació** respon qui envia la petició. En el cas de l’hort, el client intercanvia email i contrasenya per un token en `POST /api/v1/login` i després el presenta en la capçalera `Authorization`. Un token *Bearer* dona accés a qui el posseïx i s’ha de tractar com una credencial. `POST /api/v1/logout` revoca el token actual. Usa credencials de prova en local i HTTPS quan et connectes a un servidor remot.

L’**autorització** respon què pot fer eixa persona sobre un recurs concret. El servidor comprova el responsable de la parcel·la amb la identitat autenticada. Així distingix una petició sense credencial vàlida, que rep `401`, d’una petició identificada d’un usuari sense permís, que rep `403`. El cos del `POST` només ha d’aportar els litres. El servidor assigna la parcel·la a partir de la ruta i l’usuari a partir de la credencial.

## Implementació en el teu framework

Comença amb el `GET` i dues parcel·les de prova. Després incorpora el `POST` amb la credencial, el permís i la validació dels litres. A mesura que afegisques cada operació, contrasta-la amb l’OpenAPI.

- [Itinerari Laravel amb Eloquent, Sanctum i una policy](api_laravel.md)
- [Itinerari Django amb Django REST framework i serializers](api_django.md)

## Consum de l’API

Prepara dues identitats de prova i una parcel·la assignada només a una. Usa l’identificador que retorna el teu catàleg i una credencial de prova de cada identitat. Les ordres següents funcionen contra les dues implementacions. Cada petició amb `201` crea una fila a la base de dades de prova.

```bash
BASE_URL=http://127.0.0.1:8000
curl -sS -i -H 'Accept: application/json' "$BASE_URL/api/v1/parcelles"

# Inici de sessió: copia data.token de la resposta a TOKEN_RESPONSABLE
curl -sS "$BASE_URL/api/v1/login" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"email":"responsable@example.test","password":"hort-demo-2026"}'
TOKEN_RESPONSABLE='substituïx-ho-pel-token-retornat'

PARCELLA_ID=3
URL_REG="$BASE_URL/api/v1/parcelles/$PARCELLA_ID/regs"

# Cas autoritzat: 201
curl -sS -i "$URL_REG" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN_RESPONSABLE" \
  -d '{"litres":12}'

# Sense credencial: 401
curl -sS -i "$URL_REG" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"litres":12}'

# Amb credencial d’una altra persona: 403
curl -sS -i "$URL_REG" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN_ALTRE" \
  -d '{"litres":12}'

# Amb permís i una entrada incorrecta: 422
curl -sS -i "$URL_REG" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN_RESPONSABLE" \
  -d '{"litres":0}'

# Amb credencial vàlida i un identificador absent: 404
# Comprova al catàleg que l’identificador triat no existix.
curl -sS -i "$BASE_URL/api/v1/parcelles/999999/regs" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN_RESPONSABLE" \
  -d '{"litres":12}'

# Tancament de sessió: 204 i el token queda revocat
curl -sS -i -X POST "$BASE_URL/api/v1/logout" \
  -H 'Accept: application/json' \
  -H "Authorization: Bearer $TOKEN_RESPONSABLE"
```

Inicia també sessió amb `altre@example.test` i carrega el token retornat en `TOKEN_ALTRE` abans de provar el `403`. Guarda a l’evidència el mètode, l’URL, el cos i el resultat observat, però oculta els tokens en la transcripció i les captures. Usa HTTPS quan el client es connecte a un servidor remot.

També pots guardar les mateixes peticions en Postman o Insomnia i posar URL, identificador i credencials en variables d’entorn. Si el consumidor té interfície, fes que llija `data` quan la petició té èxit i que mostre els errors segons el codi HTTP. Reserva un cas per als problemes de connexió, en què no has rebut cap resposta HTTP.

## Proves i comprovació del contracte

Una prova de **consum** executa peticions contra un servidor en marxa, amb les mateixes capçaleres i el mateix cos que enviaria un client extern. Una prova **automatitzada** del framework prepara unes dades inicials, executa una petició i comprova la resposta i la persistència. Pots repetir la segona en cada canvi per detectar regressions i fer servir la primera per demostrar que un client pot parlar amb el servidor real.

| Cas | Què supose abans de la petició | Què verifique després |
|---|---|---|
| Login correcte | El compte existix i la contrasenya coincidix. | `200`, `data.token` no buit i `token_type: Bearer`. |
| Login incorrecte | L’email o la contrasenya no coincidixen. | `401` i cap token nou. |
| Logout | El token és vàlid. | `204` i el mateix token obté `401` després. |
| Catàleg amb dades | Hi ha dues parcel·les conegudes. | `200`, contingut dins de `data` i només els camps públics. |
| Catàleg buit | No hi ha parcel·les. | `200` i `data: []`. |
| Reg correcte | La persona autenticada és la responsable. | `201`, identificador retornat i fila guardada amb la parcel·la i l’usuari correctes. |
| Credencial absent o invàlida | La parcel·la existix. | `401` i cap reg nou. |
| Usuari sense permís | La credencial és vàlida i pertany a una altra persona. | `403` i cap reg nou. |
| Parcel·la inexistent | La credencial és vàlida. | `404` i cap reg nou. |
| Litres invàlids | La persona té permís i envia `0`, `101` o `"12"`. | `422`, `errors.litres` i cap reg nou. |

Prepara cada prova amb dades pròpies o compara el recompte de regs abans i després. Una resposta correcta per si sola no comprova què s’ha guardat.

En el README, indica com arrancar el backend, carregar les dades de demo, generar una credencial local i executar el consumidor i les proves. Enllaça l’OpenAPI o la documentació equivalent i conserva un exemple verificat de cada operació. Si durant la prova detectes un desajust, apunta el resultat esperat, el resultat observat, el canvi aplicat i la segona execució.

## Reutilització en R5

Per preparar R5, identifica quina operació es reutilitzaria en una integració. Per exemple, un panell extern podria recuperar el catàleg amb el `GET`. Deixa documentades l’URL base, la versió, els camps que llegirà i com ha de reaccionar si la petició falla.
