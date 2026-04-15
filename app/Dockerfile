FROM php:8.2-apache

# Instalamos dependencias del sistema y extensiones de PHP en un solo paso
RUN apt-get update && apt-get install -y \
    libzip-dev \
    unzip \
    default-mysql-client \
    && docker-php-ext-install mysqli pdo_mysql zip \
    && a2enmod rewrite \
    && sed -i 's/Listen 80/Listen 5524/' /etc/apache2/ports.conf \
    && rm -rf /var/lib/apt/lists/*

# Definimos el directorio de trabajo
WORKDIR /var/www/html

# Exponemos el puerto 5524
EXPOSE 5524