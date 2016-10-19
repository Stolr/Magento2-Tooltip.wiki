## Version antérieure à Magento 2.1

Pour rajouter le header/footer sur la page de checkout , il faut
override le layout par défault de la page dans le dossier :

yourthemenameMagento_CheckoutlayoutoverridethemeMagentoblank

Il suffit ensuite de copier le contenu du fichier originale en mettant
en commentaire ce qui concerne ces élements

### checkout_index_index.xml
```
<page xmlns:xsi=”http://www.w3.org/2001/XMLSchema-instance“
layout=”1column”
xsi:noNamespaceSchemaLocation=”urn:magento:framework:View/Layout/etc/page_configuration.xsd”>
  <body>
  <!– <referenceBlock name=”minicart” remove=”true”/>–>
   <!–<referenceContainer name=”header.panel” remove=”true”/>–>
    <referenceBlock name=”top.search” remove=”true”/>
    <referenceBlock name=”catalog.compare.link” remove=”true”/>
    <referenceBlock name=”catalog.topnav” remove=”true”/>
   <!–<referenceContainer name=”footer-container” remove=”true”/>–>
</body>
```
## Version supérieures à Magento 2.1

A partir de magento2.1 , le checkout se base sur un layout spécifique
nommé empty se trouvant dans
<project_base>/vendor/magento/module-theme/view/base/page_layout/empty.xml

Il faut donc crée un layout de page custom :


### <project_base>/app/code/Namespace/Module/view/base/layouts.xml
```
<?xml version=”1.0″ encoding=”UTF-8″?>
<page_layouts xmlns:xsi=”http://www.w3.org/2001/XMLSchema-instance“
xsi:noNamespaceSchemaLocation=”urn:magento:framework:View/PageLayout/etc/layouts.xsd”>
    <layout id=”checkout-layout”>
        <label translate=”true”>Checkout Layout</label>
    </layout>
</page_layouts>
```
### <project_base>/app/code/Namespace/Module/view/base/page_layout/checkout-layout.xml

```
<?xml version=”1.0″?>
<layout xmlns:xsi=”http://www.w3.org/2001/XMLSchema-instance“
xsi:noNamespaceSchemaLocation=”urn:magento:framework:View/Layout/etc/page_layout.xsd”>
    <container name=”root”>
        <container name=”after.body.start” as=”after.body.start”
before=”-” label=”Page Top”/>
        <container name=”page.wrapper” as=”page_wrapper” htmlTag=”div”
htmlClass=”page-wrapper”>
            <container name=”global.notices” as=”global_notices”
before=”-“/>
            <container name=”main.content” htmlTag=”main”
htmlId=”maincontent” htmlClass=”page-main”>
                <container name=”columns.top” label=”Before Main Columns”/>
                <container name=”columns” htmlTag=”div” htmlClass=”columns”>
                    <container name=”main” label=”Main Content
Container” htmlTag=”div” htmlClass=”column main”/>
                </container>
            </container>
            <container name=”page.bottom.container”
as=”page_bottom_container” label=”Before Page Footer Container”
after=”main.content” htmlTag=”div” htmlClass=”page-bottom”/>
            <container name=”before.body.end” as=”before_body_end”
after=”-” label=”Page Bottom”/>
            <container name=”header.container” as=”header_container”
label=”Page Header Container” htmlTag=”header” htmlClass=”page-header”
before=”main.content”/>
            <container name=”page.top” as=”page_top” label=”After Page
Header” after=”header.container”/>
            <container name=”footer-container” as=”footer”
before=”before.body.end” label=”Page Footer Container” htmlTag=”footer”
htmlClass=”page-footer”/>
        </container>
    </container>
</layout>
```
On utilise ensuite ce nouveau layout pour la page de checkout

### <project_base>/app/design/frontend/ThemeName/luma/Magento_Checkout/page_layout/checkout.xml
```
<?xml version=”1.0″?>
<layout xmlns:xsi=”http://www.w3.org/2001/XMLSchema-instance“
xsi:noNamespaceSchemaLocation=”urn:magento:framework:View/Layout/etc/page_layout.xsd”>
    <update handle=”checkout-layout”/>
    <referenceContainer name=”page.wrapper”>
        <container name=”checkout.header.container”
as=”checkout_header_container” label=”Checkout Page Header Container”
htmlTag=”header” htmlClass=”page-header” before=”main.content”>
            <container name=”checkout.header.wrapper” label=”Checkout
Page Header” as=”checkout_header_wrapper” htmlTag=”div”
htmlClass=”header content”/>
        </container>
    </referenceContainer>
</layout>
```