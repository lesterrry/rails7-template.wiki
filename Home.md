# Production
How to deploy and update

## Initial deployment
- Clone the repo
- Install rbenv
- Install ruby-build as plugin
- Install libyaml-dev 
- Install correct version of ruby
- `bundle install`
- `passenger-install-apache2-module`
- edit apache configs
- `rails secret` -> secrets.yml
- `rake assets:precompile`
- probably sort out all the permissions
- rm cache from tmp/
- `bundle install` every time after `git pull`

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
- `rails assets:clobber`
- `rails assets:clean`
- `rake assets:precompile`
- `rm -r ./tmp`
- `sudo service apache2 start`

## Troubleshooting
- Logs in _We're sorry_ are here: `/var/log/apache2/error.log`