En informatique, une constante est un identificateur associé à une valeur fixe. 
Par **convention**, les constante sont écrites en **majuscule**.

# 1. Définition : define()

En PHP, pour déclarer une constante globale, il faut utiliser la fonction `define()` 

Exemple :

```php
define('DB_NAME', 'blog');
define('DB_USER', 'root');
define('DB_PASSWORD', 'password');
define('DB_HOST', 'localhost');
```
La constante sera accessible partout. 

📌 Utilisez `define()` pour les constantes globales si elles ne contiennent pas d’informations sensibles.


## 2. Const dans une classe

Si vous avez besoin de déclarer des constantes dans une classe PHP utiliser le mot clé `const` :

```php
class Config {
    public const DB_NAME = 'blog';
    public const DB_USER = 'root';
}
```
📌 Utilisez `const` dans une classe si la constante est liée à une structure spécifique.

## 3. Constante d'environnement : 

Bonne pratique pour la configuration ! 

Si vos constante varie d'un environnement à l'autre, utilisez plutôt les variables d'environnement. 
 
Exemple d'utilisation de env avec `getenv()` ou `$_ENV`

Fichier .env
```ini
DB_NAME=blog
DB_USER=root
DB_PASSWORD=password
DB_HOST=localhost
```
Dans PHP 
```php
$dbName = getenv('DB_NAME'); // ou $_ENV['DB_NAME']
```

📌 Utiliser un fichier `.env` et `getenv()` pour les informations sensibles comme les identifiants de base de données.

Avantage : Facilite le changement de configuration sans modifier le code. ( environnement de développement et environnement de production)

⚠️ Le fichier  `.env`doit être ignorer sur le repo github, mais vous devez cependant fournir un fichier `.env.example` pour permettre au collaborateur de travailler avec vous. 




