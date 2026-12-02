# Envoi de fichiers en PHP

Petit script PHP (`index.php`) qui permet d'envoyer une image depuis un formulaire HTML vers le serveur.

## Fonctionnement

1. L'utilisateur choisit une image via le formulaire et clique sur **Envoyer**.
2. Le script vérifie que :
   - un fichier a bien été reçu, sans erreur d'envoi (`$_FILES['image']['error'] == 0`) ;
   - sa taille est inférieure ou égale à **3 Mo** ;
   - son extension fait partie des extensions autorisées : `png`, `gif`, `jpg`, `jpeg`.
3. Si tout est valide, le fichier est déplacé dans le dossier `uploads/` et renommé avec un horodatage (`time()`) placé devant le nom d'origine, afin d'éviter les collisions de noms.
4. Le message « Envoi bien réussi ! » s'affiche, puis le formulaire est réaffiché.

## Prérequis

- PHP 7.4 ou supérieur
- Un serveur web (Apache, Nginx, ou le serveur intégré de PHP)
- Un dossier `uploads/` à la racine du projet, **accessible en écriture** par le serveur web :

```bash
mkdir uploads
chmod 755 uploads
```

## Installation et lancement

```bash
git clone <url-du-depot>
cd <nom-du-projet>
mkdir uploads
php -S localhost:8000
```

Ouvrir ensuite <http://localhost:8000/index.php> dans un navigateur.

## Structure du projet

```
.
├── index.php     # Formulaire + traitement de l'envoi
├── uploads/      # Images envoyées (à créer)
└── README.md
```

## Configuration

| Paramètre | Emplacement dans le code | Valeur actuelle |
|---|---|---|
| Taille maximale | `$_FILES['image']['size'] <= 3000000` | 3 Mo |
| Extensions autorisées | `$extensionsArray` | png, gif, jpg, jpeg |
| Dossier de destination | `move_uploaded_file(..., 'uploads/' ...)` | `uploads/` |

Pensez aussi à vérifier les directives `upload_max_filesize` et `post_max_size` de votre `php.ini`, qui peuvent limiter la taille avant même l'exécution du script.

## Limites et améliorations recommandées

Ce script est un exemple pédagogique. Avant toute mise en production, il est conseillé de :

- **Vérifier le vrai type du fichier** (et pas seulement l'extension), par exemple avec `finfo_file()` ou `getimagesize()`.
- **Mettre l'extension en minuscules** (`strtolower`) : `PHOTO.JPG` est actuellement refusé.
- **Ne pas réutiliser le nom d'origine** du fichier : générer un nom aléatoire (`bin2hex(random_bytes(16))`) et ajouter l'extension contrôlée, pour éviter les caractères problématiques et les collisions.
- **Désactiver l'exécution de scripts** dans `uploads/` (par exemple avec un `.htaccess`) pour empêcher l'exécution d'un fichier malveillant déposé.
- **Afficher des messages d'erreur** quand le fichier est trop gros ou de format invalide (le script reste actuellement silencieux dans ces cas).
- **Vérifier le retour de `move_uploaded_file()`** avant d'afficher le message de succès.
- **Échapper** toute donnée utilisateur affichée dans la page (`htmlspecialchars`).

## Licence

Libre d'utilisation à des fins d'apprentissage.
