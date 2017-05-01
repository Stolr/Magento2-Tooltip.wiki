```
UPDATE admin_user SET password = CONCAT(SHA2('xxxxxxxxPassword123456', 256), ':xxxxxxxx:1') WHERE username = 'stolron';
```