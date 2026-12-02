# Paraula Viva · Jornades Literàries de Vilaclara

Web de les jornades literàries i del concurs de microrelats organitzats conjuntament amb l'Ajuntament de Vilaclara. Projecte de la **PAC 2** de l'assignatura *Eines HTML i CSS II* del Màster Universitari en Desenvolupament de Llocs i Aplicacions Web (UOC).

> Tot el contingut (poble, ajuntament, ponents, dates i premis) és fictici i amb finalitat acadèmica.

- **Web publicada:** https://glowing-stroopwafel-e3d766.netlify.app
- **Autor:** Marc Ferré Pedrero (marcferre21)
- **Base:** [UOC Boilerplate](https://github.com/uoc-advanced-html-css/uoc-boilerplate) 3.14.0

## Pàgines

| Pàgina | Fitxer | Contingut |
| --- | --- | --- |
| Portada | `src/index.html` | Cartell fet amb CSS Grid (amb fallback amb flex via `@supports`) |
| Ponents | `src/ponents.html` | Graella de ponents amb flexbox i tallers |
| Crònica | `src/article.html` | Article amb `:has()`, `:is()`, `:where()` i `@layer` |
| Concurs | `src/concurs.html` | Contingut lliure amb unitats i colors nous (`oklch`, `hwb`, `display-p3`) |

## Requisits

- Node.js 24 (vegeu `.nvmrc`)
- npm

## Com executar-lo

```bash
npm install        # instal·la les dependències
npm run dev        # servidor de desenvolupament a http://localhost:8123
npm run stylelint  # valida els estils SCSS
npm run build      # valida i compila el projecte a la carpeta dist/
```

`npm run build` executa primer Stylelint i només compila si no hi ha errors.

## Tecnologies i dependències

- **Parcel 2**, **Sass** i **PostHTML** (de la plantilla UOC Boilerplate)
- **Bootstrap 5.3** personalitzat amb variables Sass (navbar, buttons, card, badge, accordion i alert)
- **Font Awesome Free** (icones)
- **Stylelint** amb `stylelint-scss`, `stylelint-config-recommended-scss` i `stylelint-config-recess-order`

## Estructura de carpetes

```text
src/
├── index.html, ponents.html, article.html, concurs.html
├── views/              # capçalera i peu compartits (posthtml-include)
└── assets/
    ├── images/         # il·lustracions SVG pròpies
    ├── scripts/main.js # JS de Bootstrap (Collapse) i icones
    └── styles/
        ├── main.scss        # només @use
        ├── _variables.scss  # paleta, tipografia i breakpoints
        ├── tools/           # funcions i mixins de Sass
        ├── vendor/          # Bootstrap personalitzat
        ├── base/            # estils base
        ├── components/      # capçalera, peu, targeta de ponent, seccions
        └── layouts/         # un parcial per pàgina
```

## Metodologia

Organització inspirada en ITCSS, noms de classe BEM i guia de codi de Mark Otto. Les regles es validen amb Stylelint (`.stylelintrc.json`).

## Desplegament

Netlify, amb la configuració a `netlify.toml` (`npm run build`, directori `dist`).
