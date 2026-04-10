FROM httpd:2.4-alpine

# On copie notre page d'accueil
COPY index.html /usr/local/apache2/htdocs/

# On remplace la conf par défaut par la nôtre
COPY httpd.conf /usr/local/apache2/conf/httpd.conf