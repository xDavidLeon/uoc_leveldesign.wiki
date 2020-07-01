**PID_00272084**

Índex
-----

-   **1. [Funcions d\'un dissenyador de nivells](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aab5)**

-   **2. [Mecàniques del joc](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aab7)**

    -   2.1. [Personatge principal](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aab7b5)

    -   2.2. [Enemics](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aab7b6)
    -   2.3. [L'escenari]
(http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aab7b7)

-   **3. [Concepció d\'un esbós](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aab9)**

-   **4. [Primer esborrany del nivell amb caixes](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aac11)**

    -   4.1. [Per què no afegim detalls en aquesta fase?](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aac11c10)

-   **5. [Joc d\'anàlisi](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aac13)**

    -   5.1. [Conclusions de l\'anàlisi](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/PID_00247898.html#w31aac13c84)

### 1. Funcions d\'un dissenyador de nivells

Si busquem a Viquipèdia què és el disseny de nivells, obtenim aquesta
descripció:

> «**Disseny de nivells**, **disseny d\'entorns o mapatge del joc** és
> una disciplina del desenvolupament de videojocs que se centra en la
> creació dels nivells dels videojocs (llocs, escenaris o missions).
> Això es fa normalment usant un editor de nivells, una eina de
> desenvolupament de jocs dissenyada per a la construcció dels nivells;
> no obstant això, alguns jocs presenten eines d\'edició de nivells
> incorporades. El disseny de nivells és alhora un procés artístic i
> tècnic».
>
> Font:
> Viquipèdia <https://ca.wikipedia.org/wiki/Disseny_de_nivells>

Amb aquesta definició, podem tenir una idea clara de la funció principal
d\'un dissenyador de nivells, que no és una altra que muntar els
escenaris on el jugador podrà interactuar amb el videojoc que estem
desenvolupant. Això que, com ho indica el nom mateix, sembla tan senzill
i obvi comporta molts detalls de gran importància que poden fer que un
videojoc sigui molt bo o bé que sigui un autèntic fracàs.

Què passaria si en un videojoc no s\'il·luminés correctament una porta i
el jugador no la trobés? O si hi hagués un objecte que obstaculitzés un
element important per al desenvolupament de la trama del joc i no
poguéssim agafar-lo? O, pitjor encara, si no hi hagués una sortida i no
poguéssim avançar? Totes aquestes preguntes tenen la seva resposta en el
dissenyador de nivells, que és l\'encarregat de posar tots els elements
necessaris en un ordre correcte perquè el nivell sigui
completament** jugable i divertit**.

Un **nivell perfecte** per a un dissenyador de nivells podria ser aquell
en què **no fa falta explicar res al jugador**, que va descobrint per si
sol tots els elements de *gameplay* del joc i els elements amb els quals
pot interactuar. I al final del nivell, al jugador li ha suposat un
repte i una bona dosi de diversió. Però arribar a això no és gens
senzill, i moltes vegades no es pot aconseguir.

Avui dia, en una empresa petita/mitjana, és normal trobar-nos que el
dissenyador de nivells és qui també dissenya el joc (*game designer*).
En altres empreses, la tasca de dissenyar els nivells pot recaure en
algun artista. Aquestes empreses no tenen prou diners per ocupar una
plaça estrictament dedicada a aquest lloc de treball, i segurament
tampoc el valoren com un lloc imprescindible per dur a terme el
projecte.

Quin és, doncs, el perfil del dissenyador de nivells?

Enrique Colinet, dissenyador de nivells a Yager Development, diu:

> «\[...\] **per ser dissenyador de nivells no hi ha un perfil concret,
> sinó que depèn del tipus de joc en què ha de treballar**. No es podria
> dir que un dissenyador de nivells que sàpiga més sobre arquitectura
> serà més bo dissenyant puzles que un que té un perfil més artístic.
> L'assoliment més gran per a un dissenyador de nivells és crear un
> nivell divertit emprant el mínim nombre d\'estímuls visuals o
> jugables. És molt difícil, però no impossible».
>
> Yager Development: <http://www.yager.de/>

Imatge 1.

![Font: http://www.fsgamer.com/como-trabaja-un-disenador-de-niveles-20140807.html](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_001-1.jpg)

Font:
http://www.fsgamer.com/como-trabaja-un-disenador-de-niveles-20140807.html

> «El dissenyador de nivell ha d\'analitzar cada moviment possible del
> jugador, comprovar cada escenari i estar segur que ho controla tot; no
> es pot deixar res de la situació sense predicció o prendre riscos. És
> una mica com jugar a ser déu, però sobretot el jugador no pot veure't
> els dits, perquè se sentirà enganyat. Com es veuria si el jugador
> sortís per una porta destruïda, es girés i veiés una nova porta de
> metall materialitzant-se, només perquè volia bloquejar-se-li el camí
> de retorn? Ell estava sentint l\'estat d\'ànim, creia que era un
> soldat i se li acaba de recordar que això només és un joc de merda.
> Mira, sense mans! Màgia pura!».
>
> Szymon Barchan, *level designer* a People Can Fly.

Imatge 2.

![Imatge d\'un dels treballs de l\'estudi People Can Fly. Aquí, l\'acabat
final que veurà el jugador quan jugui a aquest títol.  Font: http://www.gamedev.net/page/resources/_/creative/game-design/life-of-a-level-designer-r3121](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_002.jpg)

Imatge d\'un dels treballs de l\'estudi People Can Fly. Aquí, l\'acabat
final que veurà el jugador quan jugui a aquest títol. Font:
<http://www.gamedev.net/page/resources/_/creative/game-design/life-of-a-level-designer-r3121>

Imatge 3.

![Imatge d\'un dels treballs de l\'estudi People Can Fly. Aquí, el disseny
que hi ha darrere d\'aquest nivell perquè el jugador pugui jugar i
interactuar amb aquest escenari. Fuente: http://www.gamedev.net/page/resources/_/creative/game-design/life-of-a-level-designer-r3121](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_003.jpg)

Imatge d\'un dels treballs de l\'estudi People Can Fly. Aquí, el disseny
que hi ha darrere d\'aquest nivell perquè el jugador pugui jugar i
interactuar amb aquest escenari. Font: <http://www.gamedev.net/page/resources/_/creative/game-design/life-of-a-level-designer-r3121>

Podem veure que no és fàcil definir un perfil ideal per a un dissenyador
de nivells; no té per què ser millor un dissenyador de nivells amb una
gran experiència en entorns i mapats que un que tingui uns coneixements
més artístics. No obstant això, sí que podem dir que el dissenyador de
nivells ha de tenir aptituds en tres temàtiques bàsiques:

-   **Aptituds en *gameplay***. Sens dubte, és l\'aspecte més important
    dels tres. El dissenyador de nivells ha de saber que està guiant en
    tot moment un usuari que no cal que sàpiga absolutament res del que
    té davant. A més, a aquest usuari li ha de suposar un repte, i al
    mateix temps, aquest repte ha de ser prou divertit com per seguir
    amb el joc.
	
	Com hem dit anteriorment, les dues coses no són fàcils
    d\'aconseguir, i molts jocs fracassen precisament per la falta d\'un
    dels dos elements en determinades fases del joc.

-   **Aptituds artístiques**. El dissenyador de nivells no modela ni
    texturitza els elements de l\'escenari, però sí que és l\'encarregat
    de posar-los en aquest entorn. Per tant, ha de tenir nocions de
    composició d\'elements perquè almenys l'ordre en què es disposen
    dins de l\'escenari sigui agradable i no una mera composició
    aleatòria.

-   **Aptituds tècniques**. Com els coneixements artístics, també és
    important tenir bones nocions tècniques. Per exemple, en un editor
    de nivells hi ha moltes eines i opcions que cal saber dominar si
    volem treure el màxim rendiment a les nostres creacions.

Gràfica 1.

![Gráfica 1.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_004-1.gif)

A més d\'aquestes aptituds que hem vist, el dissenyador de nivells
sempre ha de tenir en compte altres aspectes importants que no vénen
determinats pels coneixements del dissenyador, sinó pel nivell o el
videojoc que estiguem desenvolupant.

Abans de posar-nos a dissenyar el nivell, hem de saber a
quina** plataforma va dirigit el joc** per conèixer les limitacions
tècniques a les quals haurem d\'enfrontar-nos. I parlem d\'enfrontament
perquè, realment, aconseguir que un nivell llueixi tant com sigui
possible dins de les limitacions de la plataforma a la qual va dirigit
no és una tasca senzilla.

Això fa que la **qualitat gràfica **del joc pugui ressentir-se'n, i serà
feina del dissenyador de nivells decidir quins elements gràfics posa a
l\'escena (que podem anomenar *props*) i quins elements deixa fora.
Aquests *props* poden ser objectes com cases, arbres, pedres, decoració,
etc. L\'objectiu del dissenyador de nivells serà intentar sempre
aconseguir que un nivell llueixi al màxim possible des del punt de vista
visual, però sempre sense afectar el *framerate* del joc (és a dir, fent
que el joc es mogui amb fluïdesa, sense cap salt ni alentiment de
l\'acció).

Finalment, un altre aspecte fonamental per al dissenyador de nivells
serà **la comprovació i la correcció de *bugs ***(errors que es detecten
en el joc). És tant o més important aquest punt que el disseny del
nivell en si mateix, ja que un nivell mal comprovat pot tenir errors que
no hem detectat prèviament. Cal passar temps jugant i rejugant en un
nivell fins a deixar-lo ben polit.

I la persona que comprova el nivell no ha de ser sempre la mateixa, sinó
que** l'han de provar diverses persones** i, si pot ser, que no hagin
tingut cap contacte amb el joc i, encara millor, si no en saben
absolutament res. Per què? Perquè és més que probable que trobin petits
o grans *bugs* en el joc que a nosaltres se\'ns escapen. Hem jugat
tantes vegades al mateix nivell dissenyat que tenim moltes coses ja
«viciades», i és molt important que algú de fora, sense cap contacte
previ, el provi per veure el comportament que té davant el joc i
poder-hi trobar errors on crèiem que no n'hi havia cap.

### 2. Mecàniques del joc

Abans de fer-nos determinades preguntes («quants objectes posaré en
aquesta part de l\'escenari?», «aquí hi posaré un parany?», «poso un
element sorpresa a l\'inici o al final del mapa?», «quants enemics
hauria de posar-hi?»...), el primer i essencial és saber tots els
detalls en relació amb la jugabilitat o *gameplay* del joc.

#### 2.1. Personatge principal

Imatge 4.

![Fonts: http://vignette4.wikia.nocookie.net/smbz/images/0/02/Theperfi%C3%B1lMario.png/revision/latest?cb=20120509193446&path-prefix=eshttps://www.wired.com/images_blogs/gamelife/2013/05/marioworld_660.jpghttp://info.sonicretro.org/images/0/04/Unleashed_Sonic.pnghttp://www.vizzed.com/vizzedboard/retro/user_screenshots/saves17/178800/Sonic%20the%20Hedgehog_Mar17%2018_11_12.png](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_005.jpg)

Fonts: <http://vignette4.wikia.nocookie.net/smbz/images/0/02/Theperfi%C3%B1lMario.png/revision/latest?cb=20120509193446&path-prefix=es><https://www.wired.com/images_blogs/gamelife/2013/05/marioworld_660.jpg><http://info.sonicretro.org/images/0/04/Unleashed_Sonic.png><http://www.vizzed.com/vizzedboard/retro/user_screenshots/saves17/178800/Sonic%20the%20Hedgehog_Mar17%2018_11_12.png>

Què passaria si intercanviéssim Mario i Sonic i els poséssim al món de l\'altre sense canviar-los cap de les
seves habilitats? Podríem acabar els nivells? Recollir totes les
monedes? Derrotar tots els enemics?

La resposta a totes les preguntes és **no**, encara que probablement
podríem avançar algun nivell. Però cada nivell dels jocs de Mario i
Sonic va ser creat comptant prèviament amb les habilitats dels
protagonistes, i canviar a la meitat o al final del nivell alguna de les
habilitats del personatge podria fer-nos tirar directament tot el nivell
a la paperera de reciclatge.

Hem de saber quins moviments podrà realitzar el nostre personatge,
quines accions podrà dur a terme, si podrà recollir objectes, si podrà
córrer, si podrà córrer més ràpid, saltar, fer un salt doble, lliscar
pel terra, disparar amb un arma de foc, amb un arc, etc. Tot això hem de
tenir-ho molt clar abans de posar-nos a esbossar el nostre nivell amb
paper i llapis.

Sense tots aquests coneixements previs de les** habilitats del nostre
personatge**, estaríem fent un disseny de nivell totalment a cegues. No
podem plantejar un nivell pensant que podem disparar a un enemic amb un
arma de foc i després que el nostre personatge només pugui agafar una
corda en tot el nivell.

La persona que ha de facilitar-nos aquesta informació és el *game
designer*. Com ja hem comentat, és normal que en les empreses petites o
mitjanes la feina de dissenyar el nivell recaigui sobre el mateix *game
designer*. Així, doncs, abans de posar-nos a dissenyar el nivell hem de
tenir molt clar què podrem fer, i què no, amb el nostre personatge.

Imatge 5. Videojoc Super Smash Bros

![Font: http://as01.epimg.net/epik/imagenes/2016/10/21/portada/1477072875_582690_1477073879_sumario_normal.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_006.jpg)

Font: <http://as01.epimg.net/epik/imagenes/2016/10/21/portada/1477072875_582690_1477073879_sumario_normal.jpg>

#### 2.2. Enemics

De la mateixa manera que el nostre personatge principal, hem de tenir
definits **quins tipus d\'enemics hi haurà en el joc i quines habilitats
tindran**.

Definir els enemics als quals haurà d\'enfrontar-se el nostre
protagonista és també una bona manera d\'acabar de definir el nostre
personatge principal i les seves característiques. No podem pensar, per
exemple, en uns enemics que disparin al nostre personatge i que aquest
no pugui cobrir-se amb alguna cosa o no pugui esquivar els trets.

Així, doncs, és important saber com seran els enemics per poder
interactuar amb ells i el nostre personatge principal.

La persona encarregada de facilitar-nos aquesta informació torna a ser
el *game designer*, que, com ja hem dit, pot ser que sigui la mateixa
persona que dissenya els nivells.

Imatge 6.

![Font: http://the-void.co.uk/wp-content/uploads/2013/08/roguesgallerycover.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_007.jpg)

Font: <http://the-void.co.uk/wp-content/uploads/2013/08/roguesgallerycover.jpg>

#### 2.3. L\'escenari

Quantes vegades hem pensat alguna d\'aquestes frases mentre jugàvem a un
dels nostres videojocs favorits?

«Encara sort que hi havia aquesta taula a terra i he pogut posar-me a
recer dels trets».

«Uf! Sort que he recollit aquesta vida extra, perquè si no, no passo el
nivell ni de broma».

«Sort que he disparat a aquest barril de gasolina i tot ha saltat pels
aires, perquè si no, segur que no surto viu d\'aquesta pantalla».

Cal tenir en compte que darrere de tots aquests pensaments, que
segurament hem tingut alguna vegada i que hem pogut atribuir a la
fortuna o també a la nostra destresa (una mica d\'això hi ha, per
descomptat), darrere de tot això, **hi ha una persona que ha pensat com
havia de col·locar cadascun d\'aquests objectes i com havia d\'ajudar el
jugador a trobar-los**. Ha pensat a col·locar la taula, a deixar-vos
recollir aquesta vida extra i a posar-vos el barril de gasolina en el
punt perfecte perquè us adonéssiu que era allí. **Aquesta persona és el
dissenyador de nivells**, de manera que quan us torni a passar una
situació així, agraïu-li l'ajuda en aquest mapa.

Així doncs, com veiem, l\'escenari i els objectes que hi col·loquem
també són elements importants i ens poden arruïnar un nivell si no sabem
exactament com posar-los.

Quan ja hem definit els personatges i les habilitats del nostre
protagonista i els seus enemics, començarem a preguntar-nos per
l\'escenari i hi interactuaran els personatges.

Els elements de l\'entorn han d\'ajudar el jugador a poder fer les
accions que són capaces de fer els nostres personatges, i com veurem més
endavant, serveixen també de guia per superar els reptes que planteja el
nivell.

Imatge 7. Videojoc Call of Duty: Modern Warfare 3

![Font: http://static3.fore.4pcdn.de/premium/Screenshots/bc/80/2285762-vollbild.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_008.jpg)

Font: <http://static3.fore.4pcdn.de/premium/Screenshots/bc/80/2285762-vollbild.jpg>

### 3. Concepció d\'un esbós

Quan tenim definits tant el personatge principal com els enemics i els
elements que volem que tingui l\'escenari, sembla fàcil pensar que ja
podem encendre l\'ordinador i posar-nos a dissenyar el nostre nivell en
un editor de nivells, oi? La resposta correcta hauria de ser «no».

**És molt recomanable agafar primer paper i llapis i dibuixar el nostre
nivell a mà**, traçar el camí del nostre personatge principal fins al
final del nivell, marcar per on podrà i per on no podrà passar, els
objectes que podrà recollir, els elements de l\'entorn que l'ajudaran o
li dificultaran el pas, on es col·locaran els enemics d\'entrada, etc.

Imatge 8.


![Font: http://blog.touchmypixel.com/wp-content/uploads/2009/04/underwater_progression.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_009.jpg)

Font: <http://blog.touchmypixel.com/wp-content/uploads/2009/04/underwater_progression.jpg>

Fer aquest dibuix a mà pot semblar una ximpleria o una pèrdua de temps.
Però realment pot ajudar-nos a adonar-nos d\'un munt de coses en les
quals no havíem pensat anteriorment i que, més tard, segur que ens
haguessin fet perdre molt més temps, perquè les hauríem hagut de
corregir quan haguéssim començat amb l\'editor de nivells. A més, amb
aquest dibuix tindrem una visió global de com volem que sigui el nivell
i podrem veure la ubicació de la majoria dels elements importants que hi
aniran. I tot això ens servirà per plasmar-ho de forma més eficaç a
l\'editor de nivells (per exemple, veure si la ruta que havíem pensat
per sortir d\'un lloc és la millor o si hi ha alternatives més
adequades; com podrà cobrir-se el nostre personatge si li arriben
diversos enemics de diferents fronts; on col·locar diferents objectes
importants per al nostre personatge; on posar els punts de control
o *checkpoints*, etc.).

Imatge 9. Mapa d\'un nivell del videojoc Duke Nukem Forever

![Font: http://gamearch.com/wp-content/uploads/2009/05/49844_dukenukemforever-leveldrawing-02_normal.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_010.jpg)

Font: <http://gamearch.com/wp-content/uploads/2009/05/49844_dukenukemforever-leveldrawing-02_normal.jpg>

Imatge 10.

![Font: http://3.bp.blogspot.com/-EyzNaaJv56c/UJobshBnrSI/AAAAAAAABBc/YBmYFzkNQcE/s1600/Rough_Top_Down.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_011.jpg)

Font: <http://3.bp.blogspot.com/-EyzNaaJv56c/UJobshBnrSI/AAAAAAAABBc/YBmYFzkNQcE/s1600/Rough_Top_Down.jpg>

Imatge 11.

![Font: http://3.bp.blogspot.com/-4w7m6UGpkFw/UJobr1rpykI/AAAAAAAABBU/nBWaqLl0hO8/s640/NCallow_TopDown.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_012.jpg)

Font: <http://3.bp.blogspot.com/-4w7m6UGpkFw/UJobr1rpykI/AAAAAAAABBU/nBWaqLl0hO8/s640/NCallow_TopDown.jpg>

Imatge 12. Yoal Hernalesteen (*game and level designer*). Un altre
exemple bastant més detallat fet per un *game and level designer* que ha
treballat a Gameloft, Ninja Theory (Devil May Cry), i ara a Ubisoft
Paris Mobile

![Font: http://www.yoanhernalesteen.com/wp-content/uploads/2011/04/Level_Yoan_Hernalesteen.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_013z.jpg)

Font: <http://www.yoanhernalesteen.com/wp-content/uploads/2011/04/Level_Yoan_Hernalesteen.jpg>

Finalment, i per tal que us adoneu de la importància dels esbossos i de
com s\'han utilitzat des de fa bastants anys, al desembre de 2016, amb
la celebració del trentè aniversari de la sortida d\'un dels videojocs
mítics per excel·lència, The Legend of Zelda, Nintendo va treure a la
llum alguns dels esbossos que es van utilitzar per a aquest fantàstic
videojoc de la consola Nintendo de 8 bits.

Imatge 13.

![Imatge 13.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_014.jpg)

Imatge 14.

![Imatge 14.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_015.jpg)

Imatge 15.

![Imatge 15.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_016.jpg)

Imatge 16. Aquests esbossos són obra de Takashi Tezuka i es poden comprar amb el mapa del joc final.

![Imatge 16. Aquests esbossos són obra de Takashi Tezuka i es poden comprar amb el mapa del joc final.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_017.jpg)

Imatge 17. Mapa d\'Hyrule, on podem descobrir-hi alguns dels secrets.

![Font: https://www.nintendo.co.uk/News/2016/December/Take-a-look-behind-the-scenes-with-design-documents-from-The-Legend-of-Zelda--1169414.html](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_018z.jpg)

Font: <https://www.nintendo.co.uk/News/2016/December/Take-a-look-behind-the-scenes-with-design-documents-from-The-Legend-of-Zelda--1169414.html>

### 4. Primer esborrany del nivell amb caixes

Sabem totes les característiques del nostre personatge principal, dels
enemics i de l\'entorn gràcies a l\'esbós que hem fet amb llapis i
paper. Ara sí que és el moment d\'encendre el nostre ordinador i
posar-nos a treballar amb un editor de nivells.

En primer lloc, necessitem veure quina és l\'escala del nivell,
fixar-nos en les proporcions dels elements de l\'entorn i en la
circulació del nostre personatge per l\'interior del mapa; en
definitiva, en la composició global del nivell. La millor manera per
adonar-nos d\'això és començar a construir el nivell amb algun element
que sigui ràpid de crear a l\'escenari i que ens serveixi també per a la
funció que desenvoluparà al nivell final. Aquest element en el disseny
de nivells se sol anomenar *block design* o *blockout* ('disseny de
blocs'), i també *white box* ('caixa blanca'), ja que utilitzarem caixes
de color blanc, que sol ser el color per defecte de les caixes en els
editors de nivells.

Imatge 18.

![Font: http://www.gamasutra.com/db_area/images/blog/225061/block2.png](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_019.jpg)

Font: <http://www.gamasutra.com/db_area/images/blog/225061/block2.png>

Per a aquesta fase no fa falta afegir detalls a l\'escena; els deixarem
per més endavant. Realment, aquesta tècnica és molt semblant a la
pintura o l\'escultura, en les quals primer es crea una silueta del
model que s\'ha de representar i posteriorment s\'hi afegeixen els
detalls.

#### 4.1. Per què no afegim detalls en aquesta fase?

Encara que no és fàcil, cal tenir una mica de paciència i assegurar-se
que el nivell funciona com esperem amb les caixes. Segur que hem de
canviar coses de lloc, que hem de posar o treure coses, etc. Si en
aquesta fase ja es treballa amb elements detallats, el més probable és
que, si hi ha algun element que després no utilitzarem, això us suposi
una pèrdua de temps, a vosaltres i a la resta de les persones de
l\'equip, a més d\'una pèrdua de diners.

L\'important és que ens adonem de l\'espai que ocupen els elements de
l\'escenari, de la posició que ocupen, de com interactuaran amb el
nostre personatge i amb els enemics, i finalment, de les grandàries
reals del mapa.

Imatge 19.

![En aquest exemple, veiem com podem representar una cadira en l\'escenari
(no fa falta detallar-la; és suficient saber el lloc que ocuparà). Font: http://www.gamasutra.com/db_area/images/blog/225061/exemple.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_020.jpg)

Així, podem adonar-nos, per exemple, de les grandàries reals del mapa,
del salt de longitud que té el nostre protagonista per posar caixes que
representaran paranys, de si pot posar-se a recer en algun lloc concret
o si falten elements per a fer-ho, de si en algun camí quedem encallats
quan, en el disseny, pensàvem que no seria així, i de molts detalls que,
abans de posar-nos a deixar el nivell bonic, cal tenir molt en compte en
relació amb la seva jugabilitat.

Imatge 20.

![Font: http://dannyquesada.weebly.com/uploads/5/5/1/0/5510136/9371460_orig.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_021.jpg)

Font: <http://dannyquesada.weebly.com/uploads/5/5/1/0/5510136/9371460_orig.jpg>

### 5. Joc d\'anàlisi

En els temes anteriors hem vist la importància que té el dissenyador de
nivells per a un videojoc, i hem après alguns dels aspectes importants
que ha de tenir en compte abans i durant el procés de creació d\'un
nivell.

En el primer punt comentàvem una frase:

> «Un** nivell perfecte** per a un dissenyador de nivells podria ser
> aquell en el qual **no fa falta explicar res al jugador**, que va
> descobrint per si mateix tots els elements de *gameplay* del joc i els
> elements amb els quals pot interactuar, i a més fa que l\'usuari es
> diverteixi i al mateix temps s\'enfronti a un bon repte».

Doncs bé, l\'any 1985 els senyors Shigeru Miyamoto i Takashi Tezuka van
aconseguir precisament això amb el joc Super Mario Bros de la Nintendo
de 8 bits.

Imatge 21.
![Font: https://images.eurogamer.net/2015/usgamer/MarioMakerBookSpot2.jpg](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_022.jpg)

Font: <https://images.eurogamer.net/2015/usgamer/MarioMakerBookSpot2.jpg>


A mitjan anys vuitanta, els videojocs no eren ni molt menys tan populars
com ho són avui; eren gairebé desconeguts per a la majoria de la
societat. Per això, aconseguir que persones que no havien agafat mai un
comandament de consola o que no havien vist ni tan sols un videojoc
aprenguessin a jugar al Super Mario Bros sense cap tutorial, sense cap
explicació dels controls abans de començar, va fer que aquest joc es
considerés com un gran exemple en el disseny de nivells i un dels grans
clàssics de la història dels videojocs.

Analitzem-lo:

-   **Menú principal**. Només podem escollir un jugador o dos jugadors
    per començar la partida. No podem fer res més.

Imatge 22.

![Imatge 22.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_023.jpg)

Imatge 22.

-   **Inici de la partida**. Aquí veiem en Mario completament sol, sense
    cap objecte ni cap text d\'ajuda, únicament el fons de l\'escenari.
    Com saben els usuaris què han de fer? La primera pista que tenim és
    que Mario mira cap a la dreta, i la segona és que està situat en la
    part esquerra de la pantalla, la qual cosa deixa molt espai buit a
    la seva dreta.

    En avançar els primers passos amb Mario, veiem com la càmera es
    desplaça d\'esquerra a dreta seguint el personatge. Això ens fa
    deduir que el primer que cal fer és avançar cap a la dreta i que
    aquest serà el nostre principal objectiu durant el joc.

Imatge 23.

![Imatge 23.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_024-1.jpg)

Imatge 24.

![Imatge 24.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_025.jpg)

-   **Primer enemic**. Avancem una mica i ens trobem dos elements nous.
    Un és un interrogant que parpelleja, ben contrastat amb el fons, que
    ens està dient que hem de fer alguna cosa amb ell. I l\'altre és un
    enemic que surt pel costat dret de la pantalla.

    Per què sabem que és un enemic? Primerament perquè ve directe cap a
    nosaltres, i després per les celles de dolent que té.

    Com enfrontar-nos-hi? Si el toquem, descobrirem que perdem una vida
    i que cal tornar a començar, de manera que haurem de trobar un altre
    mètode per derrotar-ho. Aquí és on descobrirem el salt, si és que no
    ho havíem fet abans amb l\'interrogant que parpelleja.

Imatge 25.

![Imatge 25.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_026.jpg)

Imatge 26.

![Imatge 26.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_027.jpg)

Imatge 27.

![Imatge 27.]http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_028.jpg)

-   **L\'interrogant**. Segurament amb anterioritat hem descobert que el
    nostre personatge ha de saltar per no morir amb l\'enemic.

    D\'aquesta manera, és fàcil ara endevinar que cal saltar per tocar
    l\'interrogant que parpelleja i descobrir què és el que amaga.

    El primer interrogant amaga una moneda; veiem que puja el comptador
    de monedes. I en el segon interrogant apareix un xampinyó. Deu ser
    bo o dolent?

    L\'aspecte del xampinyó no ens fa pensar que sigui dolent (no té les
    celles que tenia l\'anterior enemic, per exemple). A més, quan surt,
    avança en la mateixa direcció que Mario, i els dissenyadors gairebé
    obliguen el jugador a agafar-lo, ja que cau, rebota a la canonada i
    va cap a ell. D\'aquesta manera, podem deduir que serà alguna cosa
    bona d'agafar.

    I efectivament, veiem com després d\'agafar el xampinyó ens han
    donat punts. A més, el nostre protagonista s\'ha convertit en un
    personatge més gran, la qual cosa posteriorment descobrirem que
    serveix per no perdre la vida la primera vegada que el toqui un
    enemic.

Imatge 28.

![Imatge 28.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_029.jpg)


Imatge 29.

![Imatge 29.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_030.jpg)


-   **Saltar**. Ja hem après a saltar amb el botó de salt, però faltava
    una cosa en la qual potser els usuaris encara no s\'havien fixat.

    Si deixem més o menys temps premut el botó de salt, el nostre
    personatge pot saltar més o menys distància.

    Com pot adonar-se d\'això, l\'usuari?

    Posant dues canonades característiques del joc una més alta que
    l\'altra. D\'aquesta manera, el jugador ha de trobar i adonar-se que
    mantenint el botó més temps premut, en Mario salta més alt.

Imatge 30.

![Imatge 30.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_031.jpg)

-   **Flor i estrella**. Seguim amb el nivell i en un dels interrogants
    ens apareix una flor parpellejant. Quan l'agafa, en Mario apareix
    amb un vestit diferent. Aparentment és igual que abans, però tenim
    encara un botó del comandament que no sabem què fa. El premem i
    «bingo»: amb aquest vestit en Mario llança boles de foc.

    Una mica més endavant, ens apareix una estrella. Com podem saber que
    ens fa invencibles durant una estona?

    Quan l'agafa, en Mario comença a parpellejar i canvia la música del
    joc, la qual cosa significa que aquest *power up* que acabem de
    recollir té un temps limitat. I ens vénen de seguida dos enemics de
    cara; en saltar per sobre del primer, veiem com es mor de manera
    diferent a l\'habitual, i el segon és probable que ens toqui i vegem
    com mor només pel fet de tocar-nos. Així deduïm que som invencibles.

Imatge 31.

![Imatge 31.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_032.jpg)

Imatge 32.

![Imatge 32.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_033.jpg)

-   **Final**. Al final del nivell, haurem de penjar-nos en una bandera.
    Aconseguirem més puntuació saltant més amunt.

Imatge 33.

![Imatge 33.](http://materials.cv.uoc.edu/daisy/Materials/PID_00247898/html5/img/pid_00247898_034.jpg)


#### 5.1. Conclusions de l\'anàlisi

En aquesta anàlisi del primer nivell del videojoc Super Mario Bros, hem
vist com els dissenyadors van fer un gran treball de disseny de nivells,
presentant el joc d\'una manera en què és l\'usuari qui ha d\'anar
descobrint totes les opcions per si mateix i aprenent a mesura que va
avançant.

Aquesta premissa és molt important. No obstant això, avui dia molts
videojocs cauen en l\'error de presentar extensos tutorials. En la
nostra empresa sempre diem una frase: «la gent no llegeix», la qual cosa
significa que són molts els usuaris que volen jugar ràpid, se salten els
tutorials i no llegeixen gairebé res del que se\'ls explica.

Així doncs, si el nostre videojoc necessita un aprenentatge per avançar
en la història o per descobrir algun element nou de *gameplay*, hem
d\'anar amb compte de no abusar dels textos i buscar una forma
alternativa amb què l\'usuari pugui aprendre a jugar, perquè en cas
contrari fàcilment poden passar per alt aquesta explicació, i més
endavant, trobar-se encallats en el joc. Això podria provocar la
frustració de l\'usuari i l\'abandonament del videojoc.