---
title: "ZeroBunker : j'ai créé une plateforme ouverte d'archivage sur bande LTO"
date: 2026-12-21T13:55:00+02:00
image: '/images/zerobunker-app.png'
tags: ['zerobunker', 'lto', 'backup', 'open-source']
---

J'ai créé [ZeroBunker](https://zerobunker.eu), une plateforme open source où **toute personne disposant d'un équipement LTO peut devenir fournisseur d'archivage à long terme**, aux tarifs qu'elle fixe elle-même.

## D'où tout est parti

Tout est parti d'un besoin personnel. Je travaille avec l'intelligence artificielle et j'accumule beaucoup de données : des jeux d'entraînement, des modèles, des archives que je n'ouvre pas pendant des mois, mais que je ne peux pas me permettre de perdre.

Le stockage dans le cloud se paie chaque mois, sans fin, et toutes les données restent chez une seule entreprise. **Moi, je voulais l'inverse : payer une seule fois et avoir mes données à plusieurs endroits, chez des personnes différentes.**

La bande LTO est faite pour ça. La cartouche s'écrit une fois, puis reste sur une étagère, déconnectée de tout réseau. Elle ne consomme pas d'électricité et ne peut pas être attaquée à distance.

## Ce qu'est ZeroBunker

ZeroBunker n'est pas une entreprise de stockage. C'est un logiciel open source (licence AGPL-3.0) et un annuaire public de fournisseurs indépendants.

Chaque fournisseur possède son matériel, son pays, ses tarifs et ses comptes de paiement. La plateforme ne possède pas de cartouches, ne reçoit pas d'argent et ne prend pas de commission.

Les fichiers sont chiffrés sur ton ordinateur, dans l'application de bureau, avant de partir. **Ni le fournisseur ni la plateforme ne peuvent les lire.** Le mot de passe du coffre et le code d'archivage restent uniquement chez toi. Si tu les perds, personne ne pourra te les rétablir.

Tu paies à l'entrée, directement au fournisseur : l'espace de chargement temporaire et l'archivage. Pendant que les données restent sur bande, tu ne paies rien. Tu ne paies à nouveau que si tu as besoin d'une restauration.

## Toute personne disposant d'un équipement LTO peut devenir fournisseur

Si tu as un lecteur LTO et un endroit où garder les cartouches hors ligne, tu peux postuler. Il te faut aussi un espace de stockage compatible S3 pour le chargement temporaire, et un moyen de paiement : un compte Stripe pour la carte bancaire, ou un portefeuille Bitcoin.

**Les tarifs, c'est toi qui les fixes.** Aucun tarif n'est imposé par la plateforme. L'argent arrive directement sur ton compte.

Chaque demande est vérifiée et approuvée avant d'apparaître dans l'annuaire. Après approbation, le fournisseur confirme chaque mois qu'il a toutes les cartouches. Celui qui ne confirme pas sort de la liste, et les incidents restent dans son historique public, qu'il ne peut pas effacer.

L'annuaire vient tout juste d'ouvrir et ne compte pas encore de fournisseurs approuvés. Si tu as le matériel, tu peux être parmi les premiers.

## Ma règle : les données à trois endroits

Les données qui comptent doivent se trouver à trois endroits, et non à un seul.

1. **Première copie chez un fournisseur ZeroBunker.**
2. **Deuxième copie chez un autre fournisseur ZeroBunker**, de préférence dans un autre pays. L'application te laisse choisir jusqu'à trois fournisseurs, et chacun garde une copie complète.
3. **Troisième copie chez toi.** Demande au fournisseur de t'envoyer à domicile une cartouche LTO avec ton archive. Cela se règle directement avec lui, pas par la plateforme.

Si un fournisseur disparaît, il te reste l'autre. Si les deux disparaissent, il te reste la cartouche dans ton armoire. **C'est ainsi que tu es sûr de ne pas perdre tes données.**

## La plateforme ne donne aucune garantie

Je le dis franchement : **ZeroBunker ne garantit rien.** C'est une plateforme ouverte à tous. La confirmation mensuelle est la déclaration du fournisseur ; personne ne va compter ses cartouches.

Ce que la plateforme offre, c'est de la transparence : du code que tu peux lire, un chiffrement fait chez toi, et l'historique public de chaque fournisseur. C'est pour ça que j'insiste sur les trois copies. La sécurité vient du fait que tes données sont à plusieurs endroits, et non d'une promesse.

## Où le trouver

L'application est sur [zerobunker.eu](https://zerobunker.eu), pour macOS, Windows et Linux. Le code est sur GitHub : [l'application de bureau](https://github.com/ZeroBunker/ZeroBunker) et [le serveur](https://github.com/ZeroBunker/backend).

Si tu as des données à conserver sur le long terme, jette un œil au projet. Si tu as du matériel LTO, postule et fixe tes tarifs.
