**PID_00272083**

Índex
-----

-   [**Introducció**](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aac15)
-   **1. [Eines de *modding* de Dota 2](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab5)**
    -   1.1. [Estructura](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab5b3)
    -   1.2. [Configuració del projecte](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab5b4)
    -   1.3. [Utilitzem la plantilla Barebones](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab5b5)
-   **2. [Aprenem Hammer](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab7)**
    -   2.1. [Tile Editor](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab7b3)
-   **3. [Entitats i *scripting*](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab9)**
    -   3.1. [Introducció](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab9b3)
    -   3.2. [*Scripting* mitjançant KeyValue](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab9b4)
    -   3.3. [*Scripting* amb Lua](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aab9b5)
-   **4. [Disseny d\'un mapa jugable](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aac11)**
    -   4.1. [Introducció](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aac11b3)
-   **5. [Solucions als reptes](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aac13)**
    -   5.1. [Repte 01](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aac13b3)
    -   5.2. [Repte 02](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/PID_00247902.html#w31aac13b4)

### Introducció

**Què és un *mod*?**

Els *mods* o modificacions són alteracions sobre videojocs fetes per
usuaris i fans. Hi ha diferents tipus de *mods*, des dels que actuen com
a «trucs» per afegir més vida al personatge fins als que modifiquen
l\'art del videojoc o fins i tot construeixen nous modes de joc.

Originàriament, els *mods* van sorgir com a maneres d\'allargar la vida
útil d\'un joc mitjançant la incorporació de nous nivells i enemics, o
per a canviar la temàtica del joc per una altra més d\'acord amb els
gustos del *modder*.

Els videojocs d'id Sofware van ser els precursors de la cultura del
*modding*. Wolfenstein 3D, Doom o Quake compten amb innombrables *mods*
públics a la web, i la influència que van tenir en la popularitat
d\'aquests jocs va ser tan gran que els seus creadors van donar el
vistiplau perquè el públic pogués modificar aquests videojocs i fins i
tot van crear eines per facilitar-ho.

Imatge 1.

![Imatge 1.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_001.jpg)

Amb Half-Life, Warcraft 3 i les comunitats socials en línia va arribar
l\'auge del *modding* per al públic general. En aquesta època daurada,
van sorgir jocs tan mítics com Counter-Strike o Dota, amb els quals es
van inventar nous gèneres i maneres de jugar a partir de *mods*.

Avui dia el *modding* forma part de la cultura del jugador de PC, i
plataformes com Steam Workshop atorguen eines perquè desenvolupadors i
usuaris puguin col·laborar generant nou contingut (*user generated
content*).

En aquest mòdul, analitzarem les eines de *modding* de Dota 2 i les
utilitzarem per crear el nostre propi *mod*.

**Classificació**

Els *mods* es poden classificar en:

-   **Pegats no oficials**. Els propis fans creen una actualització no
    oficial per arreglar *bugs* del joc, millorar el *gameplay* o
    estendre funcionalitats tècniques (com a suport per a monitors
    d\'alta resolució). Els pegats no oficials solen ser habituals en
    jocs antics que ja no tenen suport oficial per part del
    desenvolupador. També hi ha els pegats que simplement actualitzen
    contingut del joc per posar-lo al dia, fet molt típic en jocs
    d\'esport, on els jugadors creen *mods* anuals per actualitzar els
    equipaments i la llista de jugadors de cada equip de futbol,
    bàsquet, etc., del joc d\'acord amb les alineacions de les lligues
    en curs.

-   ***Mods* artístics**. Els *mods* més típics són els que simplement
    canvien l\'aspecte de components específics del joc. Canviar els
    *posts* FX de pantalla, afegir textures d\'alta resolució, modificar
    l\'aspecte dels enemics o els models de les armes, etc. Les
    possibilitats són infinites. Jocs com l'Skyrim es nodreixen
    principalment d\'una comunitat que treballa en aquest tipus de
    *mods*.

Imatge 2.

![Imatge 2.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_002.jpg)


-   ***Add-ons***. Els *add-ons* són *mods* que modifiquen o afegeixen
    nous elements de joc. Pot tractar-se de noves armes, més varietat
    d\'enemics, una biblioteca més àmplia de conjurs o fins i tot suport
    per a nous idiomes o nous modes de joc o mapes. Dota va començar
    originalment com un nou mapa per Warcraft 3.

-   ***Remakes* o *overhauls***. De vegades la comunitat agafa un joc i
    li refà tots els components mantenint el joc que hi ha darrere.
    *Black Mesa* seria un bon exemple d\'això; és el resultat de la
    modificació que la comunitat va fer de Half-Life 1, modificació
    basada en gràfics i millores de *gameplay* actualitzats a la nostra
    època, però en la qual la història, els nivells i el joc en si es
    van deixar intactes.

-   **Conversions totals**. Una conversió total modifica tots els
    aspectes del joc i el converteix, per definició, en un joc totalment
    nou; ara bé, aprofitant el motor i molts altres elements de
    l\'original. Counter-Strike és una conversió total de Half-Life 1,
    que transformava l\'horror i la ciència ficció de l\'original en un
    joc multijugador de policies contra terroristes. DayZ va convertir
    un simulador de guerra en un joc de supervivència en un apocalipsi
    zombi.

Imatge 3.

![Imatge 3.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_003.jpg)


**Dota 2**

Defense of the Ancients (Dota) va ser un *mod* de Warcraft 3 que
convertia el joc d\'estratègia en temps real (RTS) en un tipus de joc
totalment diferent, la qual cosa avui es coneix com a *multiplayer
online battle arena* (MOBA).

En els MOBA, dos equips de jugadors lluiten per destruir la base de
l\'altre equip, amb la peculiaritat que els jugadors no controlen una
facció o exèrcit d\'unitats; només controlen un únic heroi amb
habilitats especials, mentre que les unitats bàsiques són controlades
per la IA.

Imatge 4.

![Imatge 4.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_004.jpg)


Dota va ser el precursor del gènere, League of Legends ho va portar al
públic general i Valve va desenvolupar Dota 2 com a aposta per intentar
desenvolupar el MOBA més popular. L'avantatge principal de Dota 2, si el
comparem amb els competidors, és que inclou una sèrie d\'eines per
permetre als seus jugadors crear modificacions i nous mapes i tipus de
joc per a Dota 2. A més, utilitza l'Steam Workshop com a nexe d\'unió
entre creadors i jugadors.

En aquest mòdul, aprendrem a utilitzar les eines de *modding* de Dota 2
per crear el nostre propi *mod*.

### 1. Eines de *modding* de Dota 2

#### 1.1. Estructura

Es poden generar diferents tipus de *mods* per a Dota 2. Per a cadascun
d\'ells tenim eines diferents:

-   **Disseny de nivell**. S\'utilitza l\'eina anomenada Hammer.

-   ***Scripting***. Principalment es modifica codi en llenguatge Lua.

-   ***Mods* artístics**. Es poden importar nous models (*meshes*) o
    textures.

-   **Edició de sistemes de partícules**. S\'utilitza Particle Editor
    Tool (PET) o s\'editen sistemes de partícules existents.

-   **Modificació d\'interfície**. Es fa mitjançant l'*script* Panorama
    o modificant la UI existent de Dota 2.

En aquesta unitat, ens centrarem en el disseny de nivell amb Hammer.

Per a més informació, podeu consultar la wiki oficial de Valve:
[https://developer.valvesoftware.com/wiki/dota\_2\_workshop\_tools](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools).

#### 1.2. Configuració del projecte

Per instal·lar les eines de *modding*, seguirem els passos següents:

1.  [Instal·lar](http://store.steampowered.com/about/) Steam i crear un
    compte en aquesta plataforma en el cas que no la tinguem.

2.  Descarregar-nos i instal·lar Dota 2 des de Steam.

3.  Fer clic dret a Dota 2 a la Biblioteca i fer clic a View
    Downloadable Content.

4.  Marcar la casella Dota 2 Workshop Tools DLC i fer clic a Tancar. Les
    eines de *modding* es començaran a instal·lar.

#### 1.3. Utilitzem la plantilla Barebones

[Barebones](https://github.com/bmddota/barebones) és una plantilla
(*template*) feta per la comunitat que proporciona una base neta des de
la qual començar un *mod*. També inclou una sèrie de *scripts* en Lua
que faciliten les accions per *scripting* més comunes en un *mod*.

Podem trobar Barebones en el repositori oficial:
<https://github.com/bmddota/barebones>

Descarreguem tot el repositori en .zip mitjançant Clone or Download:

Imatge 5.

![Imatge 5.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_005.jpg)


Després seguim les instruccions d\'instal·lació. Hem de copiar les
carpetes *content* i *game* dins de la carpeta beta, que és la que conté
la instal·lació de Dota 2. En general, aquesta es troba a C: de
Programa, però variarà segons l\'equip.

Amb el Barebones instal·lat, iniciem les eines de Dota 2 des de l'Steam
fent clic al botó dret a Dota 2 i seleccionant Launch DOTA 2 - Tools. Al
llançador que apareix, hi ha *barebones* com *add-on*, que iniciarem. Si
volem, podem fer clic a Set As Default per establir-lo com a *mod* per
defecte per al futur.

Imatge 6.

![Imatge 6.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_006.jpg)

Apareixerà una finestra anomenada Asset Browser. Fem clic a la roda de
la cantonada superior dreta: Tools -\> Hammer (Map Editor).

Ja en l\'editor de mapes Hammer, anem a File \> Open i obrim
template\_map.vmap, situat dins de la carpeta *barebones \> maps*:

Imatge 7.

![Imatge 7.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_007.jpg)

Ja tenim un mapa bàsic amb el qual començar a treballar. Si premem F9,
es compilarà el mapa i podrem començar a jugar-lo directament a Dota 2.

Imatge 8.

![Imatge 8.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_008.jpg)

Per no haver d'estar treballant sobre la plantilla Barebones, podem anar
a File \> Save As i guardar-nos aquest mapa en un nou fitxer abans de
començar a treballar.

### 2. Aprenem Hammer

#### 2.1. Tile Editor

Hammer compta amb diversos tipus d\'eines. Principalment són les
següents:

Hammer compta amb diversos tipus d\'eines. Principalment són les
següents:

1.  Eines de creació i disseny del terreny. En aquesta unitat, ens
    centrarem en Tile Editor.

2.  Eines de *mesh* per a la creació i el modelatge de *meshes*.
    Usualment, és més còmode utilitzar Maya o un altre programa
    especialitzat per crear models que després es poden importar a
    Hammer.

3.  Eines d\'*entity management* i *scripting* per a la gestió
    d\'elements que afecten el *gameplay*. Són similars als *prefabs* a
    Unity 3D.

El primer que farem serà crear el nostre primer terreny amb Hammer des
de zero.

Si observem la interfície de Hammer, veiem que a la part central hi ha
un *viewport* principal, un altre *viewport* a la zona inferior i un
explorador d\'*assets* del projecte.

Imatge 9.

![Imatge 9.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_009.jpg)


A la dreta hi ha un històric d\'accions, una llista d\'objectes en
escena (a Outliner) i una finestra de propietats de la selecció actual.

Imatge 10.

![Imatge 10.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_010.jpg)

A la zona esquerra, hi ha el que més ens interessa actualment.
Primerament hi ha les eines per controlar la nostra selecció
(seleccionar, traslladar, girar, escalar i modificar el pivot), molt
similars a les eines bàsiques de Unity 3D. Després hi ha una sèrie
d\'eines per gestionar el mapa, ja sigui afegint *entities* (*prefabs*),
creant noves *meshes* o, en l\'últim botó, modificant el terreny amb
Tile Editor.

Imatge 11.

![Imatge 11.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_011.jpg)

Abans de començar a modificar el terreny, seria bona idea jugar i
experimentar una estona amb Hammer per familiaritzar-se amb els controls
i les eines. Aprendre a controlar la càmera pel *viewport* serà una
habilitat fonamental que ens facilitarà la vida durant la resta de la
unitat.

Si fem clic a l\'última icona, apareixeran les eines d\'edició del
terreny.

Imatge 12.

![Imatge 12.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_012.jpg)

A la part de baix, podem veure com el Current Tile Set és
radiant\_basic. Un *tile set* és el conjunt de peces o el ventall de
*props* i textures amb el qual pintarem el nostre mapa o nivell. Seria
l\'equivalent a la paleta de colors d\'un pintor. Canviant el *tile
set*, tindríem un conjunt de peces diferents per crear el nostre mapa.

Més avall, hi ha els controls de teclat i ratolí per poder utilitzar les
eines d\'edició del terreny.

Per ordre, disposem de les següents eines:

-   **Pintat de terreny**. Amb aquesta eina podem crear uns límits per
    al nivell en forma de cingles i penya-segats. També podem fer una
    topografia més interessant per a l\'interior del nivell. Si mirem
    els controls en les propietats de la *tool*, veiem que amb clic
    esquerre elevem el terreny; amb Ctrl esquerre + clic esquerre el
    rebaixem, i amb clic central + moviment del ratolí als costats,
    canviem la grandària del pinzell.

-   **Pintat d\'aigua**. Aquesta eina serveix per crear rius i llacs.
    Aquest tipus de superfícies seran infranquejables tret que hi
    dibuixem un camí a través.

-   **Pintat de camins**. Aquesta és l\'eina més important, ja que
    marcarà el disseny del nostre nivell. Amb aquesta eina podem definir
    els camins principals del nostre mapa, per on volem que els jugadors
    es moguin. Veureu que utilitzem una *tool*, estem «trepitjant» el
    que hi havia sota, per la qual cosa, per exemple, si vam crear un
    camí damunt d\'aigua, aquest s\'adaptarà al terreny perquè aquesta
    zona d\'aigua es pugui travessar. L\'eina de pintat de camins té una
    opció alternativa en Path Type anomenada *destruction*, que permet
    crear esquerdes intraspassables al terreny.

Imatge 13.

![Imatge 13.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_013.jpg)

-   **Pintat d\'arbres**. Aquesta eina col·loca arbres, plantes i altres
    tipus de vegetació.

-   **Pintat de plantes**. Mentre que l\'eina anterior prioritza el
    pintat d\'arbres, aquesta només col·loca plantes i herba.

-   **Pintat de *blends***. L\'eina permet triar entre diferents
    *layers* o capes (representades més avall) per pintar amb esprai la
    zona amb una altra textura. Es poden barrejar capes per crear zones
    amb diferent vegetació o roca a fi de donar-li un detall més avançat
    al mapa.

-   **Pintat de GridNav**. La GridNav o *navigation grid* és la malla de
    navegació del mapa, és a dir, zones per les quals els personatges
    podran moure\'s. La GridNav es va generant automàticament a mesura
    que dissenyem el mapa, i podem visualitzar-la amb Ctrl + Q. Si hi ha
    algun problema, podem utilitzar aquesta eina per modificar
    manualment la GridNav.

-   **Col·locació d\'objectes**. Aquesta eina permet col·locar objectes
    decoratius de manera automàtica (espelmes, campaments, calaveres i
    altres detalls diversos que donen una mica més de carisma al mapa).

-   **Selecció de Tile**.

-   **Eliminació de Tile**.

Ara que coneixem les eines bàsiques de Hammer, podem posar-les en
pràctica per crear el nostre primer mapa. Si anem a Outliner (a la dreta
de la interfície de Hammer), podem trobar el Group 1, on hi ha les
principals *entities* del joc, com la posició inicial del jugador. Hem
d\'assegurar-nos que estan en una zona transitable del mapa; si no és
així, en començar el joc ens trobarem el personatge tancat.

Imatge 14.

![Imatge 14.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_014.jpg)

Prement F9, muntarem una versió jugable del nivell que podrem comprovar
al moment.

**Repte 01**

Utilitzeu les eines d\'edició de mapa per crear el vostre propi disseny
de nivell. Pot ser un disseny de nivell per a un joc de tipus MOBA o una
mica més arriscat, com un nivell per a un *hack and slash* o un *action
RPG*.

A hores d\'ara, el que ens interessa és adquirir pràctica amb les eines
d\'edició i poder plasmar el nostre disseny de nivell d\'un esbós en
paper a Hammer, intentant transmetre les nostres decisions de disseny de
joc.

Prement F9, podem muntar el nivell i jugar-lo en el mateix Dota 2 amb un
personatge jugable. Podem seguir fent modificacions en el nivell fins
que trobem un disseny que ens convenci.

Imatge 15.

![Imatge 15.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_015.jpg)

Podeu trobar més informació sobre les eines de Hammer a:

<https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Level_Design/Tile_Editor_Basics>

### 3. Entitats i *scripting*

#### 3.1. Introducció

Crear un mapa està directament enfocat al disseny de nivell. Un bon mapa
pot canviar radicalment com es juga a un tipus de joc (penseu només en
com canviaria la manera de jugar a League of Legends si en lloc de tres
camins principals n'hi hagués cinc). Però un disseny de mapa no canvia
les regles d\'un joc. Per fer canvis substancials en un joc i arribar a
crear-ne un de nou totalment diferent a l\'original, necessitarem
utilitzar les eines de *scripting*.

El *scripting* a Dota 2 es divideix en *scripting* amb Lua i *scripting*
amb parelles de dades del tipus KeyValue. Qualsevol editor de text, com
Visual Studio Code, Notepad++ o Sublim Text, ens serveix per treballar
amb l'*scripting* de Dota 2.

Primerament, necessitarem anar a la carpeta *scripts* del nostre
*add-on*. Recordem que estem utilitzant Barebones com a plantilla, de
manera que, tret que hàgim renombrat la carpeta, estarem treballant amb
el contingut de la carpeta *barebones*, dins de *game \> data\_addons*.
La carpeta que conté els *scripts* del nostre *add-on* s'anomena
*scripts.*

Imatge 16.

![Imatge 16.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_016.jpg)

La carpeta *npc* conté el següent:

● npc\_abilities\_custom.txt. Inclou les habilitats i màgies dels
personatges del nostre *mod*.

● npc\_heroes\_custom.txt. Conté herois amb les seves habilitats i
estadístiques.

● npc\_items\_custom.txt. Reuneix els objectes que un personatge pot
portar en el seu inventari.

● npc\_units\_custom.txt. Recull estadístiques i dades d'NPC, edificis i
criatures.

● npc\_abilities\_override.txt. Inclou versions «modificades»
d\'habilitats i ítems ja existents a Dota 2.

● herolist.txt. És la llista d\'herois disponibles que podem escollir en
el nostre *mod*.

Els anteriors fitxers són dades en format KeyValue, una forma
d\'emmagatzemar i estructurar informació estàtica. Cada fitxer està
comentat, de manera que és bastant senzill entendre com realitzar
modificacions sobre els valors per defecte. Si volem crear comportaments
més interessants, haurem de recórrer a l'*scripting* amb Lua, del qual
parlarem més endavant.

#### 3.2. Scripting mitjançant KeyValue

És extremadament recomanable descarregar Sublim Text i després utilitzar
el següent *plug-in* per tenir autocompletat de *scripting* de Dota 2
dins de l\'editor de Sublim Text:

<https://github.com/bhargavrpatel/dota_kv#installation>

Si trieu instal·lar aquest *plug-in*, recordeu-vos de canviar el tipus
de sintaxi en el selector de la cantonada inferior dreta de Sublim Text
a Dota KV.

Imatge 17.

![Imatge 17.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_017.jpg)

També hi ha un altre *plug-in* per autocompletat de *scripting* a Lua,
que ens anirà bé més endavant:

<https://github.com/bhargavrpatel/Dota-2-Sublime-Packages#installation>

Procedirem a crear el nostre primer *script* amb KeyValue, que definirà
una nova habilitat màgica per al nostre personatge. Dins de la carpeta
*scripts*, creem un nou fitxer uoc.txt amb el contingut següent:

Imatge 18.

![Imatge 18.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_018.jpg)

El nostre *script* comença amb un nom identificatiu:
«habilitat\_d\_exemple».

En començar a escriure BaseClass sense cometes, el *plug-in*
d\'autocompletat ens oferirà automàticament inserir «BaseClass» i
diverses línies més que van associades a aquesta definició. Per a la
resta de claus, passarà el mateix: el *plug-in* escriurà per nosaltres
la gran majoria de codi.

BaseClass defineix quin tipus de *mod* o *scripting* tenim entre mans.
En aquest cas, definim que el nostre *script* és una
ability\_datadriven, és a dir, una habilitat definida per dades en
format KeyValue. L'AbilityTextureName es refereix a l\'identificador de
la textura utilitzada com a icona de l\'habilitat; es pot utilitzar
qualsevol identificador d\'icona existent a Dota 2.

L'AbilityBehavior defineix com es comporta la nostra habilitat. En
aquest cas, és una habilitat que afecta un únic objectiu enemic, ja
sigui un heroi o una unitat bàsica.

Qualsevol habilitat requereix esdeveniments que defineixin el que ocorre
quan l'utilitzem. L'OnSpellStart és un esdeveniment que s\'executarà
quan utilitzem l\'habilitat, i inclou l\'acció Damage, que defineix un
dany (especificat en la variable AbilityDamage), un tipus de dany
(màgic) i el rang (un únic *target*). Una mateixa habilitat pot tenir
definits múltiples esdeveniments, que poden incloure una o més accions.

La documentació oficial de Valve enumera els diferents tipus
d\'esdeveniments i accions disponibles:
<https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Scripting/Abilities_Data_Driven>

Per afegir la nostra nova habilitat a la llista d\'habilitats
disponibles en el nostre *mod*, hem d\'incloure-la a
npc\_abilities\_custom.txt, de la carpeta *scripts \> npc*. Podem
simplement copiar el contingut de uoc.txt just després de la cinquena
línia, damunt de containers\_lua\_targeting.

Ara que tenim l\'habilitat dins del *mod*, fa falta atorgar-la a algun
heroi. Obrim npc\_heroes\_custom.txt i canviem el valor dins d\'Ability1
d\'example\_ability a habilitat\_d\_exemple. Guardem fitxer i llancem el
nostre *mod* des de Hammer amb F9.

Quan iniciem el joc, escollim l\'heroi Ancient Apparition (primer heroi
de la penúltima fila), ja que és el que estem sobreescrivint a
npc\_heroes\_custom. Quan comencem la partida, el nostre heroi hauria de
tenir com a única habilitat la que acabem de definir.

Imatge 19.

![Imatge 19.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_019.jpg)

Si volem comprovar l\'efecte de la nostra habilitat, podem utilitzar la
consola d'ordres (el propi xat) per *spawnear* a un enemic. Premem Enter
i escrivim *createhero kobold enemy*. Hauria d\'aparèixer un enemic, que
començarà a atacar-nos. Fent clic a la nostra habilitat o prement Q,
podem clicar després *kobold* i veure l\'efecte de la nostra nova
habilitat.

Podeu trobar més ordres de consola a:
<http://dota2.gamepedia.com/Cheats>

A hores d\'ara, tenim els coneixements per crear noves habilitats, ítems
i fins i tot sobreescriure les estadístiques i les habilitats d\'herois
i monstres del joc. La gran varietat de valors disponibles i
possibilitats excedeix el contingut d\'aquest mòdul, però la
documentació oficial de Valve i d\'altres pàgines de la comunitat
constitueix l\'única ajuda necessària per construir qualsevol tipus de
contingut propi.

**Repte 02**

Definiu tres noves habilitats per al nostre heroi modificat. Cada
habilitat hauria de tenir un resultat diferent. Per exemple, definiu una
habilitat amb un rang en àrea que apliqui un efecte secundari als
enemics, una altra habilitat que afecti el propi heroi per guarir-lo,
etc.

Utilitzeu els «trucs» de consola del xat per pujar de nivell el
personatge i així fer que pugui emprar totes les habilitats en una
mateixa sessió de joc.

3.3. *Scripting* amb Lua

Tots els *scripts* amb Lua es col·loquen a la carpeta *scripts \>
vscripts*.

La utilització de *scripts* amb Lua a Dota 2 té les següents funcions:

1.  Definir la lògica de joc.

2.  Cridar a codi amb Lua des d\'esdeveniments de *KeyValue scripting*.

3.  Permetre l\'entrada i la sortida de dades de l\'editor Hammer.

4.  Permetre esdeveniments d\'UI.

Lua és un llenguatge genèric de *scripting* utilitzat en molts jocs.
Dota 2 posseeix una poderosa API a Lua que permet controlar cada aspecte
del joc. A la carpeta *scripts \> vscripts* trobareu els fitxers .lua
que vénen per defecte a Barebones.

Descriure i detallar l\'ús de Lua excedeix el contingut d\'aquest mòdul,
ja que adquirir un coneixement avançat de la matèria pot comportar
setmanes d\'aprenentatge. De totes maneres, proporcionarem un petit
exemple de funció amb Lua que estendrà la nostra llista d\'habilitats
d\'heroi.

Crearem un nou fitxer, atac\_especial.lua, a la carpeta *scripts \>
vscripts*. El contingut definirà el comportament de la nostra habilitat:

Imatge 20.

![Imatge 20.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_020.jpg)

L\'habilitat simplement mata l\'objectiu si aquest té més del 50% de la
seva vida. La funció definida utilitza l\'API a Lua per afectar elements
del joc.

Ara modifiquem la nostra antiga habilitat de prova i a OnSpellStart
afegim:

1.  "RunScript"
2.  {
3.  "ScriptFile"  "ataque_especial.lua"
4.  "Function"  "MiHabilidad"
5.  }

Podem eliminar l\'acció Damage que hi havia definida, ja que la nova
acció RunScript buscarà el nostre nou *script* a Lua i executarà la
funció LaMevaHabilitat, que matarà la unitat enemiga.

### 4. Disseny d\'un mapa jugable

#### 4.1. Introducció

Malgrat tot el que hem après de creació de mapes i *scripting*, ens
falta arribar al pas essencial de posar-ho en pràctica.

Crearem el nostre propi nivell jugable per a Dota 2. Aquest mapa
enfrontarà dos jugadors en un sol carril o *lane*, les bases i una torre
per equip.

Llancem les eines d\'editor i carreguem el mapa que hem fet
anteriorment.

A l\'Outliner (a la dreta), seleccionem tots els objectes Entity i els
eliminem. Ens assegurem d\'eliminar qualsevol entitat de player\_start o
coses semblants. Perquè el *mod* utilitzi les «regles» de Dota, ha
d\'haver-hi una entitat anomenada ent\_dota\_game\_events. Si no hi és,
busqueu-la a Prefabs i arrossegueu-la a l\'escena.

A baix, a Prefabs, agafem basic\_entities\_dire.vmap i ho arrosseguem a
la ubicació del mapa on volem que una facció comenci. Fem el mateix amb
basic\_entities\_radiant.vmap.

Per a col·locar les bases, arrosseguem al mapa
structure\_ancient\_radiant i structure\_ancient\_dire. En les
propietats de l\'objecte (a baix a la dreta), canviem el Target Name a
BaseA i BaseB, respectivament. També canviem Set Vulnerable On Creep
Spawn a No, i Invulnerability Link Count a 1.

El *target name* s\'utilitza per referenciar aquest objecte des
d\'altres esdeveniments. Quan destruïm una torre de l\'equip A, enviarem
un esdeveniment amb el *target name* BaseA per fer que la base es torni
vulnerable. Set Vulnerable On Creep Spawn fa que l\'objecte sigui
atacable des de l\'inici de la partida, per la qual cosa hem canviat el
seu estat a No. Invulnerability Link Count defineix quantes torres
«protegeixen» la base de manera directa. Només tindrem una torre
connectada.

Imatge 21.

![Imatge 21.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_021.jpg)

Ara col·loquem una torre per a cada facció. Arrosseguem al mapa
structure\_tower\_radiant i structure\_tower\_dire, i les col·loquem
prop de la base corresponent. A les propietats posem TowerLocation a
middle\_tier\_1.

Si llancem el *mod*, veurem que tot és jugable, però quan destruïm la
torre enemiga, la base segueix sent invulnerable. Necessitem crear un
esdeveniment que la faci vulnerable.

Imatge 22.

![Imatge 22.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_022.jpg)

A l\'Asset Browser (pestanyes de baix), fem clic a la fletxa d\'Assets i
seleccionem Entity IO. Seleccionem la TorreA i a la pestanya Outputs
cliquem a Add i definim el següent esdeveniment:

-   My output named: "OnTowerKilled"

-   Target entities named: "BaseA"

-   Via this input: "ReduceInvulnCount"

Fem el mateix amb la TorreB, amb un *target entity* que apunti a BaseB.

Quan una torre caigui, la base rebrà un esdeveniment per reduir la seva
invulnerabilitat a 1 i tornar-se vulnerable.

El joc ja és «guanyable», però ens falta alguna cosa elemental en un
MOBA: les onades de *creeps* o *mobs*. Necessitarem col·locar un edifici
(Barracks) que instancia els *creeps*, i després definir la ruta que
seguiran fins a la base enemiga.

Col·loquem structure\_barracks\_melee\_radiant al mapa arrossegant-lo
des de l\'Asset Browser. El posarem prop de la base, amagat darrere de
la torre. Farem el mateix amb structure\_barracks\_melee\_dire. Les
propietats seran les següents:

● Target Name = "BarracksA"

● Vulnerable On Creep Spawn = "No"

● Invulnerability Link Count = "1"

● Barracks Location = "middle"

Utilitzem un esdeveniment similar al que hem fet per a les torres, de
manera que en destruir la torre, el Barracks redueixi el seu
*invulnerability link count* en 1 i es torni vulnerable.

Obrim l\'Entity Tool fent clic en la bombeta de l\'esquerra o prement
*shift* + I. En el *dropdown* seleccionem npc\_dota\_spawner\_good\_mid
i cliquem enfront dels nostres *barracks* per col·locar el *spawner*. A
les propietats posem:

-   Name: "SpawnA"

-   First Waypoint: "waypointA1"

Imatge 23.

![Imatge 23.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_023.jpg)

En l\'Entity Tool busquem path\_corner i el col·loquem al mapa. Aquest
serà el primer *waypoint* o lloc al qual es dirigiran els *creeps* que
surtin del *spawner*. A les propietats posem:

-   Name = "waypointA1"

-   Next Stop Target = "waypointA2"

Col·loquem un nou path\_corner al costat de la base enemiga i posem:

-   Name = "waypointA2"

Podem comprovar com una sèrie de línies verdes connecten els
path\_corners o *waypoints*, ja que els hem anat connectant
indirectament mitjançant la propietat Next Stop Target.

Finalment, col·loquem una entitat info\_target; és igual on. Aquesta
entitat és el que es diu un *staging node*, que simplement actua com a
emmagatzematge virtual dels *creeps*. S\'utilitza per millorar el
rendiment. A Name posem npc\_dota\_spawner\_good\_mid\_staging.

Repetim el procés per a l\'altra facció utilitzant un
npc\_dota\_spawner\_bad\_mid i nous *spawners* i path\_corners per
definir la ruta dels *mobs* d\'aquesta facció. L\'info\_target tindrà un
Name = npc\_dota\_spawner\_bad\_mid\_staging.

Amb F9 podem compilar i executar el nostre mapa. Per fi tenim el nostre
propi *mod* de Dota 2 llest per jugar i compartir amb el món.

Per a més informació i detalls, la wiki oficial ofereix tota la
informació necessària:
[https://developer.valvesoftware.com/wiki/dota\_2\_workshop\_tools/level\_design/creating\_a\_dota-style\_map](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Level_Design/Creating_A_Dota-Style_Map)

Imatge 24.

![Imatge 24.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_024.jpg)


**Repte 03**

Expandiu el mapa definint tres rutes de *creeps* i col·locant un mínim
d\'una torre per ruta.

### 5. Solucions als reptes

#### 5.1. Repte 01

Solució lliure.

#### 5.2. Repte 02

Imatge 25.

![Imatge 25.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247902/html5/img/pid_00247902_025.jpg)