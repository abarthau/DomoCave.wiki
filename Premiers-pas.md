# Premiers pas

1. **Définissez un mot de passe** : Configuration > Profil et sécurité. Vous pouvez aussi ajouter un identifiant et une photo.
2. **Créez vos casiers** : dessinez-les à l'écran avec leurs dimensions, et empilez-les si besoin.
3. **Ajoutez vos bouteilles** :
   - par **scan du code-barres** (caméra, ou « Analyser une photo » sur téléphone) ;
   - par **lecture de l'étiquette** ;
   - par **saisie assistée**, avec suggestions issues de votre cave et d'un catalogue d'appellations.
4. **Complétez la fiche** : appellation, millésime, cépages, période de garde, température de service, temps d'aération / carafage, prix, notes.
5. **Consultez le tableau de bord**

![Tableau de bord et statistiques](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/statistiques.png) : remplissage, valeur, répartition, liste « à boire maintenant », carte de France des origines.

![Casiers et fiche d'un vin](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/casiers-fiche.gif)

## Recherche par IA (facultatif)

Dans Configuration > IA, saisissez votre propre clé Gemini ou Claude. Elle est enregistrée sur votre serveur, jamais dans les sauvegardes. Sans clé, vous pouvez coller une réponse obtenue ailleurs (Gemini, Copilot) pour remplir une fiche.

## Accords mets-vins

![Accord mets-vins](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/accord-mets-vins.png)

![Démo accord mets-vins](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/accord-mets-vins.gif)

Bouton **Accord mets-vins** : choisissez ou tapez un plat. DomoCave classe les bouteilles de votre cave, propose les trois meilleures et explique pourquoi. Aucune connexion ni IA n'est nécessaire. L'onglet **Liste de course** signale les appellations qui manquent à votre cave.

## Entretien de la cave

- **Fusionner les doublons** (vue Tableau) : harmonise les vins saisis sous des écritures différentes. Une sauvegarde est faite avant.
- **Anomalies** : contrôle de cohérence des fiches.
- **Benne à verre** : suivi des bouteilles terminées.
- **Sauvegardes** : copie automatique quotidienne, restauration depuis un fichier `.json`, copies chiffrées vers un partage réseau (Samba).

## Aide intégrée

Le bouton **Aide** de l'en-tête (ou la touche `?`) décrit chaque partie de l'appli, avec recherche.
