1. Bump version in `quaternions/version.py`
2. Commit and `git tag`
3. Check that there are no leftover files (`git clean -i` or clean clone)
4. Generate `sdist` and `bdist_wheel`: `python setup.py sdist bdist_wheel`
5. Upload to test environment to see that everything works: `twine upload dist/* --repository-url https://test.pypi.org/legacy/`
6. If everything is correct, upload to production environment: `twine upload dist/* --repository-url https://pypi.org/legacy/`