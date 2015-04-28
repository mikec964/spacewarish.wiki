# Welcome to the spacewarish wiki!

Let's start with setting up our programming environment. The major features are:
* [brew](#brew): installs packages
* [virtualenv](#virtualenv): manages different groups of python modules
* [git](#git): version control
* [pygame](#pygame)

And a good guide to Python:
http://docs.python-guide.org/en/latest/

## Brew
Homebrew is a package manager.
  * http://docs.python-guide.org/en/latest/starting/install/osx/
  * Make yourself an Admin for the Brew install command
  * This installs pip for you
  * Also use `brew install python3`
  * `brew list` to see packages
  * `brew update` to update brew and its formulae
  * `brew upgrade` to upgrade all packages, `brew upgrade $FORMULA` to upgrade a specific formula

## Virtualenv
[Install Pip, Virtualenv, and Virtualenvwrapper](http://jamie.curle.io/blog/installing-pip-virtualenv-and-virtualenvwrapper-on-os-x/):

(Skip the Pip part, it's already been installed by Brew.)

VirtualEnv creates a sandbox for each project where you can have a unique set of libraries. Here's a [Primer on virtualenv](http://iamzed.com/2009/05/07/a-primer-on-virtualenv/). 

In Python 3.3, it's being replaced by [venv](https://docs.python.org/3.4/library/venv.html).

2. Install virtualenv with `sudo pip -U install virtualenv`
3. Install virtualenvwrapper with `sudo pip install -U virtualenvwrapper`
  1. cd $HOME
  2. mkdir .virtualenvs
4. Add `source /usr/local/bin/virtualenvwrapper.sh` to ~/.bash_rc.
5. You might want to create a virtualenv for Hadoop and one for Pygame, for example.
  1. Check out the instructions for [virtualenvwrapper](http://virtualenvwrapper.readthedocs.org/en/latest/)
  2. And some [usage tips with autoenv](http://www.sitepoint.com/virtual-environments-python-made-easy/)
  3. `mkvirtualenv bigdata`
    1. `mkvirtualenv -p /usr/local/bin/python bigdata` will use the brew installed python
    2. `mkvirtualenv -p /usr/local/bin/python3 bigdata` will use the brew installed python3
  4. `lssitepackages`
  5. `mkvirtualenv -p /usr/local/bin/python pygames279`
  6. `ls $WORKON_HOME`
  7. `workon bigdata`
  8. If needed, you can turn it off with `deactivate`.
  9. If needed, you can remove a virtualenv with something like `rmvirtualenv pygames`.

## Git
You can download git from http://git-scm.com/downloads.

You can update to the latest rev with `git clone https://github.com/git/git`.

## Pygame
When creating the virtualenv, use the -p option to set the correct version of Python.

* brew install sdl sdl_image sdl_mixer sdl_ttf smpeg portmidi
* workon pygames279
* pip install -U mercurial
* sudo pip install hg+http://bitbucket.org/pygame/pygame

```
Robin:python(0) mikec$ python
Python 2.7.9 (default, Apr 27 2015, 22:36:23) 
[GCC 4.2.1 Compatible Apple LLVM 4.2 (clang-425.0.28)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import pygame
>>> 
Robin:python(0) mikec$ workon pygames
(pygames)Robin:python(0) mikec$ python
Python 2.7.1 (r271:86832, Jul 31 2011, 19:30:53) 
[GCC 4.2.1 (Based on Apple Inc. build 5658) (LLVM build 2335.15.00)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import pygame
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: No module named pygame
>>> ^D
```