## Where this project can be used?

* User registration
* Shipping address selection
* City autocompletion (multilanguage)
* Geolocation (nearest city)
* SLUGs for page links

## High level goals

* Safe live server database update. Geonames is updated on daily basis, so it does not make sense to import it once. It should be possible to have FKs referencing country/region/city tables and be able to update the database as often as you want (and see what changed). Transactions (either all is ok, or everything is rolled back), dry-run mode, show what changed (added, changed, deleted), stable IDs, purge old records, safe handling of referenced FKs.
* Have data repeatability between different servers/environments (prod/staging/etc.). Fixtures.
* Be as close to upstream as possible, to simplify synchronization and merging.
* Have some written knowledge (documentation) about Geonames database format and import quirks.
* Have ability to override Geonames data (add, modify or ignore records).
* Have some sort of SLUG change control during updates, because SLUGs should be permanent.
* Changes which are not suitable for upstream should go to the "spatial" branch
* Workflow: send all new features via PRs to https://github.com/max-arnold/django-cities-light for code review. It is encouraged to rewrite PR history to make it more beautiful.
* README, docs and docstrings should reflect all the changes
* Unit test coverage should be improved (within reasonable amount of efforts)

## Checklist for PR

1. Existing tests pass (both Py2 & Py3)
2. pep8 --ignore=E402,E124,E128 --exclude=tests,south_migrations,migrations cities_light
3. Documentation reflects implementation (docstrings, README, docs). If English is a problem, add it in Russian as a comment to PR and add line numbers where it should be placed.
4. It works in a clean virtualenv
5. It is based on last version of parent branch (i.e. you should periodically do `git fetch yourlabs` then merge to spatial and rebase feature branches)
6. The feature should work on python3

## Things to investigate

During single import run there are cases when record is created and then owerwritten with another record with the same name. This either should be fixed or left for custom database patches.

## Useful links

Data format: http://download.geonames.org/export/dump/readme.txt
Feature codes: http://www.geonames.org/export/codes.html
Forums: http://forum.geonames.org/gforum/forums/show/6.page

Git Concepts for Mercurial users: https://www.mercurial-scm.org/wiki/GitConcepts
Github Git Cheat Sheet: https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf
Github Cheat Sheet: https://github.com/tiimgreen/github-cheat-sheet

### Polished commit history

http://blog.adamspiers.org/2015/03/24/why-and-how-to-correctly-amend-github-pull-requests/
http://codeinthehole.com/writing/pull-requests-and-other-good-practices-for-teams-using-github/
http://stackoverflow.com/a/15055649
https://julien.danjou.info/blog/2013/rant-about-github-pull-request-workflow-implementation


## Recommended settings

```
CITIES_LIGHT_INCLUDE_CITY_TYPES = [
    'PPL',    # populated place, a city, town, village, 69474, 29852, 14395
    'PPLA',   # seat of a first-order administrative division, 3481, 3481, 2341
    'PPLA2',  # seat of a second-order administrative division, 15796, 6476, 3457
    'PPLA3',  # seat of a third-order administrative division, 27278, 4996, 2215
    'PPLA4',  # seat of a fourth-order administrative division, 26591, 900, 151
    'PPLC',   # capital of a political entity, 242, 242, 242
    # 'PPLCH',  ## historical capital of a political entity, 0, 0, 0
    'PPLF',   # farm village, 6, 2, 1
    'PPLG',   # seat of government of a political entity, 14, 14, 14
    # 'PPLH',   ## a populated place that no longer exists, 6, 2, 2
    'PPLL',   # populated locality, 239, 82, 33
    # 'PPLQ',   ## abandoned populated place, 19, 6, 3
    'PPLR',   # religious populated place, 4,    2, 1
    'PPLS',   # populated places, 12, 6, 4
    # 'PPLW',   ## destroyed populated place, 1, 1, 1
    # 'PPLX',   ## section of populated place, 2338, 1310, 622
    'STLMT',  # israeli settlement, 1, 0, 0
]
```