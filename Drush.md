Quelques commandes Drush :

## Créer un utilisateur

```bash
drush user:create YOUR_USER_NAME --password="YOUR_PASSWORD" --mail="YOUR_MAIL@PROVIDER.DOMAIN"
```

## Ajouter un rôle à un utilisateur

```bash
drush user:role:add administrator YOUR_USER_NAME
```