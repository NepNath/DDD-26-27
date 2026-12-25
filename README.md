# Projet DDD : Atelier Strate

Nathan Lemoule Duparc, Ynov Bordeaux, 2026/2027

## Le domaine

Atelier Strate est un service (fictif) d'impression 3D à la commande pour les particuliers. Le client envoie son fichier 3D, reçoit un devis, paie, et l'atelier imprime la pièce puis l'envoie par la poste.

Ce qui change par rapport à un site classique :

- si le fichier n'est pas imprimable, on ne refuse pas la commande, on aide le client à le corriger
- chaque pièce est contrôlée avant l'envoi, et refaite à nos frais si elle est ratée

## Le scénario

> Un client commande l'impression de son fichier 3D, jusqu'à la réception de la pièce.

Tous les livrables portent sur ce scénario. L'atelier a aussi un catalogue de modèles, mais il n'est pas traité ici.

## Les livrables

1. [Explorer](1-explorer) : domain storytelling, example mapping, event storming
2. [Découper](2-decouper) : bounded contexts, distillation, context map
3. [Langage](3-langage) : ubiquitous language du core domain
4. [Code](4-code) : entities et value objects du core domain

Les schémas sont faits sur Excalidraw. Les fichiers `.excalidraw` s'ouvrent sur [excalidraw.com](https://excalidraw.com).
