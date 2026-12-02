# Gestion des ventes de vin (GitHub Pages + Firebase)

Page de gestion partagée : les ventes, les vins ajoutés et les remises sont enregistrés dans Firebase
et vus par toutes les personnes autorisées. La connexion se fait avec un compte Google.

## Ce que le public peut voir

Le dépôt GitHub est public, donc le code, le catalogue et les photos sont visibles de tous.
Les ventes, les marges et les remises modifiées sont dans Firebase : sans connexion avec une adresse autorisée, rien ne s'affiche.

## 1. Créer le projet Firebase (5 minutes)

1. Allez sur https://console.firebase.google.com et cliquez sur **Créer un projet** (Google Analytics : non).
2. **Build > Authentication > Commencer**, onglet **Sign-in method**, activez **Google** et choisissez un e-mail d'assistance.
3. **Build > Firestore Database > Créer une base de données**, mode **production**, région en Europe (par exemple `eur3`).
4. Onglet **Règles** de Firestore : collez le contenu de `firestore.rules`, remplacez `ADRESSE1@gmail.com`
   et `ADRESSE2@gmail.com` par les adresses Google autorisées, puis **Publier**.
   Faites ce remplacement uniquement dans la console, pas dans le fichier du dépôt.
5. **Paramètres du projet (roue dentée) > Vos applications > icône Web `</>`** : enregistrez l'application,
   puis copiez les valeurs `apiKey`, `authDomain`, `projectId` et `appId` dans `firebase-config.js`.

## 2. Autoriser le site

**Authentication > Paramètres > Domaines autorisés > Ajouter un domaine** : `votre-compte.github.io`.

## 3. Publier sur GitHub Pages

1. Créez un dépôt GitHub public et envoyez-y le contenu de ce dossier (`index.html`, `firebase-config.js`,
   `wines-data.js`, le dossier `images`).
2. Dans le dépôt : **Settings > Pages**, source **Deploy from a branch**, branche `main`, dossier `/ (root)`.
3. Le site est à l'adresse `https://votre-compte.github.io/nom-du-depot/`.

## Test en local avant de publier

Un navigateur refuse la connexion Google depuis un fichier ouvert par double-clic. Pour essayer en local :

```
python -m http.server 8000
```

puis ouvrez http://localhost:8000 (`localhost` est déjà autorisé par Firebase).

## Où sont les données

| Collection Firestore | Contenu |
|---|---|
| `sales` | une vente par document |
| `wines` | les vins ajoutés à la main |
| `settings/main` | remises par domaine et vins du relevé supprimés |

Le catalogue de départ (137 vins) vient de `wines-data.js`.
