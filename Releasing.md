# Get latest sources:

    git pull

# Change version in xpython/version.py:

    $ emacs xpython/version.py
    $ source xpython/version.py
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .

# Update ChangeLog:

    $ make ChangeLog

#  Update NEWS.md from ChangeLog. Then:

    $ emacs NEWS.md
    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

# Make sure pyenv is running and check newer versions

    $ admin-tools/check-newest-versions.sh

# Python before 3.6

    $ . ./admin-tools/setup-python-3.3.sh
    $ git merge master
    $ make check-full
    $ git push origin HEAD
    $ admin-tools/check-3.3-3.5-versions.sh
    $ . ./admin-tools/setup-python-3.1.sh
    $ git merge python-3.3
    $ make check-full
    $ git push origin HEAD
    $ make check-full
    $ admin-tools/check-3.1-3.2-versions.sh
    $ git push origin HEAD
    $ . ./admin-tools/setup-python-2.7.sh
    $ git merge python-3.1
    $ make check-full
    $ admin-tools/check-3.1-3.2-versions.sh
    $ git push origin HEAD
    
# Make packages and check

    $ admin-tools/make-dist.sh
    $ pyenv local 3.9.9
    $ twine check dist/x_python-$__version__*

# Check package on github

    $ $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
    $ pyenv local 3.8.6
    $ pip install -e git://github.com/rocky/xpython.git#egg=x-python
    $ xpython --version
    $ xpython src/xpython/__pycache__/__pkginfo__.cpython-38.pyc
    $ pip uninstall x-python
    $ popd

# Release on Github

Goto https://github.com/rocky/xpython/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

    $ pushd /tmp/gittest
    $ pip install -e git://github.com/rocky/xpython.git@$__version__#egg=x-python
    $ xpython --version
    $ xpython src/xpython/__pycache__/__pkginfo__.cpython-38.pyc
    $ pip uninstall x-python
    $ popd

# Pull tags:

    $ git pull --tags

# Upload to PyPI

    $ twine upload dist/x[-_]python-${__version__}*

Check on https://pypi.org/project/x=python/

# Move dist files to uploaded

    $ mv -v dist/x[-_]python-${__version__}* dist/uploaded

# Bump version to dev

In `xpython/version.py` bump number and add `.dev0`.
