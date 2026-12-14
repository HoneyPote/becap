---
title: "becap — brief produit v1"
template: brief
version: 1.4.0
status: final
created: "2026-12-14"
updated: "2026-12-14"
sources:
  - ../notes/2026-12-14-cadrage-v1.md
  - ../../../AGENTS.md
---

# becap — brief produit v1

## Executive summary

becap est une app iOS qui réunit un petit groupe de proches autour d'un défi quotidien à durée fixe : sport, dessin, lecture, ou n'importe quel objectif qu'ils se fixent. Aujourd'hui, ces groupes s'organisent sur WhatsApp, qui n'est pas fait pour ça : les preuves s'y perdent, personne ne voit qui tient, et le défi s'éteint sans fin.

Un défi becap est un **salon dédié à l'objectif**. Chaque jour, chacun y poste sa preuve en photo ou vidéo, on réagit, on discute dans le chat de groupe, on se relance quand quelqu'un manque, et la série de chacun donne envie de ne pas lâcher. La v1 ajoute ce qui manquait à l'app existante : un **récap de fin de défi** qui récompense le groupe et donne envie d'en relancer un, et des **notifications de relance** entre membres. Le reste (notation IA, premium, défi nourriture) est mis de côté.

La v1 sort sur l'App Store quand elle est **prête techniquement et sécurisée** : aucun bug bloquant sur deux semaines de bêta, des Cloud Functions et des règles Firebase verrouillées, une bêta sur un projet de dev séparé de la prod. Si les groupes vont au bout de leurs défis, becap pourra ensuite s'ouvrir aux défis publics.

## Problem

Quand des amis ou une famille se lancent un objectif commun (bouger tous les jours, dessiner, lire), ils s'organisent avec ce qu'ils ont sous la main, le plus souvent un groupe WhatsApp. Ça marche quelques jours, mais ces outils ne sont pas faits pour ça. Les preuves se perdent au milieu des autres messages, personne ne voit qui a participé ou non, et rien ne rassemble vraiment le groupe autour de l'objectif. La motivation retombe et le défi s'arrête sans fin claire.

## Solution

becap est une app iOS où un petit groupe privé (amis, famille) se lance un **défi quotidien sur une durée fixe** : sport, dessin, lecture ou tout autre objectif. Chaque jour, chacun poste une **preuve en photo ou vidéo** que tout le groupe voit, commente et à laquelle il réagit. Les séries et les jokers donnent envie de ne pas lâcher. Le groupe se relance quand quelqu'un n'a pas encore posté. À la fin, un **récap** (timelapse des preuves, statistiques, podium) donne une récompense au défi et l'envie d'en lancer un autre.

## What makes it different

Un défi becap fonctionne comme un **salon dédié à l'objectif** : tout le monde y est réuni autour d'un seul défi, chacun y montre qu'il participe activement et on en discute ensemble. Là où un groupe WhatsApp mélange tout, becap met au centre la preuve du jour, qui a posté et qui manque, la série de chacun et la fin du défi. Et ce n'est pas qu'une app de sport : on peut créer n'importe quel défi.

## Who it serves

Tout petit groupe de proches, amis ou famille, qui veut tenir un objectif ensemble, quel que soit le thème : quatre amis qui se lancent 30 jours de gainage, une famille qui s'impose 10 pages de lecture par jour, deux potes qui dessinent un croquis quotidien. Ce qu'ils veulent : ne pas lâcher, et voir que les autres tiennent aussi.

**Testeurs de la bêta :** des personnes qui lancent des défis de **types différents** (sport, lecture, dessin, libre), pour éprouver chaque partie de l'app.

## Success criteria

On soumet à l'App Store quand l'app est **prête techniquement** et **sécurisée** :

- **Prête techniquement :**
  - aucun bug bloquant pendant deux semaines de bêta TestFlight ;
  - aucun crash sur le parcours principal (créer un défi, inviter, poster une preuve, discuter, voir le récap) ;
  - le build et les tests passent.
- **Sécurisée :**
  - les Cloud Functions refusent tout appel non authentifié ;
  - les règles Firestore et Storage sont versionnées dans le repo et réservent les données d'un défi à ses membres ;
  - aucun secret dans le repo ;
  - la bêta tourne sur le projet Firebase de dev, pas sur la prod.
- **Conforme Apple :** signalement et blocage d'un utilisateur, suppression de compte, et l'app passe la validation Apple.

## Scope

**La v1 livre :**
- Connexion Apple ; création d'un défi depuis un modèle (sport/gainage, lecture, dessin + mot du jour) ou en mode libre ; invitation par lien ou code.
- Preuve quotidienne en photo ou vidéo ; calendrier et fil du groupe ; réactions et commentaires ; chat de groupe ; séries, jokers et médailles.
- **Nouveau :** le récap de fin de défi (timelapse, statistiques, podium, « partager », « relancer un défi »).
- **Nouveau :** des notifications de pression sociale (« il reste 3 h », « tout le monde a posté sauf toi ») et un bouton pour relancer un ami en un geste.
- Le socle pour sortir sereinement : sécurité des Cloud Functions et des règles Firestore, signalement et blocage d'un utilisateur, suppression de compte, un projet Firebase de dev séparé de la prod, un String Catalog pour les textes, des tests qui tournent.

**Hors v1 (masqué par des flags, le code reste) :** notation IA des photos, premium et paiements, défi nourriture.

**Hors v1 (pas construit) :** défis publics, fil de découverte, monétisation.

## Vision

Si les groupes privés vont au bout de leurs défis et en relancent d'autres, becap peut s'ouvrir : des **défis publics** que des inconnus rejoignent, puis un fil de découverte. becap deviendrait alors un réseau social du progrès, où l'on partage ce qu'on apprend jour après jour. Le récap partageable de la v1 est le premier pas : c'est du contenu qui sort de l'app et la fait connaître.

## Open questions

À trancher dans le PRD de l'initiative ; aucune ne bloque le brief.

- Le défi photo avec un thème du jour entre-t-il en v1 ?
- Quelles durées propose-t-on (7, 21, 30 jours, durée libre) ?
- Série commune au groupe, ou seulement des séries individuelles ?
- Mesure-t-on l'usage pendant la bêta (jours postés, défis terminés, défis relancés), pour savoir si l'app est « utile » ? Ce n'est pas une condition de sortie.
