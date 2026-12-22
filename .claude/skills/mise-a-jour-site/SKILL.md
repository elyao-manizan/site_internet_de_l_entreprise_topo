---
name: mise-a-jour-site
description: Modifier et mettre en ligne le site vitrine GéoAxe (www.geoaxe.fr) — textes, photos, missions, pages. Utiliser dès que l'utilisateur demande un changement sur son site, même formulé simplement (« change le téléphone », « ajoute cette mission », « corrige ce mot », « remplace la photo »).
---

# Mettre à jour le site GéoAxe

Le site est statique (HTML / CSS / JS + `contact.php`), hébergé chez OVH
(offre gratuite 100 Mo). La mise en ligne est automatique : toute fusion
sur `main` déclenche `.github/workflows/deploy.yml`, qui envoie les fichiers
en SFTP dans le dossier `www` d'OVH.

**Règle d'or : rien ne part en ligne sans la validation de l'utilisateur.**
On ne pousse jamais directement sur `main` : on passe par une pull request
que l'utilisateur fusionne lui-même.

Parler à l'utilisateur en français, simplement.

## Déroulé

1. **Reformuler** la demande en une phrase et poser les questions utiles
   (texte exact, photo manquante, page concernée). Si c'est clair, commencer.
2. **Partir de `main` à jour** sur une branche de travail :
   `git fetch origin main && git checkout -B <branche> origin/main`.
3. **Faire la modification** (voir les règles ci-dessous).
4. **Vérifier le rendu** : servir le site en local
   (`python3 -m http.server`) et faire des captures Playwright ordinateur
   (1300 px) et mobile (390 px) des pages touchées, en faisant défiler la
   page avant la capture (les images sont en `loading="lazy"` et les blocs
   `.reveal` n'apparaissent qu'au défilement). Contrôler : images chargées,
   pas de débordement horizontal (`scrollWidth` = largeur de la fenêtre).
   Envoyer la capture à l'utilisateur.
5. **Commit + push** de la branche, puis **ouvrir une pull request vers
   `main`** (`gh api` REST, pas `gh pr`) avec un résumé en français de ce
   qui change.
6. **Donner le lien de la PR à l'utilisateur** : « Vérifie, puis clique sur
   *Merge pull request* → *Confirm merge* : le site se met à jour tout seul
   en 1 à 2 minutes. »
7. **Après la fusion**, vérifier l'exécution du workflow « Mise en ligne
   OVH » (`gh api repos/{owner}/{repo}/actions/runs?branch=main`) et
   annoncer le résultat. En cas d'échec, lire les journaux du job et
   corriger.

## Règles de modification

- **En-tête et pied de page identiques sur les 7 pages** (`index`,
  `domaines-activite`, `savoir-faire`, `experiences`, `contact`,
  `mentions-legales`, `confidentialite`). Un lien de menu modifié se
  modifie partout ; seul `aria-current="page"` change d'une page à l'autre.
  Une nouvelle page s'ajoute aussi dans `sitemap.xml`.
- **Photos** : redimensionner à 1400 px maximum (Pillow,
  `ImageOps.exif_transpose`, JPEG qualité ~80, progressif), dans
  `assets/images/`. Préfixe `exp-` pour les photos de missions.
  **Flouter les visages des tiers** et les informations personnelles
  visibles (notes, plaques, documents).
- **Missions** (`experiences.html`) : une `<section>` par mission, en
  alternant `section` / `section section-surface` et `is-reverse`.
  Distinguer honnêtement les missions GéoAxe (depuis le 14/09/2026) des
  expériences antérieures (salarié / indépendant). Client anonyme sauf
  accord explicite.
- **Ton** : première personne (« je », « vous me présentez ») ;
  « nous » seulement pour ce qui se fait avec le client.
- **Positionnement** : jamais de bornage ni d'acte réservé aux
  géomètres-experts.
- **Ne pas toucher** sans demande explicite : `contact.php`
  (constante `DESTINATAIRE`), `.htaccess`, le workflow de déploiement.
- **Aucun secret dans le dépôt** (il est public) : le mot de passe FTP est
  uniquement dans le secret GitHub `FTP_PASSWORD`.

## Informations de référence

- Entreprise : GéoAxe, EI YAO Manizan Emmanuel Laurent — SIRET
  130 058 670 00014 — APE 7112A — 93270 Sevran — franchise de TVA
  (art. 293 B du CGI).
- Contact : contact@geoaxe.fr — 07 48 33 70 41.
- Assurance RC Pro : MILA via Assurmax, contrat n° RCPML006153
  (le drone n'est pas couvert par ce contrat).
- Hébergement : OVH, `ftp.cluster129.hosting.ovh.net`, login `geoaxeh`,
  dossier `www`.
