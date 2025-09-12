# Genealogy op een Raspberry Pi met Docker: Een complete installatie- en troubleshooting-gids

Dit document beschrijft het volledige proces om de [Genealogy](https://github.com/MGeurts/genealogy) Laravel-applicatie succesvol te draaien in een Docker-omgeving op een Raspberry Pi 5. Het behandelt de initiële setup en alle problemen die we zijn tegengekomen, inclusief de definitieve oplossingen.

## Inhoudsopgave
1.  [Doel](#1-doel)
2.  [Initiële configuratie](#2-initiële-configuratie)
3.  [Troubleshooting-proces](#3-troubleshooting-proces)
    * [Build Fout 1: `linux/sock_diag.h` niet gevonden](#build-fout-1-linuxsock_diagh-niet-gevonden)
    * [Build Fout 2: `ext-intl` niet gevonden](#build-fout-2-ext-intl-niet-gevonden)
    * [Runtime Fout 1: `vendor/autoload.php` niet gevonden](#runtime-fout-1-vendorautoloadphp-niet-gevonden)
    * [Runtime Fout 2: 500 Internal Server Error (Rechtenprobleem)](#runtime-fout-2-500-internal-server-error-rechtenprobleem)
4.  [De Finale, Werkende Configuratie](#4-de-finale-werkende-configuratie)
    * [`docker-compose.yml`](#docker-composeyml)
    * [`Dockerfile`](#dockerfile)
    * [`docker/nginx/default.conf`](#dockernginxdefaultconf)
    * [`docker/entrypoint.sh`](#dockerentrypointsh)
5.  [Installatieprocedure voor een schone start](#5-installatieprocedure-voor-een-schone-start)

---

### 1. Doel
Het doel is om de **Genealogy** applicatie, die gebouwd is met de TALL-stack (Laravel, Alpine.js, Livewire, Tailwind CSS), te containeriseren met Docker. Dit zorgt voor een geïsoleerde en reproduceerbare omgeving. De setup omvat een PHP-container, een Nginx-webserver en een MariaDB-database, en moet kunnen communiceren met een bestaande Nginx Proxy Manager via een extern Docker-netwerk.

---

### 2. Initiële Configuratie
We zijn gestart met drie basisbestanden om de Docker-omgeving te definiëren.

* **`docker-compose.yml`**: Voor het orkestreren van de `app` (PHP), `web` (Nginx), en `db` (MariaDB) services.
* **`Dockerfile`**: Voor het bouwen van een custom PHP-image met de benodigde extensies.
* **`docker/nginx/default.conf`**: De configuratie voor de Nginx-container.

---

### 3. Troubleshooting-proces
Tijdens het `docker compose up -d --build` proces en de daaropvolgende configuratie liepen we tegen een aantal problemen aan. Hieronder volgt een overzicht van de fouten en hun oplossingen.

#### Build Fout 1: `linux/sock_diag.h` niet gevonden
De eerste build mislukte tijdens het installeren van de PHP-extensies.
> **Foutmelding:** `fatal error: linux/sock_diag.h: No such file or directory`

* **Oorzaak:** De `sockets` PHP-extensie vereist kernel-headers om gecompileerd te kunnen worden. De basisimage `php:8.4-fpm-alpine` is zeer minimaal en bevat deze bestanden niet.
* **Oplossing:** Het `linux-headers` pakket toevoegen aan de `apk add` instructie in het `Dockerfile`.

#### Build Fout 2: `ext-intl` niet gevonden
Nadat de eerste fout was opgelost, mislukte de build opnieuw, ditmaal bij `composer install`.
> **Foutmelding:** `filament/support v4.0.7 requires ext-intl * -> it is missing from your system.`

* **Oorzaak:** Een van de project-dependencies (Filament) vereist de `intl` PHP-extensie voor internationalisatie. De library die hiervoor nodig is (`icu-dev`) was niet aanwezig.
* **Oplossing:** Het `icu-dev` pakket toevoegen aan `apk add` en `intl` toevoegen aan de `docker-php-ext-install` lijst in het `Dockerfile`.

#### Runtime Fout 1: `vendor/autoload.php` niet gevonden
De Docker-image werd succesvol gebouwd, maar het uitvoeren van `php artisan` commando's mislukte.
> **Foutmelding:** `Failed opening required '/var/www/html/vendor/autoload.php'`

* **Oorzaak:** De `volumes: - .:/var/www/html` regel in `docker-compose.yml` koppelt de lokale projectmap aan de containermap. Dit overschrijft de `vendor`-map die *in* de image was gebouwd. Omdat de `vendor`-map niet lokaal bestond, was hij ook in de container niet meer aanwezig.
* **Oplossing:** Een anoniem volume toevoegen in `docker-compose.yml` om de `vendor`-map uit te sluiten van de overschrijving: `- /var/www/html/vendor`.

#### Runtime Fout 2: 500 Internal Server Error (Rechtenprobleem)
De applicatie draaide, maar gaf een HTTP 500-fout. Het logbestand `storage/logs/laravel.log` bleek niet te bestaan.
> **Foutmelding:** `tail: can't open 'storage/logs/laravel.log': No such file or directory`

* **Oorzaak:** De webserver-gebruiker (`www-data`) had geen schrijfrechten op de `storage`-map die vanuit de host was gekoppeld. Hierdoor kon Laravel geen logbestanden of cache-bestanden aanmaken. De handmatige `chown` en `mkdir` commando's waren slechts een tijdelijke oplossing.
* **Definitieve Oplossing:** Een `entrypoint.sh` script toevoegen. Dit script wordt **elke keer als de container start** uitgevoerd. Het maakt de benodigde mappen aan en zet de juiste rechten, waardoor het probleem permanent en geautomatiseerd wordt opgelost, zelfs bij een volledig schone installatie.

---

### 4. De Finale, Werkende Configuratie
Hieronder staan de volledige, correcte bestanden na alle troubleshooting-stappen.

#### `docker-compose.yml`
```yaml
version: '3.8'

services:
  # Applicatie Container (PHP-FPM)
  app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: genealogy-app
    restart: unless-stopped
    volumes:
      - .:/var/www/html
      - /var/www/html/vendor
    networks:
      - genealogy-network
    depends_on:
      - db
    environment:
      - DB_CONNECTION=mysql
      - DB_HOST=db
      - DB_PORT=3306
      - DB_DATABASE=${DB_DATABASE}
      - DB_USERNAME=${DB_USERNAME}
      - DB_PASSWORD=${DB_PASSWORD}

  # Web Server Container (Nginx)
  web:
    image: nginx:alpine
    container_name: genealogy-web
    restart: unless-stopped
    ports:
      - "8567:80"
    volumes:
      - .:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app
    networks:
      - proxy-network
      - genealogy-network

  # Database Container (MariaDB)
  db:
    image: mariadb:10.5
    container_name: genealogy-db
    restart: unless-stopped
    command: --default-authentication-plugin=mysql_native_password
    volumes:
      - genealogy-db-data:/var/lib/mysql
    environment:
      - MYSQL_ROOT_PASSWORD=${DB_ROOT_PASSWORD}
      - MYSQL_DATABASE=${DB_DATABASE}
      - MYSQL_USER=${DB_USERNAME}
      - MYSQL_PASSWORD=${DB_PASSWORD}
    networks:
      - genealogy-network

volumes:
  genealogy-db-data:
    driver: local

networks:
  genealogy-network:
    driver: bridge
  proxy-network:
    external: true
    name: proxy-network
```

#### `Dockerfile`

```dockerfile
# Gebruik een officiële PHP image als basis
FROM php:8.4-fpm-alpine AS base

# Installeer systeem dependencies, inclusief de missende headers en libraries
RUN apk add --no-cache \
    build-base \
    libzip-dev \
    oniguruma-dev \
    libxml2-dev \
    gd-dev \
    curl-dev \
    openssl-dev \
    libpng-dev \
    libjpeg-turbo-dev \
    freetype-dev \
    linux-headers \
    icu-dev

# Installeer PHP extensies
RUN docker-php-ext-install \
    pdo_mysql \
    zip \
    gd \
    exif \
    bcmath \
    sockets \
    intl

# Installeer Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Set de werkdirectory
WORKDIR /var/www/html

# Stage voor het installeren van vendor dependencies
FROM base AS vendor
COPY ./composer.json ./composer.lock ./
RUN composer install --no-interaction --no-plugins --no-scripts --prefer-dist

# Stage voor het bouwen van de applicatie
FROM base AS builder
COPY --from=vendor /var/www/html/vendor ./vendor
COPY . .
# Installeer Node.js en NPM voor het bouwen van de frontend assets
RUN apk add --no-cache nodejs npm
RUN npm install && npm run build
RUN php artisan storage:link

# Laatste stage: productie image
FROM base
COPY --from=builder /var/www/html .
# De chown hier is nog steeds nuttig voor de bestanden die in de image zelf zitten
RUN chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache

# Kopieer en configureer het entrypoint script
COPY ./docker/entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh
ENTRYPOINT ["entrypoint.sh"]

# Expose poort en standaard commando
EXPOSE 9000
CMD ["php-fpm"]
```

#### `docker/nginx/default.conf`

```nginx
server {
    listen 80;
    server_name _;
    root /var/www/html/public;

    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_param PATH_INFO $fastcgi_path_info;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

#### `docker/entrypoint.sh`

```sh
#!/bin/sh

# Maak de benodigde mappen aan als ze niet bestaan
mkdir -p /var/www/html/storage/framework/sessions
mkdir -p /var/www/html/storage/framework/views
mkdir -p /var/www/html/storage/framework/cache
mkdir -p /var/www/html/storage/logs

# Zet de juiste rechten voor de webserver
chown -R www-data:www-data /var/www/html/storage /var/www/html/bootstrap/cache

# Voer het oorspronkelijke commando van de container uit (in ons geval "php-fpm")
exec "$@"
```

-----

### 5\. Installatieprocedure voor een schone start

Met de bovenstaande bestanden is het installatieproces nu eenvoudig en betrouwbaar.

1.  **Kloon het project** en `cd` naar de projectmap.
2.  **Maak de mappenstructuur** aan: `mkdir -p docker/nginx`.
3.  **Plaats de vier bestanden** (`docker-compose.yml`, `Dockerfile`, `docker/nginx/default.conf`, `docker/entrypoint.sh`) in het project.
4.  **Maak en configureer je `.env` bestand**:
    ```bash
    cp .env.example .env
    # Bewerk .env met je database-credentials, APP_URL, etc.
    ```
5.  **Bouw en start de containers**:
    ```bash
    docker compose up -d --build
    ```
6.  **Initialiseer de applicatie**:
    ```bash
    docker compose exec app php artisan key:generate
    docker compose exec app php artisan migrate:fresh --seed
    ```
7.  **Configureer Nginx Proxy Manager** om naar de host-IP en poort `8567` te verwijzen.

De applicatie is nu volledig operationeel.
