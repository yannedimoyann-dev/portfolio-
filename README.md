# Portfolio Mr DESIGN · Ça Tourne

Mon site portfolio : vidéos, photo, graphisme, Africa World Market, à propos, contact.
Un seul fichier `index.html`, sans rien à installer.

🔗 **En ligne :** https://yannedimoyann-dev.github.io/portfolio-/

## Mettre le site en ligne (gratuit)

1. Dans ce dépôt sur GitHub : **Settings → Pages**.
2. **Source : Deploy from a branch** · **Branch : `main`** · dossier **`/ (root)`** · **Save**.
3. Au bout d'une ou deux minutes, le site est en ligne à l'adresse ci-dessus.

Pour un nom de domaine à toi (ex. `catourne.ca`) : Settings → Pages → Custom domain.

## Modifier le contenu

Tout se règle en haut du script dans `index.html` :
- `CONTACT` : courriel, téléphone, réseaux. Seuls les champs remplis s'affichent.
- `VIDEOS` : les vidéos YouTube (titre, description, miniature, lien).
- `WORKS` : les séries photo et graphisme. Chaque série a une image de couverture (`img`) et sa galerie (`set`).
- `AWM` : le projet Africa World Market.

Pour ajouter une photo à une série, mets le fichier dans `img/` puis ajoute une ligne dans `set` :
`{ img:'img/mon-fichier.jpg', ratio:[largeur,hauteur] },`

Exporte tes images en JPG, 1800 px max sur le grand côté, moins de 500 Ko chacune. GitHub refuse les fichiers de plus de 100 Mo, et un site léger s'ouvre vite sur téléphone.

## ⚠️ Photos à ajouter

Ces fichiers sont utilisés par le site mais ne sont pas encore dans le dépôt. Glisse-les dans `img/` et `vid/` avec **exactement ces noms** (bouton **Add file → Upload files** sur GitHub) :

- `img/awm-1.jpg`
- `img/awm-10.jpg`
- `img/awm-11.jpg`
- `img/awm-12.jpg`
- `img/awm-13.jpg`
- `img/awm-14.jpg`
- `img/awm-15.jpg`
- `img/awm-16.jpg`
- `img/awm-2.jpg`
- `img/awm-3.jpg`
- `img/awm-4.jpg`
- `img/awm-5.jpg`
- `img/awm-6.jpg`
- `img/awm-7.jpg`
- `img/awm-8.jpg`
- `img/awm-9.jpg`
- `img/blackground-1.jpg`
- `img/blackground-10.jpg`
- `img/blackground-11.jpg`
- `img/blackground-2.jpg`
- `img/blackground-3.jpg`
- `img/blackground-4.jpg`
- `img/blackground-5.jpg`
- `img/blackground-6.jpg`
- `img/blackground-7.jpg`
- `img/blackground-8.jpg`
- `img/blackground-9.jpg`
- `img/foodieschap-10.jpg`
- `img/foodieschap-11.jpg`
- `img/foodieschap-12.jpg`
- `img/foodieschap-13.jpg`
- `img/foodieschap-14.jpg`
- `img/foodieschap-15.jpg`
- `img/foodieschap-16.jpg`
- `img/foodieschap-17.jpg`
- `img/foodieschap-18.jpg`
- `img/foodieschap-19.jpg`
- `img/foodieschap-20.jpg`
- `img/foodieschap-21.jpg`
- `img/foodieschap-22.jpg`
- `img/foodieschap-23.jpg`
- `img/foodieschap-24.jpg`
- `img/foodieschap-9.jpg`
- `img/foodieschap-prod-1.jpg`
- `img/foodieschap-prod-10.jpg`
- `img/foodieschap-prod-2.jpg`
- `img/foodieschap-prod-3.jpg`
- `img/foodieschap-prod-4.jpg`
- `img/foodieschap-prod-5.jpg`
- `img/foodieschap-prod-6.jpg`
- `img/foodieschap-prod-7.jpg`
- `img/foodieschap-prod-8.jpg`
- `img/foodieschap-prod-9.jpg`
- `img/gala-1.jpg`
- `img/gala-2.jpg`
- `img/gala-3.jpg`
- `img/gala-4.jpg`
- `img/gala-5.jpg`
- `img/gala-6.jpg`
- `img/gala-7.jpg`
- `img/gala-8.jpg`
- `img/gala-9.jpg`
- `img/gym-1.jpg`
- `img/gym-2.jpg`
- `img/gym-3.jpg`
- `img/gym-4.jpg`
- `img/gym-5.jpg`
- `img/gym-6.jpg`
- `img/gym-7.jpg`
- `img/instants-10.jpg`
- `img/instants-11.jpg`
- `img/instants-12.jpg`
- `img/instants-3.jpg`
- `img/instants-4.jpg`
- `img/instants-5.jpg`
- `img/instants-6.jpg`
- `img/instants-7.jpg`
- `img/instants-8.jpg`
- `img/instants-9.jpg`
- `img/label-1.jpg`
- `img/label-10.jpg`
- `img/label-11.jpg`
- `img/label-12.jpg`
- `img/label-13.jpg`
- `img/label-14.jpg`
- `img/label-15.jpg`
- `img/label-16.jpg`
- `img/label-17.jpg`
- `img/label-2.jpg`
- `img/label-3.jpg`
- `img/label-4.jpg`
- `img/label-5.jpg`
- `img/label-6.jpg`
- `img/label-7.jpg`
- `img/label-8.jpg`
- `img/label-9.jpg`
- `img/mariages-10.jpg`
- `img/mariages-11.jpg`
- `img/mariages-12.jpg`
- `img/mariages-13.jpg`
- `img/mariages-2.jpg`
- `img/mariages-3.jpg`
- `img/mariages-4.jpg`
- `img/mariages-5.jpg`
- `img/mariages-8.jpg`
- `img/mariages-9.jpg`
- `img/produits-1.jpg`
- `img/produits-10.jpg`
- `img/produits-11.jpg`
- `img/produits-12.jpg`
- `img/produits-2.jpg`
- `img/produits-3.jpg`
- `img/produits-4.jpg`
- `img/produits-5.jpg`
- `img/produits-6.jpg`
- `img/produits-7.jpg`
- `img/produits-8.jpg`
- `img/produits-9.jpg`
- `img/publics-1.jpg`
- `img/publics-10.jpg`
- `img/publics-11.jpg`
- `img/publics-12.jpg`
- `img/publics-13.jpg`
- `img/publics-14.jpg`
- `img/publics-15.jpg`
- `img/publics-2.jpg`
- `img/publics-3.jpg`
- `img/publics-4.jpg`
- `img/publics-5.jpg`
- `img/publics-7.jpg`
- `img/publics-9.jpg`
- `img/rayon-1.jpg`
- `img/rayon-2.jpg`
- `img/rayon-4.jpg`
- `img/rayon-5.jpg`
- `img/story-1.jpg`
- `img/story-2.jpg`
- `img/story-3.jpg`
- `img/story-4.jpg`
- `img/story-5.jpg`
- `img/story-6.jpg`
- `img/studio-1.jpg`
- `img/studio-10.jpg`
- `img/studio-11.jpg`
- `img/studio-12.jpg`
- `img/studio-13.jpg`
- `img/studio-14.jpg`
- `img/studio-15.jpg`
- `img/studio-16.jpg`
- `img/studio-2.jpg`
- `img/studio-3.jpg`
- `img/studio-4.jpg`
- `img/studio-5.jpg`
- `img/studio-6.jpg`
- `img/studio-7.jpg`
- `img/studio-8.jpg`
- `img/studio-9.jpg`
- `vid/story-1.mp4`
- `vid/story-2.mp4`
- `vid/story-3.mp4`
- `vid/story-4.mp4`
- `vid/story-5.mp4`
- `vid/story-6.mp4`
