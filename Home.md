# Welcome to the ancistrus wiki!

## A brief explanation on how to understand and treat this repository.

### Look at the menu on the right for the wiki articles 
---------------------------------------------------------------------------------------->


Source compiling produces:

1. A **monolithic image firmware .img** with work packages installation included opkg itself (type `make` ).

2. The **original image firmware .img** without work additional packages and built in optimizations only (type `make orig`).

3. A set of **.ipk work packages** to `opkg install` singularly on running router (type `make ipk` ).

A quick way to start installing packages on running router is through the **[initialization script startup.sh](https://github.com/negan07/ancistrus/wiki/startup.sh)** .