# wbpiccolo.github.io

Home page and web versions of my projects, published at https://wbpiccolo.github.io/ with GitHub Pages:

- [dnd-spellbook-manager](https://wbpiccolo.github.io/dnd-spellbook-manager/) ([code](https://github.com/WBPiccolo/dnd-spellbook-manager))
- [dnd-magic-item-manager](https://wbpiccolo.github.io/dnd-magic-item-manager/) ([code](https://github.com/WBPiccolo/dnd-magic-item-manager))

`.github/workflows/deploy.yml` builds the apps from their repositories and publishes them next to `site/index.html`.
It runs at every push, every night, and by hand from the Actions tab.
To add an app, add its repository to `APPS` and a link in `site/index.html`.
