# Installation

Dans tous les cas, ouvrez ensuite l'adresse indiquée, puis **Configuration > Profil et sécurité** pour définir un mot de passe. C'est recommandé dès que l'appli est joignable depuis votre réseau.

## Windows (installateur)

1. Téléchargez `DomoCave-Setup-x.y.z.exe` dans les [Releases](https://github.com/abarthau/domocave/releases).
2. Lancez-le. Options : icône sur le Bureau, démarrage avec Windows, autorisation du pare-feu pour le réseau local (droits administrateur).
3. DomoCave s'ouvre dans votre navigateur sur `http://localhost:3000`.
4. Vos données sont dans `%APPDATA%\DomoCave`. La désinstallation ne les supprime pas.

Windows peut afficher « Windows a protégé votre ordinateur » : le programme n'est pas signé. Choisissez **Informations complémentaires**, puis **Exécuter quand même**.

**Version portable** : décompressez le ZIP où vous voulez, lancez `DomoCave.vbs`. Les données sont dans le sous-dossier `data`.

## Docker / Docker Compose

```
docker compose up -d
```

Ouvrez `http://adresse-de-la-machine:3000`. Les données sont dans le volume `domocave-data`. L'image `ghcr.io/abarthau/domocave` existe en amd64 et arm64 (PC, serveur, Raspberry Pi).

Mise à jour : `docker compose pull && docker compose up -d`.

## Portainer

**Stacks > Add stack > Web editor** : collez le contenu de `docker/portainer-stack.yml`, puis **Deploy the stack**.

Sur Synology, pour garder les données dans un dossier visible : `/volume1/docker/domocave/data:/data`, avec des droits d'écriture pour l'utilisateur 1000 (l'image ne s'exécute pas en root).

## Node.js seul

```
node server.js
```

| Variable | Rôle |
|---|---|
| `PORT` | Port d'écoute (3000 par défaut) |
| `HOST` | `127.0.0.1` (ce PC seulement) ou `0.0.0.0` (tout le réseau) |
| `DATA_DIR` | Dossier des données (par défaut le sous-dossier `data/`) |
| `CAVE_PASSWORD` | Mot de passe initial. Un mot de passe défini dans l'appli a la priorité |
| `GEMINI_API_KEY`, `ANTHROPIC_API_KEY` | Recherche de fiche par IA, facultatif |

## Mettre à jour

- **Windows** : relancez le nouvel installateur par-dessus l'ancien. Les données sont conservées.
- **Docker** : `docker compose pull && docker compose up -d`.
- **Node.js** : remplacez les fichiers de l'appli, sans toucher au dossier `data/`.
