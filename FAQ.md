# Questions fréquentes

**Où sont mes données ?**
Dans le dossier `data/` (Docker : le volume `/data`, Windows : `%APPDATA%\DomoCave`). Le fichier principal est `data.json`, lisible et facile à sauvegarder.

**Mes données partent-elles sur Internet ?**
Non. DomoCave ne contacte l'extérieur que pour les fonctions que vous déclenchez : recherche de code-barres, vérification des mises à jour (bouton dans Configuration > Version et fichiers), recherche ou lecture d'étiquette par IA avec votre clé, moteur de lecture d'étiquette.

**J'ai oublié mon mot de passe.**
Arrêtez DomoCave et supprimez `auth.json` dans le dossier des données. Si vous utilisez `CAVE_PASSWORD`, c'est ce mot de passe qui s'applique de nouveau. Vos vins ne sont pas touchés.

**Trop de mots de passe erronés.**
Après 10 essais ratés, l'adresse concernée est bloquée une minute.

**La caméra ne s'ouvre pas sur mon téléphone.**
Il faut du HTTPS : voir [HTTPS et caméra](HTTPS‐et‐caméra), ou utilisez « Analyser une photo ».

**Mes invités n'arrivent pas à ouvrir la carte.**
Vérifiez qu'ils sont sur le même réseau et que l'adresse du QR code est celle du serveur, pas `localhost`. Sous Windows, autorisez DomoCave dans le pare-feu.

**Comment migrer depuis une ancienne installation ?**
Déplacez `data.json` et les autres fichiers de données dans le sous-dossier `data/`. Une ancienne installation dont `data.json` est à côté de `server.js` continue de fonctionner sans changement.

**Comment sauvegarder ?**
Configuration > Données : sauvegarde au format `.json`, copies automatiques et copies chiffrées vers un partage réseau.

**Puis-je l'utiliser en anglais ?**
Oui, l'interface est en français et en anglais.

**Un bug, une idée ?**
Ouvrez un [ticket](https://github.com/abarthau/domocave/issues). Pour une faille de sécurité, lisez d'abord [SECURITY.md](https://github.com/abarthau/domocave/blob/main/SECURITY.md).
