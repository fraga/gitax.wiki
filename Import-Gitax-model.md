## Introduction

Objective of this section is to instruct how to install Gitax model after git and libgit2sharp dll's has been copied to the Dynamics AX 2012 client bin folder.

## Download the latest release

Download the latest Gitax model released [here](https://github.com/fraga/gitax/releases/latest)

## Install the model

Open Dynamics AX 2012 Management shell command line and use axutil to install the model:

```
> axutil import /filename:<downloadedfile.axmodel>
```
Note: Replace the <downloadedfile.axmodel> with the file you have downloaded from the releases link.


## Compile CIL

Open Dynamics AX 2012 client and recompile the CIL