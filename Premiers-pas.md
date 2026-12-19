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

## Bien réussir le scan des codes-barres et des étiquettes

La lecture dépend surtout de la qualité de l'image. Pour de bons résultats :

- **Un PC avec une webcam filaire** (USB) donne les résultats les plus fiables : l'image est stable et nette, et la caméra reste en place pendant que vous manipulez la bouteille.
- **Un bon éclairage sur la bouteille** est le facteur le plus important. Une lumière douce et uniforme, sans reflet sur le verre ni sur le papier, évite les zones blanches qui masquent le code ou le texte.
- **Une boîte à lumière pour photographie** (caisson ou tente de lumière avec éclairage intégré) aide beaucoup : fond uni, lumière diffuse, pas de reflets ni d'ombres. Le code-barres et l'étiquette sont alors lus plus vite et plus souvent du premier coup.
- Tenez l'étiquette bien à plat face à la caméra, à quelques dizaines de centimètres, sans bouger au moment de la lecture.

Sur un téléphone ou une tablette, le scan fonctionne aussi, mais il est plus sensible au flou et aux reflets. Si le scan en direct hésite, utilisez « Analyser une photo », ou la saisie assistée.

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
