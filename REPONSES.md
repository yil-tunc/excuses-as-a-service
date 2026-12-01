# TP Automation — Exercice 01

## 1. Couches et cache

Les instructions FROM, WORKDIR, COPY package*.json et RUN npm ci changent rarement. COPY . . et RUN npm run build changent lorsque le code source est modifié.

On copie package.json et package-lock.json avant le code source pour éviter de réinstaller toutes les dépendances à chaque modification du code.

## 2. Le fichier .dockerignore

Le fichier .dockerignore permet d'exclure les fichiers inutiles ou sensibles du contexte de construction, comme node_modules, dist, .git, .env et coverage.

Sans ce fichier, ces éléments pourraient être copiés dans l'image, augmenter sa taille et exposer des informations sensibles.

## 3. Image et conteneur

Une image est un modèle contenant l'environnement et les fichiers nécessaires à l'exécution de l'application.

Un conteneur est une instance de cette image. Lorsqu'il est arrêté, ses modifications sont normalement conservées jusqu'à sa suppression. Avec l'option --rm utilisée dans le TP, il est automatiquement supprimé à son arrêt.

## 4. npm ci et npm install

npm ci utilise les versions exactes présentes dans package-lock.json sans modifier ce fichier.

Cela permet d'obtenir une installation reproductible sur différentes machines, contrairement à package.json seul qui peut définir des plages de versions.

## 5. Taille de l'image

Une image volumineuse nécessite davantage d'espace de stockage et augmente la durée des téléchargements et des déploiements.

Le multi-stage build permet de conserver uniquement le code compilé et les dépendances de production.

Mon image finale mesure 282 Mo. Elle fonctionne avec l'utilisateur node et non root.

## 6. localhost

Dans un conteneur, localhost désigne le conteneur lui-même et non la machine hôte ou les autres conteneurs.

Pour joindre PostgreSQL depuis l'application, j'utilise db:5432, car les deux conteneurs appartiennent au réseau excuses-net.

## Liens et vérifications

- Dépôt GitHub : https://github.com/yil-tunc/excuses-as-a-service
- Image : ghcr.io/yil-tunc/excuses-as-a-service:cd07f28
- Application : https://excuses-as-a-service-yil-tunc.onrender.com
- Health : https://excuses-as-a-service-yil-tunc.onrender.com/health
- Version : https://excuses-as-a-service-yil-tunc.onrender.com/version
- Excuse aléatoire : https://excuses-as-a-service-yil-tunc.onrender.com/excuses/random

## Résultats obtenus

- Test PostgreSQL SELECT 1 : réussi.
- Taille de l'image finale : 282 Mo.
- Utilisateur du conteneur : node.
- Déploiement Render : réussi.
- Route /health : status ok.
- Route /version : commit cd07f28.
- Route /excuses/random : réponse valide depuis la base de données.
