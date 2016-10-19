## LESS / CSS

### Compilation automatique des fichiers LESS (en fichiers CSS)

#### Activation de la compilation LESS côté serveur

* Se rendre dans le back-office Magento
* Aller dans le menu "Stores > Configuration"
* Aller dans l'onglet "Advanced > Developer"
* Configurer le paramètre "Front-end development workflow > Workflow type" sur "Server side less compilation"

#### Installation de Grunt

En ligne de commandes:

```
npm install -g grunt-cli
cd <Magento_Directory>
npm install grunt --save-dev
npm install
npm update
```

#### Compilation du thème

En ligne de commandes:

```
cd <Magento_Directory>
grunt clean:<theme>
grunt exec:<theme>
grunt less:<theme>
```

#### Lancement du watcher Grunt

En ligne de commandes:

```
cd <Magento_Directory>
grunt watch
```

Tous changements détectés dans un fichier LESS déclenchera la recompilation automatiquement des feuilles de styles CSS.

#### Références

* http://devdocs.magento.com/guides/v2.0/frontend-dev-guide/css-topics/css_debug.html

### Mixins LESS

Exemple de création et d'appels d'une fonction "lib-module-opacity" prenant en paramètre un niveau d'opacité:

```
.lib-module-opacity(@opacity: 100) {
            filter: e(%("alpha(opacity=%d)", @opacity));
    -khtml-opacity: @opacity / 100;
      -moz-opacity: @opacity / 100;
           opacity: @opacity / 100;
}

.catalog-category-view {
    .main {
        position: relative;
    
        .products-list-loader {
            .lib-module-opacity(80);
            
            background: @color-white;
            bottom: 0;
            height: 100%;
            left: 0;
            position: absolute;
            right: 0;
            top: 0;
            width: 100%;
            z-index: 2;
        }
    }
}
```

## Tests unitaires

### Lancement manuel sur un module spécifique

Exemple avec le module Magento_Contact:

```
php vendor/phpunit/phpunit/phpunit -c dev/tests/unit/phpunit.xml.dist vendor/magento/module-contact/Test/Unit
```

## Tests d'intégration

### Lancement manuel sur un module spécifique

Exemple avec le module Magento_Contact:

```
php vendor/phpunit/phpunit/phpunit -c dev/tests/integration/phpunit.xml.dist dev/tests/integration/testsuite/Magento/Catalog
```