GitHub
------

If you are new to GitHub, this is a good place to start: 

https://guides.github.com/activities/hello-world/

Building the docs
-----------------

Once you have cloned the repository, you will need sphinx to compile the pages. The easiest way is to download anaconda, which is a package manager for python: 

https://www.continuum.io/downloads

Once you have downloaded it, you should be able to open a command window in the em folder and run:

```
make html
```

and have a local version of the website compile. It will be in the folder _build/html. The homepage is index.html. 

If you are have anaconda but are getting an error regarding the alabaster theme, try running

```
pip install --upgrade sphinx
```