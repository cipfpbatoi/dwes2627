# Demostració de l’API de l’hort escolar

Prova el catàleg i la gestió de regs dels apunts en dos servidors locals. Les dues implementacions tenen les mateixes parcel·les, expedixen credencials locals i publiquen la seua documentació. Pots mirar el codi i comparar la manera de resoldre el mateix contracte. [Codi i instruccions al repositori de l’hort escolar](https://github.com/cipfpbatoi/api-hort-escolar)

## Prepara l’entorn

Clona el repositori independent de la demo. Si ja el tens en la teua màquina, entra al directori i executa `git pull`:

```bash
git clone https://github.com/cipfpbatoi/api-hort-escolar.git
cd api-hort-escolar
docker compose up --build --wait
```

La primera arrancada descarrega les dependències i crea una base SQLite per a cada aplicació. Quan els servidors estiguen disponibles, obri la documentació en el navegador:

| Implementació | Documentació de l’API | Especificació OpenAPI |
|---|---|---|
| Laravel | [Scramble](http://127.0.0.1:8087/docs/api) | [JSON generat](http://127.0.0.1:8087/docs/api.json) |
| Django REST framework | [Swagger UI](http://127.0.0.1:8088/api/docs/) | [Esquema generat](http://127.0.0.1:8088/api/schema/) |

Estos enllaços obrin servidors locals del teu ordinador. També pots consultar el [contracte de referència en YAML](openapi-hort-escolar.yaml).

## Guió de cinc minuts

1. **Consulta el catàleg.** Obri el `GET /api/v1/parcelles` en la documentació i envia una petició. Busca la parcel·la `3`, «Aromàtiques», en el JSON `data`.
2. **Inicia sessió i registra un reg.** Envia `POST /api/v1/login` amb el compte `responsable` i copia `data.token` al camp Bearer del visor. Envia `POST /api/v1/parcelles/3/regs` amb `{"litres":12}`. Mostra el `201` i l’identificador del reg que retorna l’API.
3. **Actualitza i elimina el reg.** Amb l’identificador rebut, envia `PATCH /api/v1/parcelles/3/regs/{regId}` amb `{"litres":18}` i comprova el `200`. Envia després `DELETE` a la mateixa URL i comprova el `204` sense cos.
4. **Compara permís i validació.** Amb el token `altre`, les operacions d’escriptura obtenen `403`. Amb el token correcte i `{"litres":0}`, `POST` i `PATCH` obtenen `422` i un error de `litres`.
5. **Tanca la sessió i repetix en els dos frameworks.** Envia `POST /api/v1/logout`, comprova el `204` i confirma que el token revocat obté `401`. Executa `bash comprova.sh`. El script comprova el login, el logout, el catàleg, la documentació generada, els casos correctes de `POST`, `PATCH` i `DELETE`, i els errors `401`, `403`, `404` i `422`. Llig també cada SQLite per confirmar els canvis i que els intents rebutjats no han alterat les dades.

Els comptes de la demo són `responsable@example.test` i `altre@example.test`; tots dos usen la contrasenya local `hort-demo-2026`. Esta contrasenya és deliberadament coneguda i només servix per a l’entorn didàctic.

Si vols començar directament pel CRUD sense introduir encara els endpoints d’autenticació, pots llegir el token auxiliar que es crea en arrancar. Substituïx `laravel` per `django` quan canvies de servidor:

```bash
docker compose exec -T laravel cat /data/token-responsable
```

Per provar el `403`, usa el compte `altre` en el login o el fitxer `/data/token-altre`. En cada cas, introduïx el valor en el camp d’autenticació Bearer del visor. El terminal també és una opció per a totes les peticions. [Peticions de consum amb curl](api_hort_escolar.md#consum-de-lapi)

Para la demo amb `docker compose stop` si vols continuar amb les mateixes dades un altre dia. La següent arrancada renova els tokens. Si necessites tornar a les dades inicials, `docker compose down` elimina els dos contenidors i les seues bases de dades de demo.
