# Orientació R3M7. Localització i regressió

Localitzar un flux és separar els textos que veu la persona usuària del codi
que valida, calcula o guarda les dades. R3M7 et demana dos idiomes a elecció
per al mateix recorregut. Pots reaprofitar l’idioma original i afegir el segon.

## Acota el recorregut

Tria una acció curta que ja funcione, com publicar un recurs o registrar una
reserva. Anota què es veu quan obris el formulari, quan envies una dada
invàlida i quan l’operació funciona. Trasllada als catàlegs el títol, les
etiquetes, els botons, almenys un error i la confirmació. Mantín els codis de
domini i les dades que escriu la persona usuària amb el seu valor original.
Tria un mecanisme que es puga documentar i repetir. Una configuració o un
paràmetre documentat és suficient.

## Laravel

- Crea un catàleg per idioma en `lang/<idioma>/`, amb les mateixes claus.
  Per exemple, usa `__('reserves.confirmada')` per mostrar la confirmació.
- Usa el mateix mecanisme en Blade i en els missatges de validació de la
  `FormRequest`. Si selecciones l’idioma per petició, activa’l abans de
  validar i conserva’l en enviar el formulari i tornar a mostrar l’error.
- En La Roda, compara el formulari d’alta amb `?lang=ca` i `?lang=es`.
  Després torna a l’URL habitual i comprova que la sessió recorda la tria. El
  [cas documentat en la branca docent](https://github.com/batoi-dwes-2026/microreptes-c-igomis/blob/r3m7/docs/r3m7.md#alta-dun-servici-en-dos-idiomes)
  enllaça els catàlegs, el middleware i les proves.

[Documentació oficial de localització en Laravel](https://laravel.com/docs/13.x/localization)

## Django

- Declara els idiomes i activa el mecanisme de selecció del projecte. Amb
  `LocaleMiddleware` i sense una preferència prèvia, el client de proves pot
  enviar un `Accept-Language` diferent per a cada cas.
- Carrega `i18n` i marca els textos amb `{% translate %}` en plantilles.
  Usa `gettext_lazy` en les declaracions de formularis i `gettext` per a
  missatges resolts durant la petició.
- Genera i edita els catàlegs `.po` amb `makemessages`. Compila’ls amb
  `compilemessages` i explica en el README com preparar-los des del clon.

[Documentació oficial de traducció en Django](https://docs.djangoproject.com/en/5.2/topics/i18n/translation/)

## Prova l’idioma i el comportament

Envia la mateixa dada invàlida en cada idioma. Comprova el text concret que
veu la persona usuària i compara l’estat de la BBDD abans i després. Per
exemple, una reserva invàlida deixa el recompte de reserves igual en els dos
casos. Després mostra una confirmació d’èxit en cada idioma en la prova o en
la demo. Si el projecte té una suite, torna a executar-la amb la prova nova.

En el clon net, guarda l’identificador del commit provat, les ordres que has
executat i els resultats de la prova localitzada i de la regressió general.
Enllaça l’evidència des del README. Consulta l’[enunciat d’R3M7](../../02_reptes/repte_03/r3m7.md)
i la seua [rúbrica](../../03_com_s_avalua/rubriques/r3m7.md).
