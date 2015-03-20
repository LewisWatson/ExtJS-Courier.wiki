# ExtJS Courier Tutorial
This step by step tutorial will take you through to process of creating a simple MVC web application using Sencha Cmd and Ext JS 5.1.0-GPL

## Create a sencha directory (optional)
For simplicity we are going to create a directory called `Sencha` that will contain all Sencha Cmd, SDK's and workspaces.

    ~$ mkdir Sencha

_If you decide to skip this step then step then adapt any subsequent commands accordingly._

## Install Sencha Cmd
We will be using Sencha Cmd in order to speed up development by automating much of the development process.

Download and install Sencha Cmd from the [sencha website](http://www.sencha.com/products/sencha-cmd/). I am going to assume that the `sencha` command is on your systems path so can be called from anywhere.

If you install to your home directory then your Sencha directory will look something like this:

    ~/Sencha$ tree -d -L 2
    .
    ├── Cmd
        ├── 5.1.2.52

## Download ExtJS SDK
Sencha Cmd requires an SDK to work from which can also be downloaded from the sencha workplace. ExtJS is offered in a dual license of [commercial](http://www.sencha.com/products/extjs/) or an [Open Source GPL](http://www.sencha.com/products/extjs/details) one. Make sure you do your research and pick the appropriate license for you.

Unzip the folder into `~/Sencha/sdk`

    ~/Sencha$ tree -d -L 2
    .
    ├── Cmd
    │   ├── 5.1.2.52
    ├── sdk
        ├── ext-5.1.0-commerical
        └── ext-5.1.0-gpl

## Generate a Workspace

    ~/Sencha$ mkdir worksapces
    ~/Sencha$ cd workspaces

Generate a workspace. If using commercial version then adapt sdk path accordingly.

    ~/Sencha/workspaces$ sencha -sdk ../sdk/ext-5.1.0-gpl generate workspace ExtJS-Courier

Your Sencha directory should look something like this:

    ~/Sencha$ tree -d -L 2
    .
    ├── Cmd
    │   ├── 5.1.2.52
    ├── sdk
    │   ├── ext-5.1.0-commerical
    │   └── ext-5.1.0-gpl
    └── workspaces
        ├── ExtJS-Courier

## Generate Courier App

Change directory into `~/Sencha/workspaces`

    sencha -sdk ext generate app Courier courier

This will generate an empty application that we can then adapt to our needs. Its a fully operational app so we can compile it

    $ cd courier
    $ sencha app build

We can even start up a simple web server and view it

    $ cd ..
    $ sencha web start
    Sencha Cmd v5.1.2.52
    [INF] Mapping http://localhost:1841/ to ....
    [INF] ------------------------------------------------------------------
    [INF] Starting web server at : http://localhost:1841
    [INF] ------------------------------------------------------------------

You should find a development version of courier at <http://localhost:1841/courier/> and an optimised production version at <http://localhost:1841/build/production/Courier/>.

## Creating the Model

We are going to display some parcel data from the following JSON
    
