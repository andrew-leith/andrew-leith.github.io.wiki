Frequently Asked Questions
==========================

## How can one use Sphinx to generate structured HTML for a Github Pages page when directories beginning with an underscore are ignored?

An empty file called ".nojekyll" must be placed in the root directory of the Pages page's repository.  If Pages is configured to use the /docs/ folder of a project as its repository, for example, '.nojekyll' must go in that directory and not in the root directory of the project itself.

## When running RStudio on Windows, it is impossible to install R packages, giving an error each time.  What can be done to allow the installation of packages?

To install R packages on Windows using RStudio, it is necessary to run RStudio as an administrator (right click the icon and select 'Run as administrator').

## R (3.4.2) package installations fail catastrophically within an OSX conda environment

For some reason, R's conda recipe does not include necessary compilers as part of its run dependency list. 
 Thus, before opening R, run:
```
conda install clangxx_osx-64
```

This one additional command should prevent the entire cascade of errors that results, which is only so long because it is a monotonically increasing number of unmet dependency errors.

## Conda recipe version specification

To specify a version greater than or equal to a specific release, use the syntax (e.g.):

```
    - ncurses >=5.9                 # [not win]
```

with a space before but not after the inequality.  A space after the inequality will result in the expression being unrecognized and the build consequently failing.

## How does one implement Google Analytics in a Sphinx-generated Github Pages page (i.e. Jekyll disabled)?

In the '_templates' subdirectory of the source directory, create a file entitled 'layout.html' and include the following code:

```
{% extends "!layout.html" %} 
{% block extrahead %} 
[Script pasted from the Google Analytics dashboard]
{% endblock %}
```