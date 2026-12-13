# HTTPS et caméra du téléphone

Les navigateurs n'autorisent la caméra qu'en HTTPS (ou sur `localhost`). Trois possibilités :

## A. Tailscale (le plus simple)

Aucune ouverture de port.

1. Installez Tailscale sur le serveur et sur les téléphones.
2. Dans l'administration Tailscale, activez **MagicDNS** et **HTTPS Certificates**.
3. Sur le serveur : `tailscale serve --bg 3000`.
4. Ouvrez l'adresse `https://nom-du-serveur.xxxx.ts.net` donnée par la commande.

## B. Proxy inverse avec un nom de domaine

Sur Synology : Panneau de configuration > Portail de connexion > Avancé > Proxy inversé. Créez une règle `https://cave.votrenom.synology.me` (port 443) vers `http://localhost:3000`, et associez un certificat Let's Encrypt.

## C. Sans HTTPS

Sur téléphone, utilisez le bouton **Analyser une photo** : il ne demande pas de caméra en direct.

