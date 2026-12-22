CakePHP 5.4.6 and 4.6.8 Released
================================

The CakePHP core team is happy to announce the immediate availability of
CakePHP 5.4.6. This is a maintenance release for the 5.4 branch that fixes
security issues, community reported issues, regressions. The security fixes
have also been released as 5.2.18, 5.3.10, and 4.6.8. Security advisories will
be published in the new year. Advisories will have CVE numbers
assigned in the future as GitHub processes their backlog of requests.

Bugfixes
--------

You can expect the following changes in 5.4.6. See the `changelog
<https://github.com/cakephp/cakephp/compare/5.4.5...5.4.6>`_ for every commit.

* Fix missing split package ``suggest`` composer annotations.
* Improved API docs.
* Fix ``accessibleFields`` not being correctly applied to belongsToMany associations.
* Added validation for rate limiter configuration validation.
* Added validation for header keys in HTTP and Mailer messages.
* Rate limiter now follows mocks set by ``DateTime::setTestNow()``.
* Fix ``Text::truncate()`` closing HTML elements incorrectly.
* Fix raw SQL aggregates in GROUP BY clauses of subquery strategy filters.
* Fix ``FormProtector`` incorrectly matching unlocked fields mid path.
* Fix quadratic time complexity in ``FormProtector`` parsing unlocked fields.
* Fix primary key being automatically added to queries when a computed field is added to a query that overlaps an association name.
* Fix potential ``TypeError`` in ``ServerRequest::clientIp()`` when reading incorrectly formed ``x-forwarded-for`` headers.
* Fixed multiple validator methods accepting a trailing newline.
* Fix ``TreeBehavior`` incorrectly changing tree columns when deleting multiple rows.
* Improve ``timeAgoInWords`` for year and month values.
* Fixed long line wrapping in ``Mailer\\Message``.
* Fix ``deleteMany()`` not rolling back when a record fails its ``beforeDelete`` callback.
* Improve phpunit assertions and remove dead code in tests.
* Improve cookie attributes handling for ``Secure`` and ``Path`` attributes.
* Fix transfer-encoding of multi-part email messages.
* Fix quoting of encoded words in email addresses.
* Fix how postgres schema reflection handles default values containing quotes and newlines.
* Fix schema reflection for MySQL, SQLite and Postgres for foreign keys with ``SET DEFAULT`` clauses.
* Fix schema reflection for multi-line default values and quoted booleans.
* ``Collection::takeLast()`` now preserves keys.
* ``Validation::ipOrRange()`` now rejects fractional values in CIDR ranges.

In 4.6.8 the following changes were made. See the `changelog <https://github.com/cakephp/cakephp/4.6.7..4.6.8>`_ for every commit.

* Fix ``accessibleFields`` not being correctly applied to belongsToMany associations.
* Fix potential ``TypeError`` in ``ServerRequest::clientIp()`` when reading incorrectly formed ``x-forwarded-for`` headers.
* Fix ``FormProtector`` incorrectly matching unlocked fields mid path.
* Fix quadratic time complexity in ``FormProtector`` parsing unlocked fields.

Contributors to 5.4.6
----------------------

Thank you to all the contributors that submitted a pull request:

* Abdul Malik Ikhsan
* ADmad
* Andrei Fedoseev
* Antoine Gaubil
* Asım Mirza Çiftler
* Dylan Pulver
* Jasper Smet
* Jay
* Kevin Pfeifer
* leameiners
* Mark Scherer
* Mark Story
* Mikkel Bonde Wiuff
* Mirko Pagliai
* Muhammad Abdullah
* Oezhan
* Ofri Peretz
* Tomas Votruba
* Val Bancer

As always, we would like to also thank all the contributors that opened issues,
or updated the documentation.

Release archives can be found at `github.com/cakephp/cakephp <https://github.com/cakephp/cakephp/releases>`_.

.. author:: markstory
.. categories:: release, news, security
.. tags:: release, news, security
