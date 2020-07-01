**PID_00272081**

Índex
-----

-   [**Introducció**](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac15)
-   **1. [Configuració del projecte](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab5)**
    -   1.1. [Programari utilitzat](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab5b3)
    -   1.2. [Importació del Survival Shooter](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab5b4)
-   **2. [Disseny de nivell](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab7)**
    -   2.1. [*The UOC Gauntlet*](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab7b3)
    -   2.2. [Creació de la nostra escena de treball
        (*whitebox*)](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab7b4)
    -   2.3. [Modificació de la càmera](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab7b5)
    -   2.4. [Col·locació d\'enemics](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab7b6)
    -   2.5. [Enemics més variats](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab7b7)
-   **3. [*Triggers* i esdeveniments d'*scripting*](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab9)**
    -   3.1. [Portes interactives](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab9b3)
    -   3.2. [Creació de claus](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab9b4)
    -   3.3. [*Power-ups* de salut](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab9b5)
    -   3.4. [Emboscades enemigues](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab9b6)
    -   3.5. [Càrrega de nivells](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aab9b7)
-   **4. [Conclusions i notes sobre el Món Real™](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac11)**
-   **5. [Solucions als reptes](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13)**
    -   5.1. [Repte 01](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13b3)
    -   5.2. [Repte 02](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13b4)
    -   5.3. [Repte 03](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13b5)
    -   5.4. [Repte 04](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13b6)
    -   5.5. [Repte 05](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13b7)
    -   5.6. [Repte 06](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13b8)
    -   5.7. [Repte 07](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/PID_00247900.html#w31aac13b9)

### Introducció

Dissenyar un nivell o escenari per a un joc 2D és una tasca relativament
fàcil; una simple quadrícula d\'una llibreta pot servir com a eina
d\'edició de mapes improvisada en la qual col·locar *tiles* quadre a
quadre i fer un disseny fàcilment traslladable a un joc 2D. En aplicar
una tercera dimensió, el disseny de nivells es complica de manera
exponencial. Diferents altures, angles de càmera i profunditats no es
porten bé amb el paper, i cal buscar solucions alternatives.

En aquest mòdul, repassarem els elements que defineixen la creació de
nivells en un entorn 3D. Ens centrarem a aprendre a fer el nostre
disseny de nivell sobre Unity i a crear *whiteboxes*: dissenys
provisionals que formaran la base per a un futur nivell del nostre joc.

Imatge 1.

![Imatge 1.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_001.jpg)

Tots els conceptes d\'aquest mòdul s\'aniran explicant mitjançant la
implementació en un cas d\'ús real. Utilitzarem un projecte
d\'aprenentatge de Unity, Survival Shooter, i l'adaptarem per
convertir-lo en un nou joc que farà de base per als nostres experiments
com a dissenyadors de nivell. Durant la creació d'aquest *mod*, aniran
sorgint diversos problemes i veurem quines solucions apliquem pas a pas.

Tot el codi utilitzat i qualsevol altre contingut seran aportats en
aquest document o en els materials associats de l\'assignatura. El
repositori amb el projecte complet el podeu trobar a:
[https://github.com/xdavidleon/uoc\_leveldesign\_m3](https://github.com/xDavidLeon/uoc_leveldesign_m3).

Les solucions als reptes són a l\'últim apartat.

### 1. Configuració del projecte

#### 1.1. Programari utilitzat

Per a realitzar aquest mòdul, utilitzarem el següent programari:

-   **Unity 5.6.0**. Una versió anterior també ens servirà, encara que
    potser alguns elements d\'interfície i codi dels exemples poden
    canviar.

-   **Visual Studio Community**. S\'instal·larà automàticament juntament
    amb Unity. MonoDevelop o XCode també haurien de servir.

-   **SourceTree (opcional)**. Sempre recomanem crear un repositori de
    GIT para tots els projectes que fem. SourceTree és una interfície
    gratuïta per gestionar els nostres repositoris de GitHub o similars.

Els exemples i les captures de pantalla inclosos en aquest mòdul han
utilitzat el programari anteriorment descrit en un entorn amb Windows
10. És totalment plausible reproduir aquest mòdul en US X o Linux, i
utilitzant altres eines per a l'edició de codi o control de versions.

### 1.2. Importació del Survival Shooter

El primer que cal fer és crear un nou projecte de Unity en alguna
carpeta del nostre ordinador. En el nostre cas, hem anomenat el projecte
LevelDesign\_M3.

Imatge 2.

![Imatge 2.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_002.jpg)


Una vegada creat el projecte, podem anar a Asset Store (Ctrl + 9) i
buscar el Survival Shooter. Descarreguem el projecte gratuït i
l'importem.

A hores d\'ara, hauríeu de poder jugar al projecte sense problemes
mitjançant el *play* a l\'escena \_Complete-Game.

Imatge 3.

![Imagen 3.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_003.jpg)

Si analitzem Hierarchy, veiem el següent:

Imatge 4.

![Imatge 4.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_004.jpg)

Abans de començar a construir la nostra modificació, hem d\'aprendre amb
quin material comptem. Dediqueu uns minuts a veure en què consisteix
cada *game object* de l\'escena. Tenim la càmera, el jugador,
interfícies, música, etc. Mantindrem tots aquests elements relativament
intactes per al nostre *shooter* personalitzat. Però ja podem preveure
que haurem d'alterar l\'***environment*** (els elements que conformen
l\'escenari) i els ***spawn points*** d\'enemics (que instancien un
tipus específic d\'enemics cada pocs segons) per a començar el nostre
disseny.

### 2. Disseny de nivell

#### 2.1. *The UOC Gauntlet*

Abans de començar a crear els nostres nivells, definirem el joc que
volem prototipar.
[*Gauntlet*](https://en.wikipedia.org/wiki/Gauntlet_(1985_video_game))
va ser una sèrie de videojocs que van ajudar a definir el gènere del
*hack* *and slash* i els *third-person shooters*. Crearem la nostra
pròpia rendició de *Gauntlet* amb Unity, i l'anomenarem *The UOC
Gauntlet*, i ho farem modificant el projecte de Survival Shooter per
definir el *gameplay* i construir diversos nivells. Podeu mirar vídeos
de *Gauntlet* a YouTube a fi d\'obtenir referències i inspiració a
l\'hora de muntar la vostra versió de *The UOC Gauntlet*.

La nostra petita llista de ***features*** serà la següent:

1.  Càmera amb plànol en picat per controlar el personatge des de dalt.

2.  Posicionament d\'enemics al nivell.

3.  Tipus d\'enemics més diferenciats.

4.  Possibilitat de trobar claus que obrin portes o zones del nivell.

5.  Creació de *triggers* que ens permetin instanciar enemics a
    l\'instant (a mode de parany) o que tinguin altres efectes.

6.  Col·locació d\'ítems que regenerin la salut del personatge.

#### 2.2. Creació de la nostra escena de treball (whitebox)

Per començar a treballar sense perill de sobreescriure material
important, crearem una nova escena. Utilitzant l\'escena
\_Complete-Game, anem a File \> Save Scene As i guardem la nostra nova
escena en una carpeta que elegim. Ara eliminem Environment, Floor,
EnemyManager i Spawn Points.

Com que ens hem quedat sense terra, podríem crear un *cube* de Unity i
atorgar-li algun material vistós. Una altra opció és aprofitar el
*floor* que hi ha dins del *game object* Environment i adaptar-lo per a
fer-lo modular. Per a fer-ho, arrosseguem el *floor* fora d\'Environment
a Hierarchy, i després expandim Floor i afegim un component BoxCollider
a Planks. També li posem la *layer* Floor al *game object* Planks:

Imatge 5.

![Imatge 5.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_005.jpg)

Podem arrossegar el nostre nou *floor* des de Hierarchy a una carpeta
del Project per convertir-lo en un *prefab* i poder utilitzar-lo de
manera modular sempre que necessitem més metres de terra.

També necessitarem murs. Per poder començar a prototipar nivells al més
aviat possible, crearem un *prefab* Whitebox\_Wall a partir d'un cub al
qual posarem una *layer* Shootable (perquè les bales puguin topar amb
l\'objecte) i el marcarem amb el *toggle* de Static (perquè el motor de
renderitzat pinti totes les parets amb un sol *draw call*).

**Nota de l\'autor**

Idealment, quan ens encarreguem de prototipar un nivell construint una
*whitebox* (o en el prototipat general d\'un joc) no interessa perdre
temps embellint els *props* usats ni afegint cap tipus d\'*eye-candy*.
L\'objectiu d\'un prototip és aconseguir conclusions ràpides sobre la
viabilitat d\'un disseny, per tant, tot el temps que invertim en alguna
cosa que no estigui directament relacionada amb aquest objectiu és temps
perdut.

Dit això, hi haurà vegades en què afegir *assets* d\'art «finals» a un
prototip o *whitebox* pot ser útil per trobar més inspiració en el
disseny de nivell o per comunicar millor el nostre disseny a persones
alienes a la seva construcció (com la resta d\'artistes o altres
programadors). Si estem construint un joc de por, sempre és més fàcil
imaginar-se com se sentirà un jugador si afegim algunes tombes i una
mica de boira...

D\'altra banda, com a dissenyadors hem de cuidar les nostres eines. Si
preveiem que utilitzarem repetides vegades una sèrie d\'*assets*, no és
mala idea dedicar algun temps a crear uns materials o textures adequats
que ens facilitin la feina de cara al futur.

Podem fàcilment crear una zona àmplia i buida per reutilitzar-la en el
futur com a base dels nostres nivells. Per a aquest exemple, col·locarem
quatre *floors* vorejats per una filera de murs com a límit de nivell.
Recordem algunes dreceres del teclat útils per col·locar *props* a
l\'escenari:

-   Q: moure la càmera.

-   W: eina de translació.

-   E: eina de rotació.

-   R: eina d\'escalat.

-   T: eina d\'UI, molt útil per escalar objectes de manera
    asimètrica.

-   F: centrar la càmera en l'objecte seleccionat.

-   Ctrl + Shift + F: col·locar *prop* en posició i orientació de la
    vista d\'escena.

-   Ctrl + Alt + F: col·locar *prop* davant de la vista d\'escena.

-   Ctrl + Shift + arrossegar *prop* en escena: moure el *prop*
    «enganxant-lo» a les superfícies.

-   V: si mantenim premuda la tecla V mentre arrosseguem un objecte a
    l\'escena, aquest s'enganxarà als vèrtexs propers.

Imatge 6.

![Imatge 6.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_006.jpg)

#### 2.3. Modificació de la càmera

Actualment, la càmera utilitza una perspectiva ortogràfica que és
bastant funcional, però volem modificar-la al nostre gust. Per tenir més
flexibilitat, canviem l'*script* CameraFollow de manera que la càmera
utilitzi perspectiva i miri automàticament cap al jugador.

**Repte 01**

Canvieu les preferències del component Camera perquè utilitzi una vista
no ortogràfica (en perspectiva). Modifiqueu l'*script* CameraFollow per
assignar a la càmera un *offset* respecte de la seva posició normal
mitjançant l\'*Inspector* de Unity. Assegureu-vos també que la càmera
sempre miri el jugador utilitzant la funció LookAt.

En el nostre cas, els paràmetres utilitzats són els següents:

Imatge 7.

![Imatge 7.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_007.jpg)

I el resultat:

Imatge 8.

![Imatge 8.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_008.jpg)

**Nota de l\'autor**

Modificar la càmera no és, òbviament, un requisit per al nostre disseny
de nivell, i ni tan sols és un requisit per crear el nostre clon de
*Gauntlet*. De totes maneres, va bé practicar la creació d'*scripting*
per modificar coses tan crítiques per al disseny de nivell com l\'angle
o el comportament de càmera.

Decisions com quines són les propietats de la càmera o la grandària
d\'un nivell estan íntimament lligades al disseny de joc, i en molts
equips, el dissenyador de nivells i el dissenyador de joc són persones
totalment diferents. Al «món real», aquest tipus de decisions, igual que
les mecàniques de joc, els elements interactius del nivell o els tipus
d\'enemics, seran decidits pel dissenyador de joc **abans** de començar
el disseny de nivell, ja que un bon disseny depèn d\'aquests elements.
Si dissenyem un nivell tenint en compte una mecànica que no està tancada
al 100% i durant el desenvolupament aquesta canvia o se'n cancel·la la
implementació, el resultat pot ser desastrós.

Dit això, a causa de la inexistència d\'un document de disseny de joc
per a aquest projecte i a la seva naturalesa didàctica, anirem
«inventant-nos» les mecàniques de joc a mesura que dissenyem el nivell,
i implementarem les noves *features* nosaltres mateixos.

#### 2.4. Col·locació d\'enemics

Tenim a un personatge movent-se per un escenari buit i amb una càmera
que ens convenç. Ara falta algun objectiu on disparar.

A \_Complete-Game/Prefabs tenim diversos *prefabs* d\'enemics que podem
utilitzar. Deixant-los anar a l\'escena, els col·locarem
estratègicament, i en activar el *play*, començaran a perseguir el
jugador buscant un camí cap a ell.

Crearem una primera sèrie d\'habitacions que continguin diferents
«desafiaments» a mode d\'onades d\'enemics tancats. Encara no comptem
amb mitjans per tancar sales amb portes amb clau o tipus d\'enemics més
interessants, però a hores d\'ara el que busquem és definir el *layout*
general del nostre primer nivell.

Imatge 9.

![Imatge 9.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_009-3.jpg)


Utilitzant alguns murs, hem definit diverses habitacions introductòries
del nivell. Per ensenyar al jugador quin és el comportament dels
enemics, hem posat un conjunt d\'enemics a la vista del jugador, però
darrere d\'un mur, de manera que el jugador pugui veure com es mouen
sense estar en perill.

Actualment els enemics utilitzen *pathfinding* per trobar una ruta cap
al jugador. Si volem imitar el comportament de la IA de *Gauntlet*,
necessitem uns enemics molt més simples.

**Repte 02**

Adapteu l'*script* EnemyMovement perquè l\'enemic només segueixi el
jugador quan aquest sigui a prop. Per a adaptar-lo a una IA de l\'estil
de *Gauntlet*, l\'enemic no ha de saber evitar obstacles, per tant, no
hauria d\'utilitzar *pathfinding*.

En el nostre cas, hem modificat Enemymovement.cs de manera que els
enemics ja no utilitzin la *navigation mesh* per defecte i simplement
vagin en direcció al jugador quan aquest sigui a prop.

Si volem seguir emprant *navigation meshes* i *pathfinding* en el futur,
haurem d\'actualitzar la *nav mesh* cada vegada que hi hagi canvis en el
nivell. Anem a Window *\>* Navigation, i a la pestanya Bake fem clic
sobre el botó Bake. Recordeu que els murs han de tenir una *layer*
Shootable perquè la malla de navegació els reconegui com a obstacles.

Imatge 10.

![Imatge 10.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_010-1.jpg)


#### 2.5. Enemics més variats

Aprofitant que ja disposem d\'uns enemics funcionals, modificarem els
tres tipus d\'enemics que tenim (Hellephant, ZomBear i ZomBunny) per
fer-los més interessants. Convertirem ZomBunny en un enemic molt àgil,
però amb molt poca vida; ZomBear, en l\'enemic bàsic, i Hellephant, en
un enemic lent, però amb gran quantitat de vida. Podem definir aquests
valors canviant les variables públiques d\'EnemyHealth i EnemyMovement
dels *prefabs* dels enemics que hem de modificar.

**Repte 03**

Modifiqueu els *prefabs* d\'Hellephant, ZomBear i ZomBunny per a
aconseguir una distinció interessant des del punt de vista del
*gameplay*. També es poden crear nous *prefabs* aprofitant els models
disponibles i canviant colors en els materials, de manera que puguem
augmentar la nostra fauna.

Actualitzem el *layout* de nivell per introduir els nous tipus
d\'enemics de manera més progressiva.

Imatge 11.

![Imatge 11.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_011.jpg)



### 3. *Triggers* i esdeveniments d'*scripting*

#### 3.1. Portes interactives

Volem tenir l\'opció de poder tancar habitacions amb portes, i que
aquestes s\'obrin amb claus que col·locarem pel nivell.

Les portes seran simples cubs que es desactivaran en apropar-s'hi amb
una clau. Podem crear una «porta» agafant un cub de Unity o duplicant el
*prefab* de Whitebox\_Wall i canviant-li l'aspecte. També desactivem la
casella Static de l\'I*nspector*, ja que seran objectes que podran
activar-se i desactivar-se en temps real. Hem anomenat a aquest nou
*prefab* Whitebox\_Door.

Imatge 12.

![Imatge 12.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_013.jpg)

Si volem poder «obrir» portes, haurem d\'utilitzar *triggers*. Un
*trigger* és simplement una zona o àrea en el món que executarà una
funció de codi o *scripting* en entrar-hi o sortir-ne.

Per crear el nostre primer *trigger*, generarem un cub de Unity. En el
seu component BoxCollider, activarem l\'opció isTrigger. Podem
desactivar el component de MeshRenderer perquè no es pinti el cub en el
món, ja que aquest serà un *trigger* invisible. Quan entrem en aquesta
àrea, desactivarem el mur o porta objectiu. Això s\'aconsegueix
mitjançant un *script* al queal anomenarem TriggerDisableTargets.

**Repte 04**

Creeu l'*script* TriggerDisableTargets. L'*script* haurà de consistir en
una funció OnTriggerEnter que, en detectar el *player*, desactivi un o
diversos *game objects*.

El nostre nou *trigger* està acabat, de manera que li canviem el nom per
algun d'apropiat, com TriggerDisableTargets, i l'arrosseguem a la nostra
finestra de Project per convertir-lo en *prefab*.

Mitjançant la col·locació d\'aquest tipus de *triggers* pel nivell,
podrem fer que portes o zones secretes s\'obrin en « trepitjar» la zona
del *trigger*. Si no volem haver de col·locar un TriggerDisableTargets
per cada *door* del nivell, podem simplement fer que
TriggerDisableTargets sigui «fill» del *prefab* Whitebox\_Door i fer un
*apply* al *prefab*. D\'aquesta manera, cada Whitebox\_Door instanciada
tindrà un *trigger* ja associat.

Imatge 13.

![Imatge 13.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_012.jpg)

Si activem el *play*, podrem veure com, quan apropem el nostre
personatge a una porta, aquesta desapareix. No volem que les portes
s\'obrin simplement apropant-s'hi, sinó que el jugador hagi trobar una
clau per obrir-les.

#### 3.2.Creació de claus

Abans de crear una clau, necessitarem un lloc on emmagatzemar la
informació de quantes claus té el jugador. Crearem un *script*
PlayerInventory i l'afegirem al *prefab* del *player*:

Imatge 14.

![Imatge 14.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_014.jpg)

L'*script* porta el compte de quantes claus té el jugador.

Per crear una clau, usarem una simple càpsula de Unity com
*placeholder*, li afegirem un *sphere collider* amb el *flag*
d\'isTrigger (eliminant l'*sphere collider* original) i crearem un
*script* KeyTrigger. Aquest *script* serà molt similar, pel que fa a
l'estructura, al TriggerDisableTargets.

Imatge 15.

![Imatge 15.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_015.jpg)

**Repte 05**

Creeu l'*script* KeyTrigger, pel qual el *player*, quan toqui la clau,
incrementarà el seu inventari en +1 i la clau s\'autodestruirà.

Ara que ja tenim claus que el jugador pot adquirir, podem modificar les
nostres portes (i els *triggers* que «obren» les portes) perquè hi hagi
la possibilitat que les portes requereixin claus.

**Repte 06**

Modifiqueu TriggerDisableTargets perquè la seva execució requereixi que
el jugador posseeixi almenys una clau en el seu inventari.

A hores d\'ara, hauríem de poder tenir la llibertat de crear diferents
habitacions tancades per portes que requereixin (o no) clau per ser
obertes. També podrem col·locar claus repartides per l\'escenari
(possiblement en els racons més perillosos).

Imatge 16.

![Imatge 16.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_016.jpg)

#### 3.3. *Power-ups* de salut

La quinta essència del *power-up* és la farmaciola de salut, la poció
curativa o un equivalent.

Copiem el *prefab* de Key i li canviem el nom a Potion. Canviem també el
color o qualsevol element visual que vulguem, i substituïm el seu
*script* KeyTrigger per un PotionTrigger. El nostre nou *script* haurà
de, simplement, accedir al component PlayerHealth del *player* i
regenerar-li la vida.

**Repte 07**

Creeu un *script* PotionTrigger que formi part d\'un nou *prefab* Potion
i que regeneri la vida al *player* en tocar Potion.

Podeu col·locar el *power-up* de salut al final d\'habitacions
complicades o instanciar-lo de manera aleatòria (amb un cert percentatge
de probabilitat) en matar un enemic. Una bona idea seria modificar
l'*script* d\'EnemyHealth per instanciar pocions en morir a la funció
Death().

Imatge 17.

![Imatge 17.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_017.jpg)

#### 3.4. Emboscades enemigues

Un dels últims elements interactius que necessitem per tenir el nostre
clon de *Gauntlet* complet és una manera d\'instanciar grups d\'enemics
a l\'instant, de manera que puguem crear habitacions parany i situacions
de tensió.

Generarem una nova classe de *trigger* que instanciarà grups d\'enemics
del tipus que es desitgi en el moment en què el jugador entri en *el
trigger*.

Per a fer-ho, tornarem a crear un cub amb BoxCollider i isTrigger.
Afegirem un *script* anomenat TriggerEnemySpawn:

Imatge 18.

![Imatge 18.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_018.jpg)

El *trigger* recorre una llista d\'EnemySpawn i instancia els enemics
definits en aquests *spawns*. Un EnemySpawn és un *struct* que hem creat
per contenir la informació del nostre punt de *spawn*: tipus d\'enemic,
posició i quantitat d\'enemics que cal instanciar.

A fi de facilitar-nos la tasca en veure on apareixeran els enemics,
utilitzem la funció OnDrawGizmos per mostrar un *gizmo* en forma
d\'esfera a l\'escena per cada punt de *spawn* creat.

La següent captura de pantalla mostra un exemple de TriggerEnemySpawn
amb dos grups EnemySpawn:

Imatge 19.

![Imatge 19.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_019.jpg)

**Repte de solució oberta**

Desenvolupeu el nivell creant noves habitacions i passadissos. Utilitzeu
els elements de *gameplay* i els esdeveniments de *trigger* que hem
explicat per a crear un *gameplay* interessant. Deixeu espai per a una
habitació final des de la qual es pugui passar al nivell següent.

Recordeu-vos d\'utilitzar les dreceres de teclat introduïts durant els
primers capítols. Activeu la visualització del *grid* (Gizmos -\> Show
Grid) per quadrar millor els vostres dissenys.

#### 3.5. Càrrega de nivells

Quan comptem amb més d\'un nivell dissenyat, ens interessarà poder
passar d\'un nivell a un altre sense haver de sortir del *play* de Unity
3D ni estar canviant manualment entre escenes.

Una càrrega bàsica d\'escena es realitza mitjançant la crida a:

UnityEngine.SceneManagement.SceneManager.LoadScene («Nom de l\'escena»).

Així, doncs, si volem que el joc carregui una altra escena en arribar a
un punt concret del nivell, necessitarem crear un *trigger* que cridi a
aquesta funció.

Imatge 20.

![Imatge 20.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_020.jpg)

Per poder carregar una escena, aquesta ha d\'estar inclosa en els Build
Settings (File -\> Build Settings).

La funció LoadScene accepta un segon paràmetre per carregar additivament
escenes. «Carregar additivament» significa que en comptes de destruir
l\'escena actual i passar a l\'escena carregada, es carregarà la nova
escena de manera que tot el contingut (*game objects*) s\'afegirà a
l\'escena actual. Això és extremadament útil en jocs amb elements *open
world*, on no volem que hi hagi pantalles de càrrega, o on el món es va
carregant de manera modular i volem anar carregant-lo «per parts».

**Repte de solució oberta**

Creeu un segon nivell únicament amb elements d\'escenari i enemics, i
carregueu-lo de manera additiva de tal manera que el jugador pugui
passar d\'un nivell a un altre sense adonar-se que s\'ha «carregat» un
segon nivell.

Finalment, per evitar que el joc es «pengi» durant uns instants o
diversos segons en carregar un nou nivell, existeix la càrrega asíncrona
de nivells. Mitjançant la funció SceneManager.LoadSceneAsync, podem
carregar una escena en segon pla, i activar-la només quan estigui
disponible. En els últims anys, la majoria de jocs utilitzen alhora
càrrega asíncrona i additiva de nivells per a aconseguir simular un món
obert i sense pantalles de càrrega.

### 4. Conclusions i notes sobre el Món Real™

Durant el transcurs d\'aquest mòdul, hem agafat un prototip bàsic i
l'hem convertit en un joc «real» amb nivells dissenyats des de zero i
esdeveniments de *scripting*. El fet d\'anar afegint mecàniques i
esdeveniments a mesura que avançàvem en el disseny de nivell ens ha
obligat a jugar i a rejugar en el nivell i a iterar-lo, habilitats
essencials per a un bon dissenyador de nivells.

El procés de disseny de nivells depèn sobretot del tipus de joc: un joc
de plataformes requerirà un detall exhaustiu en les distàncies de salt;
un joc *shooter* necessitarà una bona col·locació de cobertures, mides
de cada element de l\'escenari i situació dels enemics; un joc de terror
es basarà en l'*scripting* i en el joc amb els angles de càmera per a
aconseguir crear moments de tensió i «sobresalts» en els punts adequats.
De totes maneres, el que hem après en aquest mòdul servirà com una bona
introducció per començar en el món del disseny de nivells.

Dit això, en el món real cada equip té la seva pròpia metodologia per a
dissenyar nivells, adaptada a l\'equip de treball i al tipus de joc.

Per posar un exemple de cas d\'ús real, en l\'estudi on treballa
l\'autor d\'aquest material tenen el següent *pipeline* per al procés de
creació de nivells:

Imatge 21.

![Imatge 21.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_021.jpg)

![pid_00247900_31.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_31.jpg)

La creació d\'un nivell comença amb un *draft* o esborrany, un disseny
en paper, un document escrit o *whitebox* d'un nivell molt alt que
defineix com serà el nivell i què el caracteritzarà a grans trets.

Quan el disseny s\'aprova, es comença a treballar en una *whitebox* molt
més detallada i que pugui aproximar-se al màxim possible al nivell
final, per molt que encara no hi hagi art final. A partir d\'aquest
moment, el nivell sempre haurà de ser jugable d\'inici a fi, amb els
seus esdeveniments de nivell, els enemics i altres elements perquè pugui
fer-se'n *playtesting* del principi al final.

Tant el dissenyador com els altres membres de l\'equip comencen a
comprovar el nivell per veure si és divertit i si s\'han aconseguit els
objectius plantejats. Si no és així, el nivell torna a la fase de
*whitebox*, o fins i tot a la de *draft*, si és necessari. Si passa la
prova, els artistes 3D poden començar a crear l\'art 3D final (procés de
*layout*) i a col·locar els *colliders* finals, i després els
programadors, *level designers* o *game designers* faran les passades
d'*scripting* i el poliment general que siguin necessaris abans de donar
per tancat un nivell.

És important assumir que qualsevol problema en el disseny de nivell
s\'ha de «caçar» al més aviat possible en el *pipeline*. En cas
contrari, ens arrisquem a perdre setmanes de feina d\'altres membres de
l\'equip, si ha de tirar per enrere el vestit (*layout*), l'*scripting*
o altres elements de la creació del nivell. Un *playtesting* exhaustiu
des del minut zero soluciona, la majoria de les vegades, aquest
problema.

### 5. Solucions als reptes

#### 5.1. Repte 01

Imatge 23.

![Imatge 23.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_022.jpg)

#### 5.2. Repte 02

Imatge 24.

![Imatge 24.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_023.jpg)

#### 5.3. Repte 03

**ZomBear**

Imatge 25.

![Imatge 25.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_024.jpg)

**ZomBunny**

Imatge 26.

![Imatge 26.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_025.jpg)

**Hellephant**

Imatge 27.

![Imatge 27.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_026.jpg)

#### 5.4. Repte 04

Imatge 28.

![Imatge 28.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_027-1.jpg)

Es crida la funció OnTriggerEnter cada vegada que un objecte amb *rigid
bodiy* o *character controller* entra dins del volum del *trigger*. En
el nostre *script*, comprovem que l\'objecte que ha entrat és el
jugador, i després desactivem tots els *game objects* objectiu.

#### 5.5. Repte 05

Imatge 29.

![Imatge 29.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_027.jpg)

L'*script* és un simple OnTriggerEnter que incrementa el comptador de
claus del jugador i destrueix l\'objecte.

#### 5.6. Repte 06

Imatge 30.

![Imatge 30.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_029.jpg)

El codi és bastant autoexplicatiu. Si l\'opció de needsKey està
a *true*, comprovarem que el jugador tingui alguna clau en el seu poder
per destruir la porta.

#### 5.7. Repte 07

Imatge 31.

![Imatge 31.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247900/html5/img/pid_00247900_030-1.jpg)

