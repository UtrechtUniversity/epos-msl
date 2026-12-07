# This is an image for running the MSL-API application, that is part of the EPOS-MSL catalog

# See CKAN docs on installation from Docker Compose on usage
FROM ubuntu:jammy
LABEL org.opencontainers.image.authors="Yoda team"

# Need bash to get nvm/npm to work with default init files
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Settings

# Note that the PHP version is also hard-coded in the following files:
# - msl-api.site
# - reset-ckan-token.sh
# - supervisord.conf
# - supervisord-webserver-only.conf
# - supervisord-queueworker-only.conf
ENV PHP_VERSION=8.5
# Minimum patch release of PHP
ENV PHP_MIN_MINOR_VERSION=8.5.12
ENV MSL_API_VERSION=1.12.2
ENV NVM_VERSION=0.41.0
ENV NPM_VERSION=12.2.2

# Set timezone
ENV TZ=UTC
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# Setting the locale
ENV LC_ALL=en_US.UTF-8
RUN apt-get update
RUN apt-get install --no-install-recommends -y locales
RUN sed -i "/$LC_ALL/s/^# //g" /etc/locale.gen
RUN dpkg-reconfigure --frontend=noninteractive locales
RUN update-locale LANG=${LC_ALL}

# Install required system packages
USER root

ENV COMPOSER_VERSION=2.11.1
RUN apt-get -q -y update \
    && DEBIAN_FRONTEND=noninteractive apt-get -q -y upgrade \
    && apt-get -q -y install \
       nginx \
       acl \
       git \
       curl \
       nginx \
       wget \
       nmap \
       sudo \
       vim \
       software-properties-common \
    && apt-add-repository ppa:ondrej/php \
    && install -d /usr/share/postgresql-common/pgdg \
    && curl -fsSL -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc \
       https://www.postgresql.org/media/keys/ACCC4CF8.asc \
    && echo "deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt jammy-pgdg main" \
       > /etc/apt/sources.list.d/pgdg.list \
    && apt-get -q -y update \
    && apt-get -q -y install \
       postgresql-client-18 \
       supervisor \
       libatomic1 \
    && apt satisfy -y --no-install-recommends \
       "php${PHP_VERSION} (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-bcmath (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-common (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-curl (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-fpm (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-gd (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-mbstring (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-pgsql (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-redis (>= 6.3.0)" \
       "php${PHP_VERSION}-xml (>= ${PHP_MIN_MINOR_VERSION})" \
       "php${PHP_VERSION}-zip (>= ${PHP_MIN_MINOR_VERSION})" \
    && apt-get -q clean \
    && rm -rf /var/lib/apt/lists/* \
    && wget "https://getcomposer.org/download/$COMPOSER_VERSION/composer.phar" \
       -O  /usr/local/bin/composer2

# Install NVM for MSL-API
ADD bashprofile.sh /var/www/.bash_profile
RUN chown www-data /var/www && \
    chmod +x  /var/www/.bash_profile&& \
    chsh www-data -s /bin/bash
USER www-data
RUN curl https://raw.githubusercontent.com/nvm-sh/nvm/v${NVM_VERSION}/install.sh | bash && \
    source /var/www/.nvm/nvm.sh && \
    nvm install v26 && \
    npm install -g npm@${NPM_VERSION}


USER root
ADD msl-api.site /etc/nginx/sites-enabled/msl-api
RUN rm /etc/nginx/sites-enabled/default

ADD update-api-token.sh /update-api-token.sh
RUN chmod +x /update-api-token.sh

ADD configure-redis.sh /configure-redis.sh
RUN chmod +x /configure-redis.sh

ADD configure-database.sh /configure-database.sh
RUN chmod +x /configure-database.sh

ADD msl-api-entrypoint.sh /msl-api-entrypoint.sh
RUN chmod +x /msl-api-entrypoint.sh

RUN cd /var/www && \
    git clone https://github.com/utrechtUniversity/msl_api &&  \
    cd msl_api && \
    git checkout "$MSL_API_VERSION" && \
    chown -R www-data:www-data .
USER www-data
ADD msl-api.env /var/www/msl_api/.env
ADD php.ini /etc/php/${PHP_VERSION}/fpm/php.ini
ADD supervisord.conf /var/www/msl-api-supervisord.conf
ADD supervisord-webserver-only.conf /var/www/msl-api-supervisord-webserver-only.conf
ADD supervisord-queueworker-only.conf /var/www/msl-api-supervisord-queueworker-only.conf

RUN cd /var/www/msl_api && \
    /usr/bin/php${PHP_VERSION} /usr/local/bin/composer2 install --no-dev && \
    source /var/www/.nvm/nvm.sh  && \
    npm install && \
    npm run build

USER root
RUN chown www-data /var/www/msl_api/.env && \
    chmod 0664 /var/www/msl_api/.env && \
    mkdir /run/php

CMD ["/msl-api-entrypoint.sh"]
