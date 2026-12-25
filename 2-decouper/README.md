# 2. Découper le domaine

## Bounded contexts

| Contexte | Rôle | Type |
|---|---|---|
| Accompagnement | vérifier le fichier et aider le client à le corriger | core |
| Contrôle qualité | vérifier chaque pièce avant l'envoi | core |
| Devis | calculer l'estimation, envoyer le devis | supporting |
| Commande | créer, suivre et annuler une commande | supporting |
| Production | gérer la file d'attente et les impressions | supporting |
| Paiement | encaisser et rembourser | generic |
| Expédition | envoyer le colis | generic |

## Context distillation

![Distillation](context-distillation.png)

Le core domain, c'est ce qui nous différencie des autres. Le paiement et l'expédition sont compliqués, mais des services existants le font déjà très bien.

## Context map

![Context map](context-map.png)

- **Partnership** : les deux contextes avancent ensemble. Un fichier corrigé débloque le devis, et une pièce non conforme repart en production.
- **Customer / Supplier** : l'un a besoin de ce que l'autre produit. Par exemple, une commande part d'un devis accepté.
- **Anticorruption Layer** : la commande veut juste savoir si c'est payé ou remboursé, pas dépendre des termes du prestataire de paiement.
- **Conformist** : on ne peut pas demander au transporteur de changer son système, donc on s'adapte.
