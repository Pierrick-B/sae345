# SAE 345 — Site e-commerce de boissons

Projet universitaire réalisé dans le cadre de la **SAE 345** : conception et développement d'une application web d'e-commerce dédiée à la vente de boissons, avec gestion de base de données SQL.

## Technologies utilisées

- **Backend :** Python, Flask
- **Base de données :** SQL (`sae_sql.sql`)
- **Frontend :** HTML, CSS (templates Jinja2 et fichiers statiques)

## Structure du projet

```text
sae345/
├── controllers/      # Logique métier et routes de l'application
├── static/           # Fichiers statiques (CSS, images, etc.)
├── templates/        # Vues HTML (Jinja2)
├── app.py            # Point d'entrée de l'application Flask
├── connexion_db.py   # Gestion de la connexion à la base de données
├── flask_run.sh      # Script de lancement du serveur Flask
└── sae_sql.sql       # Script de création et d'initialisation de la base de données
```

## Installation et lancement

1. **Cloner le dépôt :**
   ```bash
   git clone https://github.com/Pierrick-B/sae345.git
   cd sae345
   ```

2. **Configurer l'environnement :**
   Renseigner les variables de connexion à la base de données dans le fichier `.env`.

3. **Initialiser la base de données :**
   Importer le script `sae_sql.sql` dans votre serveur SQL.

4. **Lancer l'application :**
   ```bash
   ./flask_run.sh
   ```
   *(ou `python app.py`)*

## Contributeurs

- Alexis Bollengier
- Sidi Benhadjeba
- Jolan Bertin
- Pierrick Bapicot
