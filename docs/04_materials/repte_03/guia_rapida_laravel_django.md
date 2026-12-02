# Guia ràpida de Laravel i Django per a R3

Seguix una mateixa acció en els dos frameworks: publicar un servici en un catàleg. Usa la guia amb el teu projecte obert per localitzar qui rep la petició, qui valida les dades, qui les guarda i què veu la persona usuària.

## Una mateixa petició en els dos frameworks

```text
GET  → ruta → controlador o view → plantilla → HTML amb el formulari
POST → ruta → controlador o view → validació
                                   ├─ Error → formulari amb el missatge
                                   └─ Vàlid → ORM guarda en la BBDD
                                            → redirecció → GET del catàleg
```

En Laravel, el **controlador** coordina la petició i una **vista Blade** genera l’HTML. En Django, la **view** coordina la petició i una **plantilla** genera l’HTML.

## On està cada peça?

| Què busque? | Laravel | Django |
| --- | --- | --- |
| Quina URL rep la petició? | `routes/web.php` amb rutes `GET` i `POST` | `urls.py` amb `path(...)`. Una mateixa `view` pot gestionar `GET` i `POST`. |
| Qui coordina l’operació? | Controlador en `app/Http/Controllers/` | Funció o classe en `views.py` |
| Qui valida les dades? | `FormRequest` o validador | `Form` o `ModelForm` amb `is_valid()` |
| Qui consulta o guarda? | Models Eloquent en `app/Models/` | ORM de Django, amb els models habitualment en `models.py` |
| Qui genera l’HTML? | Blade en `resources/views/`. Pots reutilitzar components. | Plantilles en `templates/`. Pots reutilitzar parcials amb `{% include %}`. |
| Com prepare una BBDD nova? | Migracions per a l’esquema i *seeders* per a les dades demo | Migracions per a l’esquema i *fixtures* o ordres pròpies per a les dades demo |
| Com es protegix una acció? | El middleware `auth` comprova l’autenticació i una `Policy` pot decidir el permís sobre el recurs | `login_required` comprova l’autenticació i la `view` o una funció d’autorització pot comprovar el permís sobre el recurs |

En un formulari `POST`, Laravel usa `@csrf` i Django usa `{% csrf_token %}`. En l’exemple del catàleg, el servidor calcula el cost a partir de la duració validada i assigna l’autoria a partir de la persona que ha iniciat sessió.

## Prova-ho en deu minuts

1. **Dos minuts. Seguix el `GET`.** Obri el formulari i assenyala quina ruta el rep, qui prepara les dades i quina plantilla genera l’HTML.
2. **Cinc minuts. Compara dos `POST`.** Envia una alta vàlida, seguix la redirecció i comprova que el servici apareix al catàleg. Després, provoca un error de validació del servidor i comprova el missatge i que no hi ha cap fila nova.
3. **Tres minuts. Canvia de compte.** Si ja has treballat R3M5, obri l’edició com a propietari i repetix la petició amb un altre compte. Localitza el punt en què el servidor denega l’acció i comprova que les dades es conserven.

En La Roda, pots obrir `/serveis/nou` i fer una alta amb 120 minuts. Per veure com es comprova el rebuig de 241 minuts al servidor, consulta la prova de `ServeiFlowTest`. El navegador pot bloquejar eixe valor abans d’enviar-lo. [Exemple d’alta en Laravel](../../02_reptes/repte_03.md#r3m3-primer-cas-dus-complet)

Quan arribes al tancament de R3, tria una operació que escriga més d’una dada i comprova què passa si falla a mitjan camí. `DB::transaction()` en Laravel i `transaction.atomic()` en Django permeten desfer els canvis del bloc. Si l’operació envia un avís, comprova que ix després del *commit* i repetix la prova en una còpia neta amb dades demo. [Esdeveniments i correu](esdeveniments_i_correu.md)

## Materials per ampliar

- [Miniapunts de frameworks](mini_apunts_frameworks.md) per arrancar una demo mínima amb Laravel, Django o NestJS, també amb Docker.
- [Suport tècnic mínim de R3](suport_tecnic.md) per aprofundir en formularis, persistència i proves.
- [Preguntes de pràctica per al control de R3](preguntes_practica_control.md) per repassar amb el teu projecte obert.
