2. Project documentation
Project overview
The app’s central feature is a city search for current weather. The form submits to Django, which requests data from OpenWeatherMap and renders the response. Weather data is not saved by the app. The root README.md contains only the project title, so it does not document additional goals or planned features. No planned features were identifiable in the inspected source.

Project structure
The Django app is nested under weather_detector-master/.

weather/views.py handles form submissions, the API request, and template rendering.
weather/urls.py maps the app’s root URL to the view.
weatherdetector/urls.py includes the app routes and Django admin route.
templates/index.html contains the search form and results display.
weatherdetector/settings.py configures Django, middleware, templates, and SQLite.
weather/models.py has no application models; weather/tests.py has no tests.
Dockerfile and .qovery.yml provide deployment-related configuration.
Technologies and their usage
Django handles routing, request processing, templates, and the standard admin/auth/session middleware setup. Python’s urllib.request makes the weather request, and json parses the response. SQLite is configured as Django’s database, but the weather feature has no models or database persistence. The template references Bootstrap and jQuery from CDNs; styling is inline, and the app contains no custom JavaScript. Docker and Qovery configuration are present, though the Dockerfile refers to a requirements.txt that is absent from the project files.

Application workflow
A GET to / renders the search page with no weather data. A POST reads the submitted city, requests current weather, extracts selected fields, and passes them with the city name to the template. The template displays the results when it receives a country code. /admin/ is also routed to Django’s admin.

Backend explanation
The index view in weather/views.py handles both GET and POST. On POST, it reads request.POST['city'], makes the external request, parses the JSON, and builds the template context. There is no app-specific model, persistence, authentication flow, or API error handling in the inspected code.

Frontend explanation
The single index.html template provides a city input, submit button, and conditional results. It includes a Django CSRF token and loads Bootstrap and jQuery from CDNs. The view passes the city back, but the template does not use it to repopulate the input.

Weather data handling and API integration
The backend calls OpenWeatherMap’s current-weather endpoint and displays the returned country, longitude/latitude, temperature, pressure, and humidity. The temperature is displayed with a k suffix; the code does not convert it to another unit. The API key is embedded directly in the view, and the request uses HTTP. The city value is concatenated into the URL; the code does not add URL encoding, a timeout, or handling for an invalid city or failed API request. No forecasts or historical weather are implemented.

Security and configuration
settings.py has DEBUG = True, an empty ALLOWED_HOSTS, and a hardcoded Django secret key. The API key is also hardcoded in the view. These settings are unsuitable for production and are not loaded from environment variables. Django’s CSRF middleware is enabled, and the form includes a CSRF token. The app’s outgoing weather request uses unencrypted HTTP.

Testing
weather/tests.py contains only Django’s empty test scaffold; no project-specific tests were found. I did not run tests, migrations, or database operations.