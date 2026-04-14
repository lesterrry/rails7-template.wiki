## Initial deployment
1. Clone the repo
2. Install rbenv
    ```bash
    apt-get install rbenv
    ```
3. Install ruby-build as plugin
    ```bash
    git clone https://github.com/rbenv/ruby-build.git "$(rbenv root)"/plugins/ruby-build
    ```
4. Install libyaml-dev
    ```bash
    apt-get install libyaml-dev
    ```
5. Install correct version of ruby
    ```bash
    rbenv install
    ```
6. Install deps
    ```bash
    bundle install
    ```
7. Install Apache & Passenger
    ```bash
    apt-get install apache2
    passenger-install-apache2-module
    ```
> [!CAUTION]
> **DO NOT INSTALL PASSENGER SEPARATELY OF BUNDLE**
8. edit apache configs
    ```xml
   <VirtualHost *:80>
       ServerName site.aydar.media
       DocumentRoot /var/www/site/public
       <Directory /var/www/site/public>
               AllowOverride all
               Options -MultiViews
       </Directory>
   </VirtualHost>
    ```
9. `rails secret` -> `EDITOR=nano rails credentials:edit`
10. Assets
    ```bash
    rails assets:precompile
    ```
11. probably sort out all the permissions
    ```bash
    chown -R www-data:volchok project/
    chmod -R g+rwx project/
    ```
12. if using db
    ```bash
    RAILS_ENV=production rails db:create
    RAILS_ENV=production rails db:migrate
    ```

## Initial deployment (if using postgres)
- `sudo apt install postgresql postgresql-contrib`
- `psql --version`
- `trust` to all local in `nano /etc/postgresql/your_postgres_version/main/pg_hba.conf`
- `sudo service postgresql restart`

## Pull (basic)
- `git checkout .` (если вносились локальные изменения)
- `git pull`
- `bundle install` (если менялся гемфайл)
- `rake assets:precompile`
- `sudo service apache2 restart`

## Pull (nothing works)
- `sudo service apache2 stop`
- `git pull`
- `bundle install`
- `rake tmp:clear`
- probably rm cache from tmp/ manually
- `rails assets:clobber`
- `rails assets:clean`
- `rake assets:precompile`
- `rm -r ./tmp`
- `sudo service apache2 start`

## Troubleshooting
- Logs for _We're sorry_ are here: `/var/log/apache2/error.log` or here: `<project>/log/production.log`