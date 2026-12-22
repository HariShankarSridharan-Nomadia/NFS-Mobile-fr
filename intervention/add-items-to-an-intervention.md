---
description: "Enregistrez les articles que vous utilisez ou vendez pendant une intervention, et vérifiez leur prix."
---

# Ajouter des articles à une intervention

## Vue d'ensemble

La page **Articles** liste les produits liés à une intervention, avec leur nombre et leur prix total. Un libellé sur chaque article compare ce que vous avez utilisé avec ce qui était prévu. Vous ajoutez des articles depuis le **Catalogue**, ou en scannant leur code-barres.

Cette rubrique décrit le module Articles repensé dans NFS Mobile.

<!-- REVIEW: captures d'écran en anglais, et libellés à vérifier dans l'application en français. -->

## Avant de commencer

* L'intervention est en cours. Voir [Démarrer une intervention](start-an-intervention.md#ouvrir-lintervention).

## Ouvrir la page Articles

1. Sur la page **Intervention**, appuyez sur **Articles** dans les icônes en haut. Le nombre sur l'icône indique combien d'articles contient l'intervention.
2. La page **Articles** s'ouvre. **Articles** et **Prix total** s'affichent en haut.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-list-planned.png" alt="Page Articles avec les articles prévus" width="300"><figcaption><p>Page Articles avec les articles prévus</p></figcaption></figure>

Pour chaque article, la liste affiche son nom, sa référence, sa quantité prévue, son prix unitaire hors taxe et la quantité utilisée. Une icône de code-barres s'affiche sous un article qui a un code-barres.

## Comparer avec les quantités prévues

Le libellé coloré d'un article indique où vous en êtes.

| Libellé | Signification |
| ------- | ------------- |
| **-1 · 7 prévus** | Vous avez utilisé moins que prévu : il manque 1 des 7 articles prévus. |
| **+2 · 4 prévus** | Vous avez utilisé 2 de plus que les 4 prévus. |
| **Conforme · 3 prévus** | Vous avez utilisé exactement les 3 prévus. |
| **Non prévu** | L'article n'était pas prévu pour cette intervention. |

<figure><img src="../.gitbook/assets/nfs-mobile-items2-list-status.png" alt="Articles avec leurs libellés de quantité prévue" width="300"><figcaption><p>Libellés des quantités prévues</p></figcaption></figure>

## Modifier les quantités

1. Appuyez sur le bouton plus d'un article pour en ajouter un.
2. Appuyez sur le bouton moins pour en retirer un.
3. Vérifiez le libellé de l'article et le **Prix total** en haut. Le prix est calculé automatiquement quand vous augmentez ou diminuez une quantité : il n'y a pas de bouton de calcul à toucher.
4. Lorsque la liste est correcte, appuyez sur **Valider**.

Pour consulter la fiche produit d'un article, voir [Consulter les détails d'un article](view-item-details.md). Pour retirer complètement un article, voir [Retirer un article](remove-an-item.md).

<!-- REVIEW: confirmer l'action de Valider, et pourquoi certaines quantités sont en rouge (elles semblent dépasser le stock). -->

## Rechercher dans le catalogue

1. Sur la page **Articles**, appuyez sur **Ajouter**. Le **Catalogue** s'ouvre et affiche le nombre d'articles trouvés.
2. Les articles sont regroupés par famille, avec leur nombre. Chaque article affiche son stock et son prix unitaire.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-catalogue.png" alt="Catalogue regroupé par famille" width="300"><figcaption><p>Catalogue regroupé par famille</p></figcaption></figure>

| Stock | Signification |
| ----- | ------------- |
| **Rupture de stock** | Il n'en reste plus dans votre stock. |
| Un nombre, par exemple **50 en stock** | La quantité disponible. |

3. Pour chercher, appuyez sur **Rechercher un article**, saisissez un nom, par exemple **hammer**, et appuyez sur la coche. Appuyez sur la croix pour effacer la recherche.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-search.png" alt="Résultats de la recherche dans le catalogue" width="300"><figcaption><p>Résultats de la recherche</p></figcaption></figure>

### Filtrer par famille de produits

1. Appuyez sur le bouton filtre à côté du champ de recherche.
2. Dans **Familles**, sélectionnez les familles de produits à afficher.
3. Appuyez sur **Appliquer**. Un nombre sur le bouton filtre indique qu'un filtre est actif.
4. Pour sélectionner de nouveau toutes les familles, appuyez sur **Tout afficher**.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-families.png" alt="Filtre par famille" width="300"><figcaption><p>Filtre par famille</p></figcaption></figure>

## Ajouter des articles depuis le catalogue

1. Dans le **Catalogue**, appuyez sur le bouton plus d'un article. L'article est mis en évidence, et vous pouvez modifier sa quantité avec les boutons plus et moins.
2. Appuyez sur **Voir les articles** en bas pour revenir à la page **Articles**. Le bouton affiche le nombre d'articles.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-catalogue-added.png" alt="Articles sélectionnés dans le catalogue" width="300"><figcaption><p>Articles sélectionnés dans le catalogue</p></figcaption></figure>

## Ajouter un article en scannant son code-barres

1. Dans le **Catalogue**, appuyez sur le bouton code-barres à côté du champ de recherche.
2. Dans **Scanner l'article**, placez le code-barres dans le cadre. Appuyez sur le bouton flash dans un endroit sombre, ou sur le bouton clavier pour saisir le code.
3. La page **Détails de l'article** s'ouvre. Réglez la quantité, puis appuyez sur **Terminé**.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-scan.png" alt="Scanner l'article" width="300"><figcaption><p>Scanner l'article</p></figcaption></figure>

## Vérifier le prix

1. Sur la page **Articles**, appuyez sur le bouton reçu en haut à droite.
2. Lisez le **Résultat**, puis appuyez sur **Fermer**. Voir [Calculer le prix des articles](calculate-item-prices.md).

## Dépannage

| Message ou problème | Que faire |
| ------------------- | --------- |
| **Aucun article ne correspond à votre recherche. Veuillez affiner vos critères.** | Modifiez le texte recherché, ou ouvrez le filtre des familles et appuyez sur **Tout afficher**. |
| **Chargement des produits** | Patientez pendant le chargement du catalogue. |

## Rubriques associées

* [Consulter les détails d'un article](view-item-details.md)
* [Scanner ou saisir un numéro de série](scan-a-serial-number.md)
* [Retirer un article](remove-an-item.md)
* [Configuration du calcul des prix](../configuration/price-calculation-setup.md)
* [Remplir le rapport](report.md)
* [Terminer une intervention](finish-an-intervention.md)
