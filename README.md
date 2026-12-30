# Ministral VPN

Stack Docker pour exécuter Ministral localement sur un Raspberry Pi avec Portainer, Open WebUI et des recherches web DuckDuckGo. L’interface est prévue pour un usage privé via Tailscale.

## Architecture

- Ollama exécute le modèle `ministral-3:3b-instruct-2512-q4_K_M`.
- Open WebUI fournit la page web, l'authentification et la recherche web.
- La recherche utilise DuckDuckGo sans clé API.
- Ollama n'a aucun port publié ; seul Open WebUI est publié.
- La configuration privilégie les extraits de recherche pour limiter les embeddings et le téléchargement des pages complètes sur le Raspberry Pi.

## Prérequis

- Raspberry Pi OS 64 bits avec Docker et le plugin Compose.
- Portainer.
- Tailscale installé sur le Raspberry Pi et sur le poste utilisé.
- 8 Go de RAM recommandés pour Ministral 3B.

## Configuration

Pour un déploiement en ligne de commande, copiez `.env.example` vers `.env` et renseignez :

- `OPEN_WEBUI_HOST` : IP Tailscale du Raspberry Pi, obtenue avec `tailscale ip -4`, par exemple `100.x.y.z`. Ne pas utiliser `0.0.0.0`.
- `OPEN_WEBUI_PORT` : `3000`.
- `WEBUI_SECRET_KEY` : résultat de `openssl rand -hex 32`.
- `WEBUI_ADMIN_EMAIL` : votre adresse e-mail.
- `WEBUI_ADMIN_PASSWORD` : un mot de passe fort.
- `WEBUI_ADMIN_NAME` : votre nom.

Le compte administrateur est créé au premier démarrage si la base est vide. Il n'est pas recréé ou réinitialisé ensuite. Les inscriptions de nouveaux utilisateurs sont désactivées.

## Déploiement avec Portainer

1. Récupérez l'IP Tailscale du Raspberry Pi avec `tailscale ip -4`.
2. Générez deux valeurs secrètes avec `openssl rand -hex 32`.
3. Dans Portainer, ouvrez **Stacks > Add stack > Web editor**.
4. Nommez la stack `ministral-vpn` et collez le contenu de `docker-compose.yml`.
5. Ajoutez les variables d'environnement `OPEN_WEBUI_HOST`, `OPEN_WEBUI_PORT`, `WEBUI_SECRET_KEY`, `WEBUI_ADMIN_EMAIL`, `WEBUI_ADMIN_PASSWORD` et `WEBUI_ADMIN_NAME` avec les valeurs choisies.
6. Déployez la stack.
7. Dans le conteneur `ollama`, ouvrez la console et exécutez :

   ```sh
   ollama pull ministral-3:3b-instruct-2512-q4_K_M
   ```

8. Depuis un appareil connecté à Tailscale, ouvrez `http://<IP-Tailscale-du-Pi>:3000` et connectez-vous avec le compte administrateur.

## Déploiement avec Docker Compose

Copiez le fichier d'environnement :

```sh
cp .env.example .env
```

Modifiez `.env`, puis validez et démarrez la stack :

```sh
docker compose config
docker compose up -d
docker compose exec ollama ollama pull ministral-3:3b-instruct-2512-q4_K_M
```

## Utilisation

Activez la recherche web dans Open WebUI avec l'icône globe, puis posez une question. Le modèle reste local ; seule la requête de recherche est envoyée à DuckDuckGo.

Si le modèle n'apparaît pas dans Open WebUI, vérifiez les logs d'Ollama et refaites le téléchargement du modèle.

## Sécurité

- Ne publiez jamais le port Ollama sur l'hôte.
- Liez Open WebUI à l'IP Tailscale du Raspberry Pi, pas à `0.0.0.0`.
- Gardez `.env` privé ; ce fichier est ignoré par Git.
- Restreignez l'accès Tailscale avec des ACL si plusieurs appareils ou utilisateurs font partie du tailnet.

## Mise à jour

Avec Docker Compose :

```sh
docker compose pull
docker compose up -d
```

Avec Portainer, redéployez la stack après avoir mis à jour les images. Les volumes conservent le modèle, les comptes et les conversations.
