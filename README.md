# Ytb by Musichi

Lecteur de musique YouTube, pensé pour l'iPhone Duo (plié : une colonne ; déplié : deux volets).

## Fonctions

- Recherche YouTube par mots-clés (clé API YouTube Data v3 à saisir dans les réglages)
- Lecture directe d'un lien YouTube collé dans la recherche, import de playlists YouTube
- Favoris, écoutes récentes, playlists perso, file d'attente
- Aléatoire, répétition, minuteur de sommeil

## Mise en ligne avec GitHub Pages

1. Dans le dépôt : **Settings → Pages**.
2. Source : **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis **Save**.
3. Après une minute, l'app est en ligne sur `https://dihe91.github.io/MusichiYtb2/`.
4. Sur iPhone, ouvrez cette adresse dans Safari, puis **Partager → Sur l'écran d'accueil**.

## Clé API YouTube (pour la recherche)

Dans Google Cloud Console : créez un projet, activez **YouTube Data API v3**, puis **Identifiants → Créer une clé API**. Collez-la dans les réglages de Musichi (icône engrenage). La clé reste stockée sur l'appareil.

## Limites imposées par YouTube

- La lecture s'arrête quand l'écran est verrouillé ou l'app quittée.
- Musichi affiche la pochette à la place de la vidéo, ce qui va contre les règles de YouTube : YouTube pourrait un jour bloquer ce fonctionnement.
- Certaines vidéos interdisent la lecture intégrée : Musichi passe alors au titre suivant.
