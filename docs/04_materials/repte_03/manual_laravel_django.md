# Manual de Laravel i Django

Documentació de consulta per a aplicacions web renderitzades al servidor. Els capítols estan ordenats per tema i es poden llegir per separat. Els exemples seguixen dos recorreguts: donar d’alta i mantindre un **taller**, i crear una **inscripció** que consumix una plaça i genera un avís. S’indica on encaixa cada fragment.

Per situar cada peça d’un colp d’ull, consulta la [guia ràpida de Laravel i Django](guia_rapida_laravel_django.md).

Obri qualsevol infografia amb un clic per veure-la a mida completa.

[![Comparativa general de Laravel i Django: estructura del projecte, cicle d’una petició i fitxers principals.](../../imagenes/manual-laravel-django/comparativa-general.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/comparativa-general.png)

## Entorn, rutes i respostes

### Framework, configuració i entorn

El **framework** rep les peticions HTTP i proporciona mecanismes per encaminar-les, carregar la configuració i construir respostes. Laravel executa codi PHP i usa Composer per gestionar dependències. Django executa codi Python i sol instal·lar les dependències en un entorn virtual. En Django, el **projecte** reunix els ajustos globals i les **aplicacions** agrupen àrees funcionals com `tallers`.

L’arxiu de dependències descriu els paquets que necessita el projecte. La configuració de cada entorn decidix valors com el port, el mode de depuració o l’adreça de la BBDD. Laravel sol llegir-los de `.env` a través dels fitxers `config/`. En Django, `settings.py` pot llegir variables amb `os.environ`. La configuració d’exemple enumera els noms necessaris amb valors ficticis. Docker proporciona l’entorn d’execució i permet arrancar els processos de l’aplicació i, si cal, de la BBDD.

En un clon que porta els fitxers de dependències, `composer install` instal·la els paquets de Laravel a partir de `composer.lock`, i `python -m pip install -r requirements.txt` instal·la els paquets declarats d’un projecte Django que use eixe format. En un projecte amb `compose.yaml`, `docker compose up -d` arranca els servicis definits. Els ports publicats en Compose determinen des de quina URL els pot obrir el navegador de l’ordinador.

| On busque? | Laravel | Django |
| --- | --- | --- |
| Punt d’entrada web | `public/index.php` inicia el framework. | El servidor carrega `wsgi.py` o `asgi.py`. |
| Configuració | `config/` i variables d’entorn. | `settings.py` i variables d’entorn. |
| Ordres del projecte | `php artisan …` des de la carpeta que conté `artisan`. | `python manage.py …` des de la carpeta que conté `manage.py`. |
| Rutes i codi de la funcionalitat | `routes/web.php` i classes dins d’`app/`. | `urls.py` del projecte, que pot incloure el `urls.py` de cada aplicació. |

### De la URL a la resposta

[![Recorregut d’una petició des de la URL fins a la resposta i ús de les rutes anomenades en Laravel i Django.](../../imagenes/manual-laravel-django/rutes-i-respostes.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/rutes-i-respostes.png)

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

### Rutes anomenades

El **patró** indica quines adreces reconeix el framework. El **nom** identifica una ruta des del codi. Si canvies el patró de `/tallers/17` a `/agenda/tallers/17`, els enllaços que es generen a partir del mateix nom s’actualitzen sense haver de modificar les plantilles. Els paràmetres que necessita el patró, com l’identificador del taller, es passen en generar la URL.

**Laravel.** `->name()` assigna un nom únic a la ruta. `route()` genera la URL i `redirect()->route()` construïx una redirecció a eixe destí.

```php
// routes/web.php, amb Route i TallerController importats
Route::get('/tallers/{taller}', [TallerController::class, 'show'])
    ->whereNumber('taller')
    ->name('tallers.detall');
```

Ací, `whereNumber('taller')` limita el paràmetre a dígits. En el controlador, `route('tallers.detall', ['taller' => 17])` genera la URL del taller 17. En Blade pots escriure `{{ route('tallers.detall', ['taller' => $taller->id]) }}`. En un grup, `Route::prefix('gestio')` anteposa `gestio/` a l’adreça, mentre que `Route::name('gestio.')` anteposa `gestio.` als noms. Són dos ajustos independents. [Rutes i noms en Laravel](https://laravel.com/php/docs/13.x/routing#named-routes)

**Django.** `name=` assigna el nom local. `app_name = "tallers"` identifica l’espai de noms de l’aplicació i permet referir-se a `tallers:detall` encara que una altra aplicació també tinga una ruta `detall`. El convertidor `<int:pk>` fa arribar `pk` com un enter a la `view`.

```python
# tallers/urls.py
from django.urls import path
from . import views

app_name = "tallers"
urlpatterns = [path("<int:pk>/", views.detall, name="detall")]

# En el urls.py del projecte, amb path i include importats
# Afig path("tallers/", include("tallers.urls")) a urlpatterns.

# En el codi que necessita la URL
from django.urls import reverse

url = reverse("tallers:detall", kwargs={"pk": 17})
```

El resultat és `/tallers/17/`. En una plantilla, `{% url 'tallers:detall' pk=taller.pk %}` genera el mateix enllaç. `redirect("tallers:detall", pk=taller.pk)` usa el nom per redirigir. [Patrons i espais de noms en Django](https://docs.djangoproject.com/en/5.2/topics/http/urls/#url-namespaces)

### Rutes de recurs i operacions CRUD

[![Operacions CRUD del recurs tallers: rutes de recurs de Laravel i patrons i vistes genèriques de Django.](../../imagenes/manual-laravel-django/rutes-de-recurs-i-crud.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/rutes-de-recurs-i-crud.png)

Un **recurs** és una entitat accessible per HTTP, com un taller. La col·lecció té una adreça, `/tallers`, i cada taller en té una altra, com `/tallers/17`. CRUD agrupa la creació, lectura, actualització i eliminació. Laravel pot registrar eixes operacions amb una sola declaració i assignar-les a mètodes convencionals d’un controlador de recurs.

```php
// Configuració alternativa en routes/web.php
Route::resource('tallers', TallerController::class)
    ->parameters(['tallers' => 'taller']);
```

| Petició | Mètode del controlador | Nom generat | Funció |
| --- | --- | --- | --- |
| `GET /tallers` | `index` | `tallers.index` | Mostra el llistat. |
| `GET /tallers/create` | `create` | `tallers.create` | Mostra el formulari d’alta. |
| `POST /tallers` | `store` | `tallers.store` | Valida i guarda l’alta. |
| `GET /tallers/{taller}` | `show` | `tallers.show` | Mostra un taller. |
| `GET /tallers/{taller}/edit` | `edit` | `tallers.edit` | Mostra el formulari d’edició. |
| `PUT /tallers/{taller}` o `PATCH /tallers/{taller}` | `update` | `tallers.update` | Valida i guarda els canvis. |
| `DELETE /tallers/{taller}` | `destroy` | `tallers.destroy` | Elimina el taller quan es permet. |

Pots registrar només les accions disponibles amb `->only(['index', 'show'])`. La validació, el permís i la persistència es definixen en el codi de les accions. El següent exemple separa les lectures públiques de les rutes que exigixen identificació. `auth` comprova la sessió i es complementa amb la política d’accés per a cada taller.

```php
Route::resource('tallers', TallerController::class)
    ->parameters(['tallers' => 'taller'])
    ->except(['index', 'show'])
    ->middleware('auth');

Route::resource('tallers', TallerController::class)
    ->parameters(['tallers' => 'taller'])
    ->only(['index', 'show']);
```

L’ordre importa. `/tallers/create` queda registrat abans de `/tallers/{taller}` perquè el patró de detall no capture la paraula `create` com si fora un identificador.

Si adoptes la convenció de recurs en el projecte de l’exemple, actualitza els noms que usen els enllaços, formularis i proves: `tallers.llista` passa a `tallers.index`, `tallers.nou` a `tallers.create`, `tallers.guarda` a `tallers.store` i `tallers.detall` a `tallers.show`. `php artisan route:list --path=tallers` permet confirmar quins noms i accions estan registrats. [Controladors de recurs en Laravel](https://laravel.com/php/docs/13.x/controllers#resource-controllers)

**Equivalent en Django.** El nucli de Django registra cada patró amb `path()`. Una mateixa `view` pot assumir les dues parts d’una operació web. Per exemple, `GET` a la ruta d’alta mostra el formulari i `POST` a la mateixa ruta el valida i guarda. Les vistes genèriques ofereixen una base per a cada operació.

| Patró dins de `tallers/urls.py` | Vista genèrica | Comportament habitual |
| --- | --- | --- |
| `""` | `ListView` | `GET` mostra el llistat. |
| `"<int:pk>/"` | `DetailView` | `GET` mostra un taller. |
| `"nou/"` | `CreateView` | `GET` mostra l’alta i `POST` la guarda. |
| `"<int:pk>/editar/"` | `UpdateView` | `GET` obri l’edició i `POST` guarda els canvis. |
| `"<int:pk>/eliminar/"` | `DeleteView` | `GET` mostra la confirmació i `POST` elimina. |

Per exemple, `path("<int:pk>/", TallerDetall.as_view(), name="detall")` registra el detall si `TallerDetall` és una classe que hereta de `DetailView`. Configura-hi `model = Taller` i la plantilla corresponent. Les accions de manteniment necessiten els permisos i les regles del recurs, igual que quan la `view` és una funció. [Vistes genèriques d’edició en Django](https://docs.djangoproject.com/en/5.2/topics/class-based-views/generic-editing/)

## Controladors i views

[![Un controlador Laravel i una view de Django recuperen un taller, preparen el context i retornen la resposta.](../../imagenes/manual-laravel-django/controladors-i-views.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/controladors-i-views.png)

Un controlador coordina una acció HTTP: rep l’entrada, recupera o delega les dades i decidix si retorna HTML, una redirecció o un error. En Laravel, una classe com `TallerController` pot agrupar diverses accions. En Django, una *view* pot ser una funció o una classe. En els dos frameworks, una regla com reservar places amb una transacció pot viure en un servici i reutilitzar-se des de diferents punts d’entrada.

### Paràmetres, consulta i resposta

**Laravel.** En la ruta anomenada `tallers.detall`, el paràmetre `{taller}` i l’argument `Taller $taller` tenen el mateix nom. El *route model binding* recupera la fila i retorna `404` si falta. L’acció prepara la resposta amb el model ja disponible.

```php
// app/Http/Controllers/TallerController.php
namespace App\Http\Controllers;

use App\Models\Taller;
use Illuminate\View\View;

class TallerController extends Controller
{
    public function show(Taller $taller): View
    {
        return view('tallers.detall', ['taller' => $taller]);
    }
}
```

En una acció d’alta, el framework pot injectar `StoreTallerRequest` per donar accés a les dades validades. Una vegada guardades, el controlador retorna una redirecció. La plantilla rep les dades que necessita per presentar el resultat.

**Django.** En una *view* de funció, el paràmetre `pk` de la URL arriba com a argument. `get_object_or_404()` recupera el registre o genera un `404`. `render()` combina la plantilla i el context en la resposta.

```python
# tallers/views.py
from django.shortcuts import get_object_or_404, render
from django.views.decorators.http import require_GET
from .models import Taller

@require_GET
def detall(request, pk):
    taller = get_object_or_404(Taller, pk=pk)
    return render(request, "tallers/detall.html", {"taller": taller})
```

El mateix detall es pot declarar amb una classe. `.as_view()` convertix la classe en el manejador que rep la ruta. `DetailView` prepara la consulta amb el `pk` i passa el registre a la plantilla:

```python
from django.views.generic import DetailView

class TallerDetall(DetailView):
    model = Taller
    template_name = "tallers/detall.html"
    context_object_name = "taller"
```

La funció fa explícits els passos. La classe genèrica aplica convencions i deixa punts d’adaptació, com `get_queryset()` per limitar quins registres apareixen. En una *view* de formulari, `request.method` permet decidir si cal presentar-lo o processar l’enviament.

### Exemple de llistat amb HTML

Un llistat de Laravel pot retornar `view('tallers.llista', ['tallers' => $tallers])`. El primer argument apunta a `resources/views/tallers/llista.blade.php`. En Django, `render(request, "tallers/llista.html", {"tallers": tallers})` passa eixa mateixa clau a la plantilla situada, per exemple, en `tallers/templates/tallers/llista.html`. El llistat de variables que rep la plantilla s’anomena **context**.

| Peça de l’exemple | Laravel | Django |
| --- | --- | --- |
| Nom de la ruta del llistat | `tallers.llista` | `tallers:llista`, amb `app_name = "tallers"` |
| Enllaç dins de la plantilla | `{{ route('tallers.llista') }}` | `{% url 'tallers:llista' %}` |
| Recorregut dels registres | `@foreach ($tallers as $taller)` | `{% for taller in tallers %}` |
| Mostrar el títol amb escapament HTML | `{{ $taller->titol }}` | `{{ taller.titol }}` |

Les plantilles escapen el text per defecte amb eixa sintaxi. Un títol escrit per una persona es mostra com a text de la pàgina encara que continga símbols d’HTML.

Un controlador i una `view` poden preparar el llistat amb la mateixa ordenació. En el primer fragment, el controlador té `Taller` importat. En el segon, `views.py` té `render` i el model importats.

```php
// Dins de TallerController
public function index()
{
    $tallers = Taller::query()->orderBy('titol')->get();

    return view('tallers.llista', ['tallers' => $tallers]);
}
```

```python
# tallers/views.py
def llista(request):
    tallers = Taller.objects.order_by("titol")
    return render(request, "tallers/llista.html", {"tallers": tallers})
```

## Artisan i manage.py

**Artisan** és la consola de Laravel. S’executa amb `php artisan` des del directori del projecte. **`manage.py`** és el punt d’entrada a les ordres de gestió de Django. Carrega la configuració del projecte i usa el Python de l’entorn actiu. Els dos permeten fer manteniment des del terminal i carregar les peces del projecte sense una petició HTTP.

| Tasca | Laravel | Django |
| --- | --- | --- |
| Veure les ordres disponibles | `php artisan list` | `python manage.py help` |
| Consultar les opcions d’una ordre | `php artisan help migrate` | `python manage.py help migrate` |
| Arrancar el servidor de desenvolupament | `php artisan serve` | `python manage.py runserver` |
| Consultar les rutes | `php artisan route:list --path=tallers` | Des de `python manage.py shell`, `resolve('/tallers/17/')` mostra quina `view` i quin nom corresponen a eixa URL. |
| Generar l’esquelet d’un controlador o una aplicació | `php artisan make:controller TallerController --resource` | `python manage.py startapp tallers` crea una aplicació amb `views.py`. La `view` concreta s’escriu en eixe fitxer. |
| Preparar una migració | `php artisan make:migration create_tallers_table` genera un fitxer que després has de definir. | `python manage.py makemigrations tallers` genera canvis a partir dels models. |
| Aplicar i revisar migracions | `php artisan migrate` i `php artisan migrate:status` | `python manage.py migrate` i `python manage.py showmigrations` |
| Consultar models de manera interactiva | `php artisan tinker`, si està instal·lat | `python manage.py shell` |
| Executar proves | `php artisan test` | `python manage.py test` |

Per resoldre una ruta de Django en la consola, importa `resolve` des de `django.urls`. `resolve('/tallers/17/').view_name` indica el nom registrat, com `tallers:detall`. `python manage.py check` revisa la configuració del projecte. Django inclou estes dos eines per inspeccionar i comprovar la configuració. [Consola Artisan](https://laravel.com/php/docs/13.x/artisan) · [Ordres de gestió de Django](https://docs.djangoproject.com/en/5.2/ref/django-admin/)

Amb Docker, l’ordre s’executa en el servici de l’aplicació. Per exemple, `docker compose exec laravel.test php artisan migrate` en un projecte amb eixe servici Laravel, o `docker compose exec web python manage.py migrate` si el servici Django es diu `web`. Abans d’aplicar migracions, comprova a quina BBDD apunta l’entorn on executes l’ordre.

### Exemple d’una ordre pròpia

Una ordre pròpia pot oferir una operació reutilitzable del projecte, com comptar tallers sense obrir una pàgina. En l’exemple, `--pendents` limita el recompte als tallers amb estat `pendent`.

**Laravel.** `php artisan make:command ComptaTallers` crea l’esquelet en `app/Console/Commands/`. La signatura definix el nom i l’opció. `handle()` executa l’ordre.

```php
// En la classe ComptaTallers, que estén Illuminate\Console\Command
// Amb App\Models\Taller importat.
protected $signature = 'tallers:compta {--pendents : Compta només els pendents}';

public function handle(): int
{
    $consulta = Taller::query();
    if ($this->option('pendents')) {
        $consulta->where('estat', 'pendent');
    }

    $this->info((string) $consulta->count());

    return self::SUCCESS;
}
```

S’executa amb `php artisan tallers:compta --pendents`.

**Django.** En una aplicació instal·lada, crea `tallers/management/commands/compta_tallers.py` i els `__init__.py` dels directoris corresponents. El nom del fitxer és el nom de l’ordre. `add_arguments()` declara les opcions i `handle()` les rep.

```python
from django.core.management.base import BaseCommand
from tallers.models import Taller

class Command(BaseCommand):
    help = "Compta els tallers disponibles en la base de dades"

    def add_arguments(self, parser):
        parser.add_argument("--pendents", action="store_true")

    def handle(self, *args, **options):
        consulta = Taller.objects.all()
        if options["pendents"]:
            consulta = consulta.filter(estat="pendent")

        self.stdout.write(str(consulta.count()))
```

S’executa amb `python manage.py compta_tallers --pendents`. [Ordres de gestió pròpies en Django](https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/)

## Persistència, models i consultes

[![Relació entre tallers i inscripcions, migracions, restriccions i consultes en Eloquent i Django ORM.](../../imagenes/manual-laravel-django/persistencia-models-i-consultes.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/persistencia-models-i-consultes.png)

### Esquema, models i restriccions

Una **migració** descriu un canvi versionat en l’esquema de la BBDD, com afegir la taula d’inscripcions. Un **model** representa eixa informació en el codi. L’**ORM** transforma les consultes sobre models en operacions sobre la base de dades. Un **seeder** o una **fixture** aporta files inicials per fer proves. Pots tindre l’esquema completament migrat i fer una consulta correcta que retorne zero files.

Un taller pot tindre moltes inscripcions. Cada inscripció pertany a un únic taller. La clau forana `taller_id` referència la clau primària d’un taller. Una restricció única sobre `taller_id` i `participant_id` impedeix que s’inserisquen dues inscripcions amb la mateixa parella, fins i tot si arriben quasi alhora. Una validació de formulari ajuda a donar un missatge clar. La restricció de BBDD manté la integritat per a qualsevol via d’entrada.

En els exemples, `Taller` té `titol`, `places` (places disponibles), `estat` i `organitzador`. `Inscripcio` té `taller` i `participant`. El model d’usuari del framework representa tant l’organitzador com el participant. El codi d’aplicació pot treballar amb la relació entre la inscripció i el taller mentre la BBDD conserva l’identificador.

### Eloquent en Laravel

Una instància de `Taller` representa una fila. Amb un model existent pots llegir atributs com `$taller->titol` i persistir canvis amb `save()`. `Taller::query()` retorna un **constructor de consultes**. En eixe punt pots afegir condicions i ordenació, i Eloquent executarà la consulta quan crides una operació com `get()`, `first()` o `count()`.

#### El model i la taula

`php artisan make:model Taller` crea la classe en `app/Models/`. Per convenció, Eloquent usa la taula `tallers`, la clau primària `id` i les columnes de dates `created_at` i `updated_at`. Pots indicar una taula explícita amb `protected $table`, com farà el model `Inscripcio` per usar `inscripcions`. La migració és la peça que crea les taules i les restriccions.

```php
// Dins de la migració de tallers, en el bloc Schema::create(...)
$table->id();
$table->string('titol', 80);
$table->unsignedInteger('places');
$table->string('estat')->default('pendent');
$table->foreignId('organitzador_id')->constrained('users')->restrictOnDelete();
$table->timestamps();

// Dins de la migració d’inscripcions
$table->id();
$table->foreignId('taller_id')->constrained('tallers')->restrictOnDelete();
$table->foreignId('participant_id')->constrained('users')->restrictOnDelete();
$table->unique(['taller_id', 'participant_id']);
$table->timestamps();
```

El model següent afig els tipus i les relacions. La llista `Fillable` es desenvolupa més avall en [assignació massiva](#assignacio-massiva-amb-fillable-i-camps-del-formulari).

```php
// app/Models/Taller.php
namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;

#[Fillable(['titol', 'places'])]
class Taller extends Model
{
    use HasFactory;

    protected function casts(): array
    {
        return ['places' => 'integer'];
    }

    public function organitzador(): BelongsTo
    {
        return $this->belongsTo(User::class, 'organitzador_id');
    }

    public function inscripcions(): HasMany
    {
        return $this->hasMany(Inscripcio::class);
    }
}
```

`casts()` fa que el codi treballe amb el tipus PHP esperat quan llig un atribut. Per exemple, `places` es llig com un enter. Si afiges un camp de data com `comenca_at`, el *cast* `datetime` permet llegir-lo com un objecte de data. La migració determina el tipus de columna i el formulari continua encarregant-se de validar l’entrada.

#### Consultar un registre o un conjunt

| Què busque? | Exemple | Resultat |
| --- | --- | --- |
| El taller amb un identificador concret | `Taller::find($id)` | Un `Taller` o `null`. |
| Un detall que ha de donar `404` quan falta | `Taller::findOrFail($id)` | Un `Taller`. Si falta, l’excepció es transforma normalment en `404` en una petició web. |
| El primer resultat d’una cerca | `Taller::query()->where('estat', 'pendent')->orderBy('id')->first()` | El primer model segons l’orde indicat, o `null`. |
| Tots els resultats d’una cerca | `Taller::query()->where('places', '>', 0)->get()` | Una col·lecció de models que pot estar buida. |
| Saber si hi ha resultats o quants n’hi ha | `->exists()` o `->count()` | Un booleà o un recompte calculat en la BBDD. |

Fixa’t en l’orde de les crides. En `Taller::query()->where('places', '>', 0)->get()`, el filtre s’envia a la BBDD. Si crides `get()` primer, els models ja estan en memòria i un `filter()` posterior treballa sobre la col·lecció carregada.

Una pantalla amb molts resultats pot usar `paginate(15)` al final de la consulta i `{{ $tallers->links() }}` en Blade. Si repetixes el filtre de places en més d’una acció, pots donar-li un nom amb un àmbit de consulta local (*scope*):

```php
// Dins de Taller, amb Illuminate\Database\Eloquent\Attributes\Scope
// i Illuminate\Database\Eloquent\Builder importats.
#[Scope]
protected function ambPlaces(Builder $consulta): void
{
    $consulta->where('places', '>', 0);
}
```

En el controlador, `Taller::query()->ambPlaces()->orderBy('titol')->paginate(15)` combina el filtre amb l’ordenació i la paginació. El *scope* modifica la consulta abans d’executar-la. L’accessor `te_places`, que es mostra més avall, s’aplica quan ja es té un taller en memòria. [Consultes i scopes en Eloquent](https://laravel.com/php/docs/13.x/eloquent#local-scopes)

#### Relacions i càrrega anticipada

`belongsTo` va en el model que té la clau forana. `Inscripcio` pertany a un `Taller` via `taller_id`. `Taller` té moltes inscripcions, tal com declara `hasMany` en el model de dalt.

```php
// app/Models/Inscripcio.php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Inscripcio extends Model
{
    protected $table = 'inscripcions';

    public function taller(): BelongsTo
    {
        return $this->belongsTo(Taller::class);
    }

    public function participant(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

Llig `$inscripcio->taller` per obtindre el model relacionat. Si vols fer una consulta sobre les inscripcions, usa `$taller->inscripcions()`. Per exemple, `$taller->inscripcions()->exists()` comprova si n’hi ha alguna, i `$taller->inscripcions()->where('participant_id', $participantId)->exists()` comprova si eixa persona ja està inscrita.

```php
// Lectura de les inscripcions d’una persona des del controlador
$inscripcions = Inscripcio::query()
    ->where('participant_id', $participantId)
    ->with('taller')
    ->get();
```

`with('taller')` carrega els tallers associats per avançat. Això evita el problema **N+1**: una consulta per al llistat i consultes addicionals en accedir al taller de cada fila. Si la pantalla només vol mostrar el nombre d’inscripcions, `Taller::query()->withCount('inscripcions')->get()` afig `inscripcions_count` a cada taller sense carregar tots els objectes d’inscripció. [Relacions d’Eloquent](https://laravel.com/php/docs/13.x/eloquent-relationships#querying-relations)

#### Canvis en una instància i en una consulta

`new Taller` crea una instància en memòria. `save()` inserix la fila la primera vegada i guarda els canvis en un model que ja existix. Per editar el títol després de l’autorització i la validació, el controlador pot assignar `$taller->titol = $titolValidat` i cridar `save()`. `refresh()` torna a carregar la mateixa instància des de la BBDD i és útil per comprovar què ha quedat guardat. Per a l’eliminació d’un taller concret, recupera el registre, aplica el permís i la regla de reserves, i crida `$taller->delete()` quan corresponga.

`$taller->update(['titol' => $titolValidat])` ompli i guarda un model concret, d’acord amb la llista `fillable`. `Taller::query()->where(...)->update([...])` actualitza totes les files que complixen les condicions sense carregar els models. Eixa operació no dispara els esdeveniments d’actualització d’Eloquent per a cada registre. Si tens una regla d’autorització, una comprovació per registre o un avís que depén del flux d’edició, conserva eixa lògica en l’operació d’aplicació. [Actualitzacions massives en Eloquent](https://laravel.com/php/docs/13.x/eloquent#mass-updates)

### Models i consultes en Django ORM

`ForeignKey` declara la relació en el model. `on_delete=models.PROTECT` impedix eliminar un taller que encara té inscripcions. `models.CASCADE` faria que Django eliminara també les inscripcions durant l’eliminació del taller. És una decisió del domini, perquè determina què passa amb l’historial.

```python
# tallers/models.py
from django.conf import settings
from django.db import models

class Taller(models.Model):
    titol = models.CharField(max_length=80)
    places = models.PositiveIntegerField()
    estat = models.CharField(max_length=20, default="pendent")
    organitzador = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT)

class Inscripcio(models.Model):
    taller = models.ForeignKey(Taller, on_delete=models.PROTECT, related_name="inscripcions")
    participant = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["taller", "participant"], name="inscripcio_unica"),
        ]

# Lectura des de views.py
inscripcions = Inscripcio.objects.filter(participant_id=participant_id).select_related("taller")
```

`select_related("taller")` incorpora el taller en la mateixa consulta mitjançant una unió. `makemigrations` genera els fitxers que es versionen i `migrate` els aplica. `loaddata demo` pot carregar una fixture preparada amb el nom `demo`. `showmigrations` diu quines migracions consten com a aplicades. Una vegada aplicades, una llista buida pot indicar que falten les dades demo o que el filtre exclou totes les files.

### Accessors i propietats calculades

Un **accessor** transforma un valor quan el codi el llig del model. També pot exposar un valor que es calcula a partir d’altres camps. Per exemple, `te_places` respon si queden places disponibles a partir del nombre guardat en `places`. Això permet reutilitzar el mateix càlcul en un llistat i en una fitxa de detall.

**Laravel.** Un mètode protegit que retorna `Attribute` definix com s’accedix a l’atribut. Ací, `titol()` transforma la lectura de la columna `titol`. `tePlaces()` exposa l’atribut calculat `te_places`.

```php
// app/Models/Taller.php, dins de la classe Taller
// Importa Illuminate\Database\Eloquent\Casts\Attribute al principi del fitxer.
protected function titol(): Attribute
{
    return Attribute::make(
        get: fn (string $valor): string => trim($valor),
    );
}

protected function tePlaces(): Attribute
{
    return Attribute::make(
        get: fn (): bool => $this->places > 0,
    );
}
```

En el codi, `$taller->titol` retorna el text sense espais als extrems i `$taller->te_places` retorna un booleà. En Blade pots escriure `@if ($taller->te_places)` per mostrar que hi ha places. Si la fila té `titol = '  Ceràmica  '`, la lectura amb l’accessor dona `Ceràmica`. El valor original carregat continua sent accessible amb `$taller->getRawOriginal('titol')`. Un *mutator* amb `set:` intervindria en assignar el valor. Un *cast*, com `'places' => 'integer'`, servix per aplicar una conversió de tipus. [Accessors, mutators i casts en Eloquent](https://laravel.com/php/docs/13.x/eloquent-mutators#defining-an-accessor)

**Django.** Una propietat de Python amb `@property` permet exposar un valor calculat en una instància. En l’exemple, `titol_net` és una propietat addicional i el camp `titol` continua donant accés al valor del model.

```python
# tallers/models.py, dins de la classe Taller
@property
def titol_net(self):
    return self.titol.strip()

@property
def te_places(self):
    return self.places > 0
```

En Python es llig amb `taller.te_places` i en una plantilla amb `{% if taller.te_places %}`. Dona `True` amb `places = 3` i `False` amb `places = 0`. Afegir la propietat al model no requerix cap migració. [Mètodes i propietats dels models de Django](https://docs.djangoproject.com/en/5.2/topics/db/models/#model-methods)

Quan el filtre ha d’executar-se a la BBDD, usa el camp emmagatzemat. En Laravel, `Taller::query()->where('places', '>', 0)->get()` i, en Django, `Taller.objects.filter(places__gt=0)` recuperen els tallers amb places disponibles. `te_places` es calcula sobre una instància del model. La reserva de l’última plaça continua depenent de la [comprovació transaccional](#transaccions-i-consistencia).

### Assignació massiva amb fillable i camps del formulari

L’**assignació massiva** ompli diversos atributs del model a partir d’un array. En Eloquent, `$fillable` indica quins atributs pot omplir eixe mecanisme, per exemple en `fill(...)`, `create(...)` o `$taller->update(...)`. La validació respon si les dades són correctes i l’autorització decidix si la persona pot fer l’acció. `$fillable` només decidix quins atributs accepta el model en l’assignació massiva.

**Laravel.** Per a l’alta d’un taller, el model admet l’assignació de `titol` i `places`. En Laravel 13 pots declarar la llista amb `#[Fillable(['titol', 'places'])]` damunt de la classe, important `Illuminate\Database\Eloquent\Attributes\Fillable`. També trobaràs la declaració amb la propietat protegida:

```php
// app/Models/Taller.php, dins de la classe Taller
protected $fillable = ['titol', 'places'];
```

```php
// Dins de store(StoreTallerRequest $request), en una ruta amb auth
$taller = new Taller;
$taller->fill($request->validated());
$taller->estat = 'pendent';
$taller->organitzador_id = $request->user()->id;
$taller->save();
```

`fill()` prepara els camps en memòria i `save()` els persistix. El servidor assigna `estat` i `organitzador_id` directament perquè són decisions de l’aplicació. L’assignació directa a un atribut i un `update()` sobre el constructor de consultes queden fora de la llista `$fillable`. En una edició que només permet canviar el títol, limita també les dades acceptades per eixa petició. [Assignació massiva en Eloquent](https://laravel.com/php/docs/13.x/eloquent#mass-assignment)

**Django.** `Meta.fields` del `ModelForm` fa una faena semblant en el formulari. Delimita quins camps es vinculen a partir de les dades d’entrada d’eixe formulari. El model pot tindre altres camps que la `view` assigna explícitament.

```python
# En TallerForm, amb Taller importat
class Meta:
    model = Taller
    fields = ["titol", "places"]

# Dins de la view d’alta, després de form.is_valid()
taller = form.save(commit=False)
taller.estat = "pendent"
taller.organitzador = request.user
taller.save()
```

La llista afecta eixe formulari. Si guardes directament amb l’ORM, tria explícitament els camps que li passes. En els dos frameworks, si una petició envia camps addicionals com `estat` o un identificador d’organitzador, el taller d’este exemple conserva l’estat inicial `pendent` i queda vinculat a la persona autenticada. [Camps explícits de ModelForm](https://docs.djangoproject.com/en/5.2/topics/forms/modelforms/#selecting-the-fields-to-use)

### Seeders, factories i dades de prova

| Peça | Què prepara | Exemple del catàleg |
| --- | --- | --- |
| Migració | Les taules i les seues restriccions. | `tallers` i `inscripcions` amb les claus foranes. |
| Seeder, ordre de càrrega o fixture | Un conjunt de registres conegut i reproduïble. | Aina organitza «Ceràmica», Biel hi està inscrit i queden tres places. |
| Factory o funció auxiliar de prova | Registres adaptats a cada cas, amb valors per defecte que es poden substituir. | Un taller sense places per provar el filtre de disponibilitat. |

Les dades demo fan possible repetir una demostració amb el mateix punt de partida. En una prova, fixa els valors que determinen el resultat i deixa que la *factory* complete els camps accessoris. Un *seeder* també pot usar *factories*, sobretot quan necessita preparar un conjunt més gran.

#### Laravel: preparar una demo amb un seeder

`php artisan make:seeder TallerDemoSeeder` crea una classe en `database/seeders/`. En `run()` es carreguen primer els usuaris, després el taller i finalment la inscripció. Així existixen els registres referenciats quan es creen les files dependents.

```php
// database/seeders/TallerDemoSeeder.php
namespace Database\Seeders;

use App\Models\Inscripcio;
use App\Models\Taller;
use App\Models\User;
use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\Hash;

class TallerDemoSeeder extends Seeder
{
    public function run(): void
    {
        $aina = User::firstOrCreate(
            ['email' => 'aina@example.test'],
            ['name' => 'Aina Demo', 'password' => Hash::make('contrasenya-demo')],
        );
        $biel = User::firstOrCreate(
            ['email' => 'biel@example.test'],
            ['name' => 'Biel Demo', 'password' => Hash::make('contrasenya-demo')],
        );

        $taller = Taller::firstOrCreate(
            ['organitzador_id' => $aina->id, 'titol' => 'Ceràmica'],
            ['places' => 3, 'estat' => 'pendent'],
        );

        Inscripcio::firstOrCreate([
            'taller_id' => $taller->id,
            'participant_id' => $biel->id,
        ]);
    }
}
```

En `DatabaseSeeder::run()`, incorpora `$this->call(TallerDemoSeeder::class);`. Una vegada connectada la BBDD de desenvolupament o de prova, pots executar:

```bash
# Aplica migracions i carrega la demo.
php artisan migrate --seed
# Executa només este seeder quan les taules ja estan preparades.
php artisan db:seed --class=TallerDemoSeeder
```

La primera ordre aplica les migracions pendents i executa `DatabaseSeeder`. La segona executa només el *seeder* de tallers si les taules ja estan preparades. `firstOrCreate` busca pels camps del primer array i usa els valors del segon quan crea el registre. Una segona execució reutilitza les mateixes files mentre les dades de cerca es mantenen. Per exemple, si després edites el títol de «Ceràmica», el *seeder* tornarà a crear un taller amb el títol original. Si necessites reiniciar tota la demo, `migrate:fresh --seed` elimina les taules de la connexió activa i les torna a crear. Reserva eixa ordre per a una BBDD descartable. [Seeders en Laravel](https://laravel.com/php/docs/13.x/seeding)

#### Laravel: crear variants amb una factory

`php artisan make:factory TallerFactory --model=Taller` genera la classe en `database/factories/`. El model `Taller` usa `HasFactory`. `definition()` prepara un taller vàlid per defecte i `sensePlaces()` definix una variant reutilitzable.

```php
// database/factories/TallerFactory.php
namespace Database\Factories;

use App\Models\Taller;
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class TallerFactory extends Factory
{
    protected $model = Taller::class;

    public function definition(): array
    {
        return [
            'titol' => fake()->words(3, true),
            'places' => 3,
            'estat' => 'pendent',
            'organitzador_id' => User::factory(),
        ];
    }

    public function sensePlaces(): static
    {
        return $this->state(['places' => 0]);
    }
}
```

En el test següent els dos tallers compartixen organitzadora. `for($organitzadora, 'organitzador')` usa la relació `organitzador()` del model i reutilitza eixe compte. `create()` guarda la fila. `make()` retorna el taller en memòria. En este cas, si uses `for()` amb un compte existent i crides `make()`, tampoc es crea un compte addicional. [Factories i relacions en Eloquent](https://laravel.com/php/docs/13.x/eloquent-factories#belongs-to-relationships)

```php
// Dins d’una prova de Laravel amb RefreshDatabase i els models importats
$organitzadora = User::factory()->create();
$disponible = Taller::factory()->for($organitzadora, 'organitzador')
    ->create(['titol' => 'Ceràmica', 'places' => 3]);
$complet = Taller::factory()->for($organitzadora, 'organitzador')
    ->sensePlaces()->create(['titol' => 'Gravat']);

$idsAmbPlaces = Taller::query()->ambPlaces()->pluck('id');
$this->assertTrue($idsAmbPlaces->contains($disponible->id));
$this->assertFalse($idsAmbPlaces->contains($complet->id));
```

Amb `count(5)->create()` pots preparar cinc tallers per a una prova de llistat. En una prova de disponibilitat, fixa `places` i l’organitzador perquè el resultat siga sempre el mateix. Laravel desactiva la protecció d’assignació massiva durant la càrrega amb *seeders* i quan les *factories* construïxen models. Els arrays d’estos exemples contenen valors decidits pel codi de prova. En una petició HTTP, continua usant les [dades validades i els camps permesos](#assignacio-massiva-amb-fillable-i-camps-del-formulari).

#### Django: carregar dades amb una fixture o una ordre pròpia

Una *fixture* és un fitxer amb files serialitzades. Per exemple, el JSON següent es pot guardar en `tallers/fixtures/tallers_demo.json`. El compte amb `pk = 1` ha d’existir en la BBDD de prova o estar inclòs en una càrrega de dades preparada junt amb el taller.

```json
[
  {
    "model": "tallers.taller",
    "pk": 17,
    "fields": {"titol": "Ceràmica", "places": 3, "estat": "pendent", "organitzador": 1}
  }
]
```

`python manage.py loaddata tallers_demo` carrega el fitxer després d’aplicar les migracions. En tornar-lo a carregar, les files identificades per les mateixes claus primàries prenen els valors de la *fixture*. Usa una BBDD preparada per a la demo. [Fixtures en Django](https://docs.djangoproject.com/en/5.2/topics/db/fixtures/)

Si vols preparar usuaris i les seues relacions sense fixar els identificadors, una **ordre de gestió** pot crear-los i reaprofitar les instàncies. Este exemple usa el model d’usuari habitual de Django, amb `username`.

```python
# tallers/management/commands/carrega_demo.py
from django.contrib.auth import get_user_model
from django.contrib.auth.hashers import make_password
from django.core.management.base import BaseCommand
from django.db import transaction
from tallers.models import Inscripcio, Taller

class Command(BaseCommand):
    help = "Prepara un taller demo amb una inscripció"

    @transaction.atomic
    def handle(self, *args, **options):
        usuari = get_user_model()
        aina, _ = usuari.objects.get_or_create(username="aina_demo", defaults={
            "email": "aina@example.test", "password": make_password("contrasenya-demo"),
        })
        biel, _ = usuari.objects.get_or_create(username="biel_demo", defaults={
            "email": "biel@example.test", "password": make_password("contrasenya-demo"),
        })
        taller, _ = Taller.objects.get_or_create(
            titol="Ceràmica", organitzador=aina, defaults={"places": 3, "estat": "pendent"}
        )
        Inscripcio.objects.get_or_create(taller=taller, participant=biel)
```

Executa `python manage.py carrega_demo` després de `python manage.py migrate`. `get_or_create()` torna l’objecte i un booleà que indica si l’ha creat. `defaults` proporciona els valors inicials de les files noves. [Ordres de gestió en Django](https://docs.djangoproject.com/en/5.2/howto/custom-management-commands/)

#### Django: generar només les dades que necessita una prova

Amb Django pots crear les dades comunes en `setUpTestData()` i usar una funció auxiliar per generar variants. En este exemple, el filtre ha d’incloure el taller amb places i excloure el taller complet.

```python
# tallers/tests/test_consultes.py
from django.contrib.auth import get_user_model
from django.test import TestCase
from tallers.models import Taller

def crea_taller(organitzadora, **canvis):
    dades = {"titol": "Taller de prova", "places": 3, "estat": "pendent"}
    dades.update(canvis)
    return Taller.objects.create(organitzador=organitzadora, **dades)

class TallersAmbPlacesTest(TestCase):
    @classmethod
    def setUpTestData(cls):
        organitzadora = get_user_model().objects.create_user(username="aina_prova")
        cls.disponible = crea_taller(organitzadora, titol="Ceràmica", places=3)
        cls.complet = crea_taller(organitzadora, titol="Gravat", places=0)

    def test_el_filtre_exclou_el_taller_complet(self):
        ids_amb_places = list(Taller.objects.filter(places__gt=0).values_list("pk", flat=True))
        self.assertIn(self.disponible.pk, ids_amb_places)
        self.assertNotIn(self.complet.pk, ids_amb_places)
```

Si diverses proves volen partir d’un conjunt fix de files, `TestCase` també permet declarar `fixtures = ["tallers_demo"]`, amb els usuaris referenciats preparats en la mateixa càrrega. La funció auxiliar és útil quan cada test necessita una variant pròpia. [Dades compartides amb setUpTestData en Django](https://docs.djangoproject.com/en/5.2/topics/testing/tools/#django.test.TestCase.setUpTestData)

## Formularis i validació

[![Flux d’alta d’un taller: GET, POST amb CSRF, validació, persistència i redirecció en Laravel i Django.](../../imagenes/manual-laravel-django/formularis-i-validacio.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/formularis-i-validacio.png)

### Formulari, validació i regla de negoci

En una pàgina renderitzada al servidor, `GET` demana el formulari i `POST` envia els camps. La **validació** determina si les dades són aptes per a l’acció. La **regla de domini** decidix què cal fer amb elles. Per exemple, un taller té un aforament enter d’almenys una plaça. Crear-lo amb estat `pendent` és una decisió del domini que pren el servidor. L’HTML pot orientar la persona amb `required` o `min`. La comprovació de servidor s’aplica també quan la petició arriba sense passar pel formulari del navegador.

**CSRF** protegix les operacions amb sessió de peticions forjades des d’un altre lloc. `@csrf` en Blade i `{% csrf_token %}` en Django generen el camp del token. El framework comprova la petició abans de processar-la. Un token vàlid permet continuar el flux. Els camps encara s’han de validar i l’acció, quan estiga protegida, s’ha d’autoritzar.

### Laravel: FormRequest, missatges i permisos

Un `FormRequest` agrupa l’autorització i la validació d’una acció. `php artisan make:request StoreTallerRequest` crea la classe en `app/Http/Requests/`. Quan el controlador la declara com a paràmetre, Laravel comprova `authorize()` i després aplica les `rules()` abans d’executar l’acció. `messages()` personalitza el text de cada error i `attributes()` dona un nom entenedor a cada camp.

```php
// app/Http/Requests/StoreTallerRequest.php
namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;

class StoreTallerRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user() !== null;
    }

    public function rules(): array
    {
        return [
            'titol' => ['required', 'string', 'max:80'],
            'places' => ['required', 'integer', 'min:1'],
        ];
    }

    public function messages(): array
    {
        return [
            'titol.required' => 'Indica el :attribute del taller.',
            'titol.max' => 'El :attribute pot tindre com a màxim :max caràcters.',
            'places.integer' => 'El camp :attribute ha de ser un nombre enter.',
            'places.min' => 'El taller ha de tindre almenys :min plaça.',
        ];
    }

    public function attributes(): array
    {
        return ['titol' => 'títol', 'places' => 'places disponibles'];
    }
}
```

Les claus de `messages()` seguixen el patró `camp.regla`. Amb `places = 0`, falla `min:1` i el missatge diu «El taller ha de tindre almenys 1 plaça». `:min`, `:max` i `:attribute` es reemplacen quan es genera el missatge. Les altres regles usen els missatges generals del marc d’aplicació. Per traduir els missatges, consulta l’[exemple amb catàlegs d’idioma](#localitzacio). [Missatges i noms de camps en Laravel](https://laravel.com/php/docs/13.x/validation#customizing-the-error-messages)

El controlador obté els camps de `$request->validated()`, assigna l’estat inicial, guarda amb el model i retorna una redirecció. L’estat i el propietari són camps controlats pel servidor. Un camp afegit a la petició queda fora de les dades validades si l’aplicació no el declara com a entrada. [Validació de formularis en Laravel](https://laravel.com/docs/13.x/validation#form-request-validation)

Les rutes següents pressuposen que ja hi ha login de sessió. `index` consulta els tallers i passa `tallers` a la vista del llistat. `Route::view` mostra el formulari inicial perquè en este exemple encara no necessita consultar dades.

```php
// routes/web.php, amb Route i TallerController importats
Route::get('/tallers', [TallerController::class, 'index'])->name('tallers.llista');

Route::middleware('auth')->group(function () {
    Route::view('/tallers/nou', 'tallers.formulari')->name('tallers.nou');
    Route::post('/tallers', [TallerController::class, 'store'])->name('tallers.guarda');
});
```

```php
// Dins de store(StoreTallerRequest $request)
$taller = new Taller;
$taller->fill($request->validated());
$taller->estat = 'pendent';
$taller->organitzador_id = $request->user()->id;
$taller->save();

return redirect()->route('tallers.llista')->with('status', 'Taller creat');
```

Quan falla la validació d’un formulari web, Laravel torna al formulari amb els errors i les dades enviades en sessió. `old('places')` recupera el valor i `@error('places')` exposa el missatge en `$message`. Pots mostrar els errors al costat de cada camp o resumir-los amb `$errors->all()`. El camp ocult `_token` es genera amb `@csrf`.

```blade
{{-- resources/views/tallers/formulari.blade.php --}}
<form method="post" action="{{ route('tallers.guarda') }}">
    @csrf
    <label for="titol">Títol</label>
    <input id="titol" name="titol" value="{{ old('titol') }}" required>
    @error('titol') <p>{{ $message }}</p> @enderror
    <label for="places">Places</label>
    <input id="places" type="number" name="places" min="1" value="{{ old('places') }}" required>
    @error('places') <p>{{ $message }}</p> @enderror
    <button type="submit">Crear taller</button>
</form>
```

#### Permís d’edició sobre un taller concret

En l’alta de l’exemple pot continuar qualsevol persona autenticada. En editar, cal comprovar el permís sobre el taller de la ruta. Si `PATCH /tallers/{taller}` està protegit per `auth` i usa *route model binding*, el `FormRequest` pot recuperar el model amb `$this->route('taller')` i delegar la decisió en [`TallerPolicy`](#identitat-per-sessio-i-permis-sobre-un-registre).

```php
// app/Http/Requests/UpdateTallerRequest.php
namespace App\Http\Requests;

use App\Models\Taller;
use Illuminate\Foundation\Http\FormRequest;

class UpdateTallerRequest extends FormRequest
{
    public function authorize(): bool
    {
        $taller = $this->route('taller');

        return $taller instanceof Taller
            && $this->user()?->can('update', $taller) === true;
    }

    public function rules(): array
    {
        return ['titol' => ['required', 'string', 'max:80']];
    }

    public function messages(): array
    {
        return ['titol.required' => 'Indica el títol nou del taller.'];
    }
}
```

Amb `update(UpdateTallerRequest $request, Taller $taller)`, el controlador pot guardar amb `$taller->update($request->validated())`. La comprovació de la política es pot fer des d’`authorize()` o amb `Gate::authorize(...)` en el controlador. Mantín un punt d’autorització clar per a l’acció. [Autorització en Form Requests](https://laravel.com/php/docs/13.x/validation#authorizing-form-requests)

La taula pressuposa un token CSRF vàlid en les peticions d’escriptura del formulari web.

| Petició d’edició | Resposta habitual |
| --- | --- |
| Una persona sense sessió obri o envia el formulari en la ruta web amb `auth`. | Redirecció al login. |
| Un compte autenticat intenta editar un taller alié. | `403`, perquè `authorize()` denega l’acció abans de validar els camps. |
| L’organitzadora envia el títol buit. | Redirecció al formulari web amb l’error de `titol` en sessió. Si la petició espera JSON, `422` amb `errors.titol`. |
| Una persona amb sessió envia un identificador inexistent. | `404` quan el framework intenta recuperar el model de la ruta. |

### Django: formularis, missatges i permisos

Un `Form` definix camps i validació. Un `ModelForm` es vincula a un model i pot construir o actualitzar-ne una instància. `error_messages` permet personalitzar el text del camp. `clean_places()` revisaria un camp concret i `clean()` pot comparar més d’un camp, per exemple les hores d’inici i fi.

```python
# forms.py
from django import forms
from .models import Taller

class TallerForm(forms.ModelForm):
    places = forms.IntegerField(
        min_value=1,
        error_messages={"min_value": "El taller ha de tindre almenys %(limit_value)s plaça."},
    )

    class Meta:
        model = Taller
        fields = ["titol", "places"]
```

En `GET`, `TallerForm()` crea un formulari sense dades enviades. En `POST`, `TallerForm(request.POST)` vincula les dades. Si `form.is_valid()` retorna fals, renderitza eixe formulari vinculat perquè mostre errors i valors. Si retorna cert, `cleaned_data` conté els valors validats. `form.save(commit=False)` obté una instància que encara es pot completar amb l’estat o el propietari abans de `save()`. El permís per editar un taller es comprova en la `view` o en una funció d’autorització, abans de processar l’edició. [Identitat i permisos en Django](#identitat-per-sessio-i-permis-sobre-un-registre)

```python
# tallers/views.py
from django.contrib import messages
from django.contrib.auth.decorators import login_required
from django.shortcuts import redirect, render
from django.views.decorators.http import require_http_methods
from .forms import TallerForm

@login_required
@require_http_methods(["GET", "POST"])
def crear_taller(request):
    if request.method == "POST":
        form = TallerForm(request.POST)
        if form.is_valid():
            taller = form.save(commit=False)
            taller.estat = "pendent"
            taller.organitzador = request.user
            taller.save()
            messages.success(request, "Taller creat")
            return redirect("tallers:llista")
    else:
        form = TallerForm()

    return render(request, "tallers/formulari.html", {"form": form})
```

En `tallers/urls.py`, declara `app_name = "tallers"` i els patrons `path("nou/", views.crear_taller, name="nou")` i `path("", views.llista, name="llista")`. El `urls.py` del projecte pot incloure eixes rutes amb `path("tallers/", include("tallers.urls"))`. Així, l’alta envia `POST /tallers/nou/` i redirigix al llistat. La plantilla pot presentar els camps i errors amb `form.as_p`:

```django
{# tallers/templates/tallers/formulari.html #}
<form method="post" action="{% url 'tallers:nou' %}">
    {% csrf_token %}
    {{ form.as_p }}
    <button type="submit">Crear taller</button>
</form>
```

En el llistat, Blade pot mostrar `session('status')`. Django pot recórrer `messages` amb la configuració habitual del seu mecanisme de missatges. Els dos missatges viatgen fins a la petició posterior a la redirecció. [ModelForm en Django](https://docs.djangoproject.com/en/5.2/topics/forms/modelforms/)

El patró **POST → redirecció → GET** separa l’escriptura de la pàgina de resultat. Si es refresca eixa pàgina, el navegador torna a fer la lectura. Amb `places=-1`, la resposta mostra un error i no es crea cap taller. Amb `places=12`, el llistat de destinació mostra el taller després de tornar a llegir la BBDD.

## Plantilles, components i manteniment

[![Components Blade i parcials Django per compartir camps de formulari i editar un registre existent.](../../imagenes/manual-laravel-django/plantilles-components-i-manteniment.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/plantilles-components-i-manteniment.png)

### Compartir presentació i mantindre la identitat del registre

Un **component** o **parcial** és un fragment reutilitzable de presentació. El formulari compartit pot rebre els seus camps, els errors i el valor inicial o l’acció d’enviament. En una edició, el valor introduït en l’última petició fallida té prioritat sobre el valor guardat. Això permet corregir el formulari sense perdre els canvis intentats.

**Laravel.** Un component en `resources/views/components/camps-taller.blade.php` es pot invocar amb `<x-camps-taller :taller="$taller" />`. Una ruta com `Route::put('/tallers/{taller}', [TallerController::class, 'update'])` pot resoldre el registre automàticament si l’acció rep `Taller $taller`. És el *route model binding*. Si l’identificador no existix, la resposta habitual és `404`. El camp `value="{{ old('titol', $taller?->titol) }}"` fa prevaldre el valor de l’últim enviament.

**Django.** `{% include "tallers/_camps.html" with form=form only %}` passa el formulari al parcial. En l’edició, `get_object_or_404(Taller, pk=pk)` obté el taller o retorna `404`. `TallerForm(request.POST, instance=taller)` vincula el `POST` amb eixa instància. Si s’omet `instance=taller` en el `POST`, el formulari es pot comportar com una alta.

### Mètodes HTTP, regles i transaccions

| Operació | Semàntica | Formulari HTML |
| --- | --- | --- |
| Consultar o obrir l’edició | `GET` llig o presenta informació. | Enllaç o formulari `GET`. |
| Guardar una edició | `PUT` substituïx els camps editables del recurs. `PATCH` n’actualitza una part. | En Laravel, `POST` amb `@method('PUT')` o `@method('PATCH')`. En Django, és habitual un `POST` en la ruta d’edició. |
| Eliminar | `DELETE` elimina el recurs quan la regla ho permet. | En Laravel, `POST` amb `@method('DELETE')`. En Django, un `POST` de confirmació en una ruta d’eliminació. |

Les escriptures del formulari porten CSRF. Una regla com «un taller amb inscripcions es conserva» s’aplica al servidor. Un identificador inexistent dona `404`. Un taller existent que no es pot eliminar per la regla conserva les dades i dona un missatge de domini.

### Exemple d’edició del títol

Les places disponibles canvien quan es registra una inscripció. Per això, este formulari d’edició només accepta `titol`. L’alta pot continuar usant el formulari complet. Un component o parcial compartit pot presentar el títol en els dos recorreguts.

**Laravel.** En una ruta `PATCH /tallers/{taller}` protegida amb `auth`, el model arriba per *binding*. El formulari apunta a la ruta d’actualització, inclou `@csrf` i usa `@method('PATCH')`.

```php
// Dins de update(Request $request, Taller $taller)
Gate::authorize('update', $taller);

$dades = $request->validate(['titol' => ['required', 'string', 'max:80']]);
$taller->titol = $dades['titol'];
$taller->save();

return redirect()->route('tallers.llista');
```

**Django.** Declara un `TitolTallerForm` amb `Meta.model = Taller` i `fields = ["titol"]`. En la ruta d’edició, després de l’autenticació i la comprovació de propietat, passa `instance=taller` tant en obrir com en enviar el formulari.

```python
# Dins de la view d’edició, limitada a GET i POST
if request.method == "POST":
    form = TitolTallerForm(request.POST, instance=taller)
    if form.is_valid():
        form.save()
        return redirect("tallers:llista")
else:
    form = TitolTallerForm(instance=taller)

return render(request, "tallers/editar.html", {"form": form, "taller": taller})
```

Si el títol està buit, l’error es presenta amb el mateix formulari i la fila conserva el títol anterior. En l’eliminació d’un taller, una regla de domini pot mostrar un missatge quan té inscripcions. La restricció de la base de dades continua protegint la relació si s’intenta eliminar per una altra via.

## Transaccions i consistència

Una **transacció** agrupa escriptures relacionades en la mateixa BBDD. Si guardar una inscripció i reduir una plaça formen una sola operació, les dues han de quedar confirmades juntes. Si la segona falla i l’excepció ix del bloc, el *rollback* desfà també la primera. En Laravel es delimita amb `DB::transaction(function () { ... })`, i en Django amb `with transaction.atomic():`. Si dues peticions competixen per l’última plaça, cal a més una comprovació segura davant accessos simultanis, per exemple una actualització condicionada a `places > 0`.

### Exemple d’inscripció amb l’última plaça

En els dos fragments, el servici rep l’identificador del taller i la identitat autenticada del participant. La ruta ja ha comprovat que el taller existix. La BBDD redueix la plaça només si en queda alguna. El nombre de files modificades indica si es pot continuar. La restricció única del model impedix duplicats i, si la inserció falla, la transacció també recupera la plaça.

**Laravel.** `decrement()` aplica la resta a la BBDD. La funció retorna la inscripció confirmada o propaga una excepció. `SensePlaces` representa una excepció del domini definida pel projecte.

```php
// Dins de reservarPlaca($tallerId, $participantId), amb DB i els models importats
return DB::transaction(function () use ($tallerId, $participantId) {
    $files = Taller::query()
        ->whereKey($tallerId)
        ->where('places', '>', 0)
        ->decrement('places');

    if ($files !== 1) {
        throw new SensePlaces('El taller està complet');
    }

    $inscripcio = new Inscripcio;
    $inscripcio->taller_id = $tallerId;
    $inscripcio->participant_id = $participantId;
    $inscripcio->save();

    return $inscripcio;
});
```

**Django.** Una expressió `F("places") - 1` calcula el valor en la BBDD, sense llegir primer el recompte a Python. La funció `reservar_placa` usa `SensePlaces` amb la mateixa intenció. [Expressions F en Django](https://docs.djangoproject.com/en/5.2/ref/models/expressions/#avoiding-race-conditions-using-f)

```python
from django.db import transaction
from django.db.models import F
from .models import Inscripcio, Taller

def reservar_placa(taller_id, participant_id):
    with transaction.atomic():
        files = Taller.objects.filter(pk=taller_id, places__gt=0).update(
            places=F("places") - 1
        )
        if files != 1:
            raise SensePlaces("El taller està complet")

        return Inscripcio.objects.create(
            taller_id=taller_id, participant_id=participant_id
        )
```

Amb una plaça, una alta vàlida deixa zero places i una inscripció. Un intent amb zero places deixa els dos valors intactes. Si es prova una inscripció duplicada quan encara hi ha una plaça, la restricció única ha de produir un error i deixar la plaça com estava. El controlador o la `view` pot convertir la fallada en un missatge després que el bloc transaccional haja acabat.

## Autenticació i autorització

[![Identitat per sessió, política de propietat i resultats segons qui intenta editar un taller.](../../imagenes/manual-laravel-django/autenticacio-i-autoritzacio.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/autenticacio-i-autoritzacio.png)

### Identificar l’usuari autenticat

L’**autenticació** comprova qui és la persona. Després d’un login correcte, l’aplicació registra la identitat en una sessió. El navegador envia la seua cookie de sessió en les peticions següents. La contrasenya es comprova amb les eines del framework i un hash guardat. El logout elimina l’autenticació de la sessió.

| Què necessites? | Laravel | Django |
| --- | --- | --- |
| Saber si hi ha una persona autenticada | `Auth::check()` | `request.user.is_authenticated` |
| Recuperar el compte actual | `$request->user()` o `Auth::user()` | `request.user` |
| Llegir l’identificador | `$request->user()->id` en una ruta amb `auth`, o `Auth::id()` | `request.user.pk` després de comprovar l’autenticació |
| Com actua una pàgina pública quan falta sessió | `$request->user()` i `Auth::id()` tornen `null`. | Amb el middleware d’autenticació, `request.user` és un `AnonymousUser`. |

En Laravel, importa `Illuminate\Support\Facades\Auth` si uses `Auth::user()`, `Auth::id()` o `Auth::check()`. En un controlador que ja rep la petició, `$request->user()` permet accedir al compte des del mateix objecte. En Django, `AuthenticationMiddleware` posa el compte a disposició de la `view` com a `request.user`. [Usuari autenticat en Laravel](https://laravel.com/php/docs/13.x/authentication#retrieving-the-authenticated-user) · [Autenticació en peticions web de Django](https://docs.djangoproject.com/en/5.2/topics/auth/default/#authentication-in-web-requests)

#### Exemple d’autoria i llistat personal

En l’alta, el servidor atribuïx el taller a la persona autenticada. En el llistat personal, usa la mateixa identitat per filtrar els registres. El formulari només envia els camps editables del taller. El compte ix de la sessió.

```php
// Laravel, dins de l’acció d’alta en una ruta amb auth
$organitzadora = $request->user();
$taller->organitzador_id = $organitzadora->id;

// En l’acció del llistat personal, també amb auth
$tallers = Taller::query()
    ->where('organitzador_id', $request->user()->id)
    ->orderBy('titol')
    ->get();
```

```python
# Django, dins de la view d’alta amb @login_required
organitzadora = request.user
taller.organitzador = organitzadora

# En la view del llistat personal, també amb @login_required
tallers = Taller.objects.filter(organitzador=request.user).order_by("titol")
```

Si Aina inicia sessió i crea «Ceràmica», el llistat personal d’Aina inclou el taller. Si Biel obri el seu llistat, el filtre usa el compte de Biel. Intentar editar el taller des d’una altra ruta requerix comprovar també l’autorització sobre eixe registre.

En Blade, `@auth` permet mostrar `{{ auth()->user()->name }}` quan hi ha sessió. En Django, amb `user` disponible en el context de la plantilla, pots mostrar `{{ user.get_username }}` dins de `{% if user.is_authenticated %}`. Açò adapta la presentació. La ruta o la `view` continua protegint les operacions del servidor.

### Identitat per sessió i permís sobre un registre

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

### Mateixa URL, tres identitats

| Qui intenta editar el taller 17? | Què fa l’aplicació | Estat de la BBDD |
| --- | --- | --- |
| Una persona sense sessió | La protecció d’autenticació redirigix al login en una ruta web. | El títol es conserva. |
| Una persona autenticada que no l’organitza | L’autorització del registre torna `403`. | El títol es conserva. |
| L’organitzador amb un títol vàlid | La petició supera l’autorització i la validació, guarda i redirigix. | Es guarda el títol nou en el taller 17. |

Un `404` té un altre significat: l’aplicació no ha trobat el recurs o decidix no exposar-ne l’existència. En l’exemple de Laravel, `Taller $taller` permet resoldre el registre de la ruta. En el de Django, eixa faena correspon a `get_object_or_404(...)`.

## Esdeveniments i correu

[![Confirmació de la transacció, emissió de l’esdeveniment i enviament de l’avís en els dos frameworks.](../../imagenes/manual-laravel-django/esdeveniments-i-correu.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/esdeveniments-i-correu.png)

### Emissió, recepció i enviament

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

El servici crida `event(new InscripcioConfirmada($inscripcio->id))` després de guardar i abans de retornar la inscripció, encara dins de la transacció. La interfície de l’esdeveniment fa que l’emissió espere el *commit*. En el *listener*, el destinatari ix del registre guardat. El `Mailable` d’este exemple rep el títol del taller per preparar el missatge.

```php
// Dins del listener EnviaAvisInscripcio
public function handle(InscripcioConfirmada $event): void
{
    $inscripcio = Inscripcio::query()->with(['taller', 'participant'])
        ->findOrFail($event->inscripcioId);

    Mail::to($inscripcio->participant->email)
        ->send(new AvisInscripcio($inscripcio->taller->titol));
}
```

La relació `participant()` del model `Inscripcio` és un `belongsTo(User::class)`. El *listener* ha d’estar descobert o registrat per Laravel, i `php artisan event:list` permet comprovar l’associació.

**Django.** Un `Signal` de l’aplicació descriu el mateix fet. Es pot connectar un receptor amb `@receiver`. El fragment pressuposa que el senyal i el receptor estan registrats i mostra on es programa l’emissió.

```python
from django.db import transaction

with transaction.atomic():
    inscripcio = reservar_placa(taller_id, participant_id)
    transaction.on_commit(
        lambda inscripcio_id=inscripcio.pk: inscripcio_confirmada.send(
            sender=Inscripcio, inscripcio_id=inscripcio_id
        )
    )
```

`reservar_placa(...)` és el servici de l’exemple anterior. Si es confirma la transacció exterior, s’executa la funció registrada. Si es desfà, es descarta. El receptor pot usar `send_mail(...)` per enviar l’avís. [Funcions després del commit en Django](https://docs.djangoproject.com/en/5.2/topics/db/transactions/#performing-actions-after-commit)

```python
# tallers/signals.py
from django.conf import settings
from django.core.mail import send_mail
from django.dispatch import Signal, receiver
from .models import Inscripcio

inscripcio_confirmada = Signal()

@receiver(inscripcio_confirmada, sender=Inscripcio)
def enviar_avis(sender, inscripcio_id, **kwargs):
    inscripcio = Inscripcio.objects.select_related("taller", "participant").get(
        pk=inscripcio_id
    )
    send_mail(
        "Inscripció confirmada",
        f"T’has inscrit a {inscripcio.taller.titol}",
        settings.DEFAULT_FROM_EMAIL,
        [inscripcio.participant.email],
    )
```

Importa el mòdul de senyals des d’`AppConfig.ready()` perquè el receptor quede registrat en arrancar l’aplicació. El servici importa `inscripcio_confirmada` i l’emet sense construir el missatge.

### Com es prova un efecte extern

Un entorn de prova pot capturar els correus sense enviar-los a internet. En Laravel, `Mail::fake()` permet provar el listener i comprovar el missatge amb `Mail::assertSentCount(1)` i `Mail::assertSent(...)`. En Django, el transport en memòria exposa `mail.outbox`. El recompte esperat és un avís al destinatari del registre en el cas confirmat, i zero avisos en un error de domini o en una denegació. Si la prova de Django necessita un *commit* real, `TransactionTestCase` permet fer-lo on un `TestCase` acostuma a mantindre una transacció de prova oberta.

## Localització

[![Localització de formularis i missatges amb catàlegs i selecció de l’idioma en Laravel i Django.](../../imagenes/manual-laravel-django/localitzacio.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/localitzacio.png)

### Localització d’un flux

La **localització** adapta a un idioma els textos que mostra l’aplicació. El formulari, el botó, l’error i la confirmació pertanyen a la presentació. L’estat guardat `pendent` i la regla que exigix una plaça o més pertanyen al domini. La interfície pot mostrar «Pendent» o «Pendiente» a partir del mateix valor guardat.

**Laravel.** Cada idioma pot tindre un fitxer `lang/<idioma>/tallers.php` amb les mateixes claus. `__('tallers.creat')` resol el missatge en l’idioma actiu. Si la sessió guarda l’idioma, el middleware ha de seleccionar-lo abans de validar i també en la petició posterior a la redirecció. [Catàlegs i idioma actiu en Laravel](https://laravel.com/docs/13.x/localization)

```php
// lang/ca/tallers.php
return [
    'creat' => 'Taller creat',
    'places_min' => 'El taller ha de tindre almenys :min plaça.',
];
```

```php
// lang/es/tallers.php
return [
    'creat' => 'Taller creado',
    'places_min' => 'El taller debe tener al menos :min plaza.',
];
```

En `StoreTallerRequest::messages()`, una entrada `'places.min' => __('tallers.places_min')` personalitza l’error de la regla `min`. El validador substituïx `:min` pel límit declarat. En el controlador, `->with('status', __('tallers.creat'))` prepara la confirmació. En Blade, pots usar una clau del mateix catàleg per al text del botó.

**Django.** `LocaleMiddleware` selecciona l’idioma segons la configuració i les preferències de la petició. `{% load i18n %}` i `{% translate "Taller creat" %}` marquen el text de la plantilla. `gettext_lazy` permet declarar missatges de formulari que es traduiran quan s’usen. Amb les eines de GNU gettext, `python manage.py makemessages -l es` extrau les cadenes i `python manage.py compilemessages` prepara els fitxers traduïts per a l’aplicació. Si el text original és en valencià, el catàleg castellà pot contindre:

```po
msgid "Taller creat"
msgstr "Taller creado"

msgid "El taller ha de tindre almenys %(limit_value)s plaça."
msgstr "El taller debe tener al menos %(limit_value)s plaza."
```

En `TallerForm`, el camp de places pot usar `error_messages={"min_value": gettext_lazy("El taller ha de tindre almenys %(limit_value)s plaça.")}`. `min_value` és el codi de l’error i `%(limit_value)s` és el marcador que el validador reemplaça pel límit. En la `view`, `messages.success(request, gettext("Taller creat"))` genera la confirmació en l’idioma actiu. [Traducció de plantilles i catàlegs en Django](https://docs.djangoproject.com/en/5.2/topics/i18n/translation/)

## Proves i reproduïbilitat

[![Proves unitàries, funcionals i de regressió, i passos per reproduir-les des d’una còpia neta.](../../imagenes/manual-laravel-django/proves-i-reproduibilitat.png){: loading="lazy" decoding="async" }](../../imagenes/manual-laravel-django/proves-i-reproduibilitat.png)

### Què comprova cada tipus de prova?

Una **prova unitària** aïlla un càlcul o una regla. Una **prova funcional** executa un recorregut del framework, com ara enviar un formulari i comprovar la resposta i la BBDD. Una prova és **de regressió** quan fixa un comportament que ha de continuar funcionant. Una regressió pot comprovar-se amb qualsevol dels dos tipus de prova.

| Vull comprovar… | Tipus de prova | Què observe? |
| --- | --- | --- |
| El càlcul de places disponibles | Unitària, amb valors d’entrada controlats. | El resultat del càlcul en un cas normal i en el límit. |
| L’alta d’un taller | Funcional, amb una petició `POST`. | La redirecció o l’error i les files guardades. |
| L’accés a l’edició | Funcional, amb sessions diferents. | El permís de cada compte i l’estat del taller després de la petició. |
| La reserva de l’última plaça | Del servici, amb BBDD de prova. | El recompte final de places i inscripcions, inclòs el cas que desfà la transacció. |
| El correu d’inscripció | Del flux, amb una bústia de prova. | Quants avisos s’han generat, per a qui i en quin moment. |

Una prova llegible seguix tres passos. **Prepara** les dades i la sessió. **Actua** amb una sola operació que es puga identificar. **Comprova** el resultat amb assercions. Per exemple, prepara un taller amb el títol «Ceràmica», intenta editar-lo amb un compte diferent i comprova el `403` i el títol que es conserva. Un `200` o una redirecció, per si sols, diuen poc sobre les dades.

### Entorn i dades de proves

- **Laravel.** Les proves funcionals van habitualment en `tests/Feature/` i les unitàries en `tests/Unit/`. Els exemples usen PHPUnit. Configura una connexió de proves en `phpunit.xml` o en `.env.testing`, segons el projecte. `RefreshDatabase` prepara l’esquema i aïlla els canvis entre proves. Les *factories* preparen els registres de cada cas. [Proves de BBDD en Laravel](https://laravel.com/php/docs/13.x/database-testing#resetting-the-database-after-each-test)
- **Django.** `python manage.py test` crea una BBDD de proves separada. `TestCase` permet treballar amb eixa BBDD i manté els casos aïllats. `setUpTestData()` és útil per a dades comunes d’una classe. Les proves de transaccions reals poden usar `TransactionTestCase`. [Execució i base de dades de proves en Django](https://docs.djangoproject.com/en/5.2/topics/testing/overview/#the-test-database)

En els dos frameworks, fixa el valor que es prova. Si vols comprovar una franja concreta, partix d’una data controlada i una franja que saps que està lliure. La BBDD de proves i la bústia simulada permeten repetir el cas sense dependre de dades manuals. Per a restriccions, bloquejos o concurrència que depenen del motor, comprova el comportament també amb el motor del projecte.

### Prova unitària d’una regla de places

Imagina una pantalla que calcula quantes places lliures té un taller a partir de l’aforament i el nombre d’inscripcions. Mostra zero si la diferència és negativa. Este càlcul es pot provar sense preparar usuaris, rutes ni una base de dades.

**Laravel.** Un servici pot exposar el mètode `disponibles()` i una prova de PHPUnit pot cridar-lo directament.

```php
// app/Services/CalculaPlaces.php
namespace App\Services;

class CalculaPlaces
{
    public function disponibles(int $aforament, int $inscrits): int
    {
        return max(0, $aforament - $inscrits);
    }
}
```

```php
// tests/Unit/CalculaPlacesTest.php
namespace Tests\Unit;

use App\Services\CalculaPlaces;
use PHPUnit\Framework\TestCase;

class CalculaPlacesTest extends TestCase
{
    public function test_el_recompte_no_pot_ser_negatiu(): void
    {
        $calculadora = new CalculaPlaces;

        $this->assertSame(1, $calculadora->disponibles(5, 4));
        $this->assertSame(0, $calculadora->disponibles(5, 5));
        $this->assertSame(0, $calculadora->disponibles(5, 6));
    }
}
```

**Django.** Una funció de domini permet provar la mateixa regla amb `SimpleTestCase`.

```python
# tallers/regles.py
def places_disponibles(aforament, inscrits):
    return max(0, aforament - inscrits)
```

```python
# tallers/tests/test_regles.py
from django.test import SimpleTestCase
from tallers.regles import places_disponibles

class PlacesDisponiblesTests(SimpleTestCase):
    def test_el_recompte_no_pot_ser_negatiu(self):
        self.assertEqual(places_disponibles(5, 4), 1)
        self.assertEqual(places_disponibles(5, 5), 0)
        self.assertEqual(places_disponibles(5, 6), 0)
```

Estos tres casos fixen què passa abans, just en el límit i després d’arribar a l’aforament. El càlcul és independent de l’operació d’inscriure una persona, que es comprova amb les proves de transacció.

### Proves HTTP d’alta i autorització

Els dos exemples cobrixen tres situacions. L’organitzadora pot crear un taller amb dades vàlides. Amb zero places es mostra l’error i no es crea la fila. Un compte diferent no pot editar el taller. Cada prova prepara les seues dades i verifica tant la resposta com el resultat guardat.

**Laravel.** La prova usa els noms de ruta `tallers.nou`, `tallers.guarda` i `tallers.llista` del formulari d’alta. En este exemple, la ruta `PATCH /tallers/{taller}` té el nom `tallers.actualitza`. L’edició aplica la política `update` explicada al manual.

```php
// tests/Feature/TallerHttpTest.php
namespace Tests\Feature;

use App\Models\Taller;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class TallerHttpTest extends TestCase
{
    use RefreshDatabase;

    public function test_lalta_valida_guarda_el_taller_amb_la_seua_organitzadora(): void
    {
        $aina = User::factory()->create();

        $resposta = $this->actingAs($aina)->post(route('tallers.guarda'), [
            'titol' => 'Ceràmica',
            'places' => 3,
        ]);

        $resposta->assertRedirect(route('tallers.llista'));
        $resposta->assertSessionHas('status');
        $this->assertDatabaseHas('tallers', [
            'titol' => 'Ceràmica',
            'places' => 3,
            'estat' => 'pendent',
            'organitzador_id' => $aina->id,
        ]);
    }

    public function test_lalta_invalida_mostra_lerror_i_no_crea_cap_fila(): void
    {
        $aina = User::factory()->create();

        $resposta = $this->actingAs($aina)
            ->from(route('tallers.nou'))
            ->post(route('tallers.guarda'), ['titol' => 'Ceràmica', 'places' => 0]);

        $resposta->assertRedirect(route('tallers.nou'));
        $resposta->assertSessionHasErrors([
            'places' => 'El taller ha de tindre almenys 1 plaça.',
        ]);
        $this->assertDatabaseMissing('tallers', [
            'titol' => 'Ceràmica',
            'organitzador_id' => $aina->id,
        ]);
    }

    public function test_un_altre_compte_no_pot_editar_el_taller(): void
    {
        $aina = User::factory()->create();
        $biel = User::factory()->create();
        $taller = Taller::factory()->for($aina, 'organitzador')
            ->create(['titol' => 'Ceràmica']);

        $resposta = $this->actingAs($biel)->patch(
            route('tallers.actualitza', ['taller' => $taller->id]),
            ['titol' => 'Gravat'],
        );

        $resposta->assertForbidden();
        $this->assertSame('Ceràmica', $taller->fresh()->titol);
    }
}
```

`assertDatabaseHas()` i `assertDatabaseMissing()` comproven files a partir dels camps donats. Si el formulari pot retornar errors en sessió o en JSON, `assertInvalid(['places'])` permet comprovar el camp en els dos formats. Quan l’idioma o el text siga part del comportament, fixa també el missatge esperat en la prova. [Assercions HTTP en Laravel](https://laravel.com/php/docs/13.x/http-tests)

**Django.** `tallers:nou` és la ruta d’alta i `tallers:llista` és el destí de la redirecció. Registra el patró `"<int:pk>/editar/"` amb el nom `editar` en l’aplicació `tallers` per a l’exemple de permisos. La `view` d’edició comprova la propietat abans de processar `POST`.

```python
# tallers/tests/test_tallers.py
from django.contrib.auth import get_user_model
from django.test import TestCase
from django.urls import reverse
from tallers.models import Taller

class TallerHttpTests(TestCase):
    @classmethod
    def setUpTestData(cls):
        usuari = get_user_model()
        cls.aina = usuari.objects.create_user(username="aina_prova")
        cls.biel = usuari.objects.create_user(username="biel_prova")

    def test_alta_valida_guarda_el_taller_amb_lorganitzadora(self):
        self.client.force_login(self.aina)
        resposta = self.client.post(reverse("tallers:nou"), {
            "titol": "Ceràmica",
            "places": 3,
        })

        self.assertRedirects(resposta, reverse("tallers:llista"))
        self.assertTrue(Taller.objects.filter(
            titol="Ceràmica", places=3, estat="pendent", organitzador=self.aina
        ).exists())

    def test_alta_invalida_mostra_lerror_i_no_crea_cap_fila(self):
        self.client.force_login(self.aina)
        resposta = self.client.post(reverse("tallers:nou"), {
            "titol": "Ceràmica",
            "places": 0,
        })

        self.assertEqual(resposta.status_code, 200)
        self.assertFormError(
            resposta.context["form"], "places", "El taller ha de tindre almenys 1 plaça."
        )
        self.assertFalse(Taller.objects.filter(
            titol="Ceràmica", organitzador=self.aina
        ).exists())

    def test_un_altre_compte_no_pot_editar_el_taller(self):
        taller = Taller.objects.create(
            titol="Ceràmica", places=3, organitzador=self.aina
        )
        self.client.force_login(self.biel)
        resposta = self.client.post(
            reverse("tallers:editar", kwargs={"pk": taller.pk}),
            {"titol": "Gravat"},
        )

        self.assertEqual(resposta.status_code, 403)
        taller.refresh_from_db()
        self.assertEqual(taller.titol, "Ceràmica")
```

La prova d’entrada invàlida espera respostes diferents perquè els fluxos d’exemple gestionen els errors de manera diferent. Laravel redirigix al formulari amb l’error en sessió. Django torna a renderitzar el formulari vinculat en la mateixa resposta. En tots dos casos, l’error ha d’identificar `places` i la fila no s’ha de crear.

`actingAs()` i `force_login()` preparen la identitat per provar una acció protegida. Per provar el **login mateix**, envia el formulari amb credencials de prova vàlides i invàlides, i comprova després una ruta protegida. Per provar el **logout**, ha de canviar el resultat d’eixa ruta quan la sessió es tanca.

### Provar transaccions i notificacions

En una inscripció hi ha dos efectes persistents: es reserva una plaça i es crea la inscripció. El correu ha d’arribar després de confirmar-los. Si la prova només comprova el missatge, pot passar per alt una plaça mal restada. Si només comprova la BBDD, pot passar per alt un avís duplicat.

| Escenari | Què es llig de la BBDD? | Què es comprova del correu? |
| --- | --- | --- |
| Inscripció correcta amb una plaça disponible | Una inscripció i zero places. | Un avís i l’adreça de la persona inscrita. |
| Taller complet abans d’intentar la inscripció | Zero places i cap inscripció nova. | Cap avís nou. |
| Fallada després d’una escriptura de la transacció | El recompte de places i d’inscripcions torna a l’estat inicial. | Cap avís nou. |

Per comprovar el *rollback*, pots provocar la violació d’una restricció de prova. En l’exemple del manual, prepara una inscripció existent i deixa una plaça lliure. Si es torna a intentar inscriure la mateixa persona, la restricció única impedeix el duplicat. Recupera el taller des de la BBDD i comprova que encara té una plaça. L’assercció sobre la plaça detecta si el servici va descomptar-la sense revertir-la. Captura l’error fora del bloc que ha de revertir els canvis.

**Laravel.** Amb `$servei` preparat per cridar [`reservarPlaca()`](#exemple-dinscripcio-amb-lultima-placa), `assertThrows()` comprova que l’excepció ha eixit de l’operació. Després, torna a consultar les places del taller i el recompte d’inscripcions.

```php
// Cas duplicat. Importa Illuminate\Database\UniqueConstraintViolationException.
$this->assertThrows(
    fn () => $servei->reservarPlaca($taller->id, $participant->id),
    UniqueConstraintViolationException::class,
);

$this->assertSame(1, $taller->fresh()->places);
$this->assertSame(1, $taller->inscripcions()->count());
```

**Django.** El servici `reservar_placa()` delimita l’operació amb `transaction.atomic()`. En capturar `IntegrityError` fora de l’operació es pot consultar la BBDD després que s’haja revertit el bloc.

```python
# Cas duplicat. Importa IntegrityError des de django.db.
with self.assertRaises(IntegrityError):
    reservar_placa(taller.pk, participant.pk)

taller.refresh_from_db()
self.assertEqual(taller.places, 1)
self.assertEqual(taller.inscripcions.count(), 1)
```

#### Comprovar el correu després del guardat

**Laravel.** Activa `Mail::fake()` abans d’executar la inscripció. Quan l’esdeveniment i el *listener* formen part del resultat que vols comprovar, mantín-los actius. En este cas de prova, el taller comença amb una plaça i la persona encara no hi està inscrita. El servici emet `InscripcioConfirmada` amb el mecanisme descrit en [esdeveniments i correu](#esdeveniments-i-correu).

```php
// Dins d’una prova del flux, amb Mail i AvisInscripcio importats
Mail::fake();

$servei->reservarPlaca($taller->id, $participant->id);

$this->assertSame(0, $taller->fresh()->places);
$this->assertDatabaseHas('inscripcions', [
    'taller_id' => $taller->id,
    'participant_id' => $participant->id,
]);
Mail::assertSentCount(1);
Mail::assertSent(AvisInscripcio::class, $participant->email);
```

En cada cas rebutjat, `Mail::assertNothingSent()` comprova que la bústia simulada queda buida. Si l’avís està programat per al *commit* exterior, comprova que l’entorn de prova permet arribar al punt en què s’executa el callback. [Provar l’enviament de correus en Laravel](https://laravel.com/php/docs/13.x/mail#testing)

**Django.** En `TestCase`, `captureOnCommitCallbacks(execute=True)` registra i executa els callbacks nous en eixir del bloc. És útil per comprovar què enviaria una operació confirmada. Amb el client de prova, envia la petició a la ruta d’inscripció amb la sessió del participant. Per comprovar el comportament davant d’un *commit* o un *rollback* real, usa `TransactionTestCase`.

```python
# Dins de TestCase, amb django.core.mail importat com a mail
with self.captureOnCommitCallbacks(execute=True) as callbacks:
    resposta = self.client.post(url_inscripcio)

self.assertEqual(len(callbacks), 1)
self.assertEqual(len(mail.outbox), 1)
self.assertEqual(mail.outbox[0].to, [participant.email])
```

La resposta i el registre d’inscripció també es comproven dins del mateix cas de prova. En el cas denegat, el recompte de callbacks i de correus ha de quedar a zero. [Capturar callbacks després del commit en Django](https://docs.djangoproject.com/en/5.2/topics/testing/tools/#django.test.TestCase.captureOnCommitCallbacks)

### Executar proves i llegir una fallada

| Abast | Laravel | Django |
| --- | --- | --- |
| Tota la suite | `php artisan test` | `python manage.py test` |
| Un fitxer o mòdul | `php artisan test tests/Feature/TallerHttpTest.php` | `python manage.py test tallers.tests.test_tallers` |
| Un cas concret | `php artisan test --filter=test_un_altre_compte_no_pot_editar_el_taller` | `python manage.py test tallers.tests.test_tallers.TallerHttpTests.test_un_altre_compte_no_pot_editar_el_taller` |

Llig primer el nom del test i l’assercció que falla. Si esperaves un `403` i reps una redirecció al login, revisa quin compte has autenticat. Si reps un `404`, revisa la ruta i que s’haja creat el registre que li passes. Si la resposta coincidix però la BBDD conté un altre valor, revisa quina fila has identificat i torna-la a llegir amb `fresh()` en Laravel o `refresh_from_db()` en Django.

### Regressió i reproduïbilitat

Una prova de regressió sol nàixer d’un comportament que cal conservar. Per exemple, si un canvi permet a Biel editar per error el taller d’Aina, fixa una prova que espere `403` i el títol original. En la localització, envia la mateixa dada invàlida amb cada idioma i comprova el text concret i que el taller no s’ha creat. Eixes assercions detecten errors de traducció i d’escriptura en la mateixa operació.

Una **còpia neta reproduïble** ix d’un commit concret, unes dependències declarades, configuració d’exemple i una BBDD inicialitzada amb les migracions i les dades que necessiten les proves. El README descriu quines ordres cal executar. Quan reculles evidències, guarda el commit, l’ordre i el resultat real de les proves. Així una altra persona pot tornar a executar-les en el mateix punt del projecte.

## Logs i diagnòstic

Un **log** registra què ha passat durant l’execució de l’aplicació. La resposta HTTP diu què ha rebut el navegador, les assercions comproven el resultat esperat i el log ajuda a explicar com s’hi ha arribat. Per exemple, si una inscripció es rebutja, el navegador pot mostrar «El taller està complet» i el servidor pot registrar l’identificador del taller per trobar el cas després.

| Nivell | Quan és útil | Exemple |
| --- | --- | --- |
| `DEBUG` | Per seguir una dada durant el desenvolupament. | El recompte de places abans d’intentar una inscripció. |
| `INFO` | Per registrar una operació completada que interessa seguir. | Una inscripció confirmada amb el seu identificador. |
| `WARNING` | Per deixar rastre d’una situació que cal seguir encara que l’aplicació puga continuar. | Inscripció denegada per falta de places, si volem comptar eixos intents. |
| `ERROR` | Quan una errada tècnica impedix completar l’operació. | La connexió a la BBDD ha fallat durant el guardat. |

El context ha de ser suficient per trobar el cas. Sol ser útil anotar l’acció, l’identificador del recurs i l’hora. Deixa fora contrasenyes, cookies de sessió, tokens i el cos complet dels formularis. La persona usuària ha de rebre un missatge que puga entendre i actuar en conseqüència.

### Escriure un log en Laravel i Django

**Laravel.** `Log::warning()` rep el missatge i un array amb les dades de context. En este exemple, el controlador tracta la falta de places com un cas previst del [servici d’inscripcions](#transaccions-i-consistencia).

```php
// Dins del controlador, amb Log i l’excepció SensePlaces importats
try {
    $servei->reservarPlaca($taller->id, $request->user()->id);
} catch (SensePlaces) {
    Log::warning('Inscripció denegada per falta de places', [
        'taller_id' => $taller->id,
    ]);

    return back()->withErrors(['inscripcio' => 'El taller està complet.']);
}
```

`Log` s’importa de `Illuminate\Support\Facades\Log`. `config/logging.php` definix els canals i el nivell mínim. En la configuració habitual, `LOG_CHANNEL=single` escriu en `storage/logs/laravel.log` i `LOG_LEVEL=info` registra `INFO` i nivells superiors. Si captures una excepció tècnica inesperada i dones una resposta controlada, `report($error)` la deriva al mecanisme de registre d’excepcions. [Canals, nivells i context en Laravel](https://laravel.com/php/docs/13.x/logging#writing-log-messages)

**Django.** `logging.getLogger(__name__)` usa el nom del mòdul, com `tallers.views`. Configura’l amb `LOGGING` en `settings.py`. La `view` pot registrar la denegació i mostrar el missatge amb el sistema de missatges.

```python
# tallers/views.py
import logging

logger = logging.getLogger(__name__)

# Dins de la view d’inscripció, amb messages, redirect i el servici importats
try:
    reservar_placa(taller.pk, request.user.pk)
except SensePlaces:
    logger.warning("Inscripció denegada per falta de places taller_id=%s", taller.pk)
    messages.error(request, "El taller està complet.")
    return redirect("tallers:detall", pk=taller.pk)
```

Per a l’entorn de desenvolupament en Docker, per exemple, un *handler* de consola pot mostrar els registres de l’aplicació `tallers`:

```python
# settings.py
LOGGING = {
    "version": 1,
    "disable_existing_loggers": False,
    "formatters": {
        "breu": {"format": "%(asctime)s %(levelname)s %(name)s %(message)s"},
    },
    "handlers": {
        "consola": {"class": "logging.StreamHandler", "formatter": "breu"},
    },
    "loggers": {
        "tallers": {"handlers": ["consola"], "level": "INFO", "propagate": False},
    },
}
```

Amb nivell `INFO`, es registren `INFO` i nivells superiors. Dins d’un `except` que captura una errada tècnica, `logger.exception(...)` registra també la traça de l’excepció. [Configurar els logs de Django](https://docs.djangoproject.com/en/5.2/howto/logging/)

### Consultar els logs mentre reproduïxes un error

| On escriu l’aplicació? | Com es consulta? |
| --- | --- |
| Laravel escriu en el fitxer del canal `single`. | `tail -n 80 -f storage/logs/laravel.log` des de l’arrel del projecte. |
| Laravel en Docker escriu al fitxer dins del contenidor. | `docker compose exec laravel.test tail -n 80 -f storage/logs/laravel.log`, si `laravel.test` és el nom del servici. |
| Django usa el *handler* de consola, o Laravel té `LOG_CHANNEL=stderr`. | `docker compose logs -f --tail=80 web`, si el servici es diu `web`. |

`docker compose ps` ajuda a identificar el nom del servici. `docker compose logs` mostra l’eixida que el contenidor escriu a la consola. Si l’aplicació escriu en un fitxer, consulta eixe fitxer. [Consultar l’eixida dels servicis de Docker Compose](https://docs.docker.com/reference/cli/docker/compose/logs/)

Per investigar una inscripció que falla, deixa el log obert i repetix una sola petició amb dades de prova. Anota el codi HTTP i busca l’entrada del mateix moment i taller. Si el log diu que el taller està complet, confirma el recompte de places. Si mostra una excepció, llig el tipus d’error i la primera línia de la traça que apunta al codi del projecte.

### Comprovar un log en una prova

Si una entrada de log forma part del resultat esperat, es pot comprovar. Per exemple, prepara un taller sense places i envia la petició amb una persona autenticada. En Laravel, `Log::spy()` permet observar les crides al logger:

```php
// Dins d’una prova HTTP amb Illuminate\Support\Facades\Log importat
Log::spy();
$this->actingAs($participant)->post($urlInscripcio);

Log::shouldHaveReceived('warning')->with(
    'Inscripció denegada per falta de places',
    ['taller_id' => $taller->id],
)->once();
```

En Django, `assertLogs()` captura les entrades del logger indicat durant l’acció:

```python
self.client.force_login(participant)
with self.assertLogs("tallers.views", level="WARNING") as registre:
    self.client.post(url_inscripcio)

self.assertEqual(len(registre.records), 1)
self.assertIn(f"taller_id={taller.pk}", registre.records[0].getMessage())
```

La mateixa prova ha de comprovar també l’error que rep la persona i que no s’ha creat cap inscripció. El log documenta la causa del rebuig i les assercions de BBDD comproven el resultat.
