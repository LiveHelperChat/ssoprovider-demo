# OAuth2 sample application for Live Helper Chat

* Install composer dependencies
* Copy `provider.default.php` to `provider.php` and change settings.
* Enter in browser `index.php`

Make sure you have configured ssoprovider extension itself correctly.


This sample calls the REST API with the SSO access token, so in the ssoprovider extension settings the client needs `'allow_rest_api' => true`. The `rest_api` scope is then granted automatically, no `scopes` option is needed in `provider.php`.
