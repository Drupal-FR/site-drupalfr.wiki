## Géréralités

Les scripts fournis dans le dossier `scripts` doivent, pour la plupart, fonctionner que l'on soit dans un environnement Docker ou non.

## Erreurs attendues

Erreurs attendues lors de l'installation du site:
* Warning Composer :
> Warning: Ambiguous class resolution, "Drupal\Component\Utility\Random" was found in both "$baseDir . '/www/core/lib/Drupal/Component/Utility/Random.php" and "/project/vendor/drupal/drupal-driver/src/Drupal/Component/Utility/Random.php", the first will be used.
* Erreurs lors de l'import migrate des faux users car l'adresse mail example@example.com n'existe pas dans nos listes mailchimp.
* Erreurs d'indexation des paragraphes dans Search API (https://www.drupal.org/node/2867084)
* Lors du cron, Feeds crache, mais c'est dû au Webprofiler (https://www.drupal.org/project/devel/issues/2914657)