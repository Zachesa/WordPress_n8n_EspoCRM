FROM wordpress:6.3-php8.2

# Установка дополнительных PHP расширений
RUN docker-php-ext-install pdo pdo_mysql

# Копирование кастомных плагинов
COPY plugins/ /var/www/html/wp-content/plugins/custom/

# Установка прав
RUN chown -R www-data:www-data /var/www/html/wp-content