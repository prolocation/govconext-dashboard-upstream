FROM ghcr.io/openconext/openconext-basecontainers/apache2-shibboleth:latest
# Mitigation for Shibboleth SP advisory secadv_20261130 (ECP session forgery):
# remove the SAML2 ECP (PAOS) endpoint until a patched OpenSAML (>= 3.3.2) is in the base image.
RUN sed -i '\#urn:oasis:names:tc:SAML:2.0:bindings:PAOS#d' /etc/shibboleth/protocols.xml \
    && ! grep -q 'bindings:PAOS' /etc/shibboleth/protocols.xml
COPY ./docker/conf/000-default.conf /etc/apache2/sites-enabled/
COPY ./build/ /var/www/
