**Cours - Architecture de l'ordinateur**



**Cours 1 - 14 Novembre 2025**

Informatique : Science du traitement de l'information

Ordinateur :  Assemblage de composants\[Logiciels(software);Materiel(hardware)]

Ordinateur : c'est un dispositive fonctionnant grace a des composants electroniques comme des condensateurs, des resistances, etc

Les composants peuvent prendre deux etats : 0 et 1

0 : le courant ne passe pas

1 : il y a passage du courant electrique

binaire(0,1) decimal(0-9)

Coddage de l'informatique : Correspodance qui existe entre la representation externe d'une information et sa representation interne dans l'ordinateur qui est une suite de bits

Bit = la plus petite unite d'information

8 bits = 1 octet(byte)

Octet = caractere de donnee

Un ordinateur est un systeme programme de traitement de l'information, elle execute sequentiellement des instructions

Processeur : tratiement de l'information

to process : traiter

Un processeur est caracterise par :

* sa frequence
* le nombre d'instructions qu'il est capable d'executer par seconde : MIPS (Million d'instruction par seconde)
* la taille de donnees qu'il est capable de traiter

Un processeur est caracterise par sa frequence - Une memoire est caracterise par sa capacite

Frequence : nbre de fois

1000 Hz = 1 KHz -- 1000 KHz = 1 MHz -- 1000 MHz = 1 GHz





**Cours 2 - 17 Novembre 2025**

L'architecture d'un systeme informatique a microprocesseurs c'est l'organisation de ses differentes unites et de leur interconnections .

Le choix d;une architecture, c'est le resultat d'un compromise entre :

* performance et cout
* efficacite et facilite de construction



2 propositions d'architectures des ordinateurs :

* Architecture d'Havard

 	L'architecture de type Harvard est une conception de processeurs qui separe physiquement la memoire des 	donnees et la memoire de programme.

 	L'acces a chacune des 2 memoires s'effectue via 2 bus distincts



* Architecture de John Van Neuman

 	Pour Van Neuman, pour qu'un appareil soit appele un systemem de traitement d'informations; il existe 3 	categories/theories: Unite centrale - Memoire principale - Interfaces d'entrees/sorties



L'unite centrale est responable du traitement de l'information; qui est le processeur.

La memoire principale a pour role de stocker les informations.

Memoire Principale \[Vive(RAM), Morte(ROM)]

Les interfaces d'entrees et de sorties permettent la communication entre le processeur et les peripheriques

Bus : Ensemble de fils electriques permettant la transmission du meme type d'information



Il existe 3 sous-ensembles de bus :

* Bus de donnees (bidirectionnel)
* Bus de commandes (unidirectionnel)
* Bus d'adresses (unidirectionnel)



**Cours 3 - 24 Novembre 2025**

Les memoires

En informatique, une memoire est un dispositif electronique numerique qui sert a stocker les donnees. Une memoire est un circuit a semi-conducteur permettant d'enregistrer, de conserver et de restituer des informations.
Sur une memoire, les informations peuvent etre lues ou ecrites



Organisation d'une memoire

Une memoire peut etre representee comme une armoire de rangement constituee de differents tirroirs.Chaque tirroir represente alors une case memoire qui peut contenir un seul element : des donnees

Une operation de lecture ou d'ecriture de la memoire suit toujours le meme cycle :

* Selection de l'adresse
* Choix de l'operation a effectuer
* Selection de la memoire
* Lecture ou ecriture de la donnee



Caracteristique d'une memoire :

* La capacite : c'est le nombre totale de bits que contient la memoire.Elle s'exprime souvent en octet.
* Le format de donnees : c'est le nombre de bits que l'on peut memoriser par case memoire.
* Le temps d'acces : c'est le temps qui s'ecoule entre le moment ou a ete lance une operation de lecture/ecriture  en memoire et l'instant ou la premiere information est disponible sur le bus de donnees
* Le temps de cycle : l'intervalle minimum qui doit separer 2 demandes successives de lecture ou d'ecriture.
* Le debit : c'est le nombre d'informations lues ou ecrites par seconde.
* Volatilite : Elle caracterise la permanence ou non des informations dans la memoire.



UC : Unite Centrale

MP : Memoire Principale



1024 O = 1 KO === 1024 KO = 1 MO === 1024 MO = 1GO === 1024 GO = 1 T0 === 1024 TO = 1 PO === 1024 PO = 1 EO



**Cours 4 - 1er Decembre 2025**

Caracteristiques d'une memoire

Processeur : Chef d'orchestre

Format des donnees = largeur du mot memorisable



**Cours 5 - 5 Decembre 2025**

Classificagtion structurelle des memoires



Les memoires a structure lineaire, ce sont des memoires a acces sequentiel. L'acces a l'information n'est pas direct, on decale le contenu des cases memoire jusqu'a ce qu'on trouve le bon emplacement.

Les memoires a structure matricielles, ells sont accessibles d'une manière aleatoire, ells sont constitutes de plusieurs cellules elementaries qui forment une matrice.



Classification fonctionnelle des memoires

Selon le type d'operation que l'on peut effectuer sur les memoires, on peut distinguer 2 grands types de memoire(RAM \& ROM) et un troisiemem des deux autres les NVRAM



**Cours 6 - 8 Decembre 2025**

Les memoires vives

Une memoire vive sert au stockage temporaire de donnees. Elle doit avoir un temps de cycle tres court pour ne pas ralentir le microprocesseur . Les memoires vives sont en general volatiles; elles perdent leur informations en cas de coupure electrique .

Toute RAM possede 2 particularites :

* Toutes ses informations sont effaces quand elle est hors tension
* Une rafraichissement constant est necessaire pour les condensateurs transistors qui la constituent



Deux types de RAM se distinguent :

* les RAM statiques (SRAM) : qui necessitent aucun rafraichissement
* les RAM dynamiques (DRAM) : qui necessitent un rafraichissement constant de plusieurs milliers de fois par seconde.



Memoire Statique (SRAM)

Les memoires statiques

Les memoires statiques sont des types de memoire vives qui stockent les donnees dans des bascules electroniques conservant l'information tant qu'elles sont alimentees sans necessiter de rafraichissement les rendants plus rapides plus cheres et moins denses



Caracteristiques principals

* Vitesse : tres rapide grace a l'absence de rafraichissement
* Consommation : plus faible que la DRAM
* Cout : plus eleve que la DRAM



Condensateurs-transistors : retenir une charge electrique

carte mere : la plus grande puce electronique



Memoire Dynamique

En general, les memoires dynamiques qui offrent une grande densite d'information et un cout par bit plus faible sont utilisees pour la memoire centrale alorsque les memeoires statiques plus rapides sont utilisees lorsque le facteur Vitesse est critique, notamment pour des memoires de petites taille comme les caches.



Memoire Asynchrone

Quand le processor fait un acces a ce type de memoire, il doit attendre que celle-ci ait termine son travail pour faire un autre acces,la memoire asynchrone genere des wait-states(temps d'attente).La raison pour laquelle une gestion asynchrone genere des wait-states est que le processeur ne sait ps quand l'information sera disponible par la memoire.



Memoire Synchrone

Lorsque le prcesseur fait un acces a la memoire synchrone, il peut continuer a travailler en attendant la reponse. La memoire synchrone ne genere pas de wait-states.Pour synchronizer la memoire, on utilize 2 composants que l'on place entre le processeur et la memoire :

* la memoire et le processeur sont relies a un buffer qui stocke les demandes d'acces a la memoire provenant du microprocesseur. Ce processeur fait office de tampon entre la memoire et le processeur
* la memoire est relier a une horloge.Donc, celle-ci cadence les echanges entre le processeur et la memoire.



la memoire cache : rappeler au processeur les instructions qu'il a deja traits | 3 etats \[lecture, ecriture, veille]



Memoire Centreale --->> Quand l'ordinateur est sous tension :

* le systeme d'exploitation
* le/les logiciels d'applications
* les donnees en cours d'utilisation sont stockes dans cette memeoire (DRAM)



**Cours 7 - 15 Decembre 2025**

Asynchrone --> wait-states(temps d'attentes)

* DRAM FBM (Fast Paye Mode)
* EDORAM (Extended Data Out) 1995 et 1997 | 15 fois plus rapides que FBM

Synchrone --> pas de wait-states

* horloge -- rythme
* buffer (memoire tampon) -- demande d'acces



**Cours 8 - 19 Decembre 2025**

La memoire DDR

La memoire DDR (Double Data Rate) fut lance en 2000 pour succeeder a la SDRAM. La DDR transfere des donnes au processeur a la fois dans la phase montante et descendante des signaux d'horloge soit 2 fois par cycle .  Le processus pendant lequel la DDR transfere 2 bits de donnees de l'assemblage de la memoire au tampon d'Entre/Sortie interne s'appelle le "Prefetch 2 bits". La Vitesse de la DDR se situe en general entre 266 et 400 Mt/s.



Synchrone

* SDRAM (1997)
* DDR-SDRAM
* DDR2
* DDR3
* DDR4



**Cours 9 - 12 Janvier 2026**

La memoire DDR2 a ete lance en 2003 et fonctionne 2 fois plus rapidement que la DDR, mais sa Vitesse de transfert est plus rapide grace a un signal de bus d'entree/sortie

En 2007, la technologie DDR3 a ete lance, avec non seulement une bande passante et un taux de transfert 2 fois plus importante que ceux de la DDR2, mais egalement avec une consummation electrique bien inferieure.

Sept ans apres le lancement de la DDr3, la DDR4 fit mise sur le marche, la DDR4 fonctionne avec une tension inferieure et offre un taux de transfert plus eleve que les generations precedents, en traitant quatre debit de donnees par cycle cela signifie que la DDR4 est plus rapide et plus efficace que la DDR3

La DDR5 ameliore l'efficacite des canaux et la gestion de l'alimentation. Elle optimize egalement les performances a fin de s'integrer aux systems disposant de processeurs multicoeurs de nouvelle generation.





**Cours 10 - 16 Janvier 2026**

La memoire morte

La memoire morte (ROM) est un type de memoire informatique non-volatile qui stocke des instructions et des donnees permanentes essentielles au demarrage des appareils comme le BIOS|UEFI et dont le contenu ne s'efface pas meme sans electricite contrairement a la memeoire vive, elle est concue principalement pour etre lue et non modifie, assurant le fonctionnement des microprogrammes, bien que des variants modernes permettent des mises a jour. Il existe donc plusieurs types de ROM :

1er ROM

Elle est programmee par le fabricant et son contenu ne peut plus etre ni modifie, ni efface par l'utilisateur.



Avantages

* Densite elevee
* Non-volatile
* Memoire rapide



Desavantages

* Ecriture impossible
* Modification impossible



2e PROM (Programmable ROM)

C'est une ROM qui peut etre programme une seule fois par l'utilisateur



3e EPROM (Erasable PROM)

Pour faciliter la mise au point d'un programme ou tout simplement permettre une erreur de programmation, il est interessant de pouvoir reprogrammer une PROM

Avantages

* Reprogrammable et non-volatile



4e EEPROM (Electrically EPROM)]

L'EEPROM est une memoire programmable et effacable electriquement

Avantages

* Comportement d'une RAM non-volatile



Inconvenients

* Tres lenete pour une utilization en RAM
* Cout de realization





Firmware -- micrologiciel | POST : Power On Self Test

BIOS/UEFI : Basic Input Ouput System/Unified Extensible Firmware Interface





**Cours 11 - 23 Janvier 2026**

Hierarchie memoire

Une memoire ideale serait une memoire de grande capcaite, capable de stocker au maximum d'informatoins et possedant un temps d'acces tres faible afin de pouvoir travailler rapidement sur ces informations mais il se trouve que les memoires de grandes capacites sont souvnet tres lemetes et que les memoires rapides sont tres cheres. C'est la que se trouve le goulot d'etranglement entre un microprocesseur capable de traiter des informations tres rapidement et une memoire beaucoup plus lente.



Registre

 	Memoire Cache

 		Memoire Principale

 			Memoire d'appui

 				Memoire de masse



* Les registres sont les elements de memoire rapides. Ils sont situes au niveau du processeur et servant au stockage des operands et des resultats intermediaire.
* La memoire cache est une memoire rapide de faible capacite destinee a accelerer l'acces a la memoire centrale en stockant les donnees les plus utilizes.
* La memoire principale est l'organe principale de rangement des informations.
* La memoire d'appui sert de memoire intermediaire entre la memoire centrale et les memoires de masses.
* La memoire de masse est une memoire peripherique de grande capacite utilise pour le stockage permanent ou la sauvegarde permanent ou la sauvegarde des informations.





goulot d'etranglement : ralentissement de la Vitesse de la memoire du CPU





**Cours 12 - 26 Janvier 2026**

Microprocesseur

Le microprocesseur est un circuit integre miniaturise qui execute les instructions des programmes , effectue des calculs logiques et arithmetiques, gere les donnees et controle les operations. Jusqu'au debut des annees 1970, les different composants electroniques formant un processeur ne pouvaient tenir sur un seul circuit integre. On devait donc les places sur plusieurs circuites integres.

En 1971, Intel a reussi pour la premiere fois a placer tous les transistors qui constituent un processeur sur un seul circuit integre donnant naissance ainsi au microprocesseur.

Cette miniaturization a permis :

* d'augmenter les frequences de fonctionnement du processeur
* de reduire les couts
* de creer des ordinateurs bien plus petits



La loi de moore

Intel --> 1968

cofondateur :

* Robert Noyce
* Gordon Moore



BUSICOM(Calculatrice)



AMD --> 1969

Cofondateur :

* Jerry Sanders





&#x20;**SESSION FINAL** 



***Cours 1 - 23 Fevrier 2026***



Structure d'un microprocesseur

L'unite centrale d'un microprocesseur comprend essentiellement : 

\- Une unité de traitement qui effectue les operations 

\- Des registres qui permettent au microprocesseur de stocker temporairement des donnees

\- Une unite de commande qui commande l'ensemble du microprocesseur en function des instructions du programme



**L'unite de commande** 

Elle permet de sequencer le deroulement des instructions. Elle effectue la recherche en memoire de l'instruction comme chaque instruction est code sous forme binaire, elle en assure le decodage pour enfin realizer son execution puis effectue la preparation de l'instruction suivante. Pour cela, elle est compose par : 

* Le compteur ordinal qui est charge par le systeme d'exploitation avec l'adresse de la premiere instruction.
* Le register d'instruction permet de stocker  l'instruction que l'unite de commande va devoir traiter. Cette instruction estr conserve dans ce register depuis son chargement jusqu'au traitement de la prochaine instruction
* Le Bloc logique de commande est le chef de l'unite de commande. C'est lui qui envoie les microcommandes necessaires a l'execution de l'instruction charge dans le registre d'instruction
* Le Decodeur d'instruction - chacune des instructions a executer est decode par le decodeur d'instruction 



***Cours 2 - 27 Fevrier 2026***



**L'unité de traitement**

L'unité de traitement est le Coeur du processeur. Elle regroupe les circuits qui assurent les traitements necessaires a l'execution des instructions. Elle est constitué : 

* de l'unité arithmetique et logique qui est un circuit complexe qui assure les fonctions logiques (et, ou) ou arithmetiques (-, +)
* du registre d'état - le registre d'état informe que le sequencement de l'etat des divers composants du systeme et conserve les donnees relatives aux dernieres operations
* de l'accumulateur - l'accumulateur a de nombreuses fonctions, il peut contenir l'un des deux operands avant l'execution et recevoir le resultat apres.



***Cours 3 - 2 Mars 2026***



Cycle d'execution d'une instruction

Le microprocesseur ne comprend qu'un certain nombre d'instructions qui sont codes en binaire. Le traitement d'une instruction peut etre decompose en 3 phases : 

* Recherche de l'instruction 
* Decodeage de l'instruction et recherche de l'operande
* Execution de l'instruction 



Jeu d'instruction 

La premiere etape de la conception d'un microprocesseur est la definition de son jeu d'instructions. Le jeu d'instruction decrit l'ensemble des operations elementaries que le microprocesseur pourra executer.



Types d'instructions 

Les instruction que l'on retrouve dans chaque microprocesseur peuvent etre classes en plusieurs groupes :

1 - Transfert de donnees : de memoire a memoire, de registre a registre . transfert cpu --- memoire principale

2 - Operation arithmetiques : Operation entre une donnee et un accumulateur AX. Le resultat est place dans l'accumulateur

&#x09;Addition : AX ----- AX + donnee 

&#x09;Soustraction : AX ----- AX - donnee

3 - Operation Logiques : et, ou , inclusif

4 - Controle de sequence : branchements conditionnels ou on





Temps d'execution 

Chaque instruction necessite un certain nombre de cycles d'horloges pour s'effectuer. Le nombre de cycles depend de la complexite de l'instruction et du monde d'addressage. Il est plus long d'accedera la memoire principale qu'a un registre du processeur.



***Cours 4 - 9 Mars 2026***



Traitement anticipe des instructions : Pipeline

