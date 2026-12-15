# Domotique : Jeedom et Home Assistant

DomoCave se connecte à **Jeedom** ou à **Home Assistant** (un seul à la fois) pour :

- lire la **température** et l'**hygrométrie** de la cave, avec historique et courbes ;
- allumer ou éteindre la **lumière** de la cave ;
- piloter une **clim ou un chauffage** (mode et consigne).

Tout se règle dans **Configuration > Domotique**.

![Configuration > Domotique](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/domotique.png)


![Climat de la cave](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/domotique-climat.gif)
## Home Assistant

1. Dans Home Assistant, créez un **jeton d'accès longue durée** (votre profil, tout en bas).
2. Dans DomoCave, choisissez *Home Assistant*, saisissez l'adresse (par exemple `http://192.168.1.20:8123`) et le jeton.
3. Indiquez les entités : capteur de température, capteur d'hygrométrie, et si besoin la lumière et le climatiseur (de la forme `sensor.cave_temperature`, `light.cave`, `climate.cave`).
4. Cliquez sur **Tester**, puis enregistrez.

Le jeton est conservé sur votre serveur, n'est jamais renvoyé à l'interface, ni écrit dans les journaux ou les sauvegardes.

## Jeedom

Renseignez l'adresse, la clé API et les identifiants des commandes (température, hygrométrie, lumière marche / arrêt, clim). Les mêmes boutons de test sont disponibles.

## Commandes de la cave

![Climat de la cave, lumière et clim sur le tableau de bord](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/statistiques.png)

Sur le tableau de bord, les boutons de lumière et de clim apparaissent dès qu'ils sont configurés.

- La lumière peut s'éteindre automatiquement au bout d'un délai choisi. Ce minuteur est perdu si le serveur redémarre.
- La consigne de la clim est bornée par un minimum et un maximum que vous fixez (8 et 25 °C par défaut).
- Ces commandes demandent d'être connecté : elles ne sont jamais ouvertes aux invités.

## Importer un historique

Avec Home Assistant ou Jeedom, le bouton **Importer l'historique**  (1 à 365 jours) récupère les moyennes horaires passées pour remplir les courbes.

## Widget

![Widget pour Jeedom](https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/widget-jeedom.gif)

Les réglages (contenu, apparence, petit logo DomoCave, adresse du serveur, taille du cadre) s'enregistrent automatiquement sur le serveur. Un **jeton** facultatif protège l'adresse du widget : son état (présent ou absent) est affiché en haut de Configuration > Widget, avec les boutons pour le générer ou le retirer.

<img src="https://raw.githubusercontent.com/abarthau/domocave/main/docs/screenshots/widget.png" alt="Widget" width="420">

Dans un design Jeedom, ajoutez un élément Texte/HTML avec le code donné dans Configuration > Widget :

```html
<iframe src="https://IP-DU-SERVEUR:3001/widget.html" style="width:520px;height:340px;border:0"></iframe>
```

Si un jeton existe, le code fourni contient déjà `?t=...` à la fin de l'adresse : copiez-le tel quel.

Pour Home Assistant, Configuration > Widget fournit une carte Lovelace `iframe` et des capteurs `rest` prêts à coller.

Options utiles dans l'adresse du widget : `logo=1` (petit logo), `title=Mon titre`, `view=racks` ou `view=stats`, `theme=dark` ou `theme=light`.
