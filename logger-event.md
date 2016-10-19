Rajouter le code 

### vendor/magento/framework/Event/Manager.php

```
$logger = \Magento\Framework\App\ObjectManager::getInstance()->get('\Psr\Log\LoggerInterface');
$logger->info($eventName);
```

### vendor/magento/module-staging/Model/Event/Manager.php


```
$logger = \Magento\Framework\App\ObjectManager::getInstance()->get('\Psr\Log\LoggerInterface');
$logger->info($eventName);
```