# API de l’hort escolar amb Django

Seguix el [contracte comú de l’API](api_hort_escolar.md). Els exemples usen Django 5.2 i Django REST framework (DRF). Una vista consulta l’ORM, un *serializer* definix què es publica o valida i la vista retorna la resposta HTTP.

## Prepara les dades i les rutes

Els fragments assumixen una aplicació `hort` amb els models migrats i el model d’usuari estàndard del projecte. Si els noms diferixen, adapta els imports, els camps i la preparació de les proves.

| Model | Camps que usa l’exemple |
|---|---|
| `Parcella` | `id`, `nom` i `responsable`, una `ForeignKey` a l’usuari. |
| `Reg` | `id`, `litres` enter, `parcella` i `usuari`, les dues claus foranes. |

Partix d’una parcel·la assignada a un usuari de prova i crea també un segon usuari. Afig `djangorestframework` a les dependències del projecte. Instal·la’l en el teu entorn virtual i afig `"rest_framework"` i `"rest_framework.authtoken"` a `INSTALLED_APPS` abans d’executar la migració. [Autenticació per token en Django REST framework](https://www.django-rest-framework.org/api-guide/authentication/#tokenauthentication)

```bash
python -m pip install djangorestframework
python manage.py migrate
```

En l’`urls.py` del projecte, importa `include` i `path` de `django.urls` i afig `path("api/v1/", include("hort.urls_api"))` a `urlpatterns`. En `hort/urls_api.py`, declara les rutes. Pots incorporar primer el catàleg i afegir el registre de regs quan tingues preparada la comprovació de permisos.

```python
from django.urls import path

from . import views_api

urlpatterns = [
    path("login", views_api.login),
    path("logout", views_api.logout),
    path("parcelles", views_api.cataleg),
    path("parcelles/<int:parcella_id>/regs", views_api.registrar_reg),
]
```

## Vistes, ORM i serializers

En `hort/serializers.py`, declara quins camps es publiquen i com es valida l’entrada. `ParcellaSerializer` limita el catàleg als camps públics. `RegEntradaSerializer` accepta els litres dins de l’interval i usa un camp estricte per poder distingir l’enter JSON `12` del text `"12"` i d’un booleà. [Camps de serializers de DRF](https://www.django-rest-framework.org/api-guide/fields/#integerfield)

```python
from rest_framework import serializers

from .models import Parcella


class LoginEntradaSerializer(serializers.Serializer):
    email = serializers.EmailField()
    password = serializers.CharField(write_only=True)


class ParcellaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Parcella
        fields = ("id", "nom")


class EnterJSON(serializers.IntegerField):
    def to_internal_value(self, data):
        if type(data) is not int:
            self.fail("invalid")
        return super().to_internal_value(data)


class RegEntradaSerializer(serializers.Serializer):
    litres = EnterJSON(min_value=1, max_value=100)


class RegPublicSerializer(serializers.Serializer):
    id = serializers.IntegerField()
    parcella_id = serializers.IntegerField()
    litres = serializers.IntegerField()
```

En `hort/views_api.py`, prepara el catàleg i la creació. `@api_view` determina quins mètodes HTTP admet cada vista. Les declaracions d’entrada, d’eixida i d’accés van davall d’eixe decorador. [Vistes de Django REST framework](https://www.django-rest-framework.org/api-guide/views/#api-policy-decorators)

```python
from django.shortcuts import get_object_or_404
from rest_framework.authentication import TokenAuthentication
from rest_framework.decorators import (
    api_view,
    authentication_classes,
    parser_classes,
    permission_classes,
    renderer_classes,
)
from rest_framework.exceptions import PermissionDenied
from rest_framework.parsers import JSONParser
from rest_framework.permissions import AllowAny, IsAuthenticated
from rest_framework.renderers import JSONRenderer
from rest_framework.response import Response

from .models import Parcella, Reg
from .serializers import ParcellaSerializer, RegEntradaSerializer, RegPublicSerializer


class BearerAuthentication(TokenAuthentication):
    keyword = "Bearer"


@api_view(["GET"])
@authentication_classes([])
@permission_classes([AllowAny])
@renderer_classes([JSONRenderer])
def cataleg(request):
    parcelles = Parcella.objects.order_by("id")
    return Response({"data": ParcellaSerializer(parcelles, many=True).data})


@api_view(["POST"])
@authentication_classes([BearerAuthentication])
@permission_classes([IsAuthenticated])
@parser_classes([JSONParser])
@renderer_classes([JSONRenderer])
def registrar_reg(request, parcella_id):
    parcella = get_object_or_404(Parcella, pk=parcella_id)
    if parcella.responsable_id != request.user.pk:
        raise PermissionDenied("Només la persona responsable pot registrar un reg.")

    entrada = RegEntradaSerializer(data=request.data)
    if not entrada.is_valid():
        return Response({"errors": entrada.errors}, status=422)

    reg = Reg.objects.create(
        parcella=parcella,
        usuari=request.user,
        litres=entrada.validated_data["litres"],
    )
    return Response(
        {"data": RegPublicSerializer(reg).data},
        status=201,
    )
```

La vista construïx el `422` de manera explícita per seguir el contracte del cas. La resposta de validació habitual de DRF amb `is_valid(raise_exception=True)` usa `400`. Si el teu projecte ja té un servei per registrar l’operació, pots invocar-lo en lloc de crear el model directament amb l’ORM.

## Autenticació per token i permisos sobre la parcel·la

`BearerAuthentication` canvia el prefix de capçalera que espera `TokenAuthentication` de `Token` a `Bearer`. `IsAuthenticated` exigix una identitat vàlida i la comparació amb `responsable_id` comprova el permís sobre la parcel·la. Una credencial vàlida pertanyent al segon usuari arriba a la comprovació de permís i obté `403`. [Respostes 401 i 403 en DRF](https://www.django-rest-framework.org/api-guide/authentication/#unauthorized-and-forbidden-responses)

Per oferir el mateix flux a qualsevol client, importa `get_user_model`, `Token` i `LoginEntradaSerializer` en `hort/views_api.py` i afig estes vistes. El login no exigix autenticació; el logout sí i elimina el token actual:

```python
from django.contrib.auth import get_user_model
from rest_framework.authtoken.models import Token


@api_view(["POST"])
@authentication_classes([])
@permission_classes([AllowAny])
@parser_classes([JSONParser])
@renderer_classes([JSONRenderer])
def login(request):
    entrada = LoginEntradaSerializer(data=request.data)
    if not entrada.is_valid():
        return Response({"errors": entrada.errors}, status=422)

    usuari = get_user_model().objects.filter(
        email=entrada.validated_data["email"]
    ).first()
    if usuari is None or not usuari.check_password(
        entrada.validated_data["password"]
    ):
        return Response({"detail": "Credencials incorrectes."}, status=401)

    token, _ = Token.objects.get_or_create(user=usuari)
    return Response({"data": {"token": token.key, "token_type": "Bearer"}})


@api_view(["POST"])
@authentication_classes([BearerAuthentication])
@permission_classes([IsAuthenticated])
@renderer_classes([JSONRenderer])
def logout(request):
    request.auth.delete()
    return Response(status=204)
```

En una aplicació real, aplica límit d’intents al login, usa HTTPS i no guardes contrasenyes conegudes al repositori. En la demo local pots entrar amb `responsable@example.test` o `altre@example.test` i la contrasenya `hort-demo-2026`.

Si encara no vols implementar l’endpoint de login, pots començar generant les credencials manualment per als dos comptes existents. Adapta els noms als de les dades de prova.

```bash
python manage.py drf_create_token responsable
python manage.py drf_create_token altre
```

Carrega els valors en l’entorn de proves. Este mecanisme manual és una introducció o alternativa local; el flux complet usa `POST /api/v1/login` i `POST /api/v1/logout`. Si has de regenerar una credencial manual, usa `python manage.py drf_create_token -r responsable`. Les vistes web del projecte poden conservar el seu flux de sessió i CSRF.

## Ampliació opcional: actualitzar i eliminar un reg

Esta ampliació implementa el mateix contracte opcional que l’[exemple Laravel](api_laravel.md#ampliacio-opcional-actualitzar-i-eliminar-un-reg). `PATCH` modifica només els litres i retorna el reg actualitzat amb `200`; `DELETE` l’elimina i retorna `204` sense cos. No forma part del mínim de l’exemple de l’hort.

Afig la ruta del reg concret a `hort/urls_api.py`:

```python
urlpatterns = [
    path("login", views_api.login),
    path("logout", views_api.logout),
    path("parcelles", views_api.cataleg),
    path("parcelles/<int:parcella_id>/regs", views_api.registrar_reg),
    path(
        "parcelles/<int:parcella_id>/regs/<int:reg_id>",
        views_api.gestionar_reg,
    ),
]
```

En `hort/views_api.py`, afig la vista següent. Reutilitza `RegEntradaSerializer` per validar el `PATCH` i `RegPublicSerializer` per mantindre la mateixa resposta pública que en el `POST`:

```python
@api_view(["PATCH", "DELETE"])
@authentication_classes([BearerAuthentication])
@permission_classes([IsAuthenticated])
@parser_classes([JSONParser])
@renderer_classes([JSONRenderer])
def gestionar_reg(request, parcella_id, reg_id):
    parcella = get_object_or_404(Parcella, pk=parcella_id)
    if parcella.responsable_id != request.user.pk:
        raise PermissionDenied("Només la persona responsable pot gestionar els regs.")

    reg = get_object_or_404(Reg, pk=reg_id, parcella=parcella)
    if request.method == "PATCH":
        entrada = RegEntradaSerializer(data=request.data)
        if not entrada.is_valid():
            return Response({"errors": entrada.errors}, status=422)

        reg.litres = entrada.validated_data["litres"]
        reg.save(update_fields=["litres"])
        return Response({"data": RegPublicSerializer(reg).data})

    reg.delete()
    return Response(status=204)
```

Documenta les dues operacions en drf-spectacular amb dos `@extend_schema`, un limitat a `methods=["PATCH"]` i l’altre a `methods=["DELETE"]`. Per defecte, drf-spectacular considera opcionals els camps d’un `PATCH`. Com en este contracte `litres` és l’únic camp editable i una petició buida rep `422`, la demo configura `"COMPONENT_SPLIT_PATCH": False` en `SPECTACULAR_SETTINGS` perquè l’OpenAPI també el marque com a obligatori. Conserva el valor per defecte si el teu `PATCH` admet de veritat un subconjunt opcional de camps.

La [demo executable](https://github.com/cipfpbatoi/api-hort-escolar/tree/main/django) conté els decoradors complets, els casos d’error i una comprovació repetible per als dos mètodes.

Prova el `PATCH` amb `self.client.patch(url_reg, {"litres": 18}, format="json")` i comprova el `200`, la resposta i la base de dades. Després prova el `DELETE` amb `self.client.delete(url_reg)`, comprova el `204` i confirma amb `assertFalse(Reg.objects.filter(pk=reg.pk).exists())` que la fila ja no existix. Afig també els casos `401`, `403`, `404` i `422` que corresponguen.

## Consum, proves i documentació

Pots generar l’OpenAPI amb drf-spectacular i mostrar-lo amb Swagger UI dins del projecte Django. [Com instal·lar drf-spectacular i configurar el visor](documentar_api_openapi.md#django-rest-framework-amb-drf-spectacular)

Arranca el projecte i seguix les [peticions de consum](api_hort_escolar.md#consum-de-lapi). Contrasta el resultat amb l’[especificació OpenAPI](openapi-hort-escolar.yaml). Per automatitzar els casos de creació, guarda estos exemples en `hort/test_api.py` i executa `python manage.py test hort.test_api`. El client de proves envia la capçalera amb un token generat per al compte corresponent. [Proves de Django REST framework](https://www.django-rest-framework.org/api-guide/testing/#apiclient)

```python
from django.contrib.auth import get_user_model
from rest_framework.authtoken.models import Token
from rest_framework.test import APITestCase

from .models import Parcella, Reg


class HortApiTests(APITestCase):
    def setUp(self):
        usuaris = get_user_model().objects
        self.responsable = usuaris.create_user(username="responsable")
        self.altre = usuaris.create_user(username="altre")
        self.parcella = Parcella.objects.create(
            nom="Aromàtiques", responsable=self.responsable
        )
        self.url = f"/api/v1/parcelles/{self.parcella.pk}/regs"

    def autentica(self, usuari):
        token = Token.objects.create(user=usuari)
        self.client.credentials(HTTP_AUTHORIZATION=f"Bearer {token.key}")

    def test_la_persona_responsable_pot_registrar_un_reg(self):
        self.autentica(self.responsable)
        resposta = self.client.post(self.url, {"litres": 12}, format="json")

        self.assertEqual(resposta.status_code, 201)
        dades = resposta.json()["data"]
        self.assertEqual(dades["litres"], 12)
        self.assertEqual(dades["parcella_id"], self.parcella.pk)
        self.assertTrue(Reg.objects.filter(
            pk=dades["id"], parcella=self.parcella, usuari=self.responsable, litres=12
        ).exists())

    def test_un_altre_usuari_no_pot_registrar_un_reg(self):
        self.autentica(self.altre)
        resposta = self.client.post(self.url, {"litres": 12}, format="json")

        self.assertEqual(resposta.status_code, 403)
        self.assertFalse(Reg.objects.exists())
```

Amplia les proves amb `self.client.get("/api/v1/parcelles")` per comprovar el catàleg. Per als altres errors, comprova `401` sense credencial, `404` amb credencial i una parcel·la absent, i `422` amb una entrada incorrecta d’un usuari autoritzat. En l’últim cas comprova el camp `errors.litres` i que la base de dades no tinga cap reg nou.
