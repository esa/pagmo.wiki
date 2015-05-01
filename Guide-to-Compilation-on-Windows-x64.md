## Preliminaries ##

We assume your system has a freshly installed Windows 7. This guide will walk you through the necessary steps to
compile and install PyKEP module using minGW 64 bits.

* Install Python from the [official pages](https://www.python.org/). This tutorial was tested on versions 3.4.3 and 2.7.9. We assume you will install it for all users on your machine so that the python27.dll and python34.dll will be placed in the system directories. Place python directory on your root directory so that C:\Python27 or C:\Python34 exist.
 
* Install mingw. We used version 4.9.2. If necessary, select ([Installer we used](http://sourceforge.net/projects/mingw-w64/)) the following options: x86_64, posix threads, seh exceptions.

* Append C:\Program Files\mingw-w64\x86_64-4.9.2-posix-seh-rt_v4-rev2\mingw64\bin to the PATH environment variable and check that from a cmd window you can type gcc and get gcc: fatal error: no input file.
 
* Download boost source (we used [this link](http://sourceforge.net/projects/boost/files/boost/1.58.0/boost_1_58_0.tar.bz2/download)). Unzip it and rename the folder into boost, so that C:\boost\INSTALL is a correct path.

* Install cmake (we accessed it from http://www.cmake.org/download/)

## Patch Python ##

An include file from Python must be patched [original reference](http://ascend4.org/Setting_up_a_MinGW-w64_build_environment). Open the file c:\Python27\include\pyconfig.h (or c:\Python34\include\pyconfig.h), search for the text #ifdef _WIN64, which in our copy of this file was at line 141, and cut out the following three lines:

    #ifdef _WIN64
    #define MS_WIN64
    #endif

Now, search for the text 
    #ifdef _MSC_VER
, which in our copy of this file was at line 107. Paste in the cut-out lines, ABOVE the #ifdef _MSC_VER.

vai su "Setup Python for compilation of extensions "
fai quello che dicono qui:
Next, patch the  file:
Francesco • 15:14
che mmmmerda
15:15
Dario Izzo
Francesco Biscani
salva il file prima di ediare
editare
almeno se rifacciamo tutto verifichiamo che non mi sono dimenticato cose...
Francesco • 15:16
fatto
15:17
Dario Izzo
Francesco Biscani
ok... come e' l'installazione di mingw?
puoi anche scompattare boost e installare cmake intanto
Francesco • 15:18
minGW finito
boost -> finito
cmake ... devo ancora downloadare
15:19
Dario Izzo
Francesco Biscani
ok allora facciamo il setup di mingw
in teoria non e' ancora aggiunto al path giusto?
fai andare cmd.exe
Francesco • 15:19
fatto
15:19
Dario Izzo
Francesco Biscani
e prova a fare andare il comando "gcc"
fa qualcosa?
Francesco • 15:19
no
15:19
Dario Izzo
Francesco Biscani
dice comando non trovato?
o "no input files"?
Francesco • 15:20
la prima
15:20
Dario Izzo
Francesco Biscani
ok allora vai su pannello di contorllo -> system
Francesco • 15:20
wait .. dove e minGW?
15:20
Dario Izzo
Francesco Biscani
program files/mingw/...
Francesco • 15:20
ok si
15:20
Dario Izzo
Francesco Biscani
system variables
Francesco • 15:21
dai
daje
15:21
Dario Izzo
Francesco Biscani
edita la vriable "PATH"
e aggiungi il percorso:
C:\Program Files\mingw-w64\x86_64-4.9.2-posix-seh-rt_v4-rev2\mingw64\bin
dovrebbe essere queso
ma controlla
Francesco • 15:22
ok fatto checked funge
15:22
Dario Izzo
Francesco Biscani
adesso puoi invocare gcc giusto?
Francesco • 15:23
si
15:23
Dario Izzo
Francesco Biscani
ok controola anche che hai gendef
prova a chiamarlo
Francesco • 15:23
ok fatto
15:23
Dario Izzo
Francesco Biscani
ok allora adesso
copy the file c:\windows\system32\python27.dll into the folder c:\Python27\Libs
(quotando dal link precedente)
Francesco • 15:23
wait
perche?
15:24
Dario Izzo
Francesco Biscani
dobbiamo generare una nuova versione di quella libreria
compatibile con mingw64
solo per la compilazione
non occorre distribuirla
Francesco • 15:25
cmake va bene il 32 bit?
15:25
Dario Izzo
Francesco Biscani
si'
Francesco • 15:25
fatto
cmake a posto e nel path
15:27
Dario Izzo
Francesco Biscani
ok
Francesco • 15:27
py27.dll in Lib
15:27
Dario Izzo
Francesco Biscani
ok ora apri cmd.exe
Francesco • 15:27
ok
15:27
Dario Izzo
Francesco Biscani
cd c:\Python27\libs
apri gestione risorse e rinomina
python27.lib -> old-python27.lib
sempre dentro quella directory
Francesco • 15:28
ok
15:28
Dario Izzo
Francesco Biscani
ok da cmd ora dai:
gendef python27.dll
Francesco • 15:29
ma non cé'piu il file
e rinominato
15:29
Dario Izzo
Francesco Biscani
no il dll c'e'
Francesco • 15:29
dovevo duplicarlo?
15:29
Dario Izzo
Francesco Biscani
hai rinominato il lib
il dll lo hai copiato da system32
prima
Francesco • 15:30
il dll lo ho messo in Lib no libs
cosi avevi scritto (guarda il log)
15:30
Dario Izzo
Francesco Biscani
scusa
mettilo in libs
Francesco • 15:30
fatoo
15:30
Dario Izzo
Francesco Biscani
spostalo
Francesco • 15:30
gendef fatto
15:30
Dario Izzo
Francesco Biscani
niente messaggi di errore?
controlla che e' stato creato un file
c:\Python27\Libs\python27.def
Francesco • 15:31
No dice Found PE+ image
15:31
Dario Izzo
Francesco Biscani
di size non zero
Francesco • 15:31
si fatto
15:31
Dario Izzo
Francesco Biscani
ok adesso facciamo le boost allora
Francesco • 15:31
e facciamole!!!
15:31
Dario Izzo
Francesco Biscani
☺ scompatta da qualche parte
Francesco • 15:31
fatoo
15:31
Dario Izzo
Francesco Biscani
ora muovi dentro c:\boost per semplicita', cosicche' hai:
c:\boost\doc
c:\boost\tools
etc.
non ricordo esattamente la struttura del tar bz2
Francesco • 15:32
che intendi?
sono in boost
cd boost
15:33
Dario Izzo
Francesco Biscani
intendo che la struttura finale dovrebbe essere
Francesco • 15:33
quella che ho dowlodato
15:33
Dario Izzo
Francesco Biscani
c:\boost\b2
c:\boost\bjam
senza numeri di versione
Francesco • 15:34
b2 no
15:34
Dario Izzo
Francesco Biscani
ah gia'
viene creato dopo
Francesco • 15:34
bjam manco non dobbiamo ancora farle?
15:34
Dario Izzo
Francesco Biscani
c:\boost\doc
Francesco • 15:34
cut the crap
sto in boost ppi?
poi?
15:34
Dario Izzo
Francesco Biscani
cmd.exe
cd dentro boost
Francesco • 15:34
CI STOOOOO
15:35
Dario Izzo
Francesco Biscani
bootstrap.bat mingw
Francesco • 15:35
done
15:36
Dario Izzo
Francesco Biscani
b2 toolset=gcc link=shared,static -j 8
aspeta
quando parte ti dice all'inizio quali librerie ha trovato
controlla che effettivamentre compila boost python
come check
Francesco • 15:37
python checked
building
this will take a while
15:37
Dario Izzo
Francesco Biscani
ok
no non molto
con 8 processori...
Francesco • 15:37
ma che e sta puttanata del gendef?
io ne ho 4
15:38
Dario Izzo
Francesco Biscani
praticamente il Python che scarichi da python.org
non puo' funzionare con mingw64
perche' usa un formato delle librerie diverso
e' stato compilato con MSVC 64 bit
il gendef ti genera un qualche tipo di file che fa da ponte fra i due formati
Francesco • 15:39
ma patcheranno sta roba o sara per sempre cosi?
15:39
Dario Izzo
Francesco Biscani
boh.. c'e' un bug aperto su Python.org
ma e' esilerante e derpimente
Francesco • 59 minuti
non vedo la prima parte .. ☺
59 minuti
Dario Izzo
Francesco Biscani
basically
il problema stated nel bugreport e' A
Francesco • 59 minuti
che git scarico per windows ?
59 minuti
Dario Izzo
Francesco Biscani
il tizio assegnato al bug si ostina  cercare di risolvere un problema B
nonostante 10 persione gli dicano che il problema non e' quello
un dialogo fra sordi
https://msysgit.github.io/
Francesco • 58 minuti
j8 e stato ottimistico ..
53 minuti
Dario Izzo
Francesco Biscani
lol
pensavo avessi una bestia di macchina
Francesco • 53 minuti
non e male .... ma e un laptop da passeggio
non da guerra
53 minuti
Dario Izzo
Francesco Biscani
ma non sei al lavoro?
Francesco • 52 minuti
si
ho un laptop con dual boot archlinux windows
52 minuti
Dario Izzo
Francesco Biscani
da quello che ho capito, tutto sto patching di Python non dovrebbe avere conseguenze sui binari finali
Francesco • 47 minuti
e allora a che serve?
46 minuti
Dario Izzo
Francesco Biscani
dovresti essere in grado di farli funzionare su normali installazioni
per la compilazione
ma dovresti verificare questa cosa
probabilmente con una virtual machine o qualcosa del genere
su una installazione da zero
Francesco • 45 minuti
quale cosa?
che devo verificare?
45 minuti
Dario Izzo
Francesco Biscani
che i binari che produci vanno su una installazione vanilla di Python
e quali librerie devi includere esattamente
Francesco • 44 minuti
ah si ... ho vari ragazzi qui con python
usero loro
44 minuti
Dario Izzo
Francesco Biscani
daje
Francesco • 44 minuti
o luis
per py3 sara lo stesso?
43 minuti
Dario Izzo
Francesco Biscani
immagino di si'
non so se il patching dell'header non e' piu' necessario
disgustorama
Francesco • 43 minuti
finito!!!
43 minuti
Dario Izzo
Francesco Biscani
ok cosa cruciale ora
dovresiavere una directory "stage" in boost
con tutte le librerie compilate
Francesco • 42 minuti
si infatti
42 minuti
Dario Izzo
Francesco Biscani
controlla se hai boost python
Francesco • 42 minuti
si
42 minuti
Dario Izzo
Francesco Biscani
libboost_python-mgw49-mt-1_58.dll
?
Francesco • 42 minuti
si
ti vedo stressato
41 minuti
Dario Izzo
Francesco Biscani
ok dovrebbe avere funzionato allora
Francesco • 41 minuti
perche non dovrei averla?
41 minuti
Dario Izzo
Francesco Biscani
questa era la libreria che non ero mai riuscito a produrre sotto mingw64
Francesco • 41 minuti
ah ... ok
41 minuti
Dario Izzo
Francesco Biscani
check out my pull request now
Francesco • 41 minuti
uff come sto su windows
non so farlo ☺
41 minuti
Dario Izzo
Francesco Biscani
non e' difficle
Francesco • 40 minuti
ho gia un pagmo
uso quello?
o devo clonare da zero?
40 minuti
Dario Izzo
Francesco Biscani
https://github.com/bluescarni/pagmo/archive/mingw64.zip
scarica questa
ti serve la mia patch
altrimenti PaGMO non compila
Francesco • 39 minuti
fatto
38 minuti
Dario Izzo
Francesco Biscani
adesso fai la solita cosa con cmake. la build/ directory etc/
c'e' solo una cosa da cambiare nella GUI cmake
Francesco • 38 minuti
apro la gui?
38 minuti
Dario Izzo
Francesco Biscani
si'
Francesco • 38 minuti
non posso fare con ccmake ?
38 minuti
Dario Izzo
Francesco Biscani
non credo ci sia in window
Francesco • 37 minuti
speravo lo avessere aggiunto
e due anni che non compilo pagmo in Win
37 minuti
Dario Izzo
Francesco Biscani
win e' zozzo, ma sempre meglio di quella merda assoluta che e' OSX
bio break
Francesco • 36 minuti
ti sbagli ..osx e come linux se hai homebrew
che devo cambiare nella gui?
35 minuti
Dario Izzo
Francesco Biscani
osx e' una merda, ti posso elencare decine di motivi oggettivi e non cambiero' mai idea ☺
fai andare cmake
poi cambia
C:/Python27/libs/python27.dll
Francesco • 34 minuti
a natale ti regalo un mac ☺
34 minuti
Dario Izzo
Francesco Biscani
quella dev essere la PYTHON_LIBRARY
bene, cosi' ci metto su gentoo ☺
Francesco • 33 minuti
strano cmake non me la trova automaticamente la py library, ma non si lamenta
33 minuti
Dario Izzo
Francesco Biscani
non so se a me trovasse quella sbagliata o non la trovasse proprio
ricordo solo che avevo dovuto settarla  a mano
Francesco • 32 minuti
fatto
32 minuti
Dario Izzo
Francesco Biscani
adesso dovresti riusicre a compilare
cd build
mingw32-make
ti ha trovato mingw no? non hai msvc installato o cose cosi'?
Francesco • 31 minuti
j5 ?
30 minuti
Dario Izzo
Francesco Biscani
yep
Francesco • 30 minuti
che brutti warnings perche?
su linux non ci sono
forse le compile flags?
29 minuti
Dario Izzo
Francesco Biscani
perche' in linux tipicamente le boost sono in usr/include
e sono trattati come system headers
alcuni warnings sono soppressi
Francesco • 29 minuti
ah gia me lo avevi detto
che merda
su osx non ci sono 
29 minuti
Dario Izzo
Francesco Biscani
se in linux installi le boost in /home hai gli stessi warnings
Francesco • 29 minuti
come puoi sostenere che e peggio di win
29 minuti
Dario Izzo
Francesco Biscani
e' una merda che i warnings vengano soppressi to be honest 😛
Francesco • 28 minuti
gia perche sono cosi utili da avere i warnings delle boostdimmerda
dimostrano che i boostaroli sono dei cani maledetti
28 minuti
Dario Izzo
Francesco Biscani
lol
Francesco • 28 minuti
e non dire no
28 minuti
Dario Izzo
Francesco Biscani
nah ce l'hai a morte con loro per qualche ragione che non capisco ☺
Francesco • 27 minuti
il motivo principale e che hanno mantenuto quel cazzo di comportamente sensa senso suu boost random
poi ci sono motivi secondari
tipo i warnings e quell altra porcata sulla adj list di boost graph
poi cé'luso di una sintassi che sinceramente ...
MANCO A LI CANI
26 minuti
Dario Izzo
Francesco Biscani
eh beh pero' vedi la pagliuzza e non la trave ☺ almeno hai una libreria per i grafi...
Francesco • 25 minuti
beh certo non hanno alternativa .. sono un male necessario
24 minuti
Dario Izzo
vogliamo parlare dell uso sconsiderato e sensa senso delle macro che pervade tutto il codice?
so che per essere arch independent e necessario .. pero ...
24 minuti
Dario Izzo
Francesco Biscani
dipende cosa intendi... arch independent e' un conto
poi ci sono tutte le macro usate per fare metaprogramming
Francesco • 24 minuti
MACRO = merda 
se sono necessarie per il meta ... beh allora meglio no-meta
23 minuti
Dario Izzo
Francesco Biscani
che hanno ispirato il design di C++11... uno dei motivi principali arriva proprio dall'esperienza dei developer boost
se fosse scritto oggi sarebbe piu' pulito certo, d'altronde fanno cose che non esistono nemmeno in altri linguaggi
senza quella merda di macro non avresti boost python, sarebbe impossibile da implementare
Francesco • 22 minuti
lecca culo
finito
install?
21 minuti
Dario Izzo
Francesco Biscani
bon.. make install, poi copia libpagmo.dll e un po' di librerie boost dentro system32
credo tu abbia bisogno di:
boost python
boost thread
boost serialization
boost system forse anche
Francesco • 20 minuti
si system serve
19 minuti
Dario Izzo
Francesco Biscani
il make install installa dentro Python27/.../site-packages no?
Francesco • 19 minuti
si
19 minuti
Dario Izzo
poi?
17 minuti
Dario Izzo
Francesco Biscani
fai psrtire python e provi import PyGMO
Francesco • 17 minuti
non trova _core ?
16 minuti
Dario Izzo
Francesco Biscani
manca una dll probabilmente
scaricati questo
http://www.dependencywalker.com/depends22_x64.zip
scompatta e fai andare l'eseguibile
Francesco • 15 minuti
ok fatto
15 minuti
Dario Izzo
Francesco Biscani
vai su apri -> _core.pyd
dovrebbe dirti quale DLL manca
Francesco • 14 minuti
works
13 minuti
Dario Izzo
Francesco Biscani
forse hai copiato le versioni debug delle boost in system32?
Francesco • 13 minuti
☺
13 minuti
Dario Izzo
Francesco Biscani
daje
Francesco • 13 minuti
le dll le ho messe icove sta core.pyd
12 minuti
Dario Izzo
Francesco Biscani
ah ok
Francesco • 12 minuti
from PyGMO import algo still works
from PyGMO.algortihm import * 
pure
12 minuti
Dario Izzo
Francesco Biscani
non so come risolvere tutta la questione delle dll, avevo provato con librerie statiche ma non sono ancora riuscito
in ogni caso tutto implementation detail ora
su come fare il packaging
l'importante e' che funzioni
Francesco • 11 minuti
ma scusa non ti piace la soluzione di shippare le dll direttamente nel folder di core?
11 minuti
Dario Izzo
Francesco Biscani
non so come sia risolta la cosa delle dipendenze
se chiudi python e riapri
Francesco • 11 minuti
fatto
e funziona
10 minuti
Dario Izzo
Francesco Biscani
e poi importi topology/algorithm/whatever
still works?
Francesco • 10 minuti
si
10 minuti
Dario Izzo
Francesco Biscani
allora credo che forse li' quello che succede
e' che nella sequenza degli import di topology
appare forse _Core prima di topology.pyf
Francesco • 10 minuti
si core e il primo
9 minuti
Dario Izzo
Francesco Biscani
ma magari se cambi l'init.py smette di funzionare
Francesco • 9 minuti
beh ma se cambio init, shippo un prodotto nuovo
e le metto dove vanno ☺
9 minuti
Dario Izzo
Francesco Biscani
e' un po' fragile cosi', se la gente ci mette mano deve sapere questa cosa
Francesco • 9 minuti
il fatto e che cosi si evita all utente (laggente) di essere admins
9 minuti
Dario Izzo
Francesco Biscani
no sono d'accordo, non puoi fare altrimenti
ma questo ti impone dei constraints
sto solo dicendo che se l'indiano del gsoc ci mette mano, c'e' una probabiliya' che rompa il giocattolo
metti dei bei commenti negli init
Francesco • 7 minuti
☺ lol
ora devo solo installare nlopt, gsl
7 minuti
Dario Izzo
Francesco Biscani
trivial
Francesco • 7 minuti
ipopt
7 minuti
Dario Izzo
Francesco Biscani
😛
Francesco • 7 minuti
snopt
scherzo
7 minuti
Dario Izzo
Francesco Biscani
per installare alcuni package gnu avrai bisogno di MSYS anche
se mai vuoi compilare le GSL per esempio
Francesco • 6 minuti
si, ma ho paura mi faccia casino con il mingw che ho installato
6 minuti
Dario Izzo
Francesco Biscani
no msys non include il compilatore
e' solo bash + aculcuni comandi
http://sourceforge.net/projects/mingw-w64/files/External%20binary%20packages%20%28Win64%20hosted%29/MSYS%20%2832-bit%29/
io lo ho installato per piranha
altrimenti software che usa ./configure non puoi compilarlo
Francesco • 5 minuti
dove lo metto?
sempe in c:/
?
4 minuti
Dario Izzo
Francesco Biscani
si'
e' solo un eseguibile che ti fa partire una shell
Francesco • 4 minuti
e poi da li faccio configure make install
?
3 minuti
Dario Izzo
Francesco Biscani
baste che fai configure e make, poi ti copi le dll dove servono
dipende
Francesco • 2 minuti
senti, ma msys 32 va bene on mingw 64?
2 minuti
Dario Izzo
Francesco Biscani
se il package fa dll o librerie statice
si'
Francesco • 2 minuti
Inizio con il keptoolbox va
1 minuto
Dario Izzo
Francesco Biscani
msys non include niente per compilare o linkare
Francesco • 1 minuto
piu facile
adesso provo con python 3
1 minuto
Dario Izzo
Francesco Biscani
usa msys solo per packages con configure
altrimenti evita
Francesco • 1 minuto
win64 con py2 e py3 coesistenti!!
cosa potrebbe andare storto?
1 minuto
Dario Izzo
Francesco Biscani
per python3 devi anche ricompilare le boost ho apura
Francesco • 1 minuto
in teoria solo la boost python 3
1 minuto
Dario Izzo
Francesco Biscani
devi dire a boot che vuoi usare Python 3
Francesco • Ora
si, dovrebbe fare da solo e creare boost2 e boost3
Ora
Dario Izzo
Francesco Biscani
si' ma non lo ho mai fatto, forse devi toccare qualcosa nella configuarionze del pboost build system
Francesco • Ora
vabbe uina cosa alla volta
Ora