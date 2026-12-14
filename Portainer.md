# Installer DomoCave avec Portainer

Aucun fichier à copier et aucun dossier à créer : Portainer télécharge l'image tout seul et prépare le stockage des données.

## Pas à pas

1. Dans Portainer, ouvrez **Stacks > Add stack** et nommez-la `domocave`.
2. Choisissez **Web editor** et collez ceci :

```yaml
services:
  domocave:
    image: ghcr.io/abarthau/domocave:latest
    container_name: domocave
    restart: unless-stopped
    ports:
      - "3000:3000"                  # Facultatif : changez le nombre de gauche si le port 3000 est déjà pris (ex. "3010:3000")
    environment:
      TZ: "Europe/Paris"                                  # Facultatif : votre fuseau horaire
      CAVE_PASSWORD: "${CAVE_PASSWORD:-}"                 # Facultatif (recommandé) : mot de passe initial, modifiable ensuite dans l'appli
      GEMINI_API_KEY: "${GEMINI_API_KEY:-}"               # Facultatif : recherche de fiche par IA (clé gratuite Google AI Studio)
      ANTHROPIC_API_KEY: "${ANTHROPIC_API_KEY:-}"         # Facultatif : recherche de fiche par IA avec Claude
    volumes:
      - domocave-data:/data   # Vos données (volume Docker). Facultatif : remplacez par un dossier, voir plus bas
    security_opt:
      - no-new-privileges:true
    cap_drop: [ALL]
    pids_limit: 200
    mem_limit: 512m
volumes:
  domocave-data:
```

3. Facultatif : dans **Environment variables**, ajoutez `CAVE_PASSWORD`, `GEMINI_API_KEY` ou `ANTHROPIC_API_KEY`. Le mot de passe peut aussi se définir plus tard dans **Configuration > Profil et sécurité**.
4. Cliquez sur **Deploy the stack**.
5. Ouvrez `http://adresse-du-serveur:3000`.

## Où sont mes données ?

Dans le volume Docker `domocave-data`, visible dans Portainer (menu **Volumes**). Il survit aux mises à jour, aux redémarrages et à la suppression de la pile (tant que vous ne cochez pas la suppression des volumes). Le dossier `data` n'est donc **pas obligatoire**.

Sauvegarde : **Configuration > Données** (fichier `.json`, copies automatiques, copies chiffrées vers un partage réseau).

## Garder les données dans un dossier visible

Utile sur Synology, Unraid ou pour reprendre une cave existante. Remplacez la ligne du volume :

```yaml
    volumes:
      - /volume1/docker/domocave/data:/data
```

et supprimez le bloc `volumes: domocave-data:` en bas. Créez le dossier et donnez-lui les droits d'écriture à l'utilisateur 1000 (l'image ne tourne pas en root). Pour reprendre une cave existante, copiez-y `data.json` et les autres fichiers de données avant de démarrer.

## Port déjà utilisé

Changez le nombre de gauche : `"3010:3000"`, puis ouvrez `http://adresse-du-serveur:3010`.

## Mettre à jour

Ouvrez la pile, cliquez sur **Update the stack** et activez **Re-pull image**.

## Problèmes courants

- **« unauthorized » au téléchargement** : l'image n'est pas encore publique côté GitHub. Réessayez plus tard ou signalez-le dans les [tickets](https://github.com/abarthau/domocave/issues).
- **« permission denied » avec un dossier monté** : l'utilisateur 1000 n'a pas le droit d'écrire dans ce dossier.
- **Les téléphones n'atteignent pas la carte des vins** : vérifiez l'adresse du QR code dans Configuration > Général. Elle doit être l'adresse du serveur et le bon port.
- **La caméra ne s'ouvre pas** : il faut du HTTPS, voir [HTTPS et caméra](HTTPS‐et‐caméra).
