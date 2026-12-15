FROM dunglas/frankenphp:1-php8.6-bookworm

EXPOSE 80
WORKDIR /app

HEALTHCHECK --interval=1m --timeout=3s --start-period=5s --start-interval=1s --retries=3 \
    CMD ["/bin/sh", "-c", "curl -f http://localhost:2019/metrics || exit 1"]

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

ENV COMPOSER_ALLOW_SUPERUSER=1
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0
ENV SERVER_NAME=:80

# git, unzip & zip are for composer
RUN apt-get update -qq && \
    apt-get install -qy \
    git \
    gnupg \
    unzip \
    zip && \
    apt-get clean && rm -rf /var/lib/apt/lists/* /var/log/*

# PHP Extensions
RUN install-php-extensions @composer intl opcache pdo_mysql

RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"
COPY --link conf/php.ini $PHP_INI_DIR/conf.d/app.ini

# Caddy
COPY --link conf/Caddyfile /etc/frankenphp/Caddyfile
COPY --link conf/symfony-worker.Caddyfile /etc/frankenphp/symfony-worker.Caddyfile
COPY --link conf/symfony-worker-native.Caddyfile /etc/frankenphp/symfony-worker-native.Caddyfile
COPY --link index.php /app/public/index.php
