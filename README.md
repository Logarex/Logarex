<picture>
  <source media="(max-width: 600px)" srcset="assets/header-mobile.svg" />
  <img src="assets/header.svg" width="100%" alt="Louis Chabert · Développement mobile, systèmes et réseaux · EPITA, promotion 2029" />
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/louis-chabert/">LinkedIn</a> ·
  <a href="https://nephoos.com">Nephoos</a> ·
  <a href="mailto:louischabert31@gmail.com">Me contacter</a> ·
  <a href="PARCOURS.md">Mon parcours en détail</a>
</p>

## Salut, moi c'est Louis

Je suis étudiant en informatique à l'**EPITA Toulouse, promotion 2029**. Je développe des applications mobiles et j'administre une infrastructure auto-hébergée. J'aime partir d'un besoin concret, comprendre comment les choses fonctionnent et aller jusqu'à une application qu'on peut utiliser au quotidien.

À côté des études, j'aide des commerces de proximité avec leur informatique et je participe à la vie de mon école : tutorat, ateliers de programmation, EpiMac et Capgemini Student Connection. J'ai aussi travaillé chez C&C et iConcept, au contact des utilisateurs de l'écosystème Apple.

**Je recherche un stage en 2027, en développement logiciel ou mobile.** Pour en discuter : [louischabert31@gmail.com](mailto:louischabert31@gmail.com).

## Mes projets

### <img src="assets/avocook.png" width="32" height="32" alt="" /> AvoCook

**Mes recettes, mes repas et ma cuisine, même sans connexion.**

J'ai commencé AvoCook pour regrouper mes recettes et les retrouver facilement sur mon téléphone. L'application permet de les importer depuis le web, de les conserver en local et de les synchroniser avec Nextcloud Cookbook. Elle a depuis évolué avec la planification des repas, les listes de courses, le suivi des stocks et une cave à vin.

Je travaille aussi sur ce qui se voit moins : la fiabilité des synchronisations, les sauvegardes, les migrations de données et les problèmes remontés par les utilisateurs. Le projet est libre, avec une interface en six langues.

`React Native` `Expo` `TypeScript` `SQLite` `Nextcloud` `iCloud`

[Code source](https://github.com/Logarex/AvoCook) · [App Store](https://apps.apple.com/app/avocook/id6769012665) · [Google Play](https://play.google.com/store/apps/details?id=app.avocook.mobile) · [APK](https://github.com/Logarex/AvoCook/releases/latest)

### Pylo

**Comprendre les antennes mobiles autour de soi.**

Je voulais comprendre les indications 4G et 5G de mon iPhone. J'ai créé Pylo pour explorer les stations déclarées à l'ANFR : carte, filtres par opérateur et génération, fréquences, orientations et favoris accessibles hors ligne. J'y ai aussi intégré un guide du menu Field Test de l'iPhone.

L'application est gratuite, sans publicité ni compte, sur iPhone et iPad. Les données décrivent les installations déclarées ; les orientations affichées ne sont pas une mesure de couverture et l'app n'identifie pas l'antenne à laquelle le téléphone est connecté.

`Swift` `SwiftUI` `MapKit` `SQLite` `Données ouvertes ANFR` `GitHub Actions`

[Code source](https://github.com/Logarex/Pylo) · [App Store](https://apps.apple.com/app/pylo/id6829750711)

### <img src="assets/atlas.png" width="32" height="32" alt="" /> Atlas Places

**Explorer les Apple Stores, leur histoire et leur architecture.**

Atlas permet de retrouver les boutiques sur une carte et de garder une trace de ses visites, avec des notes et des photos personnelles. Les visites restent sur l'appareil et peuvent être exportées. Les données publiques sont dans le dépôt et les propositions de corrections ou de photos passent par GitHub.

Ce projet m'a permis de travailler sur la cartographie, le stockage local et la contribution à un jeu de données partagé. Le code est sous GPLv3 et les données sous ODbL.

`React Native` `Expo` `TypeScript` `Cartographie` `GitHub`

[Code source et données](https://github.com/Logarex/Atlas-Places)

### Nephoos / Home Lab

**Un serveur que je déploie, utilise et entretiens.**

J'héberge des services sous Linux avec Docker, notamment Nextcloud, Jellyfin et Matrix. Je m'occupe du réseau, des accès distants, des sauvegardes, de la supervision et de la maintenance. J'utilise aussi cet environnement pour expérimenter, automatiser et apprendre à diagnostiquer les pannes.

`Linux` `Docker` `GitOps` `WireGuard` `DNS` `Reverse proxy` `Sauvegardes`

[Mon site](https://nephoos.com) · [Plus de détails sur mes projets](PARCOURS.md#projets)

### Projets d'école et travaux complémentaires

- **Mini-make**, individuel, novembre 2026 : reproduire une partie de `make` en C, avec des règles et des dépendances de compilation.
- **Malloc**, individuel, octobre 2026 : développer un allocateur en C pour comprendre la gestion de la mémoire dynamique.
- **[CyberScape](https://github.com/Epita-Toulouse/CyberScape)**, collectif, depuis 2025 : atelier cyber, réseau et système pour les journées d'immersion, avec exercices en équipe et interface enseignant. Next.js, TypeScript, Prisma et PostgreSQL.
- **OCR**, collectif, 2025 : reconnaissance de texte et résolution de mots cachés à partir d'images, en C, avec réseaux de neurones et interface graphique.
- **HorizonBreak**, collectif, 2024–2025 : jeu vidéo en C# avec Unity, réalisé en première année à l'EPITA.
- **Coupe Coupe !**, collectif, mars 2025 : jeu iPhone en C# intégrant la réalité augmentée.
- **Finance Assurance**, mars 2025 : projet de mathématiques avec GNU Octave et modélisation financière.
- **TheSleepBuddy**, collectif, 2023 : objet connecté avec Arduino Uno Wi-Fi, bruits blancs, réveil lumineux et communication entre appareils.

Je travaille également sur **Halo**, un client Matrix natif en Swift/UIKit avec un backend Rust relié par UniFFI, et sur l'intégration iOS d'**Apolline**, la plateforme communautaire du BDE ALL-IN d'EPITA Toulouse. [Voir le contexte de ces travaux](PARCOURS.md#autres-travaux).

## Les outils que j'utilise

| Domaine | Technologies et pratique |
| --- | --- |
| **Mobile** | TypeScript, React Native, Expo, Swift, SwiftUI, UIKit, Xcode |
| **Système et algorithmique** | C, C#, Python, Shell, gestion mémoire, compilation |
| **Données et web** | SQLite, PostgreSQL, Next.js, Prisma, API et synchronisation |
| **Infrastructure** | Linux, Docker, Git, GitHub Actions, GitOps, réseaux et auto-hébergement |
| **Matériel et IoT** | Raspberry Pi, Home Assistant, Arduino, capteurs de température |

J'apprends ces outils à travers mes projets ; mon expérience varie selon les sujets. Je m'intéresse aussi à l'accessibilité et au numérique responsable, avec des formations de l'INR et d'Inria.

## Mon parcours, en quelques lignes

- **EPITA Toulouse, 2024–2029** : diplôme d'ingénieur en préparation. Semestre international à **Nanjing, en Chine**, de mars à juillet 2026.
- **Informatique de proximité, depuis 2021** : réseau, vidéosurveillance, suivi de températures sur Raspberry Pi, planning Excel pour sept personnes et présence en ligne de commerces.
- **C&C** : spécialiste Apple à temps partiel de septembre 2025 à février 2026, après des stages en juillet 2023 et de juin à août 2025. Premier stage chez **iConcept** en juillet 2022.
- **EPITA** : tuteur d'étudiants de première année depuis octobre 2026, ambassadeur Staff'Com depuis février 2025 et animation d'ateliers de programmation avec la Team JI en 2025–2026.
- **EpiMac** : staff en 2025–2026, secrétaire d'avril à décembre 2026, puis **trésorier à partir de janvier 2027**.
- **Capgemini Student Connection**, depuis septembre 2026 : organisation de rencontres et d'ateliers entre les étudiants et les équipes de Capgemini.
- **Communautés d'assistance Apple**, depuis juillet 2022 : aide aux utilisateurs et rédaction d'un guide sur le menu Field Test.

Je parle français, anglais et espagnol, avec des notions de chinois. En dehors de l'informatique, je fais aussi de la recherche généalogique : archives, état civil et recoupement de sources sur plus de dix générations.

[Formations, expériences, projets et certifications en détail](PARCOURS.md) · [Me retrouver sur LinkedIn](https://www.linkedin.com/in/louis-chabert/)
