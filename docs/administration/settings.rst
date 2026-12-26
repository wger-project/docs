.. _settings:

Settings
========

wger is configured via environment variables. In a Docker setup, these go in
your env file (typically extending ``prod.env``; see :doc:`/installation/docker`
for the override mechanism). For from-source installations, they go in
``/home/wger/wger.env`` (see :doc:`/installation/from-source`).

The reference ``prod.env`` in the docker repository contains commented
examples for every option and is the canonical source for what's available:
https://github.com/wger-project/docker/blob/master/config/prod.env

This page is the structured reference. For a few specialized topics like S3
storage, SSO via reverse proxy, monitoring, the relevant settings live on
their dedicated pages, linked below.

Required
--------

These should be set explicitly for any non-trivial deployment. Leaving the
defaults means new keys are generated on every restart, which invalidates
sessions and tokens.

``SECRET_KEY``
  Django's secret key, used for cryptographic signing (sessions, CSRF tokens,
  password reset links, etc.). Generate a random 50-character string::

      python -c "import secrets; print(secrets.token_urlsafe(50))"

``JWT_PRIVATE_KEY`` / ``JWT_PUBLIC_KEY``
  RSA keypair (RS256) shared by SimpleJWT, allauth.headless, and the PowerSync
  token endpoint. Use cases are separated by the JWT ``aud`` claim. Generate
  with::

      docker compose exec web ./manage.py generate-jwt-keys

  Paste the two output lines into your env file. Changing either value
  invalidates all existing access and refresh tokens; logged-in users will
  have to log in again.

``TIME_ZONE`` / ``TZ``
  Server timezone, e.g. ``Europe/Berlin``. See
  https://en.wikipedia.org/wiki/List_of_tz_database_time_zones

  Set this correctly before the first start and treat it as fixed afterwards.
  Since 2.7 users carry their own timezone once their app has reported it, but
  this value remains the fallback for everyone else. Changing it later shifts
  the training days of users without a reported timezone.

``SITE_URL``
  Default ``http://localhost``. Public base URL of your instance, no trailing
  slash. Used to build absolute links in outgoing emails.

CSRF and reverse proxy
----------------------

If you run wger behind a reverse proxy (recommended), Django needs to know
about your domain to accept form submissions. See :doc:`errors` if you run
into CSRF problems.

``CSRF_TRUSTED_ORIGINS``
  Comma-separated list of full URLs (with scheme, and port if non-default),
  e.g. ``https://wger.example.com,https://192.168.1.10:8080``.

``X_FORWARDED_PROTO_HEADER_SET``
  Default ``False``. If your proxy sets the ``X-Forwarded-Proto`` header,
  set this to ``True``. Read the security implications in
  `Django's docs <https://docs.djangoproject.com/en/dev/ref/settings/#secure-proxy-ssl-header>`_.

``USE_X_FORWARDED_HOST``
  Default ``False``. Set to ``True`` if your proxy sets the
  ``X-Forwarded-Host`` header and you need absolute URLs (e.g. the OAuth
  callback URLs for :ref:`social logins <social_auth>`) to be built with the
  public host name instead of the internal one. Only enable this if the proxy
  actually sets the header, see
  `Django's docs <https://docs.djangoproject.com/en/dev/ref/settings/#use-x-forwarded-host>`_.

``NUMBER_OF_PROXIES``
  Default ``1``. Number of proxies in front of the application. Used by
  Django REST Framework's request throttling to determine the real client IP.

URLs and media
--------------

``MEDIA_URL`` / ``STATIC_URL``
  Override the default ``/media/`` and ``/static/`` paths if you serve
  files from a different host (CDN, S3 see :doc:`storage`).

``WGER_PORT``
  Default ``8000``. Port gunicorn binds to inside the container. Rarely
  changed.

Application
-----------

``WGER_INSTANCE``
  Default ``https://wger.de``. Upstream wger instance to sync exercises and
  ingredients from.

``ALLOW_REGISTRATION``
  Default ``True``. Whether users can register accounts on their own.

``ALLOW_GUEST_USERS``
  Default ``True``. Whether the application offers guest user functionality.

``ALLOW_UPLOAD_VIDEOS``
  Default ``True``. Whether users can upload exercise videos.

``MIN_ACCOUNT_AGE_TO_TRUST``
  Default ``21`` (days). Users below this account age cannot contribute to
  exercises.

``WGER_SHOW_APP_STORE_LINKS``
  Default ``True``. Whether the footer and the landing page link to the mobile
  app stores.

``WGER_MAX_SESSION_LENGTH_HOURS``
  Default ``5`` (hours). How long a single workout session may last. The same
  value decides how long after its start a new entry still counts as part of an
  ongoing session instead of starting a new one. Raise it if your users regularly
  record very long activities such as hiking.

Database
--------

See :doc:`storage` for switching between Postgres and SQLite.

``PS_DATABASE_URI``
  Single connection string of the form ``postgres://user:password@host:port/dbname``
  (a SQLite URI such as ``sqlite:////path/to/database.sqlite`` works as well).
  Takes precedence over the ``DJANGO_DB_*`` variables below. Note that this
  variable is also used by the PowerSync service, which only supports Postgres.

``DJANGO_DB_ENGINE``
  Required unless ``PS_DATABASE_URI`` is set. Use
  ``django.db.backends.postgresql`` for Postgres or
  ``django.db.backends.sqlite3`` for SQLite.

``DJANGO_DB_DATABASE``
  Required unless ``PS_DATABASE_URI`` is set. Database name (Postgres) or full
  path to the SQLite file.

``DJANGO_DB_USER``, ``DJANGO_DB_PASSWORD``, ``DJANGO_DB_HOST``, ``DJANGO_DB_PORT``
  Postgres connection details. Ignored for SQLite. Not needed when
  ``PS_DATABASE_URI`` is set.

``DJANGO_PERFORM_MIGRATIONS``
  Default ``True``. Apply pending database migrations on container startup.

Cache (Redis)
-------------

``DJANGO_CACHE_BACKEND``
  Default ``django_redis.cache.RedisCache``.

``DJANGO_CACHE_LOCATION``
  Default ``redis://cache:6379/1``. Redis connection URL for the Django cache.

``DJANGO_CACHE_TIMEOUT``
  Default ``1296000`` seconds (15 days).

``DJANGO_CACHE_CLIENT_CLASS``
  Default ``django_redis.client.DefaultClient``.

``DJANGO_CACHE_CLIENT_PASSWORD``
  Optional. Redis password if your Redis is configured with one.

``DJANGO_CACHE_CLIENT_SSL_KEYFILE``, ``DJANGO_CACHE_CLIENT_SSL_CERTFILE``, ``DJANGO_CACHE_CLIENT_SSL_CERT_REQS``, ``DJANGO_CACHE_CLIENT_SSL_CHECK_HOSTNAME``
  Optional TLS settings for Redis connections.

Celery
------

Background task processing. See :doc:`/development/celery` for the worker
setup.

``USE_CELERY``
  Default ``True`` in the Docker setup (``False`` otherwise). Master switch, most
  ``SYNC_*_CELERY`` and ``CACHE_API_*_CELERY`` options require this. It also
  moves the sending of emails to the worker, see below.

``CELERY_BROKER``, ``CELERY_BACKEND``
  Default ``redis://cache:6379/2``. Redis URL for Celery's broker and
  result backend.

``CELERY_WORKER_CONCURRENCY``
  Default ``4``. Set to ``1`` if using SQLite (which doesn't tolerate
  concurrent writes well).

``CELERY_FLOWER_PASSWORD``
  Default ``adminadmin``. Password for the optional Celery Flower admin UI.

Data sync
---------

See :doc:`sync-data` for the operational context.

**On startup (synchronous, no Celery needed)**

``SYNC_EXERCISES_ON_STARTUP``
  Default ``False``. Sync the exercise database every time the application
  starts. Slows startup; runs synchronously.

``DOWNLOAD_EXERCISE_IMAGES_ON_STARTUP``, ``DOWNLOAD_EXERCISE_VIDEOS_ON_STARTUP``
  Default ``False``. Download exercise images / videos on startup.

``LOAD_ONLINE_FIXTURES_ON_STARTUP``
  Default ``False``. Load the base set of ingredients on startup, see
  :doc:`sync-data`. This happens on **every** start and overwrites ingredients
  with the same ID, so set it back to ``False`` after the first start.

**Periodic via Celery**

These tasks require ``USE_CELERY=True``. Each picks a random hour and minute
on Celery worker startup and keeps that schedule until the worker restarts,
so two instances won't hammer the upstream wger or Open Food Facts servers
at the same time.

``SYNC_EXERCISES_CELERY``, ``SYNC_EXERCISE_IMAGES_CELERY``, ``SYNC_EXERCISE_VIDEOS_CELERY``
  Default ``True`` in the Docker setup (``False`` otherwise). Run **weekly** on a
  random day of the week.

``CACHE_API_EXERCISES_CELERY``
  Default ``True`` in the Docker setup (``False`` otherwise). Periodically warms up
  the exercise API cache. Runs **weekly** on a random day.

``CACHE_API_EXERCISES_CELERY_FORCE_UPDATE``
  Default ``True``. Always rebuild the cache on each scheduled run, even if
  it looks current.

``SYNC_INGREDIENTS_CELERY``
  Default ``True`` in the Docker setup (``False`` otherwise). Downloads the full
  ingredient dataset as a bulk dump. Runs **monthly** on a random day of
  the month (1–28).

``SYNC_INGREDIENTS_DUMP_URL``
  Default points to the wger.de dump.

``EXPORT_INGREDIENTS_BULK_CELERY``
  Default ``False``. Generates the ingredient bulk dump that can be served
  to other instances. Runs on the **1st and 15th of every month**. Mainly
  used by the wger.de instance itself; you don't normally need to enable
  this.

``SYNC_OFF_DAILY_DELTA_CELERY``
  Default ``False``. Imports Open Food Facts' daily delta product updates.
  Runs **once a day** at a random time. Mainly
  used by the wger.de instance itself; you don't normally need to enable
  this.

``DOWNLOAD_INGREDIENTS_FROM``
  Default ``WGER`` (or ``None`` to disable). Where to fetch ingredient data
  from when scanning a barcode for an unknown product. Requires Celery.

**Always-on**

When ``USE_CELERY=True``, expired JWT refresh tokens are flushed from the
database **once a day** at a random time. There is no opt-out, without it
the token table grows monotonically.

Ingredient ranking statistics
-----------------------------

``UPDATE_INGREDIENT_STATS_CELERY``
  Default ``False``. Recomputes local ingredient usage statistics and ranking
  scores **weekly** on a random day of the week, at a random hour and minute.
  Requires ``USE_CELERY=True``, a configured Celery worker and Celery Beat.
  Apply the ``IngredientStats`` database migration before enabling this task.

The task processes ingredients in batches of 500 by default. It counts the
distinct users who logged an ingredient or have it in a nutrition plan, each
weighted by how recently they used it (the weight halves every 365 days).
Plans without an end date count at their most recent log activity, falling
back to the plan start. Ingredients used by fewer than two distinct users get
no statistics row. Repeated runs update existing rows, including removing
rows whose usage has dropped below that threshold.

The scoring formula is::

    score = ln(1 + min(weighted_users, 20)) + 0.35 * has_units + 0.10 * has_image

``weighted_users`` is the sum of the recency-weighted users, capped at 20 so a
few staples can't entrench themselves at the top. Weight units (e.g. portions)
weigh more than an image, since units make logging easier. Ingredients without
a statistics row score 0.

These statistics are shared across users of the local instance; they do not
represent an individual user's search history. Ingredient search orders
equally good matches by these scores; until statistics exist, the previous
ordering applies. Fuzzy matches stay ordered by similarity, so a popular but
poorly matching ingredient cannot jump ahead of a close typo match.

To refresh statistics immediately without a running Celery worker, use the
``update-ingredient-stats`` management command from the backend checkout
(see :doc:`commands`):

.. code-block:: bash

    uv run ./manage.py update-ingredient-stats

JWT authentication
------------------

``ACCESS_TOKEN_LIFETIME``
  Default ``10``, in **minutes**. Short-lived access token.

``REFRESH_TOKEN_LIFETIME``
  Default ``2880``, in **hours** (roughly 4 months). Long-lived
  refresh token. Mind the unit: it is hours, not days. Setting for example
  ``24`` logs users out of the app after just one day of not opening it.

For SSO via reverse proxy (``AUTH_PROXY_*``), see :doc:`auth_proxy`.

OAuth2 provider
---------------

``IDP_OIDC_PRIVATE_KEY``
  Signing key that lets wger act as an OAuth2 provider itself, so that other
  applications can let their users log in with their wger account. Unset by
  default, which leaves the feature switched off. See :doc:`oauth2_provider`
  for the setup.

Brute-force protection
----------------------

Powered by `django-axes <https://django-axes.readthedocs.io/>`_.

``AXES_ENABLED``
  Default ``True``.

``AXES_FAILURE_LIMIT``
  Default ``10``. Failed login attempts before lockout.

``AXES_COOLOFF_TIME``
  Default ``30`` (minutes). Lockout duration.

``AXES_HANDLER``
  Default ``axes.handlers.cache.AxesCacheHandler``.

``AXES_LOCKOUT_PARAMETERS``
  Default ``ip_address``. What to lock on (IP, username, etc.).

``AXES_IPWARE_PROXY_COUNT``, ``AXES_IPWARE_META_PRECEDENCE_ORDER``
  Advanced settings for IP detection behind proxies. See django-axes docs.

Captcha
-------

The registration and password reset forms can be protected with a captcha.
Both supported services load a script from their provider in the visitor's
browser, and wger checks the result with the provider, so the server needs to
reach it too.

``CAPTCHA_PROVIDER``
  Default ``none``. Which captcha the forms use: ``none``, ``recaptcha``
  (Google reCAPTCHA v3) or ``turnstile`` (Cloudflare Turnstile). If the keys of
  the selected provider are missing, ``manage.py check`` shows a warning.

``RECAPTCHA_PUBLIC_KEY``, ``RECAPTCHA_PRIVATE_KEY``
  Your keys from https://www.google.com/recaptcha/, needed for ``recaptcha``.

``RECAPTCHA_REQUIRED_SCORE``
  Default ``0.75``. The score (0 to 1) reCAPTCHA has to give a visitor. Lower
  values let more visitors through.

``TURNSTILE_SITE_KEY``, ``TURNSTILE_SECRET_KEY``
  Your keys from the Turnstile section of the Cloudflare dashboard, needed for
  ``turnstile``. Turnstile is free, add the hostname of your instance to the
  site key.

``USE_RECAPTCHA``
  Deprecated, use ``CAPTCHA_PROVIDER=recaptcha`` instead. ``manage.py check`` warns while
  it is set, it will be removed in a future release.

.. _email:

Email
-----

By default wger uses Django's console email backend (writes outgoing emails
to stdout). To use a real SMTP server:

``ENABLE_EMAIL``
  Default ``False``. Set to ``True`` to enable real email delivery.

``EMAIL_HOST``, ``EMAIL_PORT``
  SMTP server hostname and port (commonly ``587``).

``EMAIL_HOST_USER``, ``EMAIL_HOST_PASSWORD``
  SMTP credentials.

``EMAIL_USE_TLS``, ``EMAIL_USE_SSL``
  Default ``True`` and ``False``. Pick whichever your provider uses
  (typically TLS for port 587, SSL for port 465).

``FROM_EMAIL``
  Default ``wger Workout Manager <wger@example.com>``. The "From:" address
  on outgoing emails.

``DJANGO_ADMINS``
  Optional. ``Name,email@example.com`` to receive notifications about
  internal server errors. Requires a working email configuration.

With ``USE_CELERY=True`` the emails are handed to a background worker which
actually sends them. Note that this applies to all emails sent thorugh the systen,
such as registering, resetting a password, etc..

Also worth noting: ``manage.py sendtestemail`` only puts the message into the
queue, so it returns successfully even when the SMTP settings are wrong; the
result of the actual delivery is in the worker's log.

To verify your setup, run::

    python manage.py sendtestemail user@example.com

(In Docker: ``docker compose exec web python3 manage.py sendtestemail …``)

Logging
-------

``LOG_LEVEL_PYTHON``
  Default ``INFO``. Possible values: ``DEBUG``, ``INFO``, ``WARNING``,
  ``ERROR``, ``CRITICAL``.

``DJANGO_DEBUG``
  Default ``False``. **Never enable in production**, Django leaks internal
  details (stack traces, settings) on error pages.

Static files
------------

For S3-backed static and media files, see :doc:`storage`.

``DJANGO_COLLECTSTATIC_ON_STARTUP``
  Default ``True``. Run ``collectstatic`` on every container start. Set to
  ``False`` for faster startup if you call collectstatic manually.

``DJANGO_CLEAR_STATIC_FIRST``
  Default ``False``. Delete the static directory before re-collecting. Useful
  if stale files are causing problems after upgrades.

``COMPRESS_ENABLED``
  Optional. Enables django-compressor to bundle CSS/JS into single files.

Gunicorn
--------

``WGER_USE_GUNICORN``
  Default ``True`` in production, ``False`` in dev (uses Django's
  development server).

``GUNICORN_CMD_ARGS``
  Default ``--workers 3 --threads 2 --worker-class gthread --timeout 240``.
  A common starting point for worker count is ``(2 × $num_cores) + 1``.
  See https://docs.gunicorn.org/en/stable/settings.html

Monitoring
----------

``EXPOSE_PROMETHEUS_METRICS``
  Default ``False``. Expose Prometheus metrics endpoints. See :doc:`monitoring`.

Python-only settings
--------------------

Docker users can skip this section; everything common is exposed as an env
var above. If you maintain a custom settings module (see
:doc:`/development/backend`), there are two cache settings that can only be
set in Python via the ``WGER_SETTINGS`` dictionary:

.. code-block:: python

    WGER_SETTINGS['INGREDIENT_CACHE_TTL'] = 86400
    WGER_SETTINGS['ROUTINE_CACHE_TTL'] = 86400

``INGREDIENT_CACHE_TTL``
  Default ``604800`` (one week). How long ingredient list responses are cached.

``ROUTINE_CACHE_TTL``
  Default ``2419200`` (four weeks). How long routine list responses are cached.

.. _site-settings:

Site settings (Django sites framework)
--------------------------------------

Some wger features use Django's ``contrib.sites`` framework for the site
domain and name. The Docker entrypoint sets these from ``SITE_URL``
automatically via the ``set-site-url`` management command. For from-source
installations or to override manually, run::

    python manage.py set-site-url https://wger.example.com

Or, equivalently, through the Python shell::

    python manage.py shell
    >>> from django.contrib.sites.models import Site
    >>> site = Site.objects.get(pk=1)
    >>> site.domain = 'wger.example.com'
    >>> site.name = 'example.com wger Workout Manager'
    >>> site.save()

This assumes the default site ID of 1. If you use a different one, set it
in your settings module::

    SITE_ID = 2

Template customization
----------------------

If you run a public instance, you might want or need to customize a couple of
templates to match info and legal requirements:

* ``wger/software/templates/tos.html`` for your Terms of Service
* ``wger/core/templates/misc/about.html`` for your contact address or other
  legal information

With Docker, the simplest option is to mount your replacements over the
files inside the container via your ``docker-compose.override.yml``.

.. code-block:: yaml

    services:
      web:
        volumes:
          - ./my-tos.html:/home/wger/src/wger/software/templates/tos.html:ro
          - ./my-about.html:/home/wger/src/wger/core/templates/misc/about.html:ro

For other setups, these are standard Django templates. See `Django's docs on
overriding templates <https://docs.djangoproject.com/en/dev/howto/overriding-templates/>`_
for the general approach.
