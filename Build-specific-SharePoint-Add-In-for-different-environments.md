Using this approach different environments are considered at build time.

Pros:
* You could use existing Visual Studio tooling (Publishing profiles, web.config transformations, etc).

Cons:
* All environments need to be know during build time. Adding additional environments requires a new build.
* Could not make use of [Release Management](http://aka.ms/rmhelp).

## Setup

