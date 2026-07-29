# Le Club des 10 — version autonome pour Android

Cette version fonctionne **sans l'application Claude**, **hors ligne**, et **conserve la progression** sur le téléphone.

Contenu : `index.html`, `manifest.webmanifest`, `sw.js`, `icone-192.png`, `icone-512.png`, `icone-maskable.png`.
Les 6 fichiers doivent rester **dans le même dossier**.

---

## Méthode 1 — vraie icône sur l'écran d'accueil (recommandée)

Il faut une adresse `https`, sinon Android refuse d'installer l'appli.

1. Créer un dépôt GitHub public, glisser-déposer les 6 fichiers, puis
   *Settings → Pages → Source : branche `main`, dossier `/ (root)`*.
2. Attendre 1 à 2 minutes, l'adresse devient
   `https://<pseudo>.github.io/<depot>/`.
3. Sur le téléphone de l'enfant : ouvrir cette adresse dans **Chrome**, puis
   menu ⋮ → **Installer l'application** (ou *Ajouter à l'écran d'accueil*).
4. L'icône apparaît. L'appli s'ouvre en plein écran, sans barre d'adresse, et
   fonctionne ensuite **sans réseau**.

Équivalents sans compte GitHub : Netlify Drop (glisser le dossier sur
`app.netlify.com/drop`), Cloudflare Pages, ou n'importe quel hébergeur statique.

### Avec Family Link
Si le téléphone est en mode « sites approuvés uniquement », il faut autoriser le
domaine (`<pseudo>.github.io`) depuis l'app Family Link du parent :
*Contrôles → Chrome → Sites approuvés*. Le mode « Essayer de bloquer les sites
explicites » ne pose pas de problème.

---

## Méthode 2 — fichier local, sans hébergement

1. Copier le dossier sur le téléphone (câble USB, Bluetooth, clé OTG, ou
   l'envoyer par mail et l'enregistrer dans *Téléchargements*).
2. Ouvrir `index.html` avec **Chrome** depuis l'app *Fichiers*.
3. Mettre la page en favori pour la retrouver facilement.

Limites : pas d'icône ni de plein écran, et selon la version d'Android la
progression enregistrée peut être perdue si le fichier est déplacé ou si les
données de Chrome sont effacées. Dans ce cas, utiliser le **code de progression**
(voir plus bas) comme sauvegarde.

---

## Le code de progression

Dans l'appli : **Coin des parents → Sauvegarde et transfert**.

Le code ressemble à `C10-7-14-543210-2-1--...` : numéro de séance, record du
défi chrono, puis un caractère par carte (`-` = pas encore vue, `0` à `5` = son
niveau de mémorisation).

- **Copier le code** : à noter ou à s'envoyer par message, une fois par semaine.
- **Coller un code** : restaure la progression sur un autre téléphone, une
  tablette, ou après une réinstallation.

Chaque appareil garde sa propre progression : le code est le seul moyen de les
synchroniser.

---

## Mettre à jour l'appli plus tard

Après avoir modifié `index.html`, incrémenter la version dans `sw.js`
(`const CACHE = "club10-v2";`) puis renvoyer les fichiers. Sans ça, les
téléphones continuent de servir l'ancienne version depuis leur cache.
