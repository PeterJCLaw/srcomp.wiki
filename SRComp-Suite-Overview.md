
# SRComp

_SRComp_ is the family of [competition software](https://studentrobotics.org/trac/wiki/Competition/Software) originally created for the [SR2014](https://studentrobotics.org/trac/wiki/2014) competition, and subsequently improved and used in the [SR2015](https://studentrobotics.org/trac/wiki/2015) and [SR2016](https://studentrobotics.org/trac/wiki/2016) competitions.
The name also refers to the core python APIs and repo which contain most of the logic.
It is the fifth attempt to create such software.

SRComp is highly modular, with each of its components addressing a specific need and occupying its own git repository.

Information about the competition is stored in a _compstate_ repo.
This includes all the core data about the competition, from when the matches are to what the scores of a given match were.
See the [dummy-comp](https://studentrobotics.org/cgit/comp/dummy-comp.git) repo for an example.

The following the main components of the system.
For further details on each of them, see their respective READMEs.

Issues with any part of the system are reported on this trac instance, using the [suite" SRComp suite](https://www.studentrobotics.org/trac/query/"status=!closed&component=SRComp) component.

## Deployment

When deployed (via the [comp-api](https://studentrobotics.org/cgit/server/puppet.git/tree/modules/www/manifests/comp-api.pp) puppet manifest), SRComp HTTP is run as a WSGI module within apache.
This presents the world with a consistent REST interface to the available data.

This deployment requires a local clone of the state repo, which is configured (by the same puppet manifest) to automatically pull down changes from its canonical remote.
While this updates the content of the state repo, it does not cause SRComp HTTP to actually reload the data (which is cached for sanity).

The HTTP layer will instead only reload its data when the modification time of the `.update-pls` file within root of the state repo.
Typically this is changed by manually `touch`ing the file.

Details of the deployment for the 2016 competition can be found at [2016/SRCompDeployment](https://studentrobotics.org/trac/wiki/2016/SRCompDeployment).

### SRComp Puppet

[srcomp-puppet.git](https://studentrobotics.org/cgit/comp/srcomp-puppet.git) provides a puppet configuration suitable for creating the central "compbox" at the competition.
A `Vagrantfile` is provided to simplify both development and deployment.

### SRComp Kiosk

[srcomp-kiosk.git](https://studentrobotics.org/cgit/comp/srcomp-kiosk.git) provides a puppet configuration suitable for provisioning any of the Raspberry Pi based screens at the competition.
See the [INSTALL.md](https://studentrobotics.org/cgit/comp/srcomp-kiosk.git/tree/INSTALL.md) file for setup instructions, including how to bootstrap the Pis.

## SRComp (core)

[!["Build](https://travis-ci.org/PeterJCLaw/srcomp.png?branch=master)](https://travis-ci.org/PeterJCLaw/srcomp)
[!["Docs](https://readthedocs.org/projects/srcomp/badge/?version=latest)](https://srcomp.readthedocs.io/)
[srcomp.git](https://studentrobotics.org/cgit/comp/srcomp.git)

This repository provides a Python API to accessing information about the state of the competition.
It also includes some utilities for operating on compstate repos.

Python clients should submodule this repo and then import it.
```python
from srcomp import SRComp
comp = SRComp('/path/to/compstate')
```

## SRComp HTTP

[!["Build](https://travis-ci.org/PeterJCLaw/srcomp-http.png?branch=master)](https://travis-ci.org/PeterJCLaw/srcomp-http)
[!["Docs](https://readthedocs.org/projects/srcomp-http/badge/?version=latest)](https://srcomp-http.readthedocs.io/)
[srcomp-http.git](https://studentrobotics.org/cgit/comp/srcomp-http.git)

This repository provides a JSON API to accessing information about the state of the competition.
It is a lightweight [http://flask.pocoo.org/ Flask] application which wraps the SRComp core.

Most clients are expected to use this to get their information about the competition.

## SRComp Dev

[srcomp-dev.git](https://studentrobotics.org/cgit/comp/srcomp-dev.git) provides a development wrapper around the above HTTP application as well as including most of http clients via submodules.

## SRComp CLI

[srcomp-cli.git](https://studentrobotics.org/cgit/comp/srcomp-cli.git) provides a collection of command-line tools for operating on or showing data from compstate repos.

## SRWeb pages

[srweb.git](https://studentrobotics.org/cgit/srweb.git)

To display information about the competition state to competitors and the general public over the competition weekend, there are a number of special pages on the website.

These are primarily present in the [comp](https://studentrobotics.org/cgit/srweb.git/tree/content/en/comp) folder, but there are also some modifications to the front page.

Both of these are implemented as interactive [https://angularjs.org/ AngularJS] single-page applications on top of the HTTP API.

The modifications to the front page are enabled by setting the [COMPETITION_MODE](https://studentrobotics.org/cgit/srweb.git/tree/config.inc.php#n38) constant, which should be done in your [local.config.inc.php](https://studentrobotics.org/cgit/srweb.git/tree/config.inc.php#n5).

## SRComp Stream

[srcomp-stream.git](https://studentrobotics.org/cgit/comp/srcomp-stream.git)

A node.js service which polls the HTTP API for changes and issues events based on any detected.

## SRComp Screens

[srcomp-screens.git](https://studentrobotics.org/cgit/comp/srcomp-screens.git)

This repository contains the following screens:

 * The `arena.html` screens go in the four corners of the arena and display the current match information.
 * The `outside.html` screens go around the competition venue and display 4 rotating pieces of information: Knockout diagram, Leaderboard, Match Schedule and Scores.
 * The `shepherding.html` screen is used by the shepherds and contains information about the current and upcoming matches so the teams can be located in time. This replaced the previous [srcomp-shepherding.git](https://studentrobotics.org/cgit/srcomp-shepherding.git) in 2015.
 * The `staging.html` screen is used by the shepherds and contains information about the current and upcoming matches so the teams can be placed in the right arenas.

These are implemented using a lightweight [SR JavaScript library](https://studentrobotics.org/cgit/comp/srcomp-screens.git/tree/scripts/srobo.js) which interfaces with the HTTP API.
