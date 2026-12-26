Commands
========

Please note that the administration commands are intended e.g. to bootstrap/install
an application to a new system, while the management ones are made to administer a
running application (to e.g. delete guest users, send emails, etc.).

Administration Commands
-----------------------

Use the ``wger`` command to perform different administration and bootstrapping
tasks such as initialising the database. You can get a list of all available
commands by calling ``wger`` without any arguments as well as help on a specific
command with ``wger --help <command>``.

Here are some of the most important ones:

``bootstrap``
  This command bootstraps the application: it creates a settings file, initialises
  a SQLite database, loads all necessary fixtures for the application to work and
  creates a default administrator user. While it can also work with e.g. a PostgreSQL
  database, you will need to create it yourself. An already set up database is left
  untouched, so it is safe to run on every start (this is what the docker image does).
  If the database can't be reached, the command fails instead:

``create-or-reset-admin``
  Makes sure that the default administrator user exists. If you change the password,
  it is reset.

``load-fixtures``
  loads all fixture files with the default data. This data includes all data necessary
  for the application to work such as:
  * exercises, muscles, equipment
  * repetition and weight units
  * languages
  * permission groups
  * etc.

  Note that ingredients are not included and need to be installed separately with
  ``load-online-fixtures``.

``load-online-fixtures``
  Downloads a subset of ingredients, then installs them. To download all
  ingredients, use the manage.py command with the ``sync-ingredients-bulk``
  option (see below).


Management commands
-------------------

wger also implements a series of Django commands that perform different
management functions that are sometimes needed. Call them with
``python manage.py <command_name>``.

To retrieve a full list of available commands, call ``python manage.py`` without
any arguments and look under the app names (weight, nutrition, manager, core, exercises).
To get help on a specific command, call ``python manage.py <command_name> --help``.

Here are some of the most important ones:

``sync-ingredients-bulk``
  Options: `--set-mode=update|replace`

  Synchronizes the ingredient database from the default wger instance to the local
  installation. Ingredients that you added manually to the database are not touched.
  This command downloads a dump of the ingredient database from the default wger
  instance, imports the data and then deletes it. This is the recommended way to
  synchronize the ingredients. Setting the ``SYNC_INGREDIENTS_CELERY`` option uses
  Celery to perform the synchronization in the background in regular intervals.

``sync-ingredients[-async]``
  Same as ``sync-ingredients-bulk``, but instead of downloading a dump, it uses the API to
  retrieve the ingredients. This way is much slower, but is kept for backwards compatibility.
  The ``-async`` version will use Celery to perform the synchronization in the background.

``update-ingredient-stats``
  Options: `--batch-size` (default 500)

  Recomputes the ingredient usage statistics (``IngredientStats``) used to rank
  ingredient search results: equally good matches are ordered by their score,
  and until statistics exist the previous ordering applies. The command runs
  inline, so no Celery worker is needed. This is the manual counterpart to the
  weekly ``update_ingredient_stats_task`` Celery task.

``sync-exercises``
  synchronizes the exercise database from the default wger instance to the local
  installation. This will also update categories, equipment, languages, muscles
  and will delete entries that were removed on the remote server (this basically
  only applies to exercises that were submitted several times). Exercises that
  you added manually to the database are not touched.

``download-exercise-images``
  synchronizes the exercise images from the default wger instance to the local
  installation, does not overwrite existing images.

``download-exercise-videos``
  synchronizes the exercise videos from the default wger instance to the local
  installation, does not overwrite existing videos.

``import-off-products``
  Imports and updates products from the Open Food Facts database. You can select
  whether to use a local file with the full database dump, the daily delta
  updates or use a mongo database, see the help for more information. Note that
  this command is not intended to be used on a regular basis in local installations,
  in order to not put too much load on the Open Food Facts servers. To keep your
  database up-to-date, you can use the ``sync-ingredients-bulk`` management
  command.

``extract-i18n``
  Used for development only. Extracts strings from the database that need to be
  translated. See the :ref:`i18n` section for more information.

``dummy-generator-*``
  Use to generate dummy data for the different entry types. For more information
  see the :ref:`dummy_generator` section.


Celery
------

To list the currently scheduled tasks:

.. code-block:: bash

    celery -A wger inspect active

To to clear the currently waiting tasks:

.. code-block:: python

    from wger.celery_configuration import app
    app.control.purge()

For other possible commands, consult the
`celery documentation <https://docs.celeryq.dev/en/latest/reference/celery.app.control.html>`_.