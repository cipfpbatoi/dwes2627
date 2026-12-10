# Desenvolupa una API amb Laravel o Django

En un hort escolar, qualsevol classe pot consultar les parcel·les que es cultiven. La persona responsable de cada parcel·la pot registrar un reg des del mòbil. L’API oferix estes dues operacions a qualsevol client HTTP que seguisca el contracte.

Els dos itineraris partixen d’un backend amb usuaris, parcel·les i regs en la base de dades. Aplica la mateixa seqüència a un cas d’ús del teu projecte d’R3 i adapta els camps, les regles i els permisos al teu domini.

| Pas | Canvi que faràs | Comprova que funciona |
|---|---|---|
| R4M1 | Escriure el contracte del catàleg i del registre de regs. | Una altra persona sap quina petició fer i quina resposta esperar. |
| R4M2 | Implementar el catàleg i provar la consulta. | El JSON correspon a la base de dades i canvia quan canvien les dades. |
| R4M3 | Protegir la creació d’un reg i validar-ne l’entrada. | La persona responsable pot registrar-lo i les peticions denegades no creen cap fila. |
| R4M4 | Consumir l’API des d’un client HTTP. | Pots repetir les peticions d’èxit i d’error amb el mateix procediment. |
| R4M5 | Contrastar el contracte amb el codi i les proves. | El README permet repetir la demo amb una base de dades de prova. |

## R4M1. Dissenya el contracte

Una **parcel·la** té un identificador, un nom i una persona responsable. Un **reg** pertany a una parcel·la i guarda els litres i la persona que l’ha registrat. El mòbil envia els litres i el servidor trau la parcel·la de l’URL i la identitat d’usuari de la credencial.

| Petició | Entrada | Accés | Resposta correcta | Errors previstos |
|---|---|---|---|---|
| `GET /api/v1/parcelles` | Cap | Públic | `200` amb `data`, una llista de parcel·les ordenada per identificador | |
| `POST /api/v1/parcelles/{id}/regs` | Identificador a l’URL i JSON amb `litres`, enter de l’1 al 100 | Persona responsable de la parcel·la | `201` amb `data`, l’objecte creat | `401`, `403`, `404`, `422` |

Escriu les rutes tal com apareixen a la taula, sense barra final. El prefix `/api/v1` identifica la versió del contracte. Envia `Accept: application/json` per demanar JSON. En el `POST`, envia també `Content-Type: application/json` i `Authorization: Bearer <token>`.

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

Amb una mateixa petició de creació pots registrar més d’un reg si l’envies diverses vegades. Si hi ha un tall de connexió després d’enviar-la, comprova el resultat abans de repetir-la. Evita els reintents automàtics de la creació fins que el contracte contemple com evitar duplicats.

## R4M2 i R4M3. Implementa el contracte

Comença amb el `GET` i dues parcel·les de prova. Després obri el `POST` quan tingues preparada la comprovació de la credencial, el permís sobre la parcel·la i la validació dels litres. Conserva les regles d’R3 en la capa de domini si l’aplicació ja disposa d’un servei que les aplica.

- [Itinerari Laravel amb Eloquent, Sanctum i una policy](api_laravel.md)
- [Itinerari Django amb Django REST framework i serializers](api_django.md)

## R4M4. Consumix l’API

Prepara dues identitats de prova i una parcel·la assignada només a una. Usa l’identificador que retorna el teu catàleg i una credencial de prova de cada identitat. Les ordres següents funcionen contra les dues implementacions. Cada petició amb `201` crea una fila a la base de dades de prova.

```bash
BASE_URL=http://127.0.0.1:8000
curl -sS -i -H 'Accept: application/json' "$BASE_URL/api/v1/parcelles"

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
```

Carrega `TOKEN_RESPONSABLE` i `TOKEN_ALTRE` a l’entorn de prova abans dels `POST`. Guarda a l’evidència el mètode, l’URL, el cos i el resultat observat. Omet les credencials de la transcripció, del repositori i de les captures. Usa HTTPS quan el client es connecte a un servidor remot.

També pots guardar les mateixes peticions en Postman o Insomnia i posar URL, identificador i credencials en variables d’entorn. Si el consumidor té interfície, fes que llija `data` quan la petició té èxit i que mostre els errors segons el codi HTTP. Reserva un cas per als problemes de connexió, en què no has rebut cap resposta HTTP.

## R4M5. Prova, documenta i prepara R5

| Cas | Què supose abans de la petició | Què verifique després |
|---|---|---|
| Catàleg amb dades | Hi ha dues parcel·les conegudes. | `200`, contingut dins de `data` i només els camps públics. |
| Catàleg buit | No hi ha parcel·les. | `200` i `data: []`. |
| Reg correcte | La persona autenticada és la responsable. | `201`, identificador retornat i fila guardada amb la parcel·la i l’usuari correctes. |
| Credencial absent o invàlida | La parcel·la existix. | `401` i cap reg nou. |
| Usuari sense permís | La credencial és vàlida i pertany a una altra persona. | `403` i cap reg nou. |
| Parcel·la inexistent | La credencial és vàlida. | `404` i cap reg nou. |
| Litres invàlids | La persona té permís i envia `0`, `101` o `"12"`. | `422`, `errors.litres` i cap reg nou. |

Prepara cada prova amb dades pròpies o compara el recompte de regs abans i després. Una resposta correcta per si sola no comprova què s’ha guardat.

En el README o la documentació d’API, indica com arrancar el backend, carregar les dades de demo, generar una credencial local i executar el consumidor i les proves. Inclou el mapa d’endpoints i un exemple real de cada operació. Si durant la prova detectes un desajust, apunta el resultat esperat, el resultat observat, el canvi aplicat i la segona execució.

Per preparar R5, identifica quina operació es reutilitzaria en una integració. Per exemple, un panell extern podria recuperar el catàleg amb el `GET`. Deixa documentades l’URL base, la versió, els camps que llegirà i com ha de reaccionar si la petició falla.
