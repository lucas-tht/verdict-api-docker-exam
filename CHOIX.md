# Exam Docker Prod

## Dockerfile (API)

1. Image de base : python:3.12-slim
   - image officielle, plus légère que python:3.12 complète
   - pas de alpine : Alpine utilise musl, les dépendances lourdes (modèle Hugging Face, numpy, etc.) devraient alors être compilées, ce qui est lent et fragile.
   - pas distroless : il n'y a ni shell ni curl, donc le HEALTHCHECK ne marcherait pas
2. Build
   - L'étage build contient uv
   - installe les dépendances avant de copier le code (modifier le code ne relance pas l'installation des dépendances (cache))
   - --no-dev en prod : pytest n'est pas dans l'image publiée
3. Etage Final
   - L'étage final ne récupère que /app avec son .venv
   - uv et les outils de build ne sont donc pas dans l'image publiée
4. Sécurité
   - Utilisateur non root appuser
   - on lui donne les droits seulement pour les dir nécessaires
5. Check
   - curl est installé uniquement pour le HEALTHCHECK
6. Endpoint : même que pour le cours, uvicorn en mode exec list pour observer le bon signal

## Dockerfile.test

Idem dans le principe que le précédent dockerfile avec les nuances suivantes:

1. Dockerfile.test est séparé
2. il contient les dépendances de dev --dev pour les dépendances lors uv sync
3. teste l'API par le réseau
4. un même user applicatif avec uniquement les droits sur les fichiers/dir de pytest
5. Endpoint : ici simple on ne lance que pytest pour observer les tests

> le rapport de test est sorti dans /reports


## docker-compose.yml

1. Services : 
   1. qdrant pull depuis le registre
   2. verdict api en build context
   3. tests en build contexte
2. Ordre/dépendance
   1. verdict se lance si qdrant est healthy
   2. test ne se lance que si verdict est aussi healthy
3. networks : les trois services partagent le même network exam pour leur permettra de communiquer
   1. verdict peut appeler qdrant par le dns docker
   2. test peut faire les test sur l'adresse de verdict api dans le bridge directement via dns
4. volumes : comme fourni pour le cours
   1. un volume pour qdrant
   2. un volume pour huggingface et verdict
   3. **test obtient un volume bind mount dans le dossier reports : dans le but de récupérer sur la machine le rapport pytest**
5. profiles
   1. test continet un profil `test` pour être uniquement utilisé avec `--profile test`et non en prod
6. environment
   1. verdict api : le fichier .env contient l'adresse qdrant pour la passer à verdict-api pour cacher mais ce n'est pas nécessaire en protection
   2. test reçoit : l'adresse de l'api visible et le dossier des rapports de tests, pas besoin de protection
7. secrets
   1. la clé api est dans le fichier verdict_api_key 
   2. montage /run/secrets
   3. fournie auprès de verdict et test pour auth


## Publish / GitHub Actions

> Le fichier Github actions est exactement celui du cours précédent mais avec quelques modifs

1. le test pytest est retiré 
   1. car pytest est en dev
   2. n'est pas utile puisque les test sont réalisés sur machine avant
2. Trivy ne fail pas le workflow
   1. pour quand même récupérer le rapport
   2. les failles restantes n'ont pas de rapport avec l'api mais l'image utilisée de base

> Le scan Trivy est à retrouver dans le fichier : 
`reports/trivy-report.zip`

> L'image publiée est sur le lien suivant : 
https://github.com/lucas-tht/verdict-api-docker-exam/pkgs/container/verdict-api