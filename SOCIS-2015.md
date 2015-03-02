# Table of Contents:

1. [Introduction](#introduction)
1. [First steps and guidelines](#first-steps-and-guidelines)
1. [Project ideas](#project-ideas)
 1. [PyKEP: Precise solar system ephemerides and Solar Electric Propulsion - difficulty 3/5](#1-pykep-precise-solar-system-ephemerides-and-solar-electric-propulsion---difficulty-35)
 1. [PaGMO code reusability improvement](#2-pagmo-code-reusability-improvement---difficulty-45)
 1. [BBOB testbed implementation](#3-bbob-testbed-implementation---difficulty-35)
 1. [Asynchronous communication layer (ØMQ) for the asynchronous island model](#4-asynchronous-communication-layer-%C3%98mq-for-the-asynchronous-island-model---difficulty-45)
 1. [Propose your own project](#5-propose-your-own-project---difficulty-5)

# Introduction

This the Summer of Code in Space (SOCIS) 2015 ideas page for the PaGMO & PyKEP mentoring organization. In the following chapters we will provide you with all the necessary information to get familiar with PaGMO and PyKEP and get started on your project.

# First steps and guidelines:

In the remainder of this document you will see three names occurring quite often:

* [PaGMO](http://esa.github.io/pagmo/) - The core C++ codebase providing all the optimization features
* [PyGMO](http://esa.github.io/pygmo/) - Interface exposing most of the PaGMO C++ functionality to Python
* [PyKEP](https://esa.github.io/pykep/) - The astrodynamics scientific library providing basic tools for space mechanics research

In order to get started, we suggest first installing PyKEP, using this tutorial: [https://esa.github.io/pykep/installation.html](https://esa.github.io/pykep/installation.html)), and then PaGMO, along with its Python interface: [https://esa.github.io/pygmo/install.html](https://esa.github.io/pygmo/install.html).

In order to get familiar with the general features of the software, we suggest following this quick-start guide, which covers the main features of both packages: [https://esa.github.io/pygmo/quickstart.html](https://esa.github.io/pygmo/quickstart.html).

If you find any problems with running PaGMO/PyKEP on your local machine or if you think you're ready and would like to get started on a project contact of our [mentors](mentors) directly or chat to us at our [gitter](https://gitter.im/esa/pagmo/gsoc2015) channel.
**We find from experience that the interaction with the PaGMO/PyKEP community before, during and after the actual project duration is one of the key element of success for all projects!**

# Project ideas
In this section we propose several project ideas, which we think would benefit PaGMO/PyKEP the most. When defining the project we made sure that no additional background is required for carrying out the project, but software engineering and C++/Python programming skills. The mentors are all qualified scientific programmers/researchers competent on the scientific part of the project. They are willing to bring people into the science of optimization, evolutionary computation and celestial mechanics, doing their best to make PaGMO/PyKEP programming a rewarding experience also from the scientific point of view.

## 1. PyKEP: Precise solar system ephemerides and Solar Electric Propulsion - difficulty 3/5
![](http://www.esa.int/gsp/ACT/images/core/mad_banner.jpg)

PaGMO and PyKEP, although maintained as separate packages, are developed concurrently by the same team of developers with the shared goal in mind: pushing the frontier of the evolutionary approaches in the aerospace engineering and spacecraft mission planning. Although PaGMO is the main *tool* in this composition, PyKEP plays an important role in problems definition and celestial mechanics computations.
The goal of this project is enriching PyKEP with the possibility to:

* Use JPL DE405 ephemerides for solar system planets
* Use some other type of ephemerides for Jupiter and Saturn moons
* Introduce the possibility to have the spacecraft low-thrust as a function of solar distance and time as to be able to model Solar Electric Propulsion (at the moment only Nuclear Electric Propulsion is allowed)

Although the knowledge of celestial mechanics would be a valuable asset, it is not necessary as long as the student is willing to get familiar with the basic concepts through the help of the mentor. 

**Implementation Details**: 

For the first part of the project we would like to have  a simple interface such as:

```Python
from PyKEP import *
pl = planet_de405(name = "jupiter", ...) # here planet_de405 object derives from  planet and re-implements the eph method
r,v = pl.eph(epoch(5700,"mjd2000")) # here the actual computations are made
```

And similar for the Jupiter/Saturn moons. All needed external files (to contain the binary ephemerides) will have to be downloaded by the user prior to the use of these calls and check for integrity at run-time.

For the second part of the project we will need to rethink the spacecraft class, adding an engine class that describes the propulsion characteristics (i.e. the time and distance dependence of the thrust). This would, in turn, have to feedback into the leg class without impacting the efficiency in case the thrust law is simple (as in the current case).

**Required programming skills**: C++, Python, boost-python

**Skills that help**: Knowledge of Newtonian and space flight mechanics.

**Mentors**: [Mentors#Dario](https://github.com/esa/pagmo/wiki/Mentors#dario-izzo), [Mentors#Luís](https://github.com/esa/pagmo/wiki/Mentors#lu%C3%ADs-f-sim%C3%B5es)

##4. Asynchronous communication layer (ØMQ) for the asynchronous island model - difficulty 4/5 

<!-- LINK WITH THE SOURCE OF THE IMAGE BELOW: https://www.overleaf.com/2278833khqbmt -->
<img src="http://i.imgur.com/ne9bo9K.jpg" width=400px />

PaGMO provides powerful parallelization built around the generalized island-model paradigm ("optimization in an archipelago of islands"). The optimization algorithms are automatically parallelized (asynchronously, coarse-grained approach) thus making efficient use of todays multi/many-core architectures. Islands may run in complete isolation in parallel but once candidate solutions start to migrate between islands the optimization process is speed up.
The current implementation of the island model in PaGMO is mainly based on the two classes island_base and archipelago. The island_base class is a polymorphic class that takes care of starting computational tasks. Currently three tpyes of islands are available. A POSIX type of island (spawning a thread), a python type of island (spawning a process), and an MPI island.

This project will make use of a modern approach, namely ØMQ, an asynchronous communication layer that it very "light-weight" to define a new type of island (the ØMQ island) able to communicate to similar islands (anywhere in the network) and exchange information (regardless of their belonging or not to an archipelago object). This would allow an easy access to grid-computing architectures where different machines could be running isolated ØMQ island (on the same "topic") or have them embedded in some local archipelago and still have communication (migration) happening via the network.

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

**Mentors**: [Mentors#Daniel](https://github.com/esa/pagmo/wiki/Mentors#daniel-hennes), [Mentors#Dario](https://github.com/esa/pagmo/wiki/Mentors#dario-izzo)

##5. Propose your own project! - difficulty ?/5
<img align="left" src="http://i.imgur.com/7nGomsZ.jpg"> Do you have an idea on how to improve PaGMO/PyKEP ? - Share it with us!

Since PaGMO/PyKEP packages were of scientific and exploratory nature from the very beginning, we are always looking forward to enhancing it with new optimization algorithms, data visualization techniques or a new paradigm for more efficient computation and parallelism. We find that students are often the most motivated when they can pursue their own idea. Even if you don't have any concrete ideas but an expertise in some branch of computer science or software development, feel free to contact us and we might forge an idea for a possible project together. In that case, the sooner you contact us the better, as we need to make sure we will be able to find the mentor for the project.