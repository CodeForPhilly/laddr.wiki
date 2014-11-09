1. Visit <kbd>http://discourse.example.org/admin/site_settings/category/login</kbd> on your Discourse instance
2. Uncheck `enable local logins` and `allow new registrations`
3. Check `enable sso`
4. Set `sso url` to <kbd>http://laddr.example.org/connectors/discourse/login</kbd>
5. Set `sso secret` to a [randomly generated string](http://randomkeygen.com/)
6. Create or override in your Laddr instance <kbd>php-config/Emergence/Connectors/Discourse.config.php</kbd>:

```php
<?php

Emergence\Connectors\Discourse::$host = 'discourse.example.org';
Emergence\Connectors\Discourse::$ssoSecret = 'YOUR_GENERATED_SSO_SECRET';
```