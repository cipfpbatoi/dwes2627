# API de l’hort escolar amb Laravel

Seguix el [contracte comú de l’API](api_hort_escolar.md). Els exemples usen Laravel 13, Eloquent i Sanctum. El catàleg llig la mateixa base de dades que l’aplicació web i el registre de regs usa els mateixos models.

## Prepara les dades i les rutes

Els fragments assumixen estos models amb clau primària `id` i les taules ja migrades. Si uses altres noms, adapta tant els exemples com les proves.

| Model | Taula i camps que usa l’exemple |
|---|---|
| `User` | `users`, amb comptes de prova. |
| `Parcella` | `parcelles`, amb `nom` i una clau forana `responsable_id` a `users`. |
| `Reg` | `regs`, amb `litres` enter i les claus foranes `parcella_id` a `parcelles` i `usuari_id` a `users`. |

Si uses eixos noms de taula, indica’ls explícitament en els models amb `protected $table = 'parcelles';` i `protected $table = 'regs';`. L’exemple pressuposa els camps habituals `created_at` i `updated_at` en les dues taules. Carrega una parcel·la assignada a un usuari de prova i crea també un segon usuari.

Si l’aplicació encara no té activades les rutes d’API, executa estes ordres des de l’arrel Laravel. Revisa primer si el projecte ja té `routes/api.php` i Sanctum configurats. [Documentació de Laravel Sanctum](https://laravel.com/docs/13.x/sanctum#installation)

```bash
php artisan install:api
php artisan migrate
```

En `routes/api.php`, declara les rutes dins del prefix `v1`. Laravel ja hi anteposa `/api`. Pots incorporar primer el `GET` i afegir el `POST` quan tingues preparada la policy.

```php
<?php

use App\Http\Controllers\Api\AuthController;
use App\Http\Controllers\Api\HortController;
use Illuminate\Support\Facades\Route;

Route::prefix('v1')->group(function (): void {
    Route::post('/login', [AuthController::class, 'login']);
    Route::post('/logout', [AuthController::class, 'logout'])
        ->middleware('auth:sanctum');
    Route::get('/parcelles', [HortController::class, 'index']);
    Route::post('/parcelles/{id}/regs', [HortController::class, 'store'])
        ->whereNumber('id')
        ->middleware('auth:sanctum');
});
```

Executa `php artisan route:list --path=api/v1` per comprovar els mètodes, les URL i el controlador registrat.

## Primer pas: resposta manual sense API Resources

Per entendre el recorregut abans d’afegir una capa nova, pots començar construint l’array de resposta dins del controlador. Esta versió és vàlida per al primer endpoint i deixa visible la transformació entre el model i el JSON:

```php
public function index(): JsonResponse
{
    $parcelles = Parcella::query()
        ->orderBy('id')
        ->get(['id', 'nom'])
        ->map(fn (Parcella $parcella): array => [
            'id' => (int) $parcella->id,
            'nom' => $parcella->nom,
        ]);

    return response()->json(['data' => $parcelles]);
}
```

En crear el reg, pots retornar també l’array manualment i fixar el `201`:

```php
return response()->json([
    'data' => [
        'id' => (int) $reg->id,
        'parcella_id' => (int) $reg->parcella_id,
        'litres' => (int) $reg->litres,
    ],
], 201);
```

Esta opció és útil com a introducció o en una resposta puntual. El risc apareix quan repetixes la mateixa transformació en `store()`, `update()` i altres controladors: és fàcil oblidar un camp, canviar-ne el nom o exposar informació interna. Quan el contracte ja funciona, fes el segon pas i centralitza la representació en API Resources. No mantingues les dues implementacions alhora: tria la resposta manual o la resposta amb Resource per a cada mètode.

## Segon pas: serialització amb API Resources

Un *API Resource* separa el model intern de la representació JSON pública. Així evites retornar accidentalment camps com `responsable_id`, `usuari_id` o les marques de temps, i reutilitzes la mateixa forma de resposta en diferents controladors. La [demo executable](https://github.com/cipfpbatoi/api-hort-escolar/tree/main/laravel) usa esta versió final. Genera els dos recursos de l'exemple:

```bash
php artisan make:resource ParcellaResource
php artisan make:resource RegResource
```

Defineix `app/Http/Resources/ParcellaResource.php` amb els camps públics del catàleg:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class ParcellaResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => (int) $this->id,
            'nom' => $this->nom,
        ];
    }
}
```

Defineix `app/Http/Resources/RegResource.php` per a la resposta d'un reg:

```php
<?php

namespace App\Http\Resources;

use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\JsonResource;

class RegResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => (int) $this->id,
            'parcella_id' => (int) $this->parcella_id,
            'litres' => (int) $this->litres,
        ];
    }
}
```

`ParcellaResource::collection(...)` envolta la llista en `data` i `new RegResource(...)` fa el mateix amb un element. Per tant, les respostes continuen complint el [contracte comú](api_hort_escolar.md#el-contracte-de-lhort) sense construir els arrays a mà. Si necessites metadades o paginació, pots crear també una classe `ResourceCollection`, però no és necessària per a este exemple. [API Resources de Laravel](https://laravel.com/docs/13.x/eloquent-resources)

## Controlador i consulta

Crea `app/Http/Controllers/Api/HortController.php` amb el controlador següent. El mètode `index()` llig i ordena les parcel·les, i els Resources decidixen els camps publicats.

```php
<?php

namespace App\Http\Controllers\Api;

use App\Http\Resources\ParcellaResource;
use App\Http\Resources\RegResource;
use App\Models\Parcella;
use App\Models\Reg;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;
use Illuminate\Support\Facades\Gate;

class HortController
{
    public function index(): AnonymousResourceCollection
    {
        $parcelles = Parcella::query()
            ->orderBy('id')
            ->get(['id', 'nom']);

        return ParcellaResource::collection($parcelles);
    }

    public function store(Request $request, int $id): JsonResponse
    {
        $parcella = Parcella::query()->findOrFail($id);
        Gate::authorize('gestionarRegs', $parcella);

        $dades = $request->validate([
            'litres' => ['bail', 'required', 'integer:strict', 'between:1,100'],
        ]);

        $reg = new Reg();
        $reg->parcella_id = $parcella->id;
        $reg->usuari_id = $request->user()->id;
        $reg->litres = $dades['litres'];
        $reg->save();

        return (new RegResource($reg))
            ->response()
            ->setStatusCode(201);
    }
}
```

Amb una petició JSON, `integer:strict` admet `12` com a enter i detecta `"12"` com a text. El controlador assigna les claus foranes a partir de la parcel·la recuperada i de l’usuari autenticat. Si el teu projecte ja té un servei per registrar l’operació, crida’l en el punt on l’exemple guarda el model. [Validació de Laravel](https://laravel.com/docs/13.x/validation#rule-integer)

## Autenticació amb Sanctum i permisos amb una policy

Importa `Laravel\Sanctum\HasApiTokens` i incorpora `use HasApiTokens;` dins del teu model `User`. El middleware `auth:sanctum` identifica l’usuari a partir de la credencial de la petició. La policy decidix si eixe usuari pot registrar un reg en la parcel·la concreta. Defineix-la en `app/Policies/ParcellaPolicy.php`, on Laravel la detecta amb els noms i directoris convencionals.

Perquè un client puga obtindre i revocar la seua credencial sense accedir al terminal, crea `app/Http/Controllers/Api/AuthController.php`. El login valida l’entrada, comprova el hash de la contrasenya i retorna el token només una vegada. El logout elimina el token que autentica la petició actual:

```php
<?php

namespace App\Http\Controllers\Api;

use App\Models\User;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Illuminate\Support\Facades\Hash;

class AuthController
{
    public function login(Request $request): JsonResponse
    {
        $dades = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required', 'string'],
        ]);

        $usuari = User::query()->where('email', $dades['email'])->first();
        if (! $usuari || ! Hash::check($dades['password'], $usuari->password)) {
            return response()->json(['message' => 'Credencials incorrectes.'], 401);
        }

        $usuari->tokens()->where('name', 'hort-login')->delete();
        $token = $usuari->createToken('hort-login')->plainTextToken;

        return response()->json([
            'data' => ['token' => $token, 'token_type' => 'Bearer'],
        ]);
    }

    public function logout(Request $request): Response
    {
        $request->user()->currentAccessToken()->delete();

        return response()->noContent();
    }
}
```

En una aplicació real, aplica límit d’intents al login, usa HTTPS i no guardes contrasenyes conegudes al repositori. En la demo local pots entrar amb `responsable@example.test` o `altre@example.test` i la contrasenya `hort-demo-2026`.

```php
<?php

namespace App\Policies;

use App\Models\Parcella;
use App\Models\User;

class ParcellaPolicy
{
    public function gestionarRegs(User $user, Parcella $parcella): bool
    {
        return (int) $parcella->responsable_id === (int) $user->id;
    }
}
```

Si encara no vols implementar l’endpoint de login, pots començar generant una credencial manual per a un compte de prova existent. Entra amb `php artisan tinker` i repetix l’operació per al segon compte.

```php
$usuari = \App\Models\User::where('email', 'responsable@example.test')->firstOrFail();
$usuari->createToken('hort-demo')->plainTextToken;
```

Guarda el valor retornat com a variable de la sessió de proves. Este mecanisme manual és una introducció o alternativa local; el flux complet usa `POST /api/v1/login` i `POST /api/v1/logout`. Pots revocar les credencials manuals amb `$usuari->tokens()->where('name', 'hort-demo')->delete();`. En les peticions envia `Accept: application/json` perquè Laravel renderitze els errors com a JSON. Si vols garantir JSON en els errors de totes les rutes d’API encara que falte la capçalera, configura `shouldRenderJsonWhen` per al prefix `api/*` en el bloc `withExceptions` de `bootstrap/app.php`. [Gestió d’errors de Laravel](https://laravel.com/docs/13.x/errors#rendering-exceptions-as-json)

## Ampliació opcional: actualitzar i eliminar un reg

Esta ampliació mostra els altres dos mètodes habituals d'un CRUD, però **no forma part del mínim de l'exemple de l'hort**. Afig-la només si editar i eliminar té sentit en el teu producte i incorpora les operacions al teu OpenAPI i a les proves.

L'exemple usa `PATCH` perquè només canvia els litres, no substituïx tota la representació del reg. Un `PUT` seria més adequat si el client enviara tots els camps editables per reemplaçar l'estat complet. Les dues operacions treballen sobre un reg concret de la parcel·la i exigixen que l'usuari autenticat en siga responsable.

| Petició | Entrada | Resposta correcta | Errors previstos |
|---|---|---|---|
| `PATCH /api/v1/parcelles/{parcellaId}/regs/{regId}` | JSON amb `litres`, enter de l'1 al 100 | `200` amb el reg actualitzat dins de `data` | `401`, `403`, `404`, `422` |
| `DELETE /api/v1/parcelles/{parcellaId}/regs/{regId}` | Cap | `204` sense cos | `401`, `403`, `404` |

Afig estes rutes dins del grup amb prefix `v1` de `routes/api.php`:

```php
Route::patch('/parcelles/{parcellaId}/regs/{regId}', [HortController::class, 'update'])
    ->whereNumber('parcellaId')
    ->whereNumber('regId')
    ->middleware('auth:sanctum');

Route::delete('/parcelles/{parcellaId}/regs/{regId}', [HortController::class, 'destroy'])
    ->whereNumber('parcellaId')
    ->whereNumber('regId')
    ->middleware('auth:sanctum');
```

Importa `Illuminate\Http\Response` en `HortController` i afig els dos mètodes següents. La consulta de `Reg` inclou `parcella_id`: així un reg d'una altra parcel·la no es pot modificar canviant només l'URL.

```php
public function update(
    Request $request,
    int $parcellaId,
    int $regId,
): RegResource
{
    $parcella = Parcella::query()->findOrFail($parcellaId);
    Gate::authorize('gestionarRegs', $parcella);

    $reg = Reg::query()
        ->where('parcella_id', $parcella->id)
        ->findOrFail($regId);

    $dades = $request->validate([
        'litres' => ['bail', 'required', 'integer:strict', 'between:1,100'],
    ]);

    $reg->litres = $dades['litres'];
    $reg->save();

    return new RegResource($reg);
}

public function destroy(int $parcellaId, int $regId): Response
{
    $parcella = Parcella::query()->findOrFail($parcellaId);
    Gate::authorize('gestionarRegs', $parcella);

    $reg = Reg::query()
        ->where('parcella_id', $parcella->id)
        ->findOrFail($regId);

    $reg->delete();

    return response()->noContent();
}
```

Pots comprovar les dues operacions amb una credencial de prova. Substituïx `21` per l'identificador retornat en crear el reg:

```bash
BASE_URL=http://127.0.0.1:8000
PARCELLA_ID=3
REG_ID=21
URL_REG="$BASE_URL/api/v1/parcelles/$PARCELLA_ID/regs/$REG_ID"

# Actualització parcial: 200 amb data
curl -sS -i -X PATCH "$URL_REG" \
  -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $TOKEN_RESPONSABLE" \
  -d '{"litres":18}'

# Eliminació: 204 sense cos
curl -sS -i -X DELETE "$URL_REG" \
  -H 'Accept: application/json' \
  -H "Authorization: Bearer $TOKEN_RESPONSABLE"
```

En les proves automatitzades, comprova `assertOk()` i `assertDatabaseHas(...)` després del `PATCH`; per al `DELETE`, comprova `assertNoContent()` i `assertDatabaseMissing(...)`. Repetix també els casos `401`, `403`, `404` i, per a l'actualització, `422`.

## Consum, proves i documentació

Pots generar l’OpenAPI del projecte amb Scramble i llegir-lo en `/docs/api` des del navegador. [Com instal·lar i usar Scramble](documentar_api_openapi.md#laravel-amb-scramble)

### Què llig Scramble en el controlador

En `store(Request $request, int $id)`, Laravel injecta l’objecte `Illuminate\Http\Request` de la petició i passa el valor d’`{id}` que ha llegit de la ruta. Si el client envia `POST /api/v1/parcelles/3/regs` amb `{"litres":12}`, el `3` arriba com a `$id` i el `12` forma part del cos de la petició. [Peticions i paràmetres de ruta en Laravel](https://laravel.com/docs/13.x/requests#dependency-injection-route-parameters)

En l’exemple, les regles estan escrites dins del mètode. Laravel les aplica quan executa `$request->validate(...)` i Scramble les llig quan genera la documentació.

```php
$dades = $request->validate([
    'litres' => ['bail', 'required', 'integer:strict', 'between:1,100'],
]);
```

| Què veus en OpenAPI | D’on ix en el codi |
|---|---|
| Paràmetre `id` en la ruta | El segment `{id}` de la ruta i el tipus `int $id` de `store()`. |
| Camp `litres` en el cos JSON | La clau `litres` de `validate()` i les regles que la fan obligatòria, entera i limitada de l’1 al 100. |
| Autenticació Bearer | El middleware `auth:sanctum` i l’estratègia d’autenticació activada en el Scramble de la demo. |

Si més avant extragueres la validació a una classe pròpia, com `StoreRegRequest extends FormRequest`, la signatura rebria `StoreRegRequest $request` i Scramble llegiria el mètode `rules()` d’eixa classe. Les dues formes permeten generar la documentació del cos. Els camps que veus en la pantalla de prova del visor es generen a partir de l’OpenAPI. [Com llig les entrades Scramble](https://scramble.dedoc.co/usage/request) · [Autenticació en Scramble](https://scramble.dedoc.co/usage/authentication)

### Per a què servix l’atribut Response

La demo usa l’atribut PHP `Dedoc\Scramble\Attributes\Response` damunt del mètode `store()` per descriure les respostes en OpenAPI. Pots posar-ne un per a cada codi d’estat.

```php
#[Response(201, 'Reg creat.', type: 'array{data: array{id: int, parcella_id: int, litres: int}}')]
#[Response(403, 'La persona autenticada no té permís.', type: 'array{message: string}')]
```

Cada atribut indica el **codi d’estat**, la **descripció** i l’**estructura del JSON**. En el `201`, `type` descriu un objecte `data` amb tres enters. En el `403` descriu un objecte amb el text `message`. El comportament real el determina el codi del controlador. La resposta de `RegResource` fixa el `201` amb `setStatusCode(201)` i `Gate::authorize(...)` pot provocar el `403`. [Com documentar respostes en Scramble](https://scramble.dedoc.co/usage/response#responses)

### Comprova l’OpenAPI i les respostes

En la demo, desplega el `POST` en [el visor de Scramble](http://127.0.0.1:8087/docs/api). Busca `id` en els paràmetres de ruta, `litres` en el cos i els codis `201` i `403` en les respostes. Pots contrastar el document generat amb les [peticions del guió de classe](demo_api_hort_escolar.md).

Arranca el projecte i seguix les [peticions de consum](api_hort_escolar.md#consum-de-lapi). Contrasta el resultat amb l’[especificació OpenAPI](openapi-hort-escolar.yaml). Per automatitzar els casos de creació, guarda este exemple en `tests/Feature/HortApiTest.php`. La prova genera credencials reals de Sanctum per comprovar també la capçalera `Authorization`. Executa-la amb `php artisan test --filter=HortApiTest` sobre la base de dades de proves.

```php
<?php

namespace Tests\Feature;

use App\Models\Parcella;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class HortApiTest extends TestCase
{
    use RefreshDatabase;

    public function test_la_persona_responsable_pot_registrar_un_reg(): void
    {
        $responsable = User::factory()->create();
        $parcella = $this->creaParcella($responsable);
        $token = $responsable->createToken('prova')->plainTextToken;

        $resposta = $this->withToken($token)
            ->postJson("/api/v1/parcelles/{$parcella->id}/regs", ['litres' => 12])
            ->assertCreated()
            ->assertJsonPath('data.parcella_id', $parcella->id)
            ->assertJsonPath('data.litres', 12);

        $this->assertDatabaseHas('regs', [
            'id' => $resposta->json('data.id'),
            'parcella_id' => $parcella->id,
            'usuari_id' => $responsable->id,
            'litres' => 12,
        ]);
    }

    public function test_un_altre_usuari_no_pot_registrar_un_reg(): void
    {
        $parcella = $this->creaParcella(User::factory()->create());
        $token = User::factory()->create()->createToken('prova')->plainTextToken;

        $this->withToken($token)
            ->postJson("/api/v1/parcelles/{$parcella->id}/regs", ['litres' => 12])
            ->assertForbidden();

        $this->assertDatabaseCount('regs', 0);
    }

    private function creaParcella(User $responsable): Parcella
    {
        $parcella = new Parcella();
        $parcella->nom = 'Aromàtiques';
        $parcella->responsable_id = $responsable->id;
        $parcella->save();

        return $parcella;
    }
}
```

Completa la cobertura amb `getJson()` per a les dades del catàleg, `assertUnauthorized()` sense token, `assertNotFound()` amb un identificador absent i `assertUnprocessable()` amb `assertJsonValidationErrors('litres')` per a l’entrada incorrecta. Comprova l’absència de files noves després de cada error. [Proves HTTP de Laravel](https://laravel.com/docs/13.x/http-tests)
