## Checklist for PR

1. Existing tests pass (both Py2 & Py3)
2. pep8 --ignore=E402,E124,E128 --exclude=tests,south_migrations,migrations cities_light
3. Documentation reflects implementation (docstrings, README, docs). If English is a problem, add it in Russian as a comment to PR and add line numbers where it should be placed.
4. It works in a clean virtualenv
5. It is based on last version of parent branch (i.e. you should periodically do `git fetch yourlabs` then merge to spatial and rebase feature branches)
6. The feature should work on python3

## 