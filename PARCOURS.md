# Mon parcours

[Retour au profil](README.md) · [LinkedIn](https://www.linkedin.com/in/louis-chabert/) · [Me contacter](mailto:louischabert31@gmail.com)

Je m'appelle Louis Chabert. Je suis étudiant à l'EPITA Toulouse, dans la promotion 2029, et je m'intéresse surtout au développement logiciel et mobile, aux réseaux et à l'auto-hébergement. Cette page regroupe mes projets, mes expériences et les formations que j'ai suivies.

**Je recherche un stage en 2027.** Les dates, la durée et les missions sont à discuter. Je suis basé à Toulouse.

[Projets](#projets) · [Autres travaux](#autres-travaux) · [Expériences](#expériences) · [Formation](#formation) · [Certifications et attestations](#certifications-et-attestations) · [Langues](#langues) · [Bénévolat](#bénévolat) · [Compétences](#compétences)

## Projets

### AvoCook

**Projet personnel, depuis mai 2026.** [Dépôt](https://github.com/Logarex/AvoCook) · [App Store](https://apps.apple.com/app/avocook/id6769012665) · [Google Play](https://play.google.com/store/apps/details?id=app.avocook.mobile)

J'ai développé AvoCook pour conserver mes recettes et les consulter facilement sur mon téléphone. Les recettes locales fonctionnent hors ligne, sans compte. On peut les saisir, les importer depuis des sites de cuisine ou les numériser depuis des photos et des PDF. Les quantités s'adaptent au nombre de portions et les ingrédients peuvent être regroupés et associés aux étapes.

Le projet comprend aujourd'hui plusieurs fonctions autour de la cuisine :

- Planification des repas, menus enregistrés et gestion des restes.
- Inventaire du réfrigérateur, du congélateur et des placards, avec codes-barres et rappels de péremption.
- Listes de courses locales ou partagées, avec intégration de Rappels sur iOS.
- Cuisson pas à pas, minuteurs persistants, commandes vocales locales et maintien de l'écran allumé.
- Sauvegardes automatiques, partage de recettes et export de livres de cuisine en PDF.
- Cave à vin : bouteilles, millésimes, fenêtres de garde et accords avec les repas.
- Sur iPhone : Live Activities, Dynamic Island, widget, raccourcis Siri et recherche Spotlight.

La synchronisation est facultative : iCloud pour la bibliothèque personnelle sur iOS, ou un serveur Nextcloud pour Cookbook, My kitchen et les stocks Pantry. Le choix de la bibliothèque intervient dans le fonctionnement de la synchronisation : iCloud est suspendu quand une bibliothèque Nextcloud Cookbook est utilisée.

L'application propose aussi des recettes communautaires, avec signalement et blocage d'auteurs, et des assistants facultatifs utilisant la clé API de l'utilisateur. L'interface est disponible en français, anglais, allemand, espagnol, italien et danois.

Je travaille sur l'interface, le stockage SQLite, les imports, les sauvegardes et la compatibilité des synchronisations. La maintenance comprend les retours des utilisateurs, les issues, les traductions et les textes des stores. Certains sujets demandent de descendre jusque dans les modules natifs iOS, les notifications ou le relais Cloudflare.

**Technologies :** React Native, Expo, TypeScript, SQLite, SwiftUI pour des composants natifs iOS, Nextcloud Cookbook et Pantry, iCloud, GitHub. Code sous GPLv3. EpiMac a fourni la licence Apple Developer utilisée au lancement.

### Pylo

**Projet personnel, depuis octobre 2026.** [Dépôt](https://github.com/Logarex/Pylo) · [App Store](https://apps.apple.com/app/pylo/id6829750711)

Pylo est né de mon envie de comprendre les antennes mobiles autour de moi et les indications 4G et 5G de mon iPhone. L'application affiche les installations déclarées à l'ANFR sur une carte. On peut filtrer par opérateur et génération, consulter les fréquences et orientations, enregistrer des favoris et retrouver les données hors ligne.

J'ai ajouté un guide du menu Field Test pour expliquer les informations radio affichées par l'iPhone. Les orientations des antennes restent des données déclarées, pas une carte de couverture mesurée. iOS ne permet pas à Pylo d'identifier à elle seule la station effectivement utilisée par le téléphone.

Le projet comprend également la préparation des données ANFR, les bases SQLite compressées, les manifestes de données et les workflows GitHub Actions. L'app est gratuite, sans publicité ni compte, sur iPhone et iPad.

**Technologies :** Swift, SwiftUI, MapKit, SQLite, GitHub Actions. Code open source sous GPLv3.

### Atlas Places

**Projet personnel, commencé en mai 2026 ; première période de développement de mai à août 2026.** [Dépôt et données](https://github.com/Logarex/Atlas-Places)

J'ai créé Atlas pour explorer les Apple Stores, leur histoire et leur architecture. L'application propose une carte des boutiques, leurs informations et un carnet de visites avec dates, notes et photos personnelles. Les visites restent sur l'appareil et peuvent être sauvegardées dans un fichier puis restaurées.

Le projet a évolué : une première version utilisait Supabase et PostgreSQL pour les comptes et les contributions. Dans la version du dépôt actuel, les données publiques sont conservées dans GitHub, les photos publiques dans les releases et les propositions de corrections ou de photos passent par des issues GitHub.

**Technologies :** React Native, Expo, TypeScript, cartographie et stockage local. Code sous GPLv3, données sous ODbL ; les photos conservent leur licence propre.

### Mini-make

**Projet individuel EPITA, novembre 2026.**

J'ai développé en C un outil reproduisant une partie du fonctionnement de `make`. Le but était de comprendre comment automatiser la compilation à partir de règles et de dépendances entre les fichiers.

**Sujets :** langage C, compilation, dépendances.

### Malloc

**Projet individuel EPITA, octobre 2026.**

J'ai développé un allocateur mémoire en C pour comprendre la gestion de la mémoire dynamique et l'organisation de l'espace utilisé par un programme.

**Sujets :** langage C et gestion de la mémoire.

### Home Lab / Nephoos

**Projet personnel, lancé début 2026 et entretenu depuis.** [Mon site](https://nephoos.com)

J'administre un serveur Linux auto-hébergé et plusieurs services Docker. L'infrastructure comprend notamment Nextcloud, Jellyfin, Matrix/Synapse, du DNS, un reverse proxy, des certificats, des sauvegardes et de la supervision. Les configurations sont suivies dans Git, avec un fonctionnement GitOps.

J'y travaille sur les accès distants, l'isolation du trafic, le stockage, la reprise des services et le diagnostic des pannes. J'ai notamment utilisé WireGuard, Trojan et Hysteria pour les accès réseau, y compris pendant mon semestre en Chine. J'ai aussi automatisé des cycles d'alimentation avec une prise connectée pour limiter la consommation du serveur.

Une bonne partie du travail consiste à lire les journaux, comprendre les dépendances entre services, comparer le dépôt à ce qui tourne réellement et vérifier le fonctionnement après une intervention. J'ai également travaillé sur le réseau local, le Wi-Fi, l'Ethernet, la résolution DNS et IPv6.

**Technologies :** Linux, Docker, Git, GitOps, réseaux, WireGuard, DNS, reverse proxy, supervision et sauvegardes.

### CyberScape

**Projet collectif EPITA, commencé en septembre 2025, avec un suivi ultérieur.** [Dépôt](https://github.com/Epita-Toulouse/CyberScape)

Avec Antoine Richard-Capponi et Valentina Duretz-Barrientos, nous avons conçu un atelier de cybersécurité, réseau et système pour les journées d'immersion de l'EPITA Toulouse.

Les participants choisissent une équipe et avancent dans trois séries d'exercices. Une interface enseignant permet de consulter les réponses, d'associer des plans aux équipes et de déclencher des alertes pendant l'atelier. Le projet comprend une documentation d'installation et un guide enseignant.

**Technologies :** Next.js, TypeScript, Prisma et PostgreSQL. L'atelier est prévu pour un usage encadré.

### OCR

**Projet collectif EPITA, septembre à décembre 2025.**

Nous avons développé une application capable de reconnaître du texte sur des images, de corriger certains défauts visuels et de résoudre des grilles de mots cachés, avec des réseaux de neurones et une interface graphique interactive.

**Technologies :** C, traitement d'images, réseaux de neurones et interface graphique.

### HorizonBreak

**Projet collectif EPITA, septembre 2024 à mai 2025.**

Développement d'un jeu vidéo en C# avec Unity pendant ma première année de cycle préparatoire. Le projet m'a permis de travailler la programmation orientée objet et le développement d'un jeu en équipe. Une version intitulée HorizonBreakDeluxe figure également sur le Mac App Store.

**Technologies :** C#, Unity, programmation orientée objet, game design ; environnements Linux, macOS et Windows.

### Coupe Coupe !

**Projet collectif EPITA, mars 2025.**

Développement d'un jeu iPhone en C# avec de la réalité augmentée, dans le cadre du cours « Nouvelles technologies et sociétales » de première année. Le projet est associé à une fiche App Store sous le nom CoupeCoupe.

**Technologies :** C#, Unity, réalité augmentée et iOS.

### Finance Assurance

**Projet EPITA, mars 2025.**

Projet de mathématiques avec GNU Octave, autour de la modélisation mathématique et financière.

### TheSleepBuddy

**Projet collectif au lycée Pierre de Fermat, janvier à juin 2023.**

Nous avons réalisé un objet connecté avec un Arduino Uno Wi-Fi, combinant des bruits blancs, un réveil lumineux, la communication entre appareils et l'envoi de messages à des proches en cas d'absence de réveil.

**Technologies :** Arduino, électronique et IoT.

### Recherche généalogique

**Projet personnel, de 2023 à avril 2026 pour la période renseignée.**

J'ai construit un arbre généalogique avec Filae et Geneanet, en croisant registres d'état civil, archives municipales, recherches de terrain et témoignages oraux. Le travail de vérification porte sur plus de dix générations.

## Autres travaux

### Informatique de commerces de proximité

Depuis 2021, j'aide des commerces avec leur informatique : installation et configuration réseau, vidéosurveillance, planning Excel pour une équipe de sept personnes, suivi de températures sur Raspberry Pi et alertes. Je m'occupe aussi d'informations sur Google Maps et Apple Plans et de publications sur les réseaux sociaux.

J'ai notamment travaillé sur l'informatique de la Pharmacie du Capitole : Raspberry Pi et Home Assistant, capteurs de température, supervision, réseau, stockage et sauvegardes. La continuité du suivi des réfrigérateurs est une contrainte concrète de ces interventions. Cela m'amène à chercher les causes d'une panne et à contrôler le fonctionnement après maintenance.

### Halo

Je travaille sur Halo, un client Matrix natif pour iPhone, iPad et Mac Catalyst. Le projet associe une interface Swift/UIKit à un backend Rust utilisant le SDK Matrix et exposé à Swift par UniFFI.

Les sujets travaillés comprennent la stabilité des conversations, les contacts, les avatars, les états de lecture, les médias et les notifications APNs, ainsi que la cohérence entre le client et le serveur. Le projet prend notamment en charge les fils de discussion, les sondages, les stickers et plusieurs comptes. Il s'agit ici de travaux de développement et de maintenance ; je ne le présente pas comme une application publiée sur l'App Store.

### Apolline

Je travaille sur la préparation et l'intégration iOS d'Apolline, la plateforme communautaire du BDE ALL-IN d'EPITA Toulouse. Le périmètre comprend Xcode, la signature, les capacités Apple, les notifications APNs, App Store Connect, TestFlight et l'intégration Capacitor.

L'application principale est développée avec SvelteKit, TypeScript et Supabase/PostgreSQL. Mon travail décrit ici porte sur l'intégration iOS, sans m'attribuer l'ensemble du développement de la plateforme.

### La Pomme

La Pomme est une communauté Discord francophone d'entraide autour d'Apple. J'ai travaillé sur l'organisation des salons, l'accueil, les rôles et les notifications de sorties logicielles. J'ai aussi étudié des automatisations d'annonces via des flux et MonitoRSS.

### Pistes personnelles

J'étudie un assistant personnel et un tuteur de révision accessibles depuis l'iPhone, même lorsque mon Mac est éteint. L'idée est de réunir cours, exercices, agenda, mails et Moodle, avec un fonctionnement local quand c'est possible et un recours maîtrisé à des services distants.

J'ai exploré Ollama, Open WebUI, des modèles locaux et Hermes. Le projet reste une étude d'architecture, avec des questions de permissions, de ressources serveur et de coût d'utilisation.

Je m'intéresse aussi à l'automatisation de mon environnement de travail : maintenance des artefacts de compilation sur Mac, sauvegardes Time Machine, configuration i3/Vim de l'environnement EPITA et étude d'une VM Linux sur Mac Apple Silicon.

## Expériences

### Informatique de proximité

**Depuis janvier 2021 · Toulouse.**

Aide informatique à des commerces de proximité, présentée comme une activité indépendante sur mon profil LinkedIn. Réseau, vidéosurveillance, Raspberry Pi, suivi de températures, planning d'équipe et présence en ligne. [Quelques réalisations](#informatique-de-commerces-de-proximité).

### C&C France, Apple Premium Partner

| Période | Poste | Cadre |
| --- | --- | --- |
| Septembre 2025 à février 2026 | Spécialiste Apple | CDI à temps partiel, Toulouse |
| Juin à août 2025 | Conseiller commercial et technique | Stage, Toulouse |
| Juillet 2023 | Conseiller commercial | Stage, Toulouse |

Ces expériences m'ont permis de travailler au contact des utilisateurs de l'écosystème Apple, sur le conseil, la relation client et le support technique.

### iConcept, Apple Premium Reseller

**Juillet 2022 · Conseiller commercial · Stage, Toulouse.**

Première expérience en boutique, autour de la vente et de la relation client.

### Tutorat étudiant, EPITA

**Depuis octobre 2026 · Toulouse.**

J'accompagne des étudiants de première année pour reprendre les notions difficiles, avancer dans leurs exercices et construire leur raisonnement.

### Capgemini Student Connection

**Depuis septembre 2026 · Ambassadeur à l'EPITA Toulouse.**

Je participe à l'organisation d'ateliers, de rencontres et d'événements sur le campus pour faire découvrir Capgemini et ses métiers aux étudiants.

J'ai participé au lancement national du programme à Paris en octobre 2026, relayé le programme de marrainage et pris part à un atelier CV avec des recruteuses. En décembre 2026, j'ai organisé une rencontre à l'EPITA Toulouse avec Alicia Gonzalez et Arnaud Gatumel, réunissant une quinzaine de personnes autour de son parcours et des métiers de la cybersécurité.

### EpiMac

| Période | Rôle |
| --- | --- |
| À partir de janvier 2027 | Trésorier |
| Avril à décembre 2026 | Secrétaire |
| Juin 2025 à avril 2026 | Membre du staff |

Au staff, je représentais l'association sur le campus de Toulouse et je créais des publications pour ses réseaux sociaux. Comme secrétaire, je m'occupais du suivi administratif et des démarches liées au fonctionnement de l'association. Je prends le poste de trésorier à partir de janvier 2027.

### Staff'Com, EPITA

**Depuis février 2025 · Ambassadeur · Toulouse.**

Je participe aux journées portes ouvertes, aux salons et aux journées d'immersion. Je présente l'école aux lycéens et à leurs familles et je réponds à leurs questions sur les études et la vie sur le campus.

### Team JI, EPITA

**Septembre 2025 à juillet 2026 · Toulouse.**

Je préparais et animais des ateliers de programmation pour des lycéens pendant les journées d'immersion. CyberScape s'inscrit dans ce contexte.

### EPI Ambassadeur

**Décembre 2025 à juillet 2026 · Rôle rattaché à Nanjing, Chine.**

Rôle d'ambassadeur de l'EPITA, avec la communication orale et les réseaux sociaux parmi les compétences associées.

### Concours Advance, EPITA

**Avril 2025 · Encadrant · CDD, Toulouse.**

J'ai participé à l'encadrement des candidats de terminale pendant les épreuves du concours Advance.

### Conseil de la vie lycéenne

**Septembre 2023 à juillet 2024 · Lycée Pierre de Fermat, Toulouse.**

Participation au CVL. J'ai également été délégué de classe au lycée et de la sixième à la troisième au collège.

## Formation

| Période | Formation |
| --- | --- |
| Septembre 2024 à juillet 2029, fin prévue | **EPITA**, Toulouse : diplôme d'ingénieur en préparation, informatique, promotion 2029. |
| Mars à juillet 2026 | **Semestre international à Nanjing**, Chine, organisé dans le cadre du cursus EPITA. |
| Septembre 2021 à juillet 2024 | **Lycée Pierre de Fermat** : baccalauréat général, mention Bien. Enseignements suivis : mathématiques, physique-chimie et NSI. |
| Septembre 2017 à juillet 2021 | **Collège Pierre de Fermat** : diplôme national du brevet, mention Très bien. |

À l'EPITA, mes travaux couvrent notamment l'algorithmique, la programmation C, la mémoire et la compilation, les applications mobiles, les jeux, les réseaux et les bases de données. J'ai aussi étudié l'assembleur x86-64, les requêtes PostgreSQL, l'algèbre linéaire et l'optimisation, ainsi que des questions d'éthique du numérique et d'équité en apprentissage automatique.

## Certifications et attestations

### Informatique et numérique responsable

| Date | Intitulé | Organisme |
| --- | --- | --- |
| Septembre 2026 | TASK – The Assessment for Sustainability Knowledge | Sulitest |
| Mai 2026 | Certificat de connaissances numérique responsable | Institut du Numérique Responsable |
| Mai 2026 | Cisco Packet Tracer | Cisco Networking Academy |
| Avril 2026 | Introduction To Cybersecurity | Cisco Networking Academy |
| Avril 2026 | Apple Teacher | Apple |
| Avril 2026 | Apple Teacher Swift Playground | Apple |
| Avril 2026 | MOOC Intelligence Artificielle Responsable | Institut du Numérique Responsable |
| Avril 2026 | Les principes fondamentaux du marketing digital | Google |
| Décembre 2025 | Bambu Lab Academy Certificate of Completion A1 mini | BambulabInspire |
| Janvier 2025 | Impacts Environnementaux du numérique, d'Inria | France Université Numérique |
| Décembre 2024 | Agir pour contribuer à ma sécurité numérique et à celle de mon environnement | Cybermalveillance.gouv.fr |
| Mars 2024 | Pix | Pix |

<details>
<summary>Références de justificatifs</summary>

- Pix : `P-WX9XPMGF`.
- Bambu Lab A1 mini : `mo3jpqh5`.
- Certificat de connaissances numérique responsable : `b7UZi75d`.

</details>

### Autres formations et titres

| Date | Intitulé | Organisme |
| --- | --- | --- |
| Août 2025 | Permis de conduire | Ministère de l'Intérieur |
| Août 2021 | PSC1 | Fédération nationale des sapeurs-pompiers de France |
| Août 2019 | Plongée, Niveau 1 | Guides de la Mer / ANMP |

### Cours complémentaires

- **Apple Deployment & Management**, Apple, dans le cadre de mon parcours chez C&C.
- **Apple Professional Training: Apple Device Support**, Apple, également rattaché à C&C.
- **Conception responsable d'un service numérique**, Institut du Numérique Responsable.
- **Initiez-vous à la gestion de projet agile**, OpenClassrooms.
- **Introduction to Web Accessibility**, W3Cx.
- **Sensibilisation au Numérique Responsable**, Institut du Numérique Responsable.

## Langues

| Langue | Niveau déclaré |
| --- | --- |
| Français | Langue natale |
| Anglais | Capacité professionnelle fonctionnelle |
| Espagnol | Capacité professionnelle fonctionnelle |
| Chinois | Notions de base |
| Grec ancien | Notions de base |
| Latin | Notions de base |

J'utilise aussi Duolingo : score de progression de 130 en anglais en septembre 2025 et de 115 en espagnol en juillet 2026. Ce sont des scores dans l'application, distincts d'un test de langue certifiant.

## Bénévolat

### Communautés d'assistance Apple

**Depuis juillet 2022.**

Je réponds aux questions des utilisateurs et j'essaie de rendre les explications techniques compréhensibles. Mon profil, fin 2026, indique un niveau 5 et plus de 1 000 personnes aidées. En mars 2026, j'ai publié une première astuce utilisateur consacrée au menu Field Test de l'iPhone.

### Banque Alimentaire de Toulouse et sa région

**Novembre 2020.**

Tri de denrées alimentaires pour leur redistribution.

## Rencontres et événements

- **Capgemini Student Connection, Paris, octobre 2026** : participation au lancement national du programme avec les autres ambassadeurs.
- **DevFest Toulouse, Diagora de Labège, novembre 2026** : participation à des conférences, dont une sur les passkeys, sur invitation dans le cadre de Student Connection.
- **Atelier CV à l'EPITA Toulouse, novembre 2026** : échanges avec Alicia Gonzalez et Victoria Munier, dans le cadre du programme Capgemini.
- **Rencontre Capgemini à l'EPITA Toulouse, décembre 2026** : organisation d'une rencontre avec Alicia Gonzalez et Arnaud Gatumel.
- **Préparation d'une intervention autour de l'IA, décembre 2026** : exemples tirés d'AvoCook et de mon projet d'assistant personnel.

## Compétences

Je préfère montrer ce que j'ai réalisé plutôt que donner un niveau unique à chaque outil. Le développement mobile, la programmation système et l'auto-hébergement occupent une place importante dans mes projets. Mes expériences en boutique et dans les associations m'ont aussi appris à expliquer, accompagner et travailler avec des profils différents.

<details>
<summary>Les 87 compétences renseignées sur mon profil LinkedIn</summary>

- Compilation
- Gestion de la mémoire
- PostgreSQL
- TypeScript
- SQLite
- React Native
- Développement d’applications mobiles
- Échanges internationaux
- Expertise Apple
- Administration
- Développement de logiciels
- Réseaux sociaux
- Swift (langage de programmation)
- Optimisation pour les moteurs de recherche (SEO)
- Impression 3D
- Modélisation 3D
- Intelligence artificielle (IA)
- Assistants
- Conception de TP
- Impact environnemental du numérique
- IoT
- Arduino
- Électronique
- Modélisation financière
- Modélisation mathématique
- Développement Linux
- Développement MacOS
- Développement Windows
- Unity
- Réalité augmentée
- Développement de jeux mobiles
- iOS
- C (langage de programmation)
- C#
- Programmation orientée objet (POO)
- Conception de jeux vidéo
- Game design
- Interface utilisateur graphique
- Recherche d’information (RI)
- Réseaux de neurones artificiels
- Cybersécurité
- Développement web
- Outils numériques
- Culture numérique
- Protection des données
- Sensibilisation cybersécurité
- Hygiène informatique
- Responsabilité sociétale
- Sobriété numérique
- Développement durable
- Informatique générale
- Algorithmes
- Ingénierie des réseaux
- Gestion de projet
- Gestion du temps
- Méthodologie de travail
- Esprit scientifique
- Rigueur
- Curiosité intellectuelle
- Esprit critique
- Permis de conduire
- Plongée sous-marine
- Formation aux premiers secours
- Fidélisation
- Formation des clients
- Service après-vente
- Gestion de la satisfaction clients
- Gestions des objections
- Résolution de problèmes
- Gestion d’événements
- Animation informatique
- Relation publique
- Encadrement
- Gestion de groupes
- Communication orale
- Sens pédagogique
- Organisation d’événements
- Travail d’équipe
- Représentation
- Support technique
- Démonstration de produits
- Installation matérielle
- Conseil aux clients
- Sens du service
- Vente
- Accueil client
- Relation client

</details>

[Retour au profil](README.md) · [LinkedIn](https://www.linkedin.com/in/louis-chabert/) · [louischabert31@gmail.com](mailto:louischabert31@gmail.com)
