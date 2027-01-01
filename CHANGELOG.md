# pytest-responsemock changelog

### v2.0.1 [2027-01-01]
* ** Add reject unsupported response_mock backends.

### v2.0.0 [2026-11-17]
* ++ Added httpx support (sync and async clients) via respx package: `backend` argument of `response_mock` manager selects the backend (`requests`/`httpx`/`all`), `aresponse_mock` fixture is an httpx-oriented shortcut.

### v1.1.1 [2022-03-10]
* ** Made responses 0.19.0 compatible.

### v1.1.0 [2022-02-04]
* !! Dropped support for Python 3.6.

### v1.0.1 [2020-10-10]
* ** Handle setting 'Content-Type' header correctly.

### v1.0.0 [2020-07-26]
* ++ Add support for binary responses.

### v0.2.0 [2020-03-31]
* ++ Added support for response header fileds.

### v0.1.1 [2020-03-10]
* ** Plugin made friendly to shared virtual envs.

### v0.1.0 [2020-03-05]
* ++ Basic functionality.
