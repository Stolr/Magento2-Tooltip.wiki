## 1. Créer la classe de Log
Dans NameSpace\Module\Logger

```
<?php
namespace NameSpace\Module\Logger;

class Logger extends \Monolog\Logger
{
}
```
## 2. Créer la classe de Handler

Dans NameSpace\Module\Logger
```
<?php
namespace NameSpace\Module\Logger;

class Handler extends \Magento\Framework\Logger\Handler\Base
{
    /**
     * Logging level
     * 
     * @var integer
     */
    protected $loggerType = Logger::INFO;

    /**
     * File name
     * 
     * @var string
     */
    protected $fileName = '/var/log/myfilename.log';
}
```

## 3. Enregistrer la classe dans l'injection de dépendance di.xml

Note : Cette étape est optionnelle mais permet de passer les arguments au constructeur. Il est possible de passer les arguments directement dans la classe Logger sans passer par le di.xml

```
<?xml version="1.0"?>
<config xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:noNamespaceSchemaLocation="../../../../../lib/internal/Magento/Framework/ObjectManager/etc/config.xsd">
    <type name="NameSpace\Module\Logger\Handler">
        <arguments>
            <argument name="filesystem" xsi:type="object">Magento\Framework\Filesystem\Driver\File</argument>
        </arguments>
    </type>
    <type name="NameSpace\Module\Logger\Logger">
        <arguments>
            <argument name="name" xsi:type="string">myLoggerName</argument>
            <argument name="handlers"  xsi:type="array">
                <item name="system" xsi:type="object">NameSpace\Module\Logger\Handler</item>
            </argument>
        </arguments>
    </type>
</config>

```

## 4. Utiliser le Logger dans la classe

Voici un exemple de classe pour l'utilisation :

```
<?php
namespace NameSpace\Module\Model;

class MyModel
{
    /**
     * Logging instance
     * @var \NameSpace\Module\Logger\Logger
     */
    protected $_logger;

    /**
     * Constructor
     * @param \NameSpace\Module\Logger\Logger $logger
     */
    public function __construct(
        \NameSpace\Module\Logger\Logger $logger
    ) {
        $this->_logger = $logger;
    }

    public function doSomething()
    {
        $this->_logger->info('I did something');
    }
}

```
