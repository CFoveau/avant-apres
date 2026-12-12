# Comparo – Comparateur d'images

Comparateur d'images en ligne avec barre coulissante, pensé pour la classe et pour les sites web.

👉 **Utiliser l'outil : https://cfoveau.github.io/avant-apres/**

On colle les liens de deux images de même taille, on ajoute un titre et une description, et on obtient une comparaison interactive : en faisant glisser la barre, on passe d'une image à l'autre. La comparaison peut être partagée par un simple lien ou intégrée dans un site, un blog, un ENT ou un média grâce à un code iframe.

## Le principe : tout est dans le lien

L'outil n'a **ni serveur, ni base de données, ni compte**. C'est une seule page web.

Quand vous enregistrez une comparaison, toutes ses informations (adresses des deux images, titre, description, étiquettes, orientation et position de la barre, taille des images) sont écrites **dans le lien partageable lui-même**. Quiconque ouvre ce lien voit donc exactement la même comparaison, sur n'importe quel appareil, sans rien installer.

Conséquences :

- **Les images ne sont pas copiées.** Elles restent chez votre hébergeur (Nextcloud, Dropbox, Google Drive, votre site…) et sont affichées directement depuis là.
- **Le lien fonctionne tant que les images restent en ligne.** Si le partage expire (Nextcloud apps.education.fr impose souvent une date d'expiration), s'il est retiré, ou si le fichier est déplacé, renommé ou supprimé, la comparaison ne s'affiche plus, y compris dans les sites où elle est intégrée. Remplacer un fichier par une nouvelle version au même endroit garde en général le lien valide.
- **Aucune donnée personnelle n'est collectée.** Rien n'est envoyé à un serveur de l'outil.

## Fonctionnalités

- **Page d'accueil** : un exemple interactif s'affiche d'entrée, avec deux accès directs : « Créer une nouvelle comparaison » et « Mes comparaisons enregistrées ».

- **Jusqu'à 6 images** d'un même lieu ou d'un même objet (carte IGN, carte de Cassini, carte géologique, vue aérienne, années différentes…) : un menu sur chaque étiquette permet de choisir les deux images comparées, y compris en plein écran et dans les iframes.
- **Barre verticale ou horizontale** : comparaison gauche / droite ou haut / bas.
- **Position de départ réglable** de 0 à 100 %.
- **Étiquettes personnalisables** (« Avant / Après », « Brute / Annotée », « 1950 / Aujourd'hui », « Visible / Infrarouge »…).
- **Vérification des tailles** : l'outil indique si les deux images ont les mêmes dimensions en pixels.
- **Lien partageable** et **deux codes d'intégration** :
  - une iframe *responsive* qui s'adapte à la largeur de la page, avec la description en légende ;
  - une iframe à taille fixe, pour les éditeurs qui n'acceptent pas le CSS.
- **Mode quiz** (option) : l'élève voit d'abord l'image 1 et une question ; un clic sur « Voir la réponse » fait apparaître l'image 2 et débloque la barre (« Cacher la réponse » pour recommencer). Idéal pour une paire brute / annotée.
- **Zoom** : pincement à deux doigts sur tablette et téléphone, Ctrl + molette (ou pincement du pavé tactile) et boutons + / − sur ordinateur. Une fois zoomé, on déplace l'image en la faisant glisser loin de la barre ; « Vue entière » revient à l'image complète. Les deux images restent toujours alignées.
- **Plein écran** : bouton en bas à droite de chaque comparaison (ou double-clic), idéal pour le vidéoprojecteur ou le TNI. Sur iPhone, un plein écran simulé est utilisé.
- **QR code** : généré automatiquement pour chaque comparaison, téléchargeable en PNG ou affichable en grand pour que les élèves le scannent. Si le lien est très long, le QR code ouvre la comparaison sans la description pour rester lisible.
- **Accessibilité** : la barre se déplace aussi au clavier (flèches, Maj + flèches pour aller plus vite, Début / Fin), et la description sert de texte alternatif aux images.
- **Bouton « Idées »** : une trentaine d'exemples pédagogiques (SVT, géographie, histoire, physique-chimie, arts…) qui pré-remplissent le titre et les étiquettes.
- **Bouton « Exemples »** : quatre comparaisons réelles prêtes à présenter, classées par type (lecture d'un graphique brut / annoté, quiz sur le fond d'œil, coupe de côlon au microscope, et le puy de Dôme vu à travers six couches : vue aérienne, carte géologique, plan IGN, photo des années 1950, carte d'état-major, carte de Cassini), avec des images libres hébergées dans le dossier `exemples/`.
- **Crédit par image (facultatif)** : une case « Indiquer la source de chaque image » ajoute un champ crédit sous chaque lien ; le crédit s'affiche en petit dans un coin de l'image et suit l'image choisie dans les menus.
- **Bouton « Catalogue »** : une banque de comparaisons à réutiliser, classées par type et filtrables par matière (Mer de Glace, Serre-Ponçon, dune du Pilat, baie du Mont-Saint-Michel, gorges du Verdon…). Chaque fiche peut être présentée ou ajoutée à « Mes comparaisons ». Le catalogue est rangé dans le fichier `catalogue.json` : pour ajouter une comparaison, il suffit d'y ajouter une fiche.
- **Bouton « Ajouter à mes comparaisons »** sous une comparaison ouverte par un lien partagé.
- **Bouton « Tutoriel »** : comment trouver deux images au même cadrage, les mettre à la même taille et les partager.

## Hébergeurs d'images compatibles

Collez simplement le lien de partage, l'outil le convertit tout seul en lien direct vers l'image :

| Hébergeur | Ce qu'il faut faire |
|---|---|
| **Nextcloud** (dont apps.education.fr) | Partager › Lien de partage, sans mot de passe. Vérifiez la date d'expiration. |
| **Dropbox** | Partager › Copier le lien (« Toute personne disposant du lien »). |
| **Google Drive** | Partager › « Tous les utilisateurs disposant du lien » › Copier le lien. |
| **Tout autre site** | Un lien qui mène directement à l'image (JPG, PNG, WebP…). |

Les photos HEIC de l'iPhone ne s'affichent pas dans la plupart des navigateurs : convertissez-les en JPG.

## Obtenir deux images de même taille

L'astuce la plus simple : faire les deux captures d'écran **sans toucher à la fenêtre ni au zoom** entre les deux (Windows : `Win + Maj + S` ; Mac : `Cmd + Maj + 4`). Elles ont alors la même taille et le même cadrage.

Sources utiles : [IGN Remonter le temps](https://remonterletemps.ign.fr), [Géoportail](https://geoportail.gouv.fr), Google Earth Pro (images historiques), [Copernicus Browser](https://browser.dataspace.copernicus.eu), [NASA Earth Observatory](https://earthobservatory.nasa.gov).

Pour redimensionner ou annoter : [Photopea](https://photopea.com), [Squoosh](https://squoosh.app), Photos ou Paint (Windows), Aperçu (Mac), GIMP.

Pour une paire « brute / annotée », dupliquez l'image puis annotez la copie : les tailles sont identiques d'office.

## « Mes comparaisons » : une liste gardée dans le navigateur

La liste des comparaisons enregistrées est stockée **uniquement dans le navigateur** (stockage local), sur l'appareil utilisé :

- elle n'apparaît pas sur un autre ordinateur ni sur le téléphone ;
- elle disparaît si l'on vide les données de navigation ou en navigation privée.

Pour la sauvegarder ou changer d'appareil, utilisez **Exporter ma liste** (fichier `.json`) puis **Importer une sauvegarde** sur l'autre appareil. L'import fusionne les listes sans créer de doublons, et plusieurs fichiers peuvent être importés à la suite. Si une même comparaison a été modifiée entre deux sauvegardes, c'est la version la plus récemment modifiée qui est gardée.

Les liens et iframes déjà publiés **ne dépendent pas de cette liste** : ils continuent de fonctionner même si elle est effacée.

## Intégrer une comparaison dans un site

Après avoir enregistré une comparaison, copiez l'un des deux codes proposés et collez-le dans le mode HTML de votre éditeur (WordPress, Moodle, ENT, Genially, Padlet, Digipad…). Exemple :

```html
<figure style="margin:0;max-width:1600px">
  <iframe src="https://cfoveau.github.io/avant-apres/?a=…&b=…&embed=1"
          title="Recul du glacier" style="width:100%;aspect-ratio:1600/1000;border:0;display:block"
          loading="lazy" allowfullscreen></iframe>
  <figcaption>Mer de Glace, 1900 et aujourd'hui.</figcaption>
</figure>
```

## Paramètres du lien (pour les curieux)

| Paramètre | Rôle |
|---|---|
| `a`, `b` | adresses des images « avant » et « après » |
| `t`, `d` | titre et description |
| `la`, `lb` | étiquettes des deux images (par défaut « Avant » / « Après ») |
| `c`, `lc` | images supplémentaires et leurs étiquettes (répétés, jusqu'à 4 fois) |
| `o` | orientation : `v` verticale (par défaut) ou `h` horizontale |
| `p` | position de départ de la barre, en % (50 par défaut) |
| `w`, `h` | taille des images en pixels, pour réserver la bonne proportion |
| `q` | question du mode quiz (active le mode quiz) |
| `ca`, `cb` | crédit (source) facultatif de l'image 1 et de l'image 2, affiché en petit dans un coin de l'image |
| `cc` | crédit facultatif de chaque image supplémentaire (répété, dans le même ordre que `c`) |
| `embed=1` | affichage épuré pour l'intégration en iframe |

## Crédits des images d'exemple

- Fond d'œil : Mikael Häggström, domaine public (CC0), via Wikimedia Commons.
- Coupe de côlon (immunohistochimie) : Center for Microscopy And Molecular Imaging (CMMI), sans restriction de droits connue, via scikit-image.
- Puy de Dôme : IGN / Géoplateforme (orthophotos, plan IGN, photos 1950-1965, carte d'état-major, carte de Cassini BnF / IGN) et BRGM (carte géologique), Licence Ouverte Etalab, affichés en direct depuis les serveurs WMS publics.
- Graphique de l'activité enzymatique : réalisé pour Comparo (données illustratives), libre de droits.
- Annotations et traitements (séparation des colorations) réalisés avec scikit-image.

## Technique

Un fichier `index.html` (HTML, CSS et JavaScript) et la bibliothèque `qrcode.js` (qrcode-generator de Kazuhiko Arase, licence MIT), publié avec GitHub Pages depuis la branche `main`.
