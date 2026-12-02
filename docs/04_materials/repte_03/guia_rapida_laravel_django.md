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

## Materials per ampliar

Els set miniapunts seguixen el mateix exemple. En un banc del temps, Aina publica servicis i sol·licita un intercanvi de Biel. Cada microrepte afig una peça al projecte i mostra com saber si funciona.

### R3M1. Arrencada del nou projecte

En R2, un mateix fitxer PHP podia llegir la petició, consultar dades i generar HTML. En R3, la **ruta** associa una URL a una acció, el **controlador o la view** coordina la petició, el **model** treballa amb les dades, la **regla de domini** decidix el comportament del projecte i la **plantilla** presenta el resultat. Una ruta mínima et permet comprovar l’arrancada abans d’afegir la resta de peces.

- **Laravel.** En `routes/web.php`, importa `Illuminate\Support\Facades\Route` i registra `Route::get('/estat', fn () => 'Aplicació en marxa');`. Amb PHP i les dependències preparades, `php artisan serve` arranca el servidor de desenvolupament.
- **Django.** En `views.py`, definix `estat(request)` i retorna `HttpResponse("Aplicació en marxa")`, importat de `django.http`. En `urls.py`, registra `path("estat/", views.estat)` amb `path` importat de `django.urls`. `python manage.py runserver` arranca el servidor de desenvolupament.

Amb Docker o l’entorn equivalent del projecte, deixa en el README el directori, les dependències, les variables d’exemple sense secrets, l’ordre exacta d’arrancada i la URL de prova. En l’exemple, un `GET /estat` en Laravel o `GET /estat/` en Django retorna `200` i el text esperat. Això demostra que la ruta arriba al framework. La connexió a dades es comprovarà en R3M2.

**Decisió del projecte.** Laravel integra Blade i Eloquent en un entorn PHP on es pot reaprofitar part de la lògica d’R2. Django oferix plantilles i ORM en Python, amb el codi agrupat en aplicacions. Justifica la tria amb una necessitat concreta. Acota dos fluxos, per exemple reconstruir l’alta de servicis d’R2 amb HTML renderitzat en servidor i gestionar un intercanvi.

### R3M2. Persistència mínima amb migracions i dades reproduïbles

El catàleg necessita `Usuari`, `Servici` i, per al segon flux, `Intercanvi`. Cada servici té un oferent. La **clau forana** assegura que l’identificador de l’oferent correspon a un usuari existent. Una restricció d’**unicitat** sobre la parella servici–sol·licitant pot impedir sol·licituds duplicades. El **model** descriu com el codi treballa amb les dades, la **migració** prepara l’esquema i les **dades demo** omplin les taules amb registres que permeten provar els fluxos.

- **Laravel.** Configura la connexió del projecte amb variables d’entorn. Declara la relació `belongsTo` en el model `Servei` i la clau forana en la migració. En una base buida, `php artisan migrate --seed` aplica les migracions i executa els *seeders*. Una consulta com `Servei::query()->with('oferent')->where('actiu', true)->get()` recupera els servicis actius amb el seu oferent.
- **Django.** Configura `DATABASES` amb les variables de l’entorn. Declara una `ForeignKey` al model `Servei`. En desenvolupament, `python manage.py makemigrations` genera la migració que versionaràs. En una base buida, `python manage.py migrate` aplica les migracions versionades. Si has preparat `demo.json` com a *fixture*, `python manage.py loaddata demo` la carrega. `Servei.objects.filter(actiu=True).select_related("oferent")` recupera les mateixes dades.

**Com es comprova.** Si la consulta falla perquè falta la taula, revisa `php artisan migrate:status` o `python manage.py showmigrations`. Si les taules existixen i encara no has carregat les dades demo, el catàleg està buit. Després de la càrrega, la ruta mostra «Conversa en anglés» i el nom de Biel. Canvia el títol en la base de prova i torna a obrir el catàleg. Si el títol visible canvia, la resposta està llegint dades reals.

### R3M3. Primer cas d’ús complet

Reconstruïx l’alta de servicis. El `GET` mostra un formulari amb títol i duració. El `POST` envia les dades amb protecció CSRF. El servidor comprova que el títol té contingut i que la duració és un enter entre 15 i 240, en múltiples de 15. Esta és **validació de l’entrada**. El càlcul del cost és una **regla de domini**: fins a 60 minuts, un token. Fins a 120, dos. Per damunt, tres. Guarda el cost calculat amb les dades validades. L’oferent ix de la identitat que usa el servidor en eixa fase del projecte. R3M5 la vincularà a la sessió real.

- **Laravel.** El formulari Blade porta `@csrf`. El `FormRequest` valida els camps i el controlador usa `$request->validated()` o `$request->safe()` per obtindre les dades acceptades. En cas d’error, mostra el missatge del camp amb `@error` i recupera els valors amb `old()`. Si l’alta és vàlida, guarda amb Eloquent i redirigix al catàleg, amb un missatge de sessió per a la confirmació.
- **Django.** La plantilla porta `{% csrf_token %}`. En `GET`, la `view` passa un `ModelForm` buit a la plantilla. En `POST`, valida el formulari vinculat a `request.POST`. Si falla, renderitza el mateix formulari amb els valors enviats i els errors. Si és vàlid, `form.save(commit=False)` dona una instància a la qual pots assignar oferent i cost abans de cridar `save()`. Després, `redirect(...)` torna al catàleg.

**Com es comprova.** Amb 120 minuts, es crea un servici de dos tokens i el `GET` després de la redirecció el mostra des de la BBDD. Refrescar eixa pàgina repetix la lectura. Amb 241 minuts, una prova que envia el `POST` al servidor comprova l’error i el mateix recompte de servicis. L’atribut `max` del navegador és una ajuda addicional.

### R3M4. Components de vista i manteniment d’un recurs

L’alta i l’edició poden compartir la mateixa peça de formulari. L’alta rep camps buits i una acció de creació. L’edició rep el servici existent, els valors guardats i una acció d’actualització. Reutilitza els camps i la presentació dels errors en els dos contextos. En tornar d’una validació fallida, els valors que s’acaben d’enviar tenen prioritat sobre els que hi havia guardats.

- **Laravel.** Crea un component Blade amb propietats com `action`, `method` i `servei`. Usa `@method('PUT')` per a una actualització completa dels camps editables, o `@method('PATCH')` si només en canvies alguns. Per a eliminar, usa `@method('DELETE')`. El formulari HTML envia `POST` amb `@csrf` i el mètode efectiu. Amb el *route model binding*, Laravel pot resoldre el servici de la ruta i retornar `404` quan no existix.
- **Django.** Comparteix un parcial amb `{% include "serveis/_camps.html" with form=form only %}`. Usa `get_object_or_404()` per recuperar el registre i associa el `ModelForm` a la instància existent amb `instance=servei`, també en processar el `POST`. En HTML pots usar un `POST` específic per a editar i un altre per a confirmar l’eliminació, amb CSRF i una correspondència documentada amb les accions.

**Regla d’eliminació.** Un servici sense intercanvis es pot eliminar. Si ja té historial, la regla conserva el servici i mostra un error. En una operació que modifica registres relacionats, usa `DB::transaction()` en Laravel o `transaction.atomic()` en Django. Per exemple, si en completar un intercanvi falla el canvi d’estat després de modificar els saldos, la transacció desfà també els canvis de saldo.

**Com es comprova.** Edita un títol i torna a consultar el registre. Envia una edició invàlida i comprova que conserva el valor anterior. Prova eliminar un servici sense intercanvis, un amb historial i un identificador inexistent. Verifica respectivament que desapareix, que es conserva amb un error i que obtens un `404`. Torna a provar l’alta d’R3M3.

### R3M5. Autenticació, autorització i middleware

L’**autenticació** identifica la persona que entra. L’**autorització** decidix si eixa persona pot fer una acció sobre un registre concret. Per exemple, Aina i Biel poden iniciar sessió, però només Biel pot completar un intercanvi d’un servici que ell oferix. Crea almenys dos comptes demo reproduïbles i pren la identitat de la sessió. Les dades enviades en un formulari no decidixen l’autoria.

- **Laravel.** Usa l’autenticació de sessió del framework i protegix les rutes amb `auth`. Una `IntercanviPolicy` comprova si `$user->id` coincidix amb l’identificador de l’oferent. El controlador aplica la regla amb `Gate::authorize('complete', $intercanvi)` abans de continuar. `@can` permet mostrar el botó quan correspon.
- **Django.** Usa el sistema `django.contrib.auth` i `@login_required` en la `view` protegida. Pren la persona autenticada de `request.user`. Abans de canviar l’estat, compara `request.user.pk` amb l’identificador de l’oferent del servici i llança `PermissionDenied` quan no coincidisquen.

**Com es comprova.** El login correcte crea sessió, el login incorrecte mostra un error i el logout tanca la sessió. Una persona convidada que envia la petició protegida va al login. Aina, amb sessió, rep un `403` i conserva l’intercanvi i els saldos. Biel pot completar-lo i el canvi queda guardat. Prova les peticions en servidor, inclús si el botó no apareix per a algun compte.

### R3M6. Esdeveniments i correu

Quan Biel completa l’intercanvi, el servici canvia l’estat i transferix els tokens dins d’una transacció. L’**esdeveniment de domini** anuncia que l’intercanvi s’ha completat. El **listener** o receptor reacciona al fet, obté el correu demo d’Aina a partir de l’intercanvi i prepara l’avís. El correu ha d’eixir després que es confirme la transacció perquè l’avís descriga un canvi real.

- **Laravel.** L’esdeveniment `IntercanviCompletat` porta les dades de l’intercanvi. Si s’emet dins de la transacció, implementa `ShouldDispatchAfterCommit`. El *listener* fa `Mail::to($destinatari)->send($avis)` amb un `Mailable` que definix l’assumpte i la plantilla. En una prova, activa `Mail::fake()` abans de la petició i comprova el recompte amb `Mail::assertSentCount(1)` i el destinatari amb `Mail::assertSent(AvisIntercanviCompletat::class, $destinatari)`. Per als casos negatius, usa `Mail::assertNothingSent()`.
- **Django.** Definix un senyal de domini, per exemple `intercanvi_completat`, i connecta-li un receptor. Dins d’`atomic()`, registra amb `transaction.on_commit(...)` una funció que emeta el senyal. El receptor pot usar `send_mail(...)` amb l’adreça demo. Amb el transport de prova en memòria i `from django.core import mail`, `len(mail.outbox)` dona el recompte i `mail.outbox[0].to` els destinataris del primer missatge. Si la prova necessita comprovar un *commit* real, usa `TransactionTestCase`.

**Com es comprova.** En l’èxit, l’estat és `completat`, els saldos reflectixen la transferència i apareix un únic avís per a Aina. Amb saldo insuficient, es conserva l’intercanvi pendent i no ix cap avís. Si Aina intenta completar-lo, el servidor denega l’acció i tampoc envia cap avís. Si la transacció es desfà després de programar l’esdeveniment, l’avís queda descartat.

### R3M7. Estabilització i tancament tècnic

La **regressió** comprova que el codi que ja funcionava continua funcionant després dels canvis. En un clon net, seguix el README com si fores una persona que veu el projecte per primera vegada. Prepara la configuració d’exemple, instal·la les dependències, arranca els servicis, aplica les migracions i carrega dades demo en una base de prova. Executa els dos fluxos, inclosos els errors d’alta i manteniment, la denegació d’accés i el correu. Guarda el commit comprovat, les ordres i els resultats de la suite o checklist.

**Localitza un flux en dos idiomes.** En l’alta de servicis, porta el títol, les etiquetes, el botó, almenys un error i la confirmació a catàlegs d’idioma. La duració, el cost i els codis de categoria continuen tenint el mateix significat. Documenta com se selecciona l’idioma i com es conserva en enviar el formulari.

- **Laravel.** Usa les mateixes claus en catàlegs com `lang/ca/serveis.php` i `lang/es/serveis.php`. Resol-les amb `__()` en Blade i en els missatges de `FormRequest`. Si l’idioma es tria per petició o sessió, activa’l abans de validar i mantín-lo en la resposta que mostra el missatge. Executa la suite amb `php artisan test`.
- **Django.** Configura els idiomes i `LocaleMiddleware`. En plantilles, carrega `i18n` i usa `{% translate %}`. Usa `gettext_lazy` en els missatges declarats al formulari i `gettext` en els missatges de confirmació. Amb GNU gettext instal·lat, genera els catàlegs amb `python manage.py makemessages -l ca -l es`, completa els textos dels fitxers `.po` i executa `python manage.py compilemessages`. Executa la suite amb `python manage.py test` o l’ordre que use el projecte.

**Com es comprova.** Una prova executable envia 241 minuts en els dos idiomes, comprova el missatge concret de cada llengua i verifica que no es crea cap fila. Envia després 120 minuts i mostra la confirmació traduïda en la prova o en la demo. En els dos idiomes s’obté el mateix resultat de negoci per a eixa alta.

**Què queda documentat.** El README inclou requisits, configuració d’exemple, arrencada i parada, migracions i dades demo, comptes de prova, recorreguts i errors, autorització, selecció d’idioma i ordres de prova. Afig les decisions tècniques i separa què ve d’R2, què has adaptat i què queda pendent. Prepara la demo de tancament i proposa un primer candidat per a R4, com una lectura del catàleg en JSON.
