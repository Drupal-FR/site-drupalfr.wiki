1. Importer la BDD du Drupal 7

2. Éditer le fichier conf/drupal/default/settings.local.php
```php
$databases['migrate']['default'] = [
  'driver' => 'mysql',
  'database' => 'drupal7_prod',
  'username' => 'root',
  'password' => 'root',
  'prefix' => '',
  'host' => 'mysql',
];
```
3. Activer le module drupalfr_migrate_d7

```bash
drush en drupalfr_migrate_d7 -y
```
4. Lancer l'import
```bash
drush migrate:import drupalfr_user_d7
```
