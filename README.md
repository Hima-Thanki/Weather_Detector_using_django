# Weather Detector

A small Django web application that lets a user search for a city and view selected current-weather details from OpenWeatherMap. The server fetches the weather data and renders it in an HTML page.

## Features

- Submit a city name through a web form.
- Display the returned country code, coordinates, temperature, pressure, and humidity.
- Render the result with a Django template.

This project does not implement forecasts, historical weather, weather-data storage, user accounts, or application-specific database models. Temperature is displayed with a `k` suffix; the application does not convert it to another unit.

## Technologies

- Python and Django for the web application and server-rendered templates.
- Python's built-in `urllib.request` and `json` modules for the weather API request and response parsing.
- SQLite is configured as Django's database. The weather feature itself does not persist data.
- HTML and inline CSS, with Bootstrap and jQuery referenced from CDNs by the page.
- A Dockerfile based on Python 3.8 and a Qovery deployment configuration are included.

The repository does not include a dependency manifest, so it does not specify or pin the Django version or other Python dependencies.

## Project structure

The Django project is inside `weather_detector-master/`:

```text
weather_detector-master/
|-- manage.py
|-- Dockerfile
|-- .qovery.yml
|-- db.sqlite3
|-- templates/
|   `-- index.html
|-- weather/
|   |-- urls.py
|   |-- views.py
|   |-- models.py
|   `-- tests.py
`-- weatherdetector/
    |-- settings.py
    |-- urls.py
    |-- asgi.py
    `-- wsgi.py
```

`weather/views.py` handles the search and API request; `templates/index.html` displays the form and results. The project URL configuration also exposes Django's admin at `/admin/`.

## OpenWeatherMap integration

On form submission, the Django view requests current weather for the supplied city from OpenWeatherMap, parses the JSON response, and passes selected fields to the template. The request uses the current-weather endpoint and is made by the server, not directly by browser-side JavaScript.

The API key is currently embedded in `weather/views.py`, rather than read from an environment variable or another configuration source. A valid key is needed for API lookups. The code does not URL-encode the city value, set a request timeout, or handle API/network errors, so unsuccessful requests may result in an error rather than a user-facing message.

## Setup and running locally

### Prerequisites

- Python and a Django version compatible with that Python version.
- A valid OpenWeatherMap API key. In the current source, the key is hardcoded in `weather/views.py`; it is not configurable through an environment variable.

There is no `requirements.txt` or other Python dependency manifest in this repository. Therefore, the required Django version is not specified and the environment cannot be reproduced from the repository alone. Django must be installed separately, and compatibility with the current project should be checked. The Python 3.8 version in the Dockerfile is a container base-image choice, not a complete or verified local setup specification.

From the repository root, enter the directory containing `manage.py`:

```console
cd weather_detector-master
```

Create and activate a virtual environment using the instructions for your operating system, then install a compatible Django release. For example, `python -m pip install Django` installs the latest available release; because this project does not pin a version, that command is illustrative and compatibility is not guaranteed.

Start the development server from `weather_detector-master/`:

```console
python manage.py runserver
```

Then open `http://127.0.0.1:8000/` in a browser. The Dockerfile currently cannot build as written because it copies and installs `requirements.txt`, which is absent.

## Configuration and security

- `weatherdetector/settings.py` has `DEBUG = True`, an empty `ALLOWED_HOSTS`, and a hardcoded Django `SECRET_KEY`.
- The OpenWeatherMap key is hardcoded in `weather/views.py`; do not publish or reuse exposed keys.
- The weather API request uses HTTP rather than HTTPS.
- Django's CSRF middleware is enabled, and the form includes a CSRF token.
- The view has no explicit handling for missing/invalid cities or failed API responses.

## Development-only warning

This repository is a basic development example, not a production-ready deployment. Do not deploy it publicly with the current debug, host, secret-key, and API-key configuration. The included Docker and Qovery files do not remove these limitations; in particular, the Docker build also requires the missing `requirements.txt`.
