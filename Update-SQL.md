
## Update current


First, test if doctrine migrate is installed : 

```
php app/console doctrine:migrations:status

 == Configuration

    >> Name:                                               Application Migrations
    >> Database Driver:                                    pdo_mysql
    >> Database Name:                                      symfony
    >> Configuration Source:                               manually configured
    >> Version Table Name:                                 migration_versions
    >> Migrations Namespace:                               Application\Migrations
 
[skip]
```

if not, install module, throw console

```
$ git pull
$ php composer.phar update
```
(see: http://symfony.com/doc/current/bundles/DoctrineMigrationsBundle/index.html for all installation).

Then migrate the database : 
````
php app/console doctrine:migrations:migrate
```