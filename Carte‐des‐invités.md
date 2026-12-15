# Carte des invités

Un QR code ouvre la carte des vins sur le téléphone de vos invités, sans compte ni mot de passe, sur votre réseau local.

## Ce que voient vos invités

<img src="https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/invites-accord.png" alt="Quel vin pour ce plat, sur téléphone" width="260">

<img src="https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/carte-invites.gif" alt="Démo de la carte des invités" width="260">

- La liste des vins, avec filtres.
- « Quel vin pour ce plat ? », comparaison de deux vins, aide au choix.
- Le choix d'un vin et leurs préférences.
- La carte de France des origines (masquable).

<img src="https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/invites-carte-france.png" alt="Carte de France sur téléphone" width="260">

Ils ne voient **jamais** : l'historique des prix, les emplacements, vos notes, vos goûts non aimés ni votre budget. Les prix sont masqués par défaut ; l'option **Prix** de Configuration > Carte Invité les rend visibles à toute personne qui a le lien.

## Mise en place

1. Configuration > Carte Invité : choisissez ce qui s'affiche.
2. Vérifiez l'**adresse du QR code** dans Configuration > Général. Elle doit être joignable depuis les téléphones, par exemple `http://192.168.1.50:3000`.
3. Ouvrez le QR code et faites-le scanner, ou imprimez la **carte A4**.

Les téléphones doivent être sur le même réseau. Ne publiez pas cette adresse sur Internet sans protection supplémentaire.

## Pages ouvertes sans mot de passe

- `/carte_des_vins.html` : la carte des invités.
- `/widget.html` et `/api/widget` : le widget en lecture seule, sans prix ni code-barres.

Tout le reste demande le mot de passe.
