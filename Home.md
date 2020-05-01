Welcome to the KAMIStudio developer's wiki! 

KAMIStudio is a bio-curation environment for modelling cellular signalling implementing the KAMI framework. It is also a part of a larger Kappa project. See a short [tool paper](https://link.springer.com/chapter/10.1007/978-3-030-31304-3_20).

KAMIStudio is a web-based Python application built using the [Flask microframework](https://flask.palletsprojects.com/en/1.1.x/). Its backend uses the [ReGraph](https://github.com/Kappa-Dev/ReGraph) and [KAMI](https://github.com/Kappa-Dev/KAMI) Python libraries developed in the same project. The above-mentioned libraries use Neo4j database and, in addition, KAMIStudio itself uses MongoDB to store persistently some auxiliary data structures (rules, protein definitions, meta-data of corpora and models).

Its frontend uses [d3.js](https://d3js.org/) and [React](https://reactjs.org/) JavaScript frameworks. To debug the React-related functionality, you may consider using a browser plugin _react developer tools_.

KAMIStudio can be installed locally by following the installation instructions [here](https://github.com/Kappa-Dev/KAMIStudio/blob/master/README.md). These instructions allow the user to either install it manually or use a Docker container that can be built using the provided image. The latter option is preferable for the users that don't want to go through the tedious process of installing and configuring Neo4j and MongoDB.

A read-only demo is available at http://kamistudio.ens-lyon.fr/.


Here are some pages that may interest you:

* [Structure of the project](https://github.com/Kappa-Dev/KAMIStudio/wiki/Structure-of-the-project)
* [Dev installation and configuration](https://github.com/Kappa-Dev/KAMIStudio/wiki/Dev-installation-and-configuration)
* [Docker container](https://github.com/Kappa-Dev/KAMIStudio/wiki/Docker-container)
* [Read-only demo at ens-lyon.fr](https://github.com/Kappa-Dev/KAMIStudio/wiki/Read-only-demo-at-ens-lyon.fr)

## TODO
- Add a possibility to select seed genes when instantiating a new model (so that we can use only a subset of all protoforms).
- Add Kappa generation directly from a corpus (see `CorpusKappaGenerator` in `kami.exporters.kappa`).
- Add Kappa initial conditions to the interface (see `KappaInitialCondition` in `kami.exporters.kappa`, possibility to specify initial conditions by clicking on the nodes of the action graph, maybe similar to the way new protein definitions are added).
- Add Kappa observables to the interface (ass in the previous bullet point).
- Add an interfaces for making queries in KamiQL (see `kamiql` in the KAMI repository).
