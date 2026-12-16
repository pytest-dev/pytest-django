Getting started with pytest and pytest-django
=============================================

Introduction
------------

pytest and pytest-django are compatible with standard Django test suites and
Nose test suites. They should be able to pick up and run existing tests without
any or little configuration. This section describes how to get started quickly.

Talks, articles and blog posts
------------------------------

 * Talk from DjangoCon Europe 2014: `pytest: helps you write better Django apps, by Andreas Pelme <https://www.youtube.com/watch?v=aaArYVh6XSM>`_

 * Talk from EuroPython 2013: `Testing Django application with pytest, by Andreas Pelme <https://www.youtube.com/watch?v=aUf8Fkb7TaY>`_

 * Three part blog post tutorial (part 3 mentions Django integration): `pytest: no-boilerplate testing, by Daniel Greenfeld <https://daniel.feldroy.com/pytest-no-boilerplate-testing.html>`_

 * Blog post: `Django Projects to Django Apps: Converting the Unit Tests, by
   John Costa
   <https://johnmcostaiii.com/posts/2013-04-21-django-projects-to-django-apps-converting-the-unit-tests/>`_.

For general information and tutorials on pytest, see the `pytest tutorial page <https://pytest.org/en/stable/getting-started.html>`_.


Step 1: Installation
--------------------

pytest-django can be obtained directly from `PyPI
<https://pypi.python.org/pypi/pytest-django>`_, and can be installed with
``pip``:

.. code-block:: bash

    pip install pytest-django

Installing pytest-django will also automatically install the latest version of
pytest. ``pytest-django`` uses ``pytest``'s plugin system and can be used right away
after installation, there is nothing more to configure.

By default, pytest-django does not depend on Django. If you want to ensure your
Django version is compatible with the installed pytest-django version (lower
bound only), it's recommended to add the ``django`` `extra`_:

.. code-block:: bash

   pip install pytest-django[django]

.. _extra: https://packaging.python.org/en/latest/tutorials/installing-packages/#installing-extras

Step 2: Point pytest to your Django settings
--------------------------------------------

You need to tell pytest which Django settings should be used for test
runs. The easiest way to achieve this is to create a pytest configuration file
with this information.

Create a file called ``pytest.ini`` in your project root directory that
contains:

.. code-block:: ini

    [pytest]
    DJANGO_SETTINGS_MODULE = yourproject.settings

Another options for people that use ``pyproject.toml`` is add the following code:

.. code-block:: toml

    [tool.pytest.ini_options]
    DJANGO_SETTINGS_MODULE = "yourproject.settings"

You can also specify your Django settings by setting the
``DJANGO_SETTINGS_MODULE`` environment variable or specifying the
``--ds=yourproject.settings`` command line flag when running the tests.
See the full documentation on :ref:`configuring_django_settings`.

Optionally, also add the following line to the ``[pytest]`` section to
instruct pytest to collect tests in Django's default app layouts, too.
See the FAQ at :ref:`faq-tests-not-being-picked-up` for more infos.

.. code-block:: ini

    python_files = tests.py test_*.py *_tests.py

Step 3: Run your test suite
---------------------------

Tests are invoked directly with the ``pytest`` command, instead of ``manage.py
test``, that you might be used to:

.. code-block:: bash

    pytest

Do you have problems with pytest not finding your code? See the FAQ
:ref:`faq-import-error`.

Example: Testing Django's polls app
-----------------------------------

If you have finished `part 5 of the Django tutorial
<https://docs.djangoproject.com/en/stable/intro/tutorial05/>`_, you can keep
your existing ``TestCase`` classes and add these functions in
``polls/test_questions.py``. Use ``mysite.settings`` in step 2 if you followed
the tutorial's project layout.

First, check when a question counts as recent. The
``@pytest.mark.parametrize`` decorator runs the test once for each case.
Constructing a ``Question`` without saving it doesn't require database access.

.. code-block:: python

    from datetime import timedelta

    import pytest
    from django.urls import reverse
    from django.utils import timezone

    from polls.models import Question


    @pytest.mark.parametrize(
        "hours, expected", [(-48, False), (-1, True), (1, False)]
    )
    def test_recent_question(hours, expected):
        question = Question(pub_date=timezone.now() + timedelta(hours=hours))
        assert question.was_published_recently() is expected

Next, check that the index shows a published question but hides a future
one. This test saves questions and the view queries them, so it needs the
:func:`pytest.mark.django_db` mark. Request the :fixture:`client` fixture
as a function argument instead of using ``self.client``.

.. code-block:: python

    @pytest.mark.django_db
    def test_index_shows_only_published_questions(client):
        now = timezone.now()
        published = Question.objects.create(
            question_text="Tea or coffee?", pub_date=now - timedelta(days=1)
        )
        Question.objects.create(
            question_text="Milk or sugar?", pub_date=now + timedelta(days=1)
        )

        response = client.get(reverse("polls:index"))

        assert response.status_code == 200
        assert list(response.context["latest_question_list"]) == [published]

Run both examples from the directory containing ``manage.py``:

.. code-block:: bash

    pytest polls/test_questions.py

Next steps
----------

The :ref:`usage` section describes more ways to interact with your test suites.

pytest-django also provides some :ref:`helpers` to make it easier to write
Django tests.

Consult the `pytest documentation <https://pytest.org/>`_ for more information
on pytest itself.

Stuck? Need help?
-----------------

No problem, see the FAQ on :ref:`faq-getting-help` for information on how to
get help.
