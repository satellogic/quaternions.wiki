1. Register in https://pypi.org/account/register/
2. Bump version in `quaternions/version.py`
3. Commit and `git tag`
4. Check that there are no leftover files (`git clean -i` or clean clone)
5. Generate `sdist` and `bdist_wheel`: `python setup.py sdist bdist_wheel`
6. Upload to test environment to see that everything works: `twine upload dist/* --repository-url https://test.pypi.org/legacy/`
7. If everything is correct, upload to production environment: `twine upload dist/* --repository-url https://pypi.org/legacy/`

To add new owners/maintainers to the project, go to the legacy interface as explained in https://github.com/pypa/warehouse/issues/2394