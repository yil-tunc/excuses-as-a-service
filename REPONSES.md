# TP Automation — Excuses-as-a-Service

Auteur : Yilmaz Tunc

# TP 1 — Conteneurisation et publication manuelle

## 1. Couches et cache

Les instructions FROM, WORKDIR, COPY package*.json et RUN npm ci changent rarement. COPY . . et RUN npm run build sont recalculées lorsque le code source change.

On copie package.json et package-lock.json avant le code source pour éviter de réinstaller toutes les dépendances à chaque modification du code.

## 2. Le fichier .dockerignore

Le fichier .dockerignore permet d'exclure les fichiers inutiles ou sensibles du contexte de construction, comme node_modules, dist, .git, .env et coverage.

Sans ce fichier, ces éléments pourraient être copiés pendant la construction, augmenter la taille de l'image et exposer des informations sensibles.

## 3. Image et conteneur

Une image est un modèle contenant l'environnement et les fichiers nécessaires à l'exécution de l'application.

Un conteneur est une instance de cette image. Lorsqu'il est arrêté, ses modifications sont normalement conservées jusqu'à sa suppression. Avec l'option --rm, le conteneur est automatiquement supprimé à son arrêt.

## 4. npm ci et npm install

npm ci utilise les versions exactes présentes dans package-lock.json sans modifier ce fichier.

Cela permet d'obtenir une installation reproductible sur différentes machines, contrairement à package.json seul qui peut définir des plages de versions.

## 5. Taille de l'image

Une image volumineuse nécessite davantage d'espace de stockage et augmente la durée des téléchargements et des déploiements.

Le multi-stage build permet de conserver uniquement le code compilé et les dépendances nécessaires en production.

Mon image finale mesure 282 Mo. Elle fonctionne avec l'utilisateur node et non root.

## 6. localhost

Dans un conteneur, localhost désigne le conteneur lui-même et non la machine hôte ou les autres conteneurs.

Pour joindre PostgreSQL depuis l'application, j'utilise db:5432, car les deux conteneurs appartiennent au réseau excuses-net.

## Résultats obtenus

- Test PostgreSQL SELECT 1 : réussi.
- Taille de l'image finale : 282 Mo.
- Utilisateur du conteneur : node.
- Publication de l'image sur GHCR : réussie.
- Déploiement manuel sur Render : réussi.
- Route /health : status ok.
- Route /version : commit cd07f28.
- Route /excuses/random : réponse valide depuis la base de données Neon.

# TP 2 — Pipeline CI/CD

## 1. actions/checkout et actions/setup-node

actions/checkout récupère le code source du dépôt sur le runner GitHub Actions.

actions/setup-node configure la version de Node.js utilisée par le runner.

Sans checkout, npm ci ne trouverait pas les fichiers du projet. Sans setup-node, la version de Node.js attendue ne serait pas garantie.

## 2. Tag sha et latest

Le tag sha permet d'identifier une image à partir du commit Git correspondant.

Le tag latest peut changer et désigner plusieurs versions au fil du temps.

Un tag sha permet de retrouver une ancienne version de l'application pour effectuer un retour arrière, appelé rollback. Il faut cependant éviter de réutiliser ce tag pour une autre image.

## 3. GITHUB_TOKEN et PAT

GITHUB_TOKEN est généré automatiquement par GitHub Actions. Sa durée de vie est limitée au job et ses permissions peuvent être restreintes aux opérations nécessaires.

Un PAT est créé manuellement et peut rester valide plus longtemps.

GITHUB_TOKEN réduit donc les risques liés à la gestion manuelle des identifiants.

## 4. Secrets et variables

RENDER_DEPLOY_HOOK est un secret car il permet de déclencher un déploiement.

APP_URL est une variable car l'adresse de l'application est publique.

Si le deploy hook est divulgué, une autre personne pourrait déclencher un déploiement. Il faut alors le régénérer et mettre à jour le secret dans GitHub.

## 5. CI et CD

La CI correspond à l'intégration continue. Elle permet de vérifier automatiquement le code avec le lint, la compilation et les tests.

La livraison continue prépare une version utilisable en production, mais nécessite une décision pour la déployer.

Le déploiement continu met automatiquement en production les versions ayant passé les contrôles.

Le pipeline prévu dans ce TP correspond au déploiement continu.

## 6. if: failure()

La condition if: failure() au niveau du job notify-ko permet d'envoyer une notification lorsqu'un job précédent échoue.

Si cette condition était uniquement placée dans un step, le job pourrait être ignoré avant même son exécution à cause de l'échec de ses dépendances.

## Résultats obtenus

- Workflow GitHub Actions intégré depuis le palier de rattrapage.
- Pull request créée et fusionnée sur main.
- Installation des dépendances : réussie.
- Lint : réussi.
- Compilation : réussie.
- Tests unitaires : réussis.
- Tests e2e avec PostgreSQL : réussis.
- Construction de l'image Docker : réussie.
- Publication automatique et déploiement bloqués par le scan Trivy.
- Protection de branche, rollback et notifications Discord non validés.

# TP 3 — Sécurité et sabotage

## 1. Épinglage des actions sur un SHA

Un tag comme v6 peut être déplacé vers un autre commit, éventuellement compromis.

Un SHA complet référence précisément une version du code de l'action. Cela réduit le risque d'exécuter une version modifiée à notre insu.

## 2. Faux positif et faux négatif

Un faux positif correspond à une alerte sur un élément qui ne présente pas réellement de danger.

Par exemple, Gitleaks pourrait détecter une chaîne de caractères de test ressemblant à un véritable token.

Un faux négatif correspond à une menace réelle qui n'est pas détectée.

Par exemple, Trivy pourrait ne pas détecter une vulnérabilité encore inconnue de sa base.

Le faux négatif est particulièrement dangereux car il peut laisser une application vulnérable arriver en production.

## 3. Pourquoi scanner l'image Docker ?

Trivy analyse l'environnement réellement destiné à la production, notamment les dépendances installées et les paquets du système.

npm audit analyse les dépendances npm, mais ne couvre pas l'ensemble de l'image Docker.

Scanner l'image permet donc de vérifier davantage d'éléments de l'environnement de production.

## 4. Position des garde-fous

- Tests unitaires : vérifier les fonctions métier.
- Tests e2e : vérifier les routes HTTP et leurs interactions avec la base de données.
- Lint : vérifier la qualité du code.
- Gitleaks : détecter les secrets présents dans le dépôt.
- Trivy : détecter les vulnérabilités de l'image avant sa publication.
- Smoke test : démarrer l'image et vérifier son fonctionnement réel avant son déploiement.

Pour une route critique comme /excuses/random, le smoke test doit effectuer une requête HTTP avec curl -f afin de faire échouer le pipeline si la route retourne une erreur HTTP 500.

## 5. Prédictions des sabotages

### Patch 1 — Compteur de votes

Les tests devraient détecter une régression fonctionnelle. Gitleaks et Trivy ne sont pas conçus pour vérifier la logique métier.

### Patch 2 — Dépendance vulnérable

Trivy devrait détecter la dépendance vulnérable si elle est présente dans l'image analysée. Les tests fonctionnels pourraient réussir malgré la présence de cette vulnérabilité.

Dans le workflow de référence intégré, le job image est réservé aux push sur main. Le scan Trivy ne s'exécute donc pas sur les pull requests.

### Patch 3 — Secret

Gitleaks devrait détecter le secret ajouté au dépôt. Les tests fonctionnels ne vérifient pas spécifiquement la présence de secrets dans le code source.

### Patch 4 — Tirage aléatoire

Une régression non couverte par les tests pourrait passer les contrôles initiaux.

Le smoke test devrait ensuite détecter une erreur sur la route /excuses/random grâce à curl -f.

Ces quatre prédictions restent théoriques : les patchs n'ont pas été appliqués individuellement.

## Incident réellement observé — Blocage Trivy

- Date : 15 décembre 2026.
- Commit : 5885eee.
- Job en échec : image.
- Étape en échec : Scan image for vulnerabilities (Trivy).
- Symptôme : 22 vulnérabilités HIGH et 0 CRITICAL détectées dans les paquets Node.js.
- Exemple : bibliothèque tar version 7.5.22, CVE-2026-140118.
- Garde-fou : Trivy avec les options --severity HIGH,CRITICAL et --exit-code 1.
- Conséquence : le smoke test, la publication de l'image et le déploiement Render sont bloqués.
- Cause : présence de composants signalés comme vulnérables dans l'image construite. L'origine exacte de ces dépendances reste à identifier.
- Correctif envisagé : identifier les dépendances concernées, les mettre à jour et relancer le pipeline.
- Action préventive : conserver le scan de sécurité avant toute publication.

Cet incident montre que le garde-fou Trivy empêche effectivement une image signalée comme vulnérable d'arriver en production.

## État final du travail

- Pipeline CI/CD intégré.
- Scan Gitleaks opérationnel.
- Actions Docker login et build épinglées sur des SHA complets.
- Construction Docker réussie.
- Scan Trivy exécuté et bloquant.
- Smoke test intégré mais non exécuté en raison de l'échec de Trivy.
- Déploiement automatique non validé.
- Notifications Discord non validées.
- Sabotages, rollback et fiche d'incident spécifique au patch 4 non réalisés.

# Liens du projet

- Dépôt GitHub : https://github.com/yil-tunc/excuses-as-a-service
- Image Docker du TP 1 : ghcr.io/yil-tunc/excuses-as-a-service:cd07f28
- Application : https://excuses-as-a-service-yil-tunc.onrender.com
- Health : https://excuses-as-a-service-yil-tunc.onrender.com/health
- Version : https://excuses-as-a-service-yil-tunc.onrender.com/version
- Excuse aléatoire : https://excuses-as-a-service-yil-tunc.onrender.com/excuses/random
- Pipeline GitHub Actions : https://github.com/yil-tunc/excuses-as-a-service/actions
- Exécution du pipeline analysée : https://github.com/yil-tunc/excuses-as-a-service/actions/runs/49551161725
- Pull request : https://github.com/yil-tunc/excuses-as-a-service/pull/1
