# Home Assistant construit cette image sur l'appareil (environ 20 s, rien
# n'est compilé) : c'est l'image publiée du compagnon, avec trois réglages.
# Version : celle de config.yaml, que le Supervisor passe en
# --build-arg BUILD_VERSION (vu dans son journal le 09.12.2026). Pour
# monter de version, ne changer que « version » dans config.yaml ; la
# valeur ci-dessous ne sert qu'à un docker build à la main.
ARG BUILD_VERSION=1.6.0
FROM ghcr.io/iponeracing/spoolmaster-relay:${BUILD_VERSION}
# En administrateur : le dossier /data que le Supervisor fournit à une app
# appartient à root (0755), pas à l'utilisateur 65532 de l'image d'origine.
# Essayé le 09.12.2026 sans cette ligne : l'app reste « démarrée » mais le
# compagnon ne peut pas ranger sa clé (PathAccessException), le port 8756
# reste fermé et l'app ne le trouve pas.
USER 0:0
ENV RELAY_DATA_DIR=/data
# Commandes du journal propres à Home Assistant (pas de docker exec ni de
# systemctl : on redémarre l'app depuis Home Assistant). Ignoré par le
# relais 1.5.8, pris en compte par les versions suivantes.
ENV RELAY_INSTALL=homeassistant
# Nom affiché par l'app quand elle trouve le compagnon (sinon « Compagnon »).
ENV RELAY_NAME="Home Assistant"
