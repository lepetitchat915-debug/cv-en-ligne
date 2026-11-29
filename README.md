# CV en ligne

CV en ligne réalisé en HTML et CSS pour postuler à un poste de développeur web junior dans une start-up de la GreenTech.

## Technologies

- HTML5 sémantique
- CSS3 (Flexbox, variables CSS, `box-sizing: border-box`)
- Polices : Lato (Google Fonts) pour les titres, Raleway (`@font-face`, fichiers locaux) pour les contenus
- Git / GitHub (issues, branches, pull requests)

## Arborescence

```
cv-en-ligne/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    ├── fonts/
    │   └── raleway/          # Raleway normal, gras, italique, gras italique
    └── images/
        ├── favicon.png
        ├── photo-profil.jpg
        └── icons/            # icônes SVG (contact, étoiles, réseaux sociaux)
```

## Fonctionnalités

- CV de 1160px de large, centré dans le navigateur
- Tailles de police en `rem` : elles suivent la taille choisie par l'utilisateur dans son navigateur
- Liens de contact : adresse vers Google Maps, e-mail (`mailto:`), téléphone (`tel:`)
- Effet n°1 : au survol d'une formation, d'un stage ou d'une expérience, un trait vertical apparaît à gauche et le fond change de couleur
- Effet n°2 : au survol de la photo, le curseur indique le zoom ; au clic, la photo s'ouvre en grand
- Effet n°3 : au survol d'une icône de réseau social, son opacité diminue légèrement

## Lancer le projet

Ouvrir `index.html` dans un navigateur (ou avec l'extension Live Server de VS Code).

## Crédits

- Icônes : [Font Awesome Free](https://fontawesome.com) (licence CC BY 4.0)
- Police Raleway : licence SIL Open Font License, fichiers issus de [Fontsource](https://fontsource.org)
- Police Lato : [Google Fonts](https://fonts.google.com/specimen/Lato)
