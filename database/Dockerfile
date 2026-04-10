# On utilise l'image officielle Postgres légère (Alpine)
FROM postgres:17.2-alpine

# On définit les variables d'environnement par défaut (optionnel si tu les mets dans le docker run)
ENV POSTGRES_DB=db \
    POSTGRES_USER=usr \
    POSTGRES_PASSWORD=pwd

# On copie les scripts SQL dans le dossier magique de Postgres.
# Tout fichier .sql dans ce dossier est exécuté automatiquement à la création.
COPY scripts/ /docker-entrypoint-initdb.d/