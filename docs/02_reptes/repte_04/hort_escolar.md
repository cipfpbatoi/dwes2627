# Pràctica guiada del Repte 4. API de l'hort escolar

## L'encàrrec

El centre necessita una API perquè qualsevol aplicació puga consultar les parcel·les de l'hort i perquè la persona responsable de cada parcel·la puga consultar-ne l'historial i gestionar-ne els regs.

Has de desenvolupar esta API en **Laravel o Django REST framework**, connectada a una base de dades real del projecte. També has de protegir les operacions sensibles, consumir el servei des de fora del backend i publicar una documentació que una altra persona puga seguir sense mirar el teu codi.

Esta pràctica recorre el mateix procés que els cinc microreptes d'R4, però amb un domini i un contracte comuns. El contracte que trobaràs més avall és l'encàrrec del client: no has d'inventar una API diferent, sinó implementar-lo, provar-lo i documentar el comportament real.

!!! warning "No entregues la demo de suport"
    El repositori de demostració i els itineraris de Laravel i Django servixen per consultar i comparar solucions. L'entrega ha de ser una implementació pròpia integrada en el teu repositori, amb commits, proves i decisions que pugues explicar.

## Què construiràs en cada fase

| Fase equivalent | Treball sobre l'hort | Resultat observable |
|---|---|---|
| `R4M1` · Contracte | Llig el contracte, representa'l en OpenAPI i prepara les dades i els casos de prova. | `docs/openapi.yaml` o documentació equivalent, enllaçada des del `README.md`. |
| `R4M2` · Primers endpoints | Implementa el catàleg i el detall públics amb dades reals i respostes serialitzades. | Dos `GET` amb dades de BBDD, cas amb dades, cas buit i `404`. |
| `R4M3` · Protecció | Implementa login, logout, historial i manteniment de regs amb token Bearer i permís de responsable. | Lectura, creació, canvi i eliminació autoritzats, amb `401`, `403`, `404` i `422`. |
| `R4M4` · Consum | Crea un script, una col·lecció o un client que use l'API. | Consum repetible amb un cas correcte i casos d'error. |
| `R4M5` · Documentació i prova | Contrasta el contracte amb el servei, completa les proves i documenta incidències. | Una altra persona pot arrancar, autenticar-se, consumir i verificar l'API. |

No cal fer cinc projectes ni cinc API diferents. Treballaràs sobre **una única API**, que anirà creixent i quedarà tancada al final.

## Punt de partida i dades mínimes

Pots incorporar l'API al projecte que ja uses o crear un mòdul clarament identificable dins d'ell. Com a mínim, necessitaràs estes dades persistents:

| Entitat | Camps mínims | Regla |
|---|---|---|
| Usuari | identificador, email i contrasenya segura | S'autentica amb el mecanisme del framework. |
| Parcel·la | `id`, `nom`, `responsable_id` | Té una única persona responsable. |
| Reg | `id`, `parcella_id`, `usuari_id`, `litres` i data de creació | La parcel·la i l'usuari els decidix el servidor, no el client. |

Prepara migracions i dades de prova reproduïbles. Has de poder reconstruir, com a mínim:

- dos usuaris de prova;
- una parcel·la assignada al primer usuari;
- una segona parcel·la o un catàleg suficient per comprovar la lectura;
- una situació en què el segon usuari intente modificar una parcel·la que no gestiona.

Pots usar `responsable@example.test` i `altre@example.test` com a comptes locals. La contrasenya de demostració pot ser `hort-demo-2026`, sempre que quede clar que és **fictícia i exclusiva de l'entorn local**. No versions cap contrasenya real, cap token generat ni cap fitxer `.env` amb secrets.

## Contracte obligatori de l'API

La URL base és:

```text
/api/v1
```

Totes les peticions han d'enviar `Accept: application/json`. Les peticions amb cos han d'enviar també `Content-Type: application/json`. Les operacions protegides reben la credencial en esta capçalera:

```http
Authorization: Bearer <token>
```

### Mapa d'operacions

| Mètode i ruta | Accés | Entrada | Èxit | Errors que has de tractar |
|---|---|---|---|---|
| `POST /api/v1/login` | Públic | `email`, `password` | `200` i token dins de `data` | `401`, `422` |
| `POST /api/v1/logout` | Autenticat | Sense cos | `204`, sense cos, i token revocat | `401` |
| `GET /api/v1/parcelles` | Públic | Sense cos | `200` i llista dins de `data` | — |
| `GET /api/v1/parcelles/{id}` | Públic | Identificador a l'URL | `200` i parcel·la dins de `data` | `404` |
| `GET /api/v1/parcelles/{id}/regs` | Responsable de la parcel·la | Identificador a l'URL | `200` i historial dins de `data` | `401`, `403`, `404` |
| `POST /api/v1/parcelles/{id}/regs` | Responsable de la parcel·la | `litres`, enter de l'1 al 100 | `201` i reg creat dins de `data` | `401`, `403`, `404`, `422` |
| `PATCH /api/v1/parcelles/{parcellaId}/regs/{regId}` | Responsable de la parcel·la | `litres`, enter de l'1 al 100 | `200` i reg actualitzat dins de `data` | `401`, `403`, `404`, `422` |
| `DELETE /api/v1/parcelles/{parcellaId}/regs/{regId}` | Responsable de la parcel·la | Identificadors a l'URL | `204`, sense cos | `401`, `403`, `404` |

Les huit operacions de la taula són el **mínim obligatori**. Escriu les rutes sense barra final.

### Inici i tancament de sessió

Petició correcta de `POST /api/v1/login`:

```json
{
  "email": "responsable@example.test",
  "password": "hort-demo-2026"
}
```

Resposta `200 OK`:

```json
{
  "data": {
    "token": "token-generat-pel-servidor",
    "token_type": "Bearer"
  }
}
```

Si les credencials no coincidixen, l'API retorna `401` i no crea cap token. Si falta un camp o el seu format no és vàlid, retorna `422` amb errors de validació.

`POST /api/v1/logout` rep el token Bearer, el revoca i retorna `204 No Content`. Després del logout, una operació protegida amb el mateix token ha de retornar `401`.

### Catàleg públic de parcel·les

`GET /api/v1/parcelles` retorna les parcel·les ordenades per `id`. Només publica l'identificador i el nom; no exposa `responsable_id` ni dades de l'usuari.

Resposta `200 OK`:

```json
{
  "data": [
    {"id": 3, "nom": "Aromàtiques"},
    {"id": 7, "nom": "Hortalisses d'hivern"}
  ]
}
```

Si no hi ha parcel·les, la resposta continua sent `200`:

```json
{"data": []}
```

La resposta s'ha de construir a partir de la base de dades. No és vàlid retornar un JSON escrit directament al controlador o a la vista.

`GET /api/v1/parcelles/3` retorna una única parcel·la amb el mateix esquema:

```json
{"data":{"id":3,"nom":"Aromàtiques"}}
```

Si l'identificador no existix, retorna `404`. Els identificadors `3`, `7` i `21` dels exemples no són valors obligatoris. Usa els que assigne la teua BBDD i fes que el consumidor obtinga o configure un identificador real abans de consultar l'historial o registrar el reg.

### Historial protegit de regs

`GET /api/v1/parcelles/3/regs` només es pot consultar amb el token de la persona responsable. Retorna els regs del més recent al més antic; si dos registres tenen la mateixa data, ordena'ls per `id` descendent.

Resposta `200 OK`:

```json
{
  "data": [
    {
      "id": 21,
      "parcella_id": 3,
      "litres": 12,
      "registrat_el": "2026-12-17T09:30:00Z"
    }
  ]
}
```

Una parcel·la sense regs retorna `200` amb `{"data":[]}`. Una petició sense credencial obté `401`; una persona autenticada que no gestiona la parcel·la obté `403`; i una parcel·la inexistent obté `404`. L'historial no exposa `usuari_id` ni dades personals.

### Registre d'un reg

Petició a `POST /api/v1/parcelles/3/regs`:

```json
{"litres": 12}
```

Resposta `201 Created`:

```json
{
  "data": {
    "id": 21,
    "parcella_id": 3,
    "litres": 12,
    "registrat_el": "2026-12-17T09:30:00Z"
  }
}
```

El servidor ha de:

1. obtindre la identitat a partir del token;
2. obtindre la parcel·la a partir de l'URL;
3. comprovar que l'usuari autenticat n'és el responsable;
4. validar que `litres` és un enter JSON entre 1 i 100;
5. guardar el reg amb la parcel·la i l'usuari correctes;
6. retornar l'identificador assignat per la base de dades.

El client **no envia** `usuari_id`, `responsable_id` ni `parcella_id` en el cos. Ignorar o confiar en eixos camps permetria registrar dades amb una identitat falsa.

### Modificació i eliminació d'un reg

`PATCH /api/v1/parcelles/3/regs/21` rep el mateix cos validat que l'alta:

```json
{"litres": 18}
```

Retorna `200` amb el reg complet actualitzat dins de `data`. `DELETE /api/v1/parcelles/3/regs/21` elimina el reg i retorna `204` sense cos.

En les dues operacions, la parcel·la ha d'existir, l'usuari n'ha de ser responsable i el reg ha de pertànyer a la parcel·la indicada en l'URL. Si el reg existix en una altra parcel·la, tracta'l com a `404` en esta ruta. Cap dels dos endpoints permet canviar `parcella_id`, `usuari_id` ni la data de registre.

### Significat dels errors

| Estat | Situació | Efecte sobre la BBDD |
|---|---|---|
| `401 Unauthorized` | No hi ha token, és invàlid o està revocat. | No es crea, modifica ni elimina cap reg. |
| `403 Forbidden` | El token és vàlid, però correspon a una persona que no gestiona la parcel·la. | No es crea, modifica ni elimina cap reg. |
| `404 Not Found` | La parcel·la o el reg de la ruta no existix. | No es crea, modifica ni elimina cap reg. |
| `422 Unprocessable Content` | `litres` falta, no és enter o queda fora del rang 1–100. | No es crea ni modifica cap reg. |

En un `422`, els errors de camp han d'estar dins d'un objecte `errors`. Per exemple:

```json
{
  "errors": {
    "litres": ["Els litres han d'estar entre 1 i 100."]
  }
}
```

El framework pot afegir un `message` o usar `detail` en altres errors. Documenta el format que retorna realment la teua implementació. Tracta també el JSON mal format i un `Content-Type` no admés amb un codi `4xx` coherent, i incorpora el comportament observat a l'OpenAPI.

### Ampliacions opcionals

Quan les huit operacions obligatòries funcionen i estiguen provades, pots afegir paginació o filtres per data a l'historial, un endpoint per consultar un reg individual o recursos nous com cultius i tasques. Documenta qualsevol ampliació amb el mateix nivell de precisió i sense canviar el contracte obligatori.

Pots [descarregar el contracte obligatori en OpenAPI](openapi-hort-escolar.yaml). És l'especificació de partida: adapta la URL del servidor i contrasta-la amb la documentació generada pel teu codi.

## Requisits d'implementació

- Usa els models, l'ORM, les migracions i els mecanismes de serialització del framework.
- Centralitza la validació d'entrada en una peça adequada del framework.
- Aplica l'autorització al servidor amb una policy, un permís o una comprovació equivalent.
- Reutilitza la lògica de negoci existent si ja tens un servei per registrar regs.
- Mantín el format `{"data": ...}` en totes les respostes correctes amb cos.
- No retornes camps interns o sensibles que no apareixen al contracte.
- No guardes dades quan la petició acaba amb `401`, `403`, `404` o `422`.
- No implementes la protecció amagant botons: qualsevol client HTTP pot cridar directament una ruta.

Per a l'autenticació, usa un mecanisme de tokens mantingut pel framework, com Sanctum en Laravel o un mecanisme Bearer equivalent en Django REST framework. No inventes un token previsible ni el guardes en text pla com si fora una contrasenya d'usuari.

## Consum obligatori

Prepara un consumidor reproduïble amb una d'estes opcions:

- un script de terminal;
- una col·lecció de Postman, Bruno o Insomnia;
- una aplicació client mínima;
- una prova d'integració que ataque el servidor en marxa.

El consumidor ha de permetre canviar la URL base i les credencials sense editar el codi principal. Ha d'executar, com a mínim:

1. catàleg públic correcte;
2. detall públic correcte i parcel·la inexistent amb `404`;
3. login correcte i obtenció del token;
4. historial autoritzat amb `200`;
5. registre autoritzat amb `201`;
6. actualització del reg creat amb `200`;
7. eliminació del reg amb `204`;
8. intent sense token amb `401`;
9. intent amb l'altre usuari amb `403`;
10. litres invàlids amb `422`;
11. reg o parcel·la inexistent amb `404`;
12. logout amb `204` i reutilització del token revocat amb `401`.

El consumidor ha de comprovar els codis i llegir el JSON; no és suficient guardar captures manuals. Conserva l'identificador retornat pel `POST` per usar-lo en el `PATCH` i el `DELETE`. No publiques els tokens en el repositori ni en les evidències.

## Proves mínimes

Automatitza les comprovacions importants amb les ferramentes del framework. En les operacions d'escriptura, comprova tant la resposta com la base de dades.

| Cas | Què has de comprovar |
|---|---|
| Login correcte | `200`, `data.token` no buit i `token_type` igual a `Bearer`. |
| Login incorrecte | `401` i cap token nou. |
| Logout | `204` i el token revocat obté `401` després. |
| Catàleg amb dades | `200`, ordre per `id`, embolcall `data` i només camps públics. |
| Catàleg buit | `200` i `data: []`. |
| Detall de parcel·la | `200` amb una parcel·la real i `404` amb un identificador absent. |
| Historial | `200`, ordre descendent, dates ISO 8601 i `data: []` quan no hi ha regs. |
| Reg correcte | `201`, identificador retornat i fila amb parcel·la, usuari i litres correctes. |
| Sense credencial | `401` i el recompte de regs no canvia. |
| Sense permís | `403` i el recompte de regs no canvia. |
| Parcel·la inexistent | `404` i el recompte de regs no canvia. |
| Litres invàlids | Prova `0`, `101` i `"12"`: `422`, `errors.litres` i cap fila nova. |
| Actualització correcta | `200`, resposta actualitzada i canvi persistent en la mateixa fila. |
| Actualització rebutjada | `401`, `403`, `404` o `422`, segons el cas, i fila sense canvis. |
| Eliminació correcta | `204` i fila eliminada. |
| Eliminació rebutjada | `401`, `403` o `404` i fila conservada. |
| Reg d'una altra parcel·la | `404` en `PATCH` i `DELETE`, sense canviar ni eliminar la fila. |

Les proves han de preparar les seues pròpies dades o partir d'un estat reproduïble. No han de dependre de l'ordre en què les executes.

## Documentació i entrega

La teua entrega ha d'incloure:

| Element | Contingut mínim |
|---|---|
| `README.md` | Com preparar l'entorn, reconstruir la BBDD, arrancar l'API, carregar dades demo, executar proves i llançar el consumidor. |
| `docs/openapi.yaml` | URL base, esquemes, seguretat, operacions implementades, exemples i respostes reals. Pot ser escrit a mà o exportat des del codi. |
| Codi de l'API | Rutes, autenticació, serialització, validació, autorització i persistència. |
| Proves automàtiques | Casos correctes i casos denegats, amb comprovació de BBDD quan correspon. |
| Consumidor | Script, col·lecció o client, amb instruccions i variables configurables. |
| Evidències | Eixida reproduïble de les proves i del consumidor, sense secrets. |
| Registre d'incidències | Almenys un contrast entre resultat esperat i observat, canvi aplicat i comprovació posterior; si no trobes cap incidència, explica com has verificat la coincidència. |
| Registre d'IA | Si n'has usat, problema consultat, ajuda rebuda, decisió pròpia i verificació real. |

La documentació és part del producte. No dones per documentat un endpoint només perquè apareix en `routes`, `urls.py` o en una captura de Swagger.

## Definició de fet

Abans d'entregar, comprova que:

- [ ] una altra persona pot reconstruir l'entorn seguint el `README.md`;
- [ ] l'OpenAPI coincidix amb les rutes, els cossos, els codis i la seguretat reals;
- [ ] el catàleg prové de la BBDD i no d'un JSON fix;
- [ ] el token identifica l'usuari i el logout el revoca;
- [ ] el detall i l'historial respecten els camps, l'ordre i els errors del contracte;
- [ ] només el responsable pot consultar, registrar, modificar i eliminar els regs;
- [ ] el `PATCH` i el `DELETE` comproven que el reg pertany a la parcel·la de l'URL;
- [ ] cap cas rebutjat modifica la BBDD;
- [ ] el consumidor comprova èxits i errors de manera repetible;
- [ ] les proves automàtiques passen des d'un estat net;
- [ ] no hi ha tokens ni secrets reals versionats;
- [ ] pots explicar el recorregut ruta → autenticació → permís → validació → BBDD → resposta.

## Suport i criteris d'avaluació

Per implementar i contrastar el treball, tens estos recursos:

- [Apunts de l'API de l'hort escolar](../../04_materials/repte_04/api_hort_escolar.md)
- [Documentar l'API amb OpenAPI](../../04_materials/repte_04/documentar_api_openapi.md)
- [Itinerari Laravel](../../04_materials/repte_04/api_laravel.md)
- [Itinerari Django](../../04_materials/repte_04/api_django.md)
- [Demo executable per comparar els endpoints comuns](../../04_materials/repte_04/demo_api_hort_escolar.md)

La pràctica es revisa amb les mateixes guies d'avaluació del Repte 4: [R4M1](../../03_com_s_avalua/rubriques/r4m1.md), [R4M2](../../03_com_s_avalua/rubriques/r4m2.md), [R4M3](../../03_com_s_avalua/rubriques/r4m3.md), [R4M4](../../03_com_s_avalua/rubriques/r4m4.md) i [R4M5](../../03_com_s_avalua/rubriques/r4m5.md).
