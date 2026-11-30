# syntax=docker/dockerfile:1

# php:8.5-cli-alpine — pinned by digest; bumped by Dependabot
FROM php:8.6-cli-alpine@sha256:19c9ad299d11db9b15a2198c1e5aa8345b1907f0ac48731f50cf024d2b64221e

# git: box.json's git-version needs `git describe`/`git log` at compile time
RUN apk add --no-cache git

# Install build dependencies for pecl extensions, then clean up
RUN apk add --no-cache --virtual .build-deps $PHPIZE_DEPS linux-headers \
    && pecl install xdebug \
    && docker-php-ext-enable xdebug \
    && apk del .build-deps

COPY xdebug.ini /usr/local/etc/php/conf.d/xdebug.ini

# Composer, from composer:2 — pinned by digest; bumped by Dependabot
COPY --from=composer:2@sha256:4d71c3c2109c61d5415544264b59ad4087e4c5b7244481723664138fd36d5040 /usr/bin/composer /usr/bin/composer

WORKDIR /app
