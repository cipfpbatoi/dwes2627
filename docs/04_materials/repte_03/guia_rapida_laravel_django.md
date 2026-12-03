# Guia ràpida de Laravel i Django per a R3

Una mateixa acció, com crear un taller, permet veure com s’organitza una petició en els dos frameworks. L’esquema i la taula ajuden a identificar les peces abans de consultar el manual.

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

En un formulari `POST`, Laravel usa `@csrf` i Django usa `{% csrf_token %}`. En donar d’alta un taller, el servidor valida els camps que ha enviat la persona, pot assignar l’estat inicial i pot obtindre l’autoria de la sessió.

## Materials per ampliar

El [manual de Laravel i Django](manual_laravel_django.md) desenvolupa cada tema amb explicacions i exemples dels dos frameworks. Pots anar directament a la peça que necessites.

- [Entorn, rutes i respostes](manual_laravel_django.md#entorn-rutes-i-respostes)
    - [Rutes anomenades](manual_laravel_django.md#rutes-anomenades)
    - [Rutes de recurs i operacions CRUD](manual_laravel_django.md#rutes-de-recurs-i-operacions-crud)
- [Controladors i views](manual_laravel_django.md#controladors-i-views)
- [Artisan i manage.py](manual_laravel_django.md#artisan-i-managepy)
- [Persistència, models i consultes](manual_laravel_django.md#persistencia-models-i-consultes)
    - [Eloquent en Laravel](manual_laravel_django.md#eloquent-en-laravel)
    - [Accessors i propietats calculades](manual_laravel_django.md#accessors-i-propietats-calculades)
    - [Assignació massiva amb fillable i camps del formulari](manual_laravel_django.md#assignacio-massiva-amb-fillable-i-camps-del-formulari)
    - [Seeders, factories i dades de prova](manual_laravel_django.md#seeders-factories-i-dades-de-prova)
- [Formularis i validació](manual_laravel_django.md#formularis-i-validacio)
    - [Laravel: FormRequest, missatges i permisos](manual_laravel_django.md#laravel-formrequest-missatges-i-permisos)
- [Plantilles, components i manteniment](manual_laravel_django.md#plantilles-components-i-manteniment)
- [Transaccions i consistència](manual_laravel_django.md#transaccions-i-consistencia)
- [Autenticació i autorització](manual_laravel_django.md#autenticacio-i-autoritzacio)
    - [Identificar l’usuari autenticat](manual_laravel_django.md#identificar-lusuari-autenticat)
- [Esdeveniments i correu](manual_laravel_django.md#esdeveniments-i-correu)
- [Localització](manual_laravel_django.md#localitzacio)
- [Proves i reproduïbilitat](manual_laravel_django.md#proves-i-reproduibilitat)
    - [Prova unitària d’una regla de places](manual_laravel_django.md#prova-unitaria-duna-regla-de-places)
    - [Proves HTTP d’alta i autorització](manual_laravel_django.md#proves-http-dalta-i-autoritzacio)
    - [Provar transaccions i notificacions](manual_laravel_django.md#provar-transaccions-i-notificacions)
    - [Executar proves i llegir una fallada](manual_laravel_django.md#executar-proves-i-llegir-una-fallada)
- [Logs i diagnòstic](manual_laravel_django.md#logs-i-diagnostic)
