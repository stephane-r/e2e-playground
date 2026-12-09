# e2e-playground

Pages HTML statiques servies par GitHub Pages, cibles des flows e2e.

**Ce README est un contrat.** Les flows tapent à des coordonnées en **pourcentage de la vue du stream** (x %, y %).
Déplacer, redimensionner ou renommer une zone ci-dessous casse un flow, et rien dans ce dépôt ne le signale.
Pour toute modification d'une page : mettre à jour ce fichier **et** prévenir les propriétaires des flows concernés.

## Règles communes à toutes les pages

| Règle                                                                  | Pourquoi                                                                           |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Zones définies en `vh` / `vw` (avec repli `dvh`), jamais en pixels     | 50 % de la page = 50 % du stream, quel que soit le téléphone                       |
| `overflow: hidden`, contenu tenant dans 100vh                          | une position ne dépend jamais du scroll                                            |
| Cibles ≥ 20 % de l'écran                                               | robustesse des taps                                                                |
| Aucune ressource externe (polices, CDN, analytics, cookies, bandeau)   | déterminisme ; l'image est servie depuis `assets/`                                 |
| Un `<title>` unique par page                                           | affiché dans le panneau de debug (`current-worker-title`) et vérifié par les flows |
| `<meta name="viewport" content="width=device-width, initial-scale=1">` | rendu mobile cohérent                                                              |
| Liens **relatifs** (`nav/a/`, `../b/`, `../assets/…`)                  | le site fonctionne aussi bien à la racine du domaine que sous `/<repo>/`           |

Le domaine affiché par la barre de recherche est le même pour toutes les pages : les flows identifient une page par son **titre**.

## Pages, zones et coordonnées

Coordonnées au format (x %, y %) de la vue.

### `/` — menus contextuels · titre `Context Menu`

Flows : **context-menu**, **favorite**, **certificate**

| Zone          | Étendue verticale              | Point d'appui    | Élément                                                 | Menu attendu (appui long)                     |
| ------------- | ------------------------------ | ---------------- | ------------------------------------------------------- | --------------------------------------------- |
| `#zone-link`  | 0 – 33,3 vh, pleine largeur    | **(50 %, 16 %)** | `<a href="nav/a/">` remplissant la bande                | open-link, copy-link (+ open-link-in-new-tab) |
| `#zone-image` | 33,3 – 66,6 vh, pleine largeur | **(50 %, 50 %)** | `<img src="assets/image.png">` en `object-fit: contain` | copy, copy-image-url, save-image              |
| `#zone-text`  | 66,6 – 100 vh, pleine largeur  | **(50 %, 83 %)** | `<div>` non sélectionnable (`user-select: none`), texte court en haut dans son propre `<p>` ; le centre reste vide | print, select-all                             |

L'image est en `contain` : son centre est toujours au centre de la bande, quel que soit le ratio de l'écran.
Les marges de la bande (letterbox) ne sont **pas** sur l'image : ne pas taper près des bords gauche/droit.

Le texte de `#zone-text` est collé en haut de sa bande et son centre reste vide : un appui long sur un mot ouvre
le menu de sélection de texte de Chrome, alors que le flow attend le menu de la page (Imprimer / Tout sélectionner).
Ne pas recentrer ni allonger ce texte.

### `/form/` — saisie · titre initial `Form`

Flow : **form-fields**

| Zone                             | Étendue                                                               | Point d'appui    |
| -------------------------------- | --------------------------------------------------------------------- | ---------------- |
| `#field` (`<input type="text">`) | ≈ 6,7 – 26,7 vh (20 vh de haut, centré dans le tiers haut), 5 – 95 vw | **(50 %, 16 %)** |

Comportement : à la validation (Entrée), `document.title = input.value` (via `<form>` + `preventDefault`, pas de rechargement).
La valeur est aussi affichée en gros sous le champ.
Autocorrection, autocapitalisation et autocomplétion désactivées pour que le texte tapé arrive tel quel.

Scénario : taper `Hello World`, Entrée → le panneau de debug affiche le titre `Hello World`.

### `/search/` — recherche dans la page · titre `Search`

Flow : **search-in-page**

La chaîne **`needle phrase`** apparaît **exactement 3 fois** dans le texte visible (une par paragraphe : haut, milieu, bas),
et nulle part ailleurs. Le flow peut donc attendre 3 résultats et tester suivant / précédent.
Ne pas ajouter ce texte ailleurs dans la page (titre, attributs, etc.).

### `/upload/` — upload · titre initial `Upload`

Flow : **download-upload**

| Zone                                       | Étendue                                | Point d'appui    |
| ------------------------------------------ | -------------------------------------- | ---------------- |
| `#file` (`<input type="file">`, invisible) | toute la page (0 – 100 vh, 0 – 100 vw) | **(50 %, 50 %)** |

Après sélection : le nom du fichier s'affiche en gros au centre et le titre devient `Uploaded: <nom du fichier>`
(vérifiable dans le panneau de debug).

### `/download/` — téléchargement · titre `Download`

Flow : **download-upload**

| Zone                                                         | Étendue       | Point d'appui    | Menu attendu                                      |
| ------------------------------------------------------------ | ------------- | ---------------- | ------------------------------------------------- |
| `#zone-image` (`<img src="../assets/image.png">`, `contain`) | toute la page | **(50 %, 50 %)** | save-image (appui long → « enregistrer l'image ») |

### `/nav/a/`, `/nav/b/`, `/nav/c/` — historique · titres `Nav A`, `Nav B`, `Nav C`

Flow : **navigation**

| Page      | Titre   | Texte visible | `#zone-link` (toute la page) → | Point d'appui    |
| --------- | ------- | ------------- | ------------------------------ | ---------------- |
| `/nav/a/` | `Nav A` | « A »         | `/nav/b/`                      | **(50 %, 50 %)** |
| `/nav/b/` | `Nav B` | « B »         | `/nav/c/`                      | **(50 %, 50 %)** |
| `/nav/c/` | `Nav C` | « C »         | `/nav/a/` (boucle)             | **(50 %, 50 %)** |

On entre dans la séquence depuis `/` (bande du haut) ou directement par l'URL `/nav/a/`.

### `/dialogs/` — dialogs JS · titre initial `Dialogs`

Flow : **dialogs**

| Zone            | Étendue                        | Point d'appui    | Dialog ouvert                                     | Titre après réponse                          |
| --------------- | ------------------------------ | ---------------- | ------------------------------------------------- | -------------------------------------------- |
| `#zone-alert`   | 0 – 33,3 vh, pleine largeur    | **(50 %, 16 %)** | `alert('Alert from playground')`                  | `Alert: closed`                              |
| `#zone-confirm` | 33,3 – 66,6 vh, pleine largeur | **(50 %, 50 %)** | `confirm('Confirm from playground?')`             | `Confirm: true` / `Confirm: false`           |
| `#zone-prompt`  | 66,6 – 100 vh, pleine largeur  | **(50 %, 83 %)** | `prompt('Prompt from playground', 'default')`     | `Prompt: <valeur saisie>` / `Prompt: cancelled` |

Chaque bande est un `<button>` qui la remplit. Le résultat devient le titre de la page (vérifiable dans le panneau de debug)
et s'affiche aussi dans la bande. Les textes des dialogs servent aux assertions : ne pas les modifier.

### `/new-tab/` — nouvel onglet · titre `New Tab`

Flow : **new-tab**

| Zone                | Étendue                      | Point d'appui    | Élément                                    | Ouvre dans un nouvel onglet |
| ------------------- | ---------------------------- | ---------------- | ------------------------------------------ | --------------------------- |
| `#zone-blank`       | 0 – 50 vh, pleine largeur    | **(50 %, 25 %)** | `<a href="../nav/b/" target="_blank">`     | `/nav/b/` (titre `Nav B`)   |
| `#zone-window-open` | 50 – 100 vh, pleine largeur  | **(50 %, 75 %)** | `<button>` → `window.open('../nav/c/')`    | `/nav/c/` (titre `Nav C`)   |

Les deux chemins sont distincts côté navigateur distant (lien `target="_blank"` / popup `window.open`), d'où deux zones.

## Récapitulatif des dépendances

| Flow                                | Page(s)                         | Dépend de                                                           |
| ----------------------------------- | ------------------------------- | ------------------------------------------------------------------- |
| context-menu, favorite, certificate | `/`, `/nav/a/`                  | 3 bandes égales, centres (50, 16), (50, 50), (50, 83) ; titre `Nav A` (onglet ouvert par le lien) |
| form-fields                         | `/form/`                        | champ à (50, 16), titre = valeur saisie après Entrée                |
| search-in-page                      | `/search/`                      | `needle phrase` × 3                                                 |
| download-upload                     | `/upload/`, `/download/`        | input fichier plein écran à (50, 50) ; image plein écran à (50, 50) |
| navigation                          | `/nav/a/`, `/nav/b/`, `/nav/c/` | titres `Nav A/B/C`, lien plein écran vers la suivante               |
| dialogs                             | `/dialogs/`                     | 3 bandes à (50, 16), (50, 50), (50, 83) ; textes des dialogs ; titre = résultat |
| new-tab                             | `/new-tab/`, `/nav/b/`, `/nav/c/` | 2 bandes à (50, 25), (50, 75) ; titres `Nav B` / `Nav C`          |

## Arborescence

```
e2e-playground/
├── index.html          # /            menus contextuels
├── form/index.html     # /form/       saisie
├── search/index.html   # /search/     recherche dans la page
├── upload/index.html   # /upload/     upload
├── download/index.html # /download/   téléchargement
├── nav/{a,b,c}/index.html
├── dialogs/index.html  # /dialogs/    alert / confirm / prompt
├── new-tab/index.html  # /new-tab/    target="_blank" / window.open
├── assets/image.png    # 800×600, 4 quadrants colorés + disque central
├── .github/workflows/deploy.yml  # déploiement GitHub Pages
└── README.md           # ce contrat
```

## Déploiement

Chaque push sur `main` déploie le site sur GitHub Pages via [.github/workflows/deploy.yml](.github/workflows/deploy.yml)
(lançable aussi à la main depuis l'onglet Actions). Le dépôt est publié tel quel, sans étape de build.

Configuration à faire une fois : **Settings → Pages → Build and deployment → Source : GitHub Actions**.

URL : `https://<user>.github.io/<repo>/` (ou `https://<user>.github.io/` si le dépôt s'appelle `<user>.github.io`).
Les liens étant relatifs, les deux fonctionnent.

## Tester en local

```sh
python3 -m http.server 8000
# puis http://localhost:8000/ (en émulation mobile dans les devtools)
```

## Pour plus tard (couverture)

- page longue pour le scroll et le pull-to-refresh ;
- types de champ variés (email, number, password, `<select>`) ;
- liens `mailto:` / `tel:` vers une appli externe ;
- vidéo avec son ;
- `/download/` : lien `download` vers un petit fichier (.txt ou .pdf).
