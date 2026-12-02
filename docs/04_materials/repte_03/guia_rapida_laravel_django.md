# Guia ràpida de Laravel i Django per a R3

Una mateixa acció, com crear un taller, permet veure com s’organitza una petició en els dos frameworks. La guia comença amb un esquema general i continua amb la teoria de cada microrepte.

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

Minimanual de Laravel i Django, de R3M1 a R3M7. Els exemples usen tallers i inscripcions per explicar les peces de cada framework. S’indica on encaixa cada fragment perquè es puga llegir i entendre per separat.

### R3M1. Arrencada del nou projecte

#### Framework, configuració i entorn

El **framework** rep les peticions HTTP i proporciona mecanismes per encaminar-les, carregar la configuració i construir respostes. Laravel executa codi PHP i usa Composer per gestionar dependències. Django executa codi Python i sol instal·lar les dependències en un entorn virtual. En Django, el **projecte** reunix els ajustos globals i les **aplicacions** agrupen àrees funcionals com `tallers`.

L’arxiu de dependències descriu els paquets que necessita el projecte. La configuració de cada entorn decidix valors com el port, el mode de depuració o l’adreça de la BBDD. Laravel sol llegir-los de `.env` a través dels fitxers `config/`. En Django, `settings.py` pot llegir variables amb `os.environ`. La configuració d’exemple enumera els noms necessaris amb valors ficticis. Docker proporciona l’entorn d’execució i permet arrancar els processos de l’aplicació i, si cal, de la BBDD.

En un clon que porta els fitxers de dependències, `composer install` instal·la els paquets de Laravel a partir de `composer.lock`, i `python -m pip install -r requirements.txt` instal·la els paquets declarats d’un projecte Django que use eixe format. En un projecte amb `compose.yaml`, `docker compose up -d` arranca els servicis definits. Els ports publicats en Compose determinen des de quina URL els pot obrir el navegador de l’ordinador.

#### De la URL a la resposta

Una **ruta** associa una adreça a un manejador. El **manejador** rep la petició i retorna una resposta amb estat, capçaleres i cos. El cos pot ser text o HTML renderitzat. Una ruta d’estat que retorna `200` confirma que el procés i l’encaminament funcionen. Una ruta que també ha de comprovar la BBDD necessita fer-hi una consulta.

**Laravel.** En `routes/web.php` es declara el mètode HTTP amb `Route::get()` o `Route::post()`. Una ruta pot rebre una funció directament o apuntar a un controlador, com `[TallerController::class, 'index']`.

```php
// routes/web.php
use Illuminate\Support\Facades\Route;

Route::get('/estat', fn () => response('En marxa', 200))
    ->name('estat');
```

El nom permet generar la URL amb `route('estat')`. `php artisan route:list` mostra el mètode, la URL i l’acció registrats. `php artisan serve` arranca un servidor de desenvolupament amb les dependències instal·lades.

**Django.** `path()` associa un patró de URL amb una `view`. Si la mateixa `view` rep diversos mètodes, els pot distingir amb `request.method` o limitar-los amb un decorador com `@require_GET`.

```python
# tallers/views.py
from django.http import HttpResponse
from django.views.decorators.http import require_GET

@require_GET
def estat(request):
    return HttpResponse("En marxa")

# urls.py del projecte
from django.urls import path
from tallers.views import estat

urlpatterns = [path("estat/", estat, name="estat")]
```

`reverse("estat")` genera la URL a partir del nom. `python manage.py runserver` arranca el servidor de desenvolupament. En una pàgina HTML, el controlador Laravel retornaria `view(...)` i la `view` de Django retornaria `render(request, plantilla, context)`. Això separa la lògica que prepara les dades de la plantilla que les mostra.

### R3M2. Persistència mínima amb migracions i dades reproduïbles

#### Esquema, models i restriccions

Una **migració** descriu un canvi versionat en l’esquema de la BBDD, com afegir la taula d’inscripcions. Un **model** representa eixa informació en el codi. L’**ORM** transforma les consultes sobre models en operacions sobre la base de dades. Un **seeder** o una **fixture** aporta files inicials per fer proves. Pots tindre l’esquema completament migrat i fer una consulta correcta que retorne zero files.

Un taller pot tindre moltes inscripcions. Cada inscripció pertany a un únic taller. La clau forana `taller_id` referència la clau primària d’un taller. Una restricció única sobre `taller_id` i `participant_id` impedeix que s’inserisquen dues inscripcions amb la mateixa parella, fins i tot si arriben quasi alhora. Una validació de formulari ajuda a donar un missatge clar. La restricció de BBDD manté la integritat per a qualsevol via d’entrada.

#### Relacions i lectures amb l’ORM

**Laravel.** La relació `belongsTo` es declara en el model que conté la clau forana. La inversa, `hasMany`, es declara en `Taller`. La migració crea la columna, la clau forana i, si escau, l’índex únic.

```php
// Dins de la migració, en el bloc Schema::create(...)
$table->foreignId('taller_id')->constrained('tallers')->restrictOnDelete();

// Inscripcio.php, dins de la classe del model
public function taller(): \Illuminate\Database\Eloquent\Relations\BelongsTo
{
    return $this->belongsTo(Taller::class);
}

// Lectura des d’un controlador
$inscripcions = Inscripcio::query()->with('taller')->get();
```

`with('taller')` carrega les relacions per avançat. Així, imprimir el títol del taller de cada fila pot evitar una consulta addicional per inscripció. `php artisan migrate` aplica les migracions pendents i `php artisan db:seed` executa els seeders configurats. `migrate:status` informa de l’estat de les migracions.

**Django.** `ForeignKey` declara la relació en el model. `on_delete=models.PROTECT` impedix eliminar un taller que encara té inscripcions. `models.CASCADE` faria que Django eliminara també les inscripcions durant l’eliminació del taller. És una decisió del domini, perquè determina què passa amb l’historial.

```python
# models.py, després de la definició de Taller
from django.db import models

class Inscripcio(models.Model):
    taller = models.ForeignKey(Taller, on_delete=models.PROTECT)

# Lectura des de views.py
inscripcions = Inscripcio.objects.select_related("taller").all()
```

`select_related("taller")` incorpora el taller en la mateixa consulta mitjançant una unió. `makemigrations` genera els fitxers que es versionen i `migrate` els aplica. `loaddata demo` pot carregar una fixture preparada amb el nom `demo`. `showmigrations` diu quines migracions consten com a aplicades. Una vegada aplicades, una llista buida pot indicar que falten les dades demo o que el filtre exclou totes les files.

### R3M3. Primer cas d’ús complet

#### Formulari, validació i regla de negoci

En una pàgina renderitzada al servidor, `GET` demana el formulari i `POST` envia els camps. La **validació** determina si les dades són aptes per a l’acció. La **regla de domini** decidix què cal fer amb elles. Per exemple, un taller té un aforament enter d’almenys una plaça. Crear-lo amb estat `pendent` és una decisió del domini que pren el servidor. L’HTML pot orientar la persona amb `required` o `min`. La comprovació de servidor s’aplica també quan la petició arriba sense passar pel formulari del navegador.

**CSRF** protegix les operacions amb sessió de peticions forjades des d’un altre lloc. `@csrf` en Blade i `{% csrf_token %}` en Django generen el camp del token. El framework comprova la petició abans de processar-la. Un token vàlid permet continuar el flux. Els camps encara s’han de validar i l’acció, quan estiga protegida, s’ha d’autoritzar.

#### Obtindre dades vàlides i construir la resposta

**Laravel.** Un `FormRequest` agrupa les regles d’un formulari. Laravel valida abans d’executar el mètode del controlador. En una petició web habitual, si falla, redirigix al formulari amb els errors i les dades anteriors en sessió. En Blade, `old('places')` recupera el valor enviat i `@error('places')` permet mostrar el missatge del camp.

```php
// Dins de StoreTallerRequest
public function rules(): array
{
    return [
        'titol' => ['required', 'string', 'max:80'],
        'places' => ['required', 'integer', 'min:1'],
    ];
}
```

El controlador obté els camps de `$request->validated()`, assigna l’estat inicial, guarda amb el model i retorna una redirecció. L’estat i el propietari són camps controlats pel servidor. Un camp afegit a la petició queda fora de les dades validades si l’aplicació no el declara com a entrada. [Validació de formularis en Laravel](https://laravel.com/docs/13.x/validation#form-request-validation)

```php
// Dins de store(StoreTallerRequest $request)
$dades = $request->validated();
$taller = new Taller;
$taller->titol = $dades['titol'];
$taller->places = $dades['places'];
$taller->estat = 'pendent';
$taller->save();

return redirect()->route('tallers.llista');
```

**Django.** Un `Form` definix camps i validació. Un `ModelForm` es vincula a un model i pot construir o actualitzar-ne una instància. `clean_places()` revisaria un camp concret i `clean()` pot comparar més d’un camp, per exemple les hores d’inici i fi.

```python
# forms.py
from django import forms
from .models import Taller

class TallerForm(forms.ModelForm):
    places = forms.IntegerField(min_value=1)

    class Meta:
        model = Taller
        fields = ["titol", "places"]
```

En `GET`, `TallerForm()` crea un formulari sense dades enviades. En `POST`, `TallerForm(request.POST)` vincula les dades. Si `form.is_valid()` retorna fals, renderitza eixe formulari vinculat perquè mostre errors i valors. Si retorna cert, `cleaned_data` conté els valors validats. `form.save(commit=False)` obté una instància que encara es pot completar amb l’estat o el propietari abans de `save()`.

```python
# Dins de la view de creació, limitada a GET i POST
if request.method == "POST":
    form = TallerForm(request.POST)
    if form.is_valid():
        taller = form.save(commit=False)
        taller.estat = "pendent"
        taller.save()
        return redirect("tallers:llista")
else:
    form = TallerForm()

return render(request, "tallers/formulari.html", {"form": form})
```

En este exemple, `estat` és un camp de `Taller` i `tallers:llista` és el nom registrat per a la ruta del llistat. Els camps que ha d’omplir la persona continuen declarats en el formulari.

El patró **POST → redirecció → GET** separa l’escriptura de la pàgina de resultat. Si es refresca eixa pàgina, el navegador torna a fer la lectura. Amb `places=-1`, la resposta mostra un error i no es crea cap taller. Amb `places=12`, el llistat de destinació mostra el taller després de tornar a llegir la BBDD.

### R3M4. Components de vista i manteniment d’un recurs

#### Compartir presentació i mantindre la identitat del registre

Un **component** o **parcial** és un fragment reutilitzable de presentació. El formulari compartit pot rebre els seus camps, els errors i el valor inicial o l’acció d’enviament. En una edició, el valor introduït en l’última petició fallida té prioritat sobre el valor guardat. Això permet corregir el formulari sense perdre els canvis intentats.

**Laravel.** Un component en `resources/views/components/camps-taller.blade.php` es pot invocar amb `<x-camps-taller :taller="$taller" />`. Una ruta com `Route::put('/tallers/{taller}', [TallerController::class, 'update'])` pot resoldre el registre automàticament si l’acció rep `Taller $taller`. És el *route model binding*. Si l’identificador no existix, la resposta habitual és `404`. El camp `value="{{ old('titol', $taller?->titol) }}"` fa prevaldre el valor de l’últim enviament.

**Django.** `{% include "tallers/_camps.html" with form=form only %}` passa el formulari al parcial. En l’edició, `get_object_or_404(Taller, pk=pk)` obté el taller o retorna `404`. `TallerForm(request.POST, instance=taller)` vincula el `POST` amb eixa instància. Si s’omet `instance=taller` en el `POST`, el formulari es pot comportar com una alta.

#### Mètodes HTTP, regles i transaccions

| Operació | Semàntica | Formulari HTML |
| --- | --- | --- |
| Consultar o obrir l’edició | `GET` llig o presenta informació. | Enllaç o formulari `GET`. |
| Guardar una edició | `PUT` substituïx els camps editables del recurs. `PATCH` n’actualitza una part. | En Laravel, `POST` amb `@method('PUT')` o `@method('PATCH')`. En Django, és habitual un `POST` en la ruta d’edició. |
| Eliminar | `DELETE` elimina el recurs quan la regla ho permet. | En Laravel, `POST` amb `@method('DELETE')`. En Django, un `POST` de confirmació en una ruta d’eliminació. |

Les escriptures del formulari porten CSRF. Una regla com «un taller amb inscripcions es conserva» s’aplica al servidor. Un identificador inexistent dona `404`. Un taller existent que no es pot eliminar per la regla conserva les dades i dona un missatge de domini.

Una **transacció** agrupa escriptures relacionades en la mateixa BBDD. Si guardar una inscripció i reduir una plaça formen una sola operació, les dues han de quedar confirmades juntes. Si la segona falla i l’excepció ix del bloc, el *rollback* desfà també la primera. En Laravel es delimita amb `DB::transaction(function () { ... })`, i en Django amb `with transaction.atomic():`. Si dues peticions competixen per l’última plaça, cal a més una comprovació segura davant accessos simultanis, per exemple una actualització condicionada a `places_disponibles > 0`.

### R3M5. Autenticació, autorització i middleware

#### Identitat per sessió i permís sobre un registre

L’**autenticació** comprova qui és la persona. Després d’un login correcte, l’aplicació registra la identitat en una sessió. El navegador envia la seua cookie de sessió en les peticions següents. La contrasenya es comprova amb les eines del framework i un hash guardat. El logout elimina l’autenticació de la sessió.

L’**autorització** aplica una regla a una persona, una acció i un recurs. Per exemple, el fet d’haver iniciat sessió permet accedir al sistema. La regla «només l’organitzador pot editar el taller» decidix si es pot editar el taller concret. Mostrar o ocultar el botó ajuda a orientar la persona. El servidor aplica la mateixa regla encara que la petició arribe directament.

**Laravel.** El middleware `auth` protegix la ruta i `$request->user()` recupera la identitat. Les eines d’autenticació del framework gestionen el login i el logout. Una *policy* agrupa regles d’accés per a un model.

```php
// Dins de TallerPolicy
public function update(User $user, Taller $taller): bool
{
    return $user->id === $taller->organitzador_id;
}

// En el controlador, abans de guardar
Gate::authorize('update', $taller);
```

El controlador importa `Illuminate\Support\Facades\Gate`. El `Gate` consulta la *policy* associada i denega l’acció quan la regla retorna fals. Blade pot consultar la mateixa autorització amb `@can('update', $taller)`.

**Django.** El sistema `django.contrib.auth` proporciona les eines de login i logout. `@login_required` redirigix les persones no autenticades al login. La identitat prové de `request.user`. L’autorització sobre un registre es pot fer en la `view` o en una funció pròpia.

```python
# views.py
from django.contrib.auth.decorators import login_required
from django.core.exceptions import PermissionDenied
from django.shortcuts import get_object_or_404, render
from .models import Taller

@login_required
def editar_taller(request, pk):
    taller = get_object_or_404(Taller, pk=pk)
    if request.user.pk != taller.organitzador_id:
        raise PermissionDenied
    return render(request, "tallers/editar.html", {"taller": taller})
```

El fragment mostra la protecció de la pantalla. L’acció que guarda en `POST` ha d’aplicar també la regla. En els dos frameworks, una persona convidada que intenta obrir una pantalla web protegida va al login. Una persona autenticada sense permís rep `403` si s’aplica esta regla. L’organitzador pot continuar. En una prova d’escriptura denegada, també cal comprovar que el taller conserva les dades.

### R3M6. Esdeveniments i correu

#### Emissió, recepció i enviament

Un **esdeveniment de domini** descriu un fet que ha passat, com `InscripcioConfirmada`. L’operació d’inscripció valida el domini i guarda el canvi. El **listener** o **receptor** fa una tasca associada al fet. Per exemple, obté l’adreça de la persona inscrita i prepara la confirmació. Separar estes peces manté les regles d’inscripció independents de la construcció del missatge.

El *commit* confirma les escriptures. Si es genera un avís abans d’eixe moment, podria anunciar una inscripció que després desapareix amb el *rollback*. Publicar l’esdeveniment després del *commit* alinea el missatge amb l’estat guardat. Si el transport de correu falla després del *commit*, la inscripció ja està confirmada.

**Laravel.** L’esdeveniment pot contindre l’identificador de la inscripció i implementar `Illuminate\Contracts\Events\ShouldDispatchAfterCommit`. Quan es crida `event(...)` dins d’una transacció, el framework espera la confirmació abans de despatxar-lo. El *listener* rep l’esdeveniment amb `handle(...)` i envia un `Mailable` amb `Mail::to($destinatari)->send($avis)`. El `Mailable` definix l’assumpte i la plantilla del missatge. [Esdeveniments després del commit en Laravel](https://laravel.com/docs/13.x/events#dispatching-events-after-database-transactions)

```php
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;

class InscripcioConfirmada implements ShouldDispatchAfterCommit
{
    public function __construct(public readonly int $inscripcioId) {}
}
```

El servici crida `event(new InscripcioConfirmada($inscripcio->id))` després de guardar, encara dins de la transacció. La interfície de l’esdeveniment és la que fa que l’emissió espere el *commit*.

**Django.** Un `Signal` de l’aplicació descriu el mateix fet. Es pot connectar un receptor amb `@receiver`. El fragment pressuposa que el senyal i el receptor estan registrats i mostra on es programa l’emissió.

```python
from django.db import transaction

with transaction.atomic():
    inscripcio = confirmar_inscripcio(taller, participant)
    transaction.on_commit(
        lambda: inscripcio_confirmada.send(
            sender=Inscripcio, inscripcio_id=inscripcio.pk
        )
    )
```

`confirmar_inscripcio(...)` representa la funció de domini que guarda la inscripció. Si es confirma la transacció exterior, s’executa la funció registrada. Si es desfà, es descarta. El receptor pot usar `send_mail(...)` per enviar l’avís. [Funcions després del commit en Django](https://docs.djangoproject.com/en/5.2/topics/db/transactions/#performing-actions-after-commit)

#### Com es prova un efecte extern

Un entorn de prova pot capturar els correus sense enviar-los a internet. En Laravel, `Mail::fake()` permet provar el listener i comprovar el missatge amb `Mail::assertSentCount(1)` i `Mail::assertSent(...)`. En Django, el transport en memòria exposa `mail.outbox`. El recompte esperat és un avís al destinatari del registre en el cas confirmat, i zero avisos en un error de domini o en una denegació. Si la prova de Django necessita un *commit* real, `TransactionTestCase` permet fer-lo on un `TestCase` acostuma a mantindre una transacció de prova oberta.

### R3M7. Estabilització i tancament tècnic

#### Localització d’un flux

La **localització** adapta a un idioma els textos que mostra l’aplicació. El formulari, el botó, l’error i la confirmació pertanyen a la presentació. L’estat guardat `pendent` i la regla que exigix una plaça o més pertanyen al domini. La interfície pot mostrar «Pendent» o «Pendiente» a partir del mateix valor guardat.

**Laravel.** Cada idioma pot tindre un fitxer `lang/<idioma>/tallers.php` amb les mateixes claus. En el fitxer de valencià, `return ['creat' => 'Taller creat'];` associa el text a la clau. En castellà, la clau `creat` manté el nom i el valor és `'Taller creado'`. `__('tallers.creat')` resol el text en l’idioma actiu. Si la sessió guarda l’idioma, el middleware ha de seleccionar-lo abans de validar i també en la petició posterior a la redirecció. [Catàlegs i idioma actiu en Laravel](https://laravel.com/docs/13.x/localization)

**Django.** `LocaleMiddleware` selecciona l’idioma segons la configuració i les preferències de la petició. `{% load i18n %}` i `{% translate "Taller creat" %}` marquen el text de la plantilla. `gettext_lazy` permet declarar missatges de formulari que es traduiran quan s’usen. Amb les eines de GNU gettext, `python manage.py makemessages -l es` extrau les cadenes i `python manage.py compilemessages` prepara els fitxers traduïts per a l’aplicació. Si el text original és en valencià, el catàleg castellà pot contindre:

```po
msgid "Taller creat"
msgstr "Taller creado"
```

Els dos idiomes han de poder seleccionar-se amb el mecanisme previst en el projecte. [Traducció de plantilles i catàlegs en Django](https://docs.djangoproject.com/en/5.2/topics/i18n/translation/)

#### Regressió i reproduïbilitat

Una **prova de regressió** fixa un comportament que ha de continuar funcionant quan es modifica el codi. Una prova **unitària** pot comprovar en aïllament el càlcul d’una regla. Una prova **funcional** envia una petició i comprova la resposta i la persistència. Per exemple, amb `places=-1`, els dos idiomes han de mostrar el seu missatge i conservar el recompte de tallers. Amb `places=12`, els dos han de guardar el mateix tipus de registre i mostrar la confirmació traduïda.

En Laravel, el test HTTP pot comprovar l’error amb `assertSessionHasErrors(...)` i la BBDD amb `assertDatabaseCount(...)` o `assertDatabaseHas(...)`. En Django, el client de prova envia el `POST`, `assertContains(...)` pot comprovar el missatge si la resposta mostra el formulari i l’ORM permet verificar les files guardades. `php artisan test` i `python manage.py test` són les ordres habituals, segons el projecte.

Una **còpia neta reproduïble** ix d’un commit concret, unes dependències declarades, configuració d’exemple i una BBDD inicialitzada amb migracions i dades demo. El README descriu l’ordre real d’eixos passos, els dos fluxos i les proves. Això permet detectar passos que només funcionaven per configuració local acumulada. El tancament distingix allò que s’ha migrat d’R2, què s’ha adaptat en R3 i què queda pendent, inclòs el primer candidat per a l’API de R4.
