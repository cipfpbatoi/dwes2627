# Preguntes de pràctica per al control de R3

Repassa els conceptes d’R3M1 a R3M7 amb les preguntes del teu framework. Tria [Laravel](#laravel) o [Django](#django) i respon amb el teu projecte obert. Explica cada resposta amb les teues paraules i busca al codi una peça que t’ajude a justificar-la.

Al control trobaràs preguntes noves sobre el teu projecte, relacionades amb estos mateixos conceptes.

## Laravel

1. **Ruta, controlador i vista.** En un catàleg d’exposicions vols canviar l’adreça d’una pàgina i el títol que s’hi mostra. En quin fitxer faries cada canvi? Quina faena fa el controlador entre els dos?
2. **Arrancada i dades inicials.** En una còpia nova, el servidor respon però el catàleg està buit. Què comprovaries en la configuració de la base de dades? Com distingiries si falten les taules o només les dades de prova?
3. **Relacions.** Cada instrument pertany a una família. Què et permet consultar la relació en Eloquent? Què garantix la clau forana a la base de dades?
4. **HTTP i formularis.** Una fitxa permet consultar un instrument, corregir-ne el nom i eliminar-lo. Quin mètode HTTP correspon a cada acció? Per a què servixen `@method` i `@csrf` als formularis Blade?
5. **Validació i resposta.** Un formulari rep un aforament negatiu. On el validaries i què hauria de veure l’usuari? Si l’alta és correcta, per què sol interessar redirigir abans de mostrar la confirmació?
6. **Components.** Tres pàgines mostren la mateixa targeta d’exposició. Quina part extrauries a un component Blade i quines dades li passaries?
7. **Autenticació i permisos.** Tota la plantilla pot entrar a la intranet, però només manteniment pot donar de baixa un equip. Quina decisió correspon al middleware i quina a una `Policy`?
8. **Transaccions.** Traslladar un instrument implica canviar-li l’aula i registrar el trasllat. Si falla la segona escriptura, què hauria de passar amb la primera? Com ho comprovaries?
9. **Esdeveniments i correu.** Quan es publica una exposició, s’avisa l’equip de premsa. Explica què fan l’esdeveniment, el *listener* i el *mailable*. En quin moment hauria d’eixir el correu si la publicació es guarda dins d’una transacció?
10. **Proves.** La prova d’edició passa perquè la pàgina respon, però el títol continua igual. Què afegiries a la prova per detectar el problema?
11. **R3M7. Clon net i regressió.** Una altra persona clona el repositori i ha de poder repetir la teua demostració seguint el README. Quins passos hi documentaries? Quines comprovacions guardaries com a evidència que els dos fluxos funcionen, que es manté la protecció i que el correu ix quan toca?

## Django

1. **URL, vista i plantilla.** En una web de tallers vols canviar l’adreça del calendari i el text que es mostra. En quins fitxers ho faries? Quines dades podria passar la vista a la plantilla?
2. **Arrancada i dades inicials.** En una còpia nova, Django arranca però el llistat falla o apareix buit. Com comprovaries si el problema és la connexió, les migracions o la càrrega de dades de prova?
3. **Relacions.** Cada activitat d’un museu pertany a una sala. Què representa la `ForeignKey`? Quina diferència hi ha entre impedir que s’elimine una sala amb activitats i eliminar també les activitats associades?
4. **HTTP i formularis.** Una vista d’edició rep `GET` i `POST`. Què ha de fer en cada cas? Per a què servix `{% csrf_token %}`?
5. **Validació i resposta.** Un formulari rep una hora de fi anterior a la d’inici. On comprovaries els dos camps i què mostraries si falla? Després d’un guardat correcte, què aporta redirigir?
6. **Plantilles reutilitzables.** La fitxa d’una activitat apareix al calendari i a la portada. Què extrauries a una plantilla parcial i quines dades li passaries amb `{% include %}`?
7. **Autenticació i permisos.** Una persona ha iniciat sessió, però només el seu departament pot validar la sol·licitud. Què resol `login_required` i on comprovaries el departament?
8. **Transaccions.** En inscriure algú en un taller es crea la inscripció i es reduïxen les places lliures. Què passaria si una escriptura falla? Què garantix `transaction.atomic()`?
9. **Correu després del guardat.** En aprovar una activitat, s’avisa la persona responsable. Quina diferència hi ha entre enviar el correu durant el guardat i programar-lo amb `transaction.on_commit()`?
10. **Proves.** Una prova comprova que el formulari invàlid mostra un error. Què afegiries per detectar si, malgrat l’error, s’ha creat una fila?
11. **R3M7. Clon net i regressió.** El projecte funciona al teu ordinador, però vols demostrar que una altra persona el pot executar amb les instruccions del README. Quins passos seguiries amb una base de dades nova? Quins resultats guardaries per demostrar que es mantenen els dos fluxos, les denegacions i el correu?
