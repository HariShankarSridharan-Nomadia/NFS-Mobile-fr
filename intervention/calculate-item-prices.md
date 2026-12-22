---
description: "Calculez le prix de chaque article et le total de l'intervention, taxe comprise."
---

# Calculer le prix des articles

## Vue d'ensemble

La page **Articles** peut calculer un prix pour chaque article de deux façons :

* À partir du **catalogue de produits** : l'application multiplie le prix unitaire de chaque produit par sa quantité.
* À partir d'un **service externe personnalisé** : l'application envoie les articles à une adresse web que définit votre entreprise, et récupère les prix. Pour chaque article, le service renvoie désormais le prix hors taxe, le montant de la taxe et le prix toutes taxes comprises, et pour l'intervention le taux de taxe et le total. Auparavant, il ne renvoyait que le total.

Le prix est calculé automatiquement quand vous augmentez ou diminuez une quantité. Vous n'avez pas à lancer le calcul vous-même. Si votre entreprise a configuré une adresse web de calcul, l'application l'utilise. Sinon, les prix viennent du catalogue de produits.

## Avant de commencer

* L'intervention est en cours. Voir [Démarrer une intervention](start-an-intervention.md).
* L'intervention contient des articles. Voir [Ajouter des articles à une intervention](add-items-to-an-intervention.md).
* Votre administrateur a configuré le calcul des prix. Voir [Configuration du calcul des prix](../configuration/price-calculation-setup.md).

## Ouvrir les articles

1. Sur la page **Intervention**, appuyez sur **Articles**.
2. La page **Articles** liste les articles. **Articles** et **Prix total** s'affichent en haut, et se mettent à jour quand vous modifiez les quantités.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-list-status.png" alt="Page Articles avec le prix total" width="300"><figcaption><p>Page Articles avec le prix total</p></figcaption></figure>

## Calculer le prix

Le prix est déjà calculé. Pour voir le détail :

1. En haut à droite de la page **Articles**, appuyez sur le bouton reçu.
2. Le **Résultat** s'ouvre. Pour chaque article, il affiche la quantité, le nom et le prix.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-result.png" alt="Résultat avec le prix de chaque article" width="300"><figcaption><p>Résultat avec le prix de chaque article</p></figcaption></figure>

En bas, vérifiez :

| Champ | Description |
| ----- | ----------- |
| **TVA** | La taxe. **--** signifie qu'aucun montant de taxe n'est indiqué. |
| **Nombre d'articles** | Le nombre total d'articles, par exemple **21**. |
| **Prix total** | Le prix total, par exemple **2 227,00 €**. |

3. Appuyez sur **Fermer** pour revenir à la page **Articles**.

<!-- REVIEW: confirmer le fonctionnement du service de prix personnalisé avec la nouvelle page Articles (détail de la taxe, prix barré). Libellés à vérifier dans l'application en français. -->

## Terminer l'intervention

1. Faites signer l'intervention et ajoutez les photos, si votre entreprise les exige. Voir [Faire signer une intervention](sign-an-intervention/README.md).

<figure><img src="../.gitbook/assets/nfs-mobile-price-signature.png" alt="Signature" width="300"><figcaption><p>Signature</p></figcaption></figure>

2. Appuyez sur **Terminer**, puis sur **Confirmer**.

<figure><img src="../.gitbook/assets/nfs-mobile-price-finish.png" alt="Terminer l'intervention" width="300"><figcaption><p>Terminer l'intervention</p></figcaption></figure>

3. Attendez le message qui confirme que l'intervention est terminée.

<figure><img src="../.gitbook/assets/nfs-mobile-price-completed.png" alt="Intervention terminée" width="300"><figcaption><p>Intervention terminée</p></figcaption></figure>

## Ce que NFS reçoit

Lorsque vous terminez l'intervention, l'application envoie les prix à NFS :

* Le **total toutes taxes comprises** et le **total hors taxe** du rendez-vous.
* Pour chaque article qui a un prix, trois montants, enregistrés dans les détails de sa commande de produit : le total hors taxe, le montant de la taxe et le total toutes taxes comprises.

Un article pour lequel le service n'a renvoyé aucun prix, par exemple un article ajouté dans l'application, contient **0** dans ces champs.

Le calcul fonctionne hors ligne comme les autres données de l'intervention. S'il n'y a pas de réseau lorsque vous terminez, les données sont conservées et envoyées au retour du réseau.

<!-- REVIEW: la démo vérifie les valeurs dans NFS dans la liste des produits, et les trois montants de chaque article sont associés aux champs quantity5, quantity6 et quantity7. Confirmer la signification de chacun (hors taxe, montant de la taxe, toutes taxes comprises), et si le prix est aussi recalculé automatiquement lorsque vous supprimez un article. L'équipe a dit que ce n'est pas le cas aujourd'hui. -->

## Rubriques associées

* [Ajouter des articles à une intervention](add-items-to-an-intervention.md)
* [Configuration du calcul des prix](../configuration/price-calculation-setup.md)
* [Terminer une intervention](finish-an-intervention.md)
