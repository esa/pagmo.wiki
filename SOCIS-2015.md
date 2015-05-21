# Table of Contents:

1. [Introduction](#introduction)
1. [First steps and guidelines](#first-steps-and-guidelines)
1. [Project ideas](#project-ideas)
 1. [PyKEP: Precise solar system ephemerides and Solar Electric Propulsion - difficulty 3/5](#1-pykep-precise-solar-system-ephemerides-and-solar-electric-propulsion---difficulty-35)
 1. [Asynchronous communication layer (ØMQ) for the asynchronous island model](#4-asynchronous-communication-layer-%C3%98mq-for-the-asynchronous-island-model---difficulty-45)

# Accepted Projects
The selected project for the SOCIS 2015 program is:

| Project                                          | Student                                                        | Mentors                                             
| ------------------------------------------------ | -------------------------------------------------------------- | --------------------------------------------------- 
| Precise ephemerides and Solar Electric Propulsion                    | Tuomas Turpeinen        | Dario Izzo            
           
# Introduction

This the Summer of Code in Space (SOCIS) 2015 ideas page for the PaGMO & PyKEP mentoring organization. In the following chapters we will provide you with all the necessary information to get familiar with PaGMO and PyKEP and get started on your project.

# First steps and guidelines:

## Installation
In the remainder of this document you will see three names occurring quite often:

* [PaGMO](http://esa.github.io/pagmo/) - The core C++ codebase providing all the optimization features
* [PyGMO](http://esa.github.io/pygmo/) - Interface exposing most of the PaGMO C++ functionality to Python
* [PyKEP](https://esa.github.io/pykep/) - The astrodynamics scientific library providing basic tools for space mechanics research

In order to get started, we suggest first installing PyKEP, using this tutorial: [https://esa.github.io/pykep/installation.html](https://esa.github.io/pykep/installation.html)), and then PaGMO, along with its Python interface: [https://esa.github.io/pygmo/install.html](https://esa.github.io/pygmo/install.html).

In order to get familiar with the general features of the software, we suggest following this quick-start guide, which covers the main features of both packages: [https://esa.github.io/pygmo/quickstart.html](https://esa.github.io/pygmo/quickstart.html).

## Contact us
If you find any problems with running PaGMO/PyKEP on your local machine please contact us on our corresponding gitter channels:
* [PyKEP gitter channel](https://gitter.im/esa/pykep)
* [PaGMO/PyGMO gitter channel](https://gitter.im/esa/pagmo)

If you think you're ready and would like to get started on a project contact us on our dedicated [SOCIS gitter channel](https://gitter.im/esa/pagmo/socis2015), or contact one of our [mentors](mentors).
**We find from experience that the interaction with the PaGMO/PyKEP community before, during and after the actual project duration is one of the key element of success for all projects!**

## Contribution before student application period

If you feel comfortable with the codebase, and feel like providing small contribution to PaGMO (+ convince us about your coding skills :wink: ) we suggest investigating and closing some of the small PaGMO issues tagged [beginner](https://github.com/esa/pagmo/labels/beginner)


# Project ideas
In this section we propose several project ideas, which we think would benefit PaGMO/PyKEP the most. When defining the project we made sure that no additional background is required for carrying out the project, but software engineering and C++/Python programming skills. The mentors are all qualified scientific programmers/researchers competent on the scientific part of the project. They are willing to bring people into the science of optimization, evolutionary computation and celestial mechanics, doing their best to make PaGMO/PyKEP programming a rewarding experience also from the scientific point of view.

## 1. PyKEP: Precise solar system ephemerides and Solar Electric Propulsion - difficulty 3/5
![](http://www.esa.int/gsp/ACT/images/core/mad_banner.jpg)

PaGMO and PyKEP, although maintained as separate packages, are developed concurrently by the same team of developers with the shared goal in mind: pushing the frontier of the evolutionary approaches in the aerospace engineering and spacecraft mission planning. Although PaGMO is the main *tool* in this composition, PyKEP plays an important role in problems definition and celestial mechanics computations.
The goal of this project is enriching PyKEP with the possibility to:

* Use JPL DE ephemerides (e.g. DE430) for solar system planets and moons. This should be using some wrapper around the SPICE toolkit (http://naif.jpl.nasa.gov/naif/toolkit.html)
* Introduce the possibility to have the spacecraft low-thrust as a function of solar distance and time as to be able to model Solar Electric Propulsion (at the moment only Nuclear Electric Propulsion is allowed) in the Sims-Flanagan model (both impulsive and continuous thrust)

Although the knowledge of celestial mechanics is a valuable asset, it is not necessary as long as the student is willing to get familiar with the basic concepts through the help of the mentor. 

**Implementation Details**: 

For the first part of the project we would like to have  a simple interface such as:

```Python
from PyKEP import *
pl = planet_spice(name = "jupiter", observer = 'ssb', eph_file='./eph/de430.bin', ref ='J2000') # here planet_spice object derives from  planet and re-implements the eph method
r,v = pl.eph(epoch(5700,"mjd2000")) # here the actual computations are made
```

All needed external files (to contain the binary ephemerides) will have to be downloaded by the user prior to the use of these calls and check for integrity at run-time. PyKEP could also offer as an utility to convert ASCII ephemerdies to binaries (optional)

For the second part of the project we will need to re-think the spacecraft class, adding an engine class that describes the propulsion characteristics (i.e. the time and distance dependence of the thrust). This would, in turn, have to feedback into the leg class without impacting its current efficiency. Essentially this paper would be a good starting point for the student to look into the issue from a physics point of view. (https://engineering.purdue.edu/people/james.m.longuski.1/JournalArticles/2003/DesignandOptimizationofLow-ThrustTrajectorieswithGravityAssists.pdf)

**Required programming skills**: C++, Python, boost-python

**Skills that help**: Knowledge of Newtonian and space flight mechanics.

**Mentors**: [Mentors#Dario](https://github.com/esa/pagmo/wiki/Mentors#dario-izzo), [Mentors#ChitHongYam](https://github.com/esa/pagmo/wiki/Mentors#chit-hong-yam)

##2. Asynchronous communication layer (ØMQ) for the asynchronous island model - difficulty 4/5 

<!-- LINK WITH THE SOURCE OF THE IMAGE BELOW: https://www.overleaf.com/2278833khqbmt -->
<img src="http://i.imgur.com/ne9bo9K.jpg" width=400px />

PaGMO provides powerful parallelization built around the generalized island-model paradigm ("optimization in an archipelago of islands"). The optimization algorithms are automatically parallelized (asynchronously, coarse-grained approach) thus making efficient use of todays multi/many-core architectures. Islands may run in complete isolation in parallel but once candidate solutions start to migrate between islands the optimization process is speed up.
The current implementation of the island model in PaGMO is mainly based on the two classes island_base and archipelago. The island_base class is a polymorphic class that takes care of starting computational tasks. Currently three tpyes of islands are available. A POSIX type of island (spawning a thread), a python type of island (spawning a process), and an MPI island.

This project will make use of a modern approach, namely ØMQ, an asynchronous communication layer that is very "light-weight" to define a new type of island (the ØMQ island) able to communicate to similar islands (anywhere in the network) and exchange information (regardless of their belonging or not to an archipelago object). This would allow an easy access to grid-computing architectures where different machines could be running isolated ØMQ island (on the same "topic") or have them embedded in some local archipelago and still have communication (migration) happening via the network.

**Implementation Details**: 

We target a completely broker-less, peer-to-peer, asynchronous message passing solution for migration of solutions between islands. 

Computer 1:
```Python
isl = island_zeromq(algo, prob, 20, topic="cool_stuff")
isl.evolve(100)
```

... in the meantime, somewhere else ....

Computer 2:
```Python
isl = island_zeromq(algo, prob, 20, topic="cool_stuff")
isl.evolve(100)
```

In this setup the two islands would be exchanging individuals as they are subscribed to and talk on the same topic (and only in case the exchange makes sense, i.e., same problem dimensions). The island_zeromq could also, on one or both computers, be embedded into a local archipelago containing other (non-ØMQ) islands. Here is an example of a more complex setup, connecting three local archipelagos (I, J, K) with three ØMQ connections (dashed edges): 

<img src="http://i.imgur.com/zQvDefl.png" width=400px/>


**Required programming skills**: C++, Python

**Skills that help**: Knowledge of ØMQ ([zeromq](http://zeromq.org/)) and [Redis](http://redis.org/),  experience with parallel computing

**Mentors**: [Mentors#Daniel](https://github.com/esa/pagmo/wiki/Mentors#daniel-hennes), [Mentors#Dario](https://github.com/esa/pagmo/wiki/Mentors#dario-izzo), [Mentors#Krzysztof](https://github.com/esa/pagmo/wiki/Mentors#krzysztof-nowak)