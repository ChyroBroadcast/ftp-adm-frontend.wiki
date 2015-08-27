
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


## Update SQL Schema => the good way

First edit your yml file for the good table. Ex: table User : 
```
Qlowd\FtpadmBundle\Ressources\config\doctrine\User.orm.yml
``` 
Change it ! 

Then regenerate the Entity : 
```
$ php app/console doctrine:generate:entities QlowdFtpadmBundle:User 
```
Generate the migration sql script : 
``` 
php app/console doctrine:migrations:diff
```
Which create sql file in app/DoctrineMigration .

Finaly, goto Update current.

