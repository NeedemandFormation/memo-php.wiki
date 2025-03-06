```bash
/mon-api
│── /public          # Point d'entrée principal (index.php)
│── /app
│   ├── /Controllers # Contrôleurs qui gèrent les requêtes
│   ├── /Models      # Modèles qui gèrent les données
│   ├── /Core        # Fichiers de base (routeur, base de données, etc.)
│   ├── /Routes      # Définition des routes de l'API
│── /config          # Fichiers de configuration (DB, variables d'environnement)
│── /vendor          # Dépendances (si usage de Composer)
│── .htaccess        # Réécriture d’URL pour Apache
│── composer.json    # Gestionnaire de dépendances (si usage de Composer)
│── .env             # Variables d'environnement
```

Proposition en cours