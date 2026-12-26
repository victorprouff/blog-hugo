---
title: "Parcours course montre Garmin"
description: "Petit outil pour gérer mes entraînements de course à pieds sur ma montre Garmin"
summary: "Petit outil pour gérer mes entraînements de course à pieds sur ma montre Garmin"
date: 2026-12-26T11:14:15+01:00
categories: [ "Outils", "Projet" ]
tags: [ "outils", "parcours", "garmin" ]
draft: false
toc: false
---

Je me suis inscrit à un semi-marathon. Je sais pas trop pourquoi... le défit, le fait de faire un truc avec ma sœur, lui faire plaisir. En vrai, ça fait longtemps que je me dis que j'aimerais bien parcourir cette distance en courant. C'est l'occasion.

Bref, je dois courir 21 bornes dans quelques mois et évidemment, je ne suis pas prêt.

Je cours régulièrement 2-3 fois par semaine. Mais depuis quelques mois, je suis moins assidu. Je me limite à des petites boucles dépassant rarement les 7km. En clair, je ne suis pas au niveau.

C'est con mais pendant 6 mois environ, j'utilisais une appli qui me créait mes entraînements. C'était dur mais j'avais un programme à suivre. J'ai une montre Garmin. Je créais l'entrainement et après synchronisation, c'était dans la montre et je n'avais qu'à appliquer. C'était facile et fluide. Sauf qu'il y a quelques mois (à peu près au même moment que j'ai lâché mon assiduité... il est "possible" que ça ait un lien) l'appli Garmin Connect s'est mise à déconner et ne synchronise plus mes entraînements. Je n'arrive pas à supprimer ni à ajouter des entraînements. Et c'est con mais quand on a envie de faire autre chose que courir 30 mins, de rajouter un peu complexité, des répétitions, du fractionner, etc, suivre une montre c'est pas mal.

Sur le moment, je ne suis pas allé plus loin, j'ai râlé, et ça a suffi à me faire perdre mon assiduité.

Je m'étais un peu résigné moi et ma flemme à devoir simplifier mes courses et du coup, j'ai ralenti et depuis je ne fais plus que de petite sortie.

Jusqu'à la semaine dernière où j'ai posé la question à Claude : "Et dis donc, est-ce qu'on peut pas récupérer les entraînements et enregistrer de nouveau directement sur la montre ?" "Bien sûr qu'il me dit, il suffi de brancher la montre en USB et tu peux tout récupérer, c'est que des fichiers. Le format n'est pas ouvert mais vu que c'est assez simple, c'est documenter donc on peut très facilement créer les entraînements qu'on veut".

Du coup on a créé Parcours. Une application desktop. J'ai vite oublié le mobile car ça aurait été galère : la communication avec la montre n'est possible que pour une seule application en simultanée, le format est fermé par Garmin, bref, trop contraignant pour un petit projet.

L'application pour le moment est tout con :
On créé un entraînement, on l'enregistre localement dans un json. Quand la montre est branchée, on peut voir, modifier et supprimer les entraînements présents sur la montre. Et on peut en pousser de nouveau. C'est encore plus simple qu'en passant par le téléphone et montre qui préfère utiliser un ordinateur plutôt qu'un téléphone, c'est parfait pour moi.

<img src="/img/2026-12-26-parcours-garmin/parcours.webp" alt="Parcours montre Garming" style="zoom:80%;" class="center">

La seule contrainte c'est justement de passer par l'ordi mais moi perso, je préfère. Ça demande juste un peu d'anticipation.

Du coup, je me remets à courir sérieusement et on va tenter de se le faire ce semi !

Les sources sont sur GitHub, le soft est accessible sous Linux et Mac. J'ai eu la flemme de faire un portage sur Windows vu que je n'utilise pas windows mais si vous me demandez, je pourrai le faire (ou vous pouvez contribuer et proposer une PR).

Pour le moment, l'appli est simpliste. Je vais voir à l'usage si je rajoute des fonctionnalités.

Si vous l'utilisez, n'hésitez pas à me le dire, ça me mettrait en joua qu'un de mes bricolages soit utilisé par d'autre.

