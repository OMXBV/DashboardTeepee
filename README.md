# DashboardTeepee

Pages HTML statiques affichées dans **TeePee**, l'intranet Omexom. Chaque page est
autonome (HTML + CSS + polices, aucune dépendance, aucun build) et est intégrée dans
TeePee via son URL de publication GitHub Pages.

## Pages

| Fichier | Rôle | URL publiée |
|---|---|---|
| `index.html` | Accueil TeePee · Omexom | https://omxbv.github.io/DashboardTeepee/ |
| `en.html` | Home TeePee · Omexom International | https://omxbv.github.io/DashboardTeepee/en.html |
| `offre.html` | Offre & Projet · Omexom Teepee | https://omxbv.github.io/DashboardTeepee/offre.html |
| `achats.html` | Achats · Omexom TeePee. Pas encore branchée dans TeePee | https://omxbv.github.io/DashboardTeepee/achats.html |
| `rh.html` | Ressources humaines · Omexom Teepee | https://omxbv.github.io/DashboardTeepee/rh.html |
| `pepiniere.html` | Pépinière · Omexom TeePee, page d'administration du suivi de la pépinière pour les RH du pôle. Pas encore branchée dans TeePee | https://omxbv.github.io/DashboardTeepee/pepiniere.html |
| `ia.html` | Assistant IA · Omexom TeePee, l'agent Copilot Studio dans un cadre de conversation plein écran | https://omxbv.github.io/DashboardTeepee/ia.html |
| `base-vie.html` | Calculateur base vie · Omexom RE Solar, dimensionne la base vie d'un chantier selon SM 08.5 et SM 15_A. Pas encore branchée dans TeePee | https://omxbv.github.io/DashboardTeepee/base-vie.html |
| `st-en.html` | Subcontractor space · Omexom, home page des sous-traitants OSI, en quatre langues (EN, FR, BG, PT), pensée pour le téléphone | https://omxbv.github.io/DashboardTeepee/st-en.html |
| `st.html` | Version française, base de la future home page des sous-traitants ORES. Pas encore branchée dans TeePee | https://omxbv.github.io/DashboardTeepee/st.html |
| `import-codex.html` | Codex import · Logistics, page de bureau OSI : l'export Codex ZMM14 devient les fichiers d'import TeePee des commandes (LOG 10) et de leurs postes (LOG 11). Tout se passe dans le navigateur. Pas encore branchée dans TeePee | https://omxbv.github.io/DashboardTeepee/import-codex.html |

## Organisation du dépôt

```
*.html            les pages, à la racine : leurs URL sont celles de la production
omexom.css        feuille de style commune à toutes les pages
robots.txt        interdit l'exploration
img/              logo Omexom
polices/          Vinci Sans en WOFF2, chargées par omexom.css
polices/source/   les TTF d'origine, pour régénérer les WOFF2
docs/LIENS.md     source de vérité des liens TeePee, et historique de ceux qui ont changé
docs/CONTEXTE.md  qui voit chaque page, et ce que son public a le droit d'ouvrir
CLAUDE.md         règles de travail sur le dépôt
```

## Publication

Le site est servi par GitHub Pages depuis la branche `main`, à la racine du dépôt.
Tout commit poussé sur `main` est mis en ligne automatiquement en une à deux minutes.

**Ces URL sont utilisées en production dans TeePee.** Renommer un fichier, renommer le
dépôt ou changer la branche de publication casse l'affichage côté intranet.

## Modifier une page

Aucun outillage nécessaire : les fichiers s'ouvrent directement dans un navigateur.

```bash
git clone https://github.com/OMXBV/DashboardTeepee.git
cd DashboardTeepee
# ouvrir index.html dans un navigateur, éditer, vérifier
git commit -am "..." && git push
```

Les styles communs sont dans `omexom.css`, les couleurs passent par des variables CSS
déclarées sur `:root` en haut de ce fichier. La balise `<style>` de chaque page ne porte
que ses grilles et ses points de rupture.

## Confidentialité

Ces pages affichent des données d'exploitation Omexom : chantiers en cours et leurs
puissances, responsables affectés, volumétrie du plan d'action et des non-conformités,
et des liens profonds vers l'application interne `safeplace.teepee.fr`.

Le dépôt étant public, **ces informations sont lisibles par toute personne connaissant
l'URL**. Toutes les pages portent un `noindex, nofollow, noarchive` et un `robots.txt`
interdit l'exploration : les moteurs de recherche sont écartés, mais ce n'est pas un
contrôle d'accès.

Avant d'ajouter une donnée à ces pages, se demander si elle peut être lue par quelqu'un
d'extérieur au groupe.

## Polices

Les fichiers `polices/vinci_sans_*.woff2` sont la police d'entreprise **Vinci Sans**, propriété du
groupe VINCI. Elles sont présentes uniquement pour le rendu des pages ci-dessus.

Elles ne sont couvertes par aucune licence de réutilisation : elles ne peuvent être ni
extraites, ni redistribuées, ni employées dans un autre projet, interne ou externe.

Elles sont sous-ensemblées au latin étendu (729 glyphes, kerning et `ss02` conservés) et
livrées en WOFF2, 396 Ko au lieu de 1,3 Mo en TTF. Les sept graisses sont déclarées une
seule fois, dans `omexom.css`, et chargées en externe par toutes les pages.

Pour régénérer après une mise à jour de la police :

```bash
pip install fonttools brotli
pyftsubset polices/source/vinci_sans_regular.ttf --output-file=polices/vinci_sans_regular.woff2 \
  --flavor=woff2 --layout-features='*' --name-IDs='*' \
  --unicodes=U+0020-024F,U+0259,U+02B0-02FF,U+0300-036F,U+1E00-1EFF,U+2000-206F,\
U+2070-209F,U+20A0-20CF,U+2100-214F,U+2190-21FF,U+2200-22FF,U+2C60-2C7F,U+A720-A7FF
```

## Conditions

Contenu, marques et identité visuelle Omexom / VINCI Energies, tous droits réservés.
Dépôt public pour les seuls besoins de la publication GitHub Pages ci-dessus.
