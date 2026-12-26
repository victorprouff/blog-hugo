---
title: "Découverte de Pinepods pour écouter des Podcasts"
description: "Découverte de Pinepods : auto-hébergement d'un outil d'écouter de Podcasts multiplateforme"
summary: "Découverte de Pinepods : auto-hébergement d'un outil d'écouter de Podcasts multiplateforme"
date: 2026-12-26T18:25:03+01:00
categories: ["Outils"]
tags: ["self-hosted", "opensource", "outils"]
toc: false
draft: false
---

J'écoute souvent des podcasts et, depuis que j'ai quitté Spotify pour Qobuz, je n'avais plus de plateforme de podcasts.

J'ai utilisé AntennaPod et si je soutiens le projet parce qu'il est libre, je dois quand même remarquer que l'ergonomie était simpliste et surtout, je subissais des bugs.

Le principal et surtout le plus agaçant étant que parfois un épisode s'arrêtait en pleine lecture. La plupart du temps, un redémarrage de l'application suffisait mais régulièrement, il n'y avait aucune solution. Mon épisode était illisible. Je précise que si je lançais un autre podcast, il fonctionnait parfaitement bien donc, contrairement au message d'erreur me suggérant de vérifier le wifi, ce n'était pas un problème de réseau.

Bref, il y a quelques jours, je me suis mis en quête d'un remplaçant et je suis tombé sur [PinePods](https://pinepods.online/).

Le service propose plusieurs avantages qui m'ont séduit :
- Écrit en Rust, garantissant une certaine légèreté sur le serveur
- Depuis une version récente, la possibilité d'utiliser une base SQLite (à la place de PostgreSQL), donc encore plus léger et suffisant pour mon usage
- Un design moderne
- Des applications natives multiplateformes (Linux, Android, iPad en plus de l'interface web)

<img src="/img/2026-12-26-découverte-pinepods-pour-écouter-podcasts/pinepods.webp" alt="Page d'accueil de PinePods" style="zoom:60%;" class="center">
<img src="/img/2026-12-26-découverte-pinepods-pour-écouter-podcasts/pinepods2.webp" alt="Liste d'épisodes d'un podcast" style="zoom:60%;" class="center">

Bref, que du bonheur.

Je l'ai installé sur mon serveur à la maison et depuis, plus de bugs !

Il consomme moins d'un pour cent de la puissance du CPU et moins de 70 Mo de RAM.

L'interface est basique, on recherche des podcasts, on les ajoute. Ce qui est bien, c'est qu'on peut reprendre la lecture d'un appareil à l'autre. J'ai pu importer ma liste de podcasts depuis AntennaPod donc en 15 min, j'étais dans mes chaussons.

Bref, je suis content et vive le self-hosted !
