# Publication du site

Le site est développé sur GitLab (`git.inge.re`). Le nom de domaine `bsides-reunion.re` pointe aujourd'hui sur un `github.io` qui sert l'ancienne version. Ce document liste ce qu'il faut corriger avant de basculer vers la nouvelle version.

## Plan de déploiement

1. Nettoyer `main` (retirer `2025/` et tout ce qui ne doit pas être publié).
2. Réécrire l'historique pour retirer les adresses privées.
3. Ajouter le dépôt GitHub comme remote.
4. Pousser le contenu publiable sur une branche `deploy` du dépôt GitHub.
5. Dans *Settings → Pages*, choisir `deploy` comme source.

Le push vers une branche `deploy` ne touche pas la branche qui sert l'ancien site. Pour revenir en arrière, il suffit de rechanger la source dans *Settings → Pages*.

## Ce qui est déjà en place

- Balises Twitter Card (`summary_large_image`) sur les 8 pages : titre, description, image et texte alternatif.
- Balises Open Graph, `canonical`, `theme-color`, favicon et `apple-touch-icon`.
- `img/og.png` au format 1200×630.
- `sitemap.xml` (8 URL) et `robots.txt`.
- Aucun lien local cassé, aucun TODO dans les pages.
- Carte Google chargée seulement au clic.

## À corriger avant de publier

### Bloquants (juridique et cohérence)

- [ ] **Hébergeur dans les mentions légales.** [mentions-legales.html:60](mentions-legales.html) annonce « GitLab Pages — association ARITMAR » avec une adresse à Saint-Pierre, et le lien « Code source » pointe vers `git.inge.re`. Sur GitHub Pages, l'hébergeur est GitHub, Inc. (88 Colin P. Kelly Jr. Street, San Francisco, CA 94107, USA). Décider si le lien « Code source » reste ou pointe vers le dépôt GitHub.
- [ ] **Politique de confidentialité.** [confidentialite.html:88](confidentialite.html), [:120](confidentialite.html) et [:128](confidentialite.html) décrivent des pages servies par l'instance GitLab d'ARITMAR. Réécrire pour GitHub, indiquer GitHub comme destinataire des adresses IP et des journaux (transfert hors UE), et corriger la ligne sur la durée de conservation.
- [ ] **Historique git.** Les adresses `@esiroi.re` (32 commits) et `@rt-iut.re` (18 commits) sont dans les 50 commits. Les réécrire avec le skill `nettoyage-emails-git` **avant** le premier push vers GitHub. Après, il faudrait un force-push et les anciens commits pourraient rester en cache.

### Déploiement

- [ ] **Retirer `2025/`.**
  - Supprimer le dossier `2025/`.
  - Retirer le lien « Archive du site » du footer des 8 pages (`index.html`, `benevoles.html`, `partenaires.html`, `jeu.html`, `cookies.html`, `code-de-conduite.html`, `confidentialite.html`, `mentions-legales.html`).
  - Retirer la ligne `cp -r 2025` de [.gitlab-ci.yml:77](.gitlab-ci.yml).
  - Mettre à jour [README.md](README.md) (lignes 43 et 117).
  - L'archive reste disponible dans l'ancienne branche du dépôt GitHub.
- [ ] **Fichier `CNAME`** contenant `bsides-reunion.re`, à récupérer de l'ancienne branche GitHub et à placer à la racine de `deploy`. Sans lui, GitHub retire le domaine personnalisé au prochain déploiement.
- [ ] **Ne publier que le contenu utile** : les `*.html`, `robots.txt`, `sitemap.xml`, `css/`, `js/`, `img/`, `logos/`, `fonts/` et le `CNAME`. Exclure `.gitlab/`, `.gitlab-ci.yml`, `tools/`, `DESIGN.md`, `DEPLOY.md` et `README.md`. Deux options :
  - une branche `deploy` orpheline qui ne contient que ces fichiers ;
  - un workflow GitHub Actions qui fait la copie et déploie, sans branche à maintenir.
- [ ] **Ajouter un `.nojekyll`** à la racine de `deploy`, pour que GitHub Pages ne passe pas par Jekyll.

### Améliorations

- [ ] **Page `404.html`** aux couleurs du site (GitHub Pages affiche sinon sa page par défaut).
- [ ] **Alléger les images** : `img/photos/hero.jpg` (1,3 Mo) et `img/photos/about.jpg` (1,2 Mo) pèsent plus que le reste. Recompresser ou passer en WebP.
- [ ] **Mettre à jour le README** : il décrit GitLab Pages, le badge pipeline et l'URL privée `pages.inge.re`.

### Après la bascule

- [ ] Vérifier le DNS : `bsides-reunion.re` doit pointer vers GitHub Pages.
- [ ] Activer « Enforce HTTPS » dans *Settings → Pages*.
- [ ] Tester les aperçus sociaux (X, LinkedIn, Facebook) avec leurs validateurs de cartes.
- [ ] À plus long terme : garder GitLab comme source de vérité et ajouter un job CI qui pousse `deploy` vers GitHub, pour éviter de le faire à la main.
