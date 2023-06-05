Do you have any of the following?
- ``REMEMBER_COOKIE_HTTPONLY`` enabled in ``app.py``
- ``session.permanent`` set to ``True``
- Non-alphanumeric characters in your ``csrf_key`` within ``config.py``

Then don't do that.

Otherwise, feel free to use [this issue](https://github.com/CryptocurrencyExplorer/CryptocurrencyExplorer/issues/38) for any CSRF issues you've bumped into.