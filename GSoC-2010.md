## Acceptance 

[**Google accepts PaGMO in GSoC 2010!**](http://www.esa.int/gsp/ACT/newsroom/NewsArchive/New32_Mar10_GSoC.htm>).

The European Space Agency's [Advanced Concepts Team](http://www.esa.int/act) has been accepted as mentoring organization in the Google [Summer of Code](http://code.google.com/soc/). The following projects are supported and funded by Google. The projects selected are:

| Project                                                                | Student           | Mentors                             
| ---- | ---- | ---- |
| [SoC2010/3DTrajectories](/SoC2010/3DTrajectories) (_3DTrajectories_)   | Edgar Simo        | Chit-Hong Yam, Dario Izzo |
| [SoC2010/ALife](/SoC2010/ALife) (_ALife_)                              | John Glover       | Eduardo Martin Moraud, Dario Izzo |
| [SoC2010/Meta](/SoC2010/Meta) (_Meta_)                                 | Andrea Mambrini   | Dario Izzo, Francesco Biscani |
| [SoC2010/MPI](/SoC2010/MPI) (_MPI_)                                    | Dante Stroe       | Francesco Biscani, Juxi Leitner |

Due to the overwhelming amount of applications we chose to also accept other students and their projects. These will follow the same timeline as the GSoC but will not be financially supported by Google, but that also means we do not have to follow Google procedures exactly, so it is possible for a project to be pursued by more than one person. Additionally, we might be able to get a tshirt from Google also for the extra projects, but in case this does not happen we commit to provide an even cooler "ESA Summer of Code" (ESoC or just simple SoC) t-shirt for the participants :)

The projects and students are:

| Project                                  | Student         | Mentors                         |
| ----                                     | ---             | ----                            |
| [SoC2010/CUDA](/SoC2010/CUDA) (_CUDA_)   | Kashif Kaleem   | Juxi Leitner, Francesco Biscani |
| PyQT                                     | tbc             | tbc                             |
| GO Test Sets                             | tbc             | tbc                             |

A bit more info can be found at the respective wiki pages (which will be updated continously), also check the [post](https://sourceforge.net/mailarchive/forum.php?thread_name=n2y12a257471005030543q4d6c2e88zb7bfba7381e77d95%40mail.gmail.com&forum_name=pagmo-devel) on the pagmo-devel mailing list at SourceForge.

The previous active list of ideas for the GSoC 2010 applicants can be found below.

## Submission

These are a few ideas for our application to the Google Summer of Code 2010.

### List of mentors 

The mentors assigned to each project are preliminary and thus subject to change. The finalized list will be available by the 29th of May, in principle, any [Advanced Concepts Team researcher](http://www.esa.int/gsp/ACT/whoweare/whoweare.htm) can be assigned to a particular mentorship.

### Interplanetary trajectory 3D graphics  ##

![](File:cassini2.gif)
![](File:messenger.gif)

**Mentors**: Chit-Hong Yam, [Francesco Biscani](http://www.bluescarni.info)

**Brief description**: Currently in PaGMO [Available_Problems](/Available_Problems) (both chemically-propelled and using an ion thruster) are represented by long vectors of doubles (i.e., a 'decision vector' or 'chromosome'). While this encoding is very efficient, it fails to provide any visual clue about the properties of the trajectory (e.g., Keplerian arcs, spiral legs, etc.). These clues have been proven to be valuable in almost all missions flown by space agencies (NASA, ESA, JAXA, etc.), and provide the possibility to add a human-in-the-loop element to the otherwise fully-automated approach pursued by PaGMO.

The goal of the coding activity in this area would be to provide a 3D visualization tool to navigate and explore interactively interplanetary trajectories, thus allowing for a fast visual inspection of chromosomes associated to these types of problems.

**Skills required**: proficiency in Python and OpenGL.

**More technical details**: The plan is to augment the trajectory problems exposed in Python with a show() method that when invoked would pop up an interactive 3D window displaying the Planets, the trajectory legs and actual spacecraft position (at an epoch set by a slider). The information needed to generate such a plot will be provided by a method of the problem returning time, position, velocity and (separately) control vector or calculated in the Python show() method using basic geometrical shapes (ellipses + hyperbola). Test trajectories will be provided including Cassini, Rosetta and Messenger.

### Massively Parallel Islands via MPI, parallel IPython, and/or BOINC

**Mentors**: [Francesco Biscani](http://www.bluescarni.info), [Juxi Leitner](http://juxi.net)

**Brief description**: At the present time, PaGMO's parallelisation is based on shared-memory multi-threading. Thanks to its coarse-grained approach, the generalised island model is suitable for massively parallel implementations, thus giving the possibility to exploit clusters and/or distributed computing environments.

The task proposed here is to extend PaGMO's base classes to be able to interface to clusters (e.g., MPI, parallel, IPython) or distributed computing environments (BOINC). This task has been discussed within the PaGMO developers and several ideas have been put forward to approach the connected issues, including: objects serialisation. creation of a polymorphic island class extensible from Python and able to interface to BOINC/Ipython/MPI.

**Skills required**: Python and C++ knowledge, experience in parallel programming.

**More technical details**: parallelisation is provided in PaGMO via the Boost thread library, used to open threads in the pagmo::island class each time an optimisation algorithm is called. The same model can be in principle used to dispatch optimisation tasks to networked computers, either in a traditional cluster environment or in a distributed-computing architecture. The task here would involve modifications to the pagmo::island class so that it would behave polymorphically when launching the algorithm. In other words, in addition to the current island class (which would be renamed local_island), additional island types would be introduced (e.g., mpi_island, ipython_island, etc.) which would distribute the computation over the network.

The task would involve the definition of the clustering strategy (MPI, BOINC or Ipython), possibly the serialisation of PaGMO's classes (needed to distribute the objects around the network) and the final coding and testing of the polymorphic island class.

### PyQt4 GUI

**Mentors**: [Francesco Biscani](http://www.bluescarni.info), [Dario Izzo](http://www.dmmm.uniroma1.it/~izzo/)

**Brief description**: PaGMO's islands are connected in an archipelago via a topology. This carries information on the cooperation strategies among populations, individuals and algorithms. The user does not have full control over migrations in an archipelago as the network complexity soon grows untractable. An interactive tool to place algorithms into the different islands, add or remove edges, visualise the island connections (graph edges or migration topologies), display in real time the migration during an evolution (optimisation) can be implemented using the PyQt4 library and would greatly enhance the user experience.

Such a GUI would essentially allow to instantiate and visualise an object of the archipelago class.

**Skills required**: GUI programming with PyQt4, elements of graph and network theory.

**More technical details**: the task involves the coding in PyQt4 of the following GUI elements:

* window to instantiate an archipelago and follow its evolution, giving the possibility to specify all the algorithms and problem parameters, follow the progress of the optimisation, etc.
* archipelago topology/graph interactive visualiser/editor, which would allow to specify in a user-friendly manner the topology and the specific connections among islands, and possibly to visualise the migration routes in the topology
For the archipelago topology visualiser/editor, a good example of what we have in mind can be found [here](http://www.math.uiuc.edu/~rkirov2/js-graph-editor/).

### CUDA massively parallel trajectory evolution

**Mentors**: [Juxi Leitner](http://juxi.net), [Francesco Biscani](http://www.bluescarni.info)

**Brief description**: GPGPU computing has recently become a strong focus of scientific computing (often allowing for substantial speed-ups in CPU intensive tasks). Since the computation involved in evolving neurocontrollers for spacecraft trajectories can be extremely time consuming and require a large number of numerical integrations, the appeal of high performance GPGPU computing is obvious. 

The goal of this project is to parallelise a neurocontroller evolution for a spacecraft docking sequence.

**Skills required**: [CUDA](http://en.wikipedia.org/wiki/CUDA) / openCL experience, c / c++ knowledge and interest in space stuff.

**More technical details**: PaGMO version 1.0 will provide a neural network toolbox (at the present time implemented in the [evolving docking branch](http://pagmo.git.sourceforge.net/git/gitweb.cgi?p=pagmo/pagmo;a=shortlog;h=refs/heads/evolving_docking)) to represent a neurocontroller (see [docking.cpp](http://pagmo.git.sourceforge.net/git/gitweb.cgi?p=pagmo/pagmo;a=blob;f=src/GOclasses/problems/docking.cpp;h=8acdea5bdf4ab1a97ce7076b523e5687dd896a34;hb=6e0f69d52d0bc227cf3767509c9d462c4edba2aa)) for a docking problem. This problem representation requires in one objective function evaluation several integrations of a dynamic system using a numerical scheme (e.g., Runge-Kutta) that can be performed in parallel. The aim is to implement in [CUDA](http://en.wikipedia.org/wiki/CUDA) / openCL

* a numerical integrator,
* the equations governing the spacecraft's dynamics,
* a neural network representation of the spacecraft control, and the interface to a pagmo::problem class representing the overall optimisation problem.

### Pseudo-spectral methods using PSOPT 

**Mentors**: [Victor Becerra](http://www.personal.rdg.ac.uk/~shs99vmb/),[Dario Izzo](http://www.dmmm.uniroma1.it/~izzo/)

**Brief description**: Pseudo-spectral methods to solve optimal control problems are a good alternative to the implemented PaGMO's impulsive transcription for the optimization of low-thrust interplanetary trajectories. The open source project <http://www.psopt.org/> contains a number of pre-cooked tools to assemble multiphase trajectory optimization problems. Its interface with PaGMO would allow to have a common interface to assembling a pseudo-spectral or an impulsive transcription to design the optimal control for an interplanetary trajectory. The aim of this project is to interface PaGMO with PSOPT coding a pagmo::problem representing the NLP resulting from the pseudo-spectral transcription.

**Skills required:** Knowledge on Optimal Control, C++ experience, interest for space trajectory optimization

**More technical details:** PaGMO automatically provides parallelism and an interface to a vast array of solvers once a pagmo::problem is coded. Optimal Control Problems can be transcribed into continuous optimization single objective non linear programming problems (NLPs) and the library PSOPT provides a nice environment to facilitate this task allowing the use of different collocation methods on different dynamics. The aim here is 

* to build pagmo wrappers around the main PSOPT classes as to allow an easy construction and solution of the transcribed NLP within PaGMO
* to test the new functionality building and solving  a multiple low-thrust fly-by trajectory problem
* build the same problem using native PaGMO capabilities (Sims-Flanagan transcription)
* cross validate the two approaches

### ALife on Asteroids (using PyBrain?) 

![](File:activevision.jpg)

**Mentors**: Eduardo Martin Moraud, [Juxi Leitner](http://juxi.net)

**Brief description**: The recently released [PyBrain](http://pybrain.org/) python modules allow for an easy interface between optimization techniques, machine learning algorithms and ALife simulations. This allows also to define ALife type of optimization tasks (see [Evolutionary Robotics](http://en.wikipedia.org/wiki/Evolutionary_robotics)) that have been one of the targets of PaGMO <http://www.esa.int/gsp/ACT/ai/op/roboticislands.html> With the release of PaGMO V1.0 it will be possible for users to define problems directly from Python and thus it becomes natural to think to exploit the synergies among the two projects.

The evolution of artificial life on an asteroid-like environment will be the target simulation of this project. Variable creatures should evolve a "walking" behaviour in various gravitational environments. 
**Skills Required**: Good Python Knowledge, C/C++ experience, interest/knowledge on machine learning and evolutionary robotics. Basic understanding of the ode environment is preferred
**More Technical Details**: The idea is to implement a pagmo::problem (in Python) interfacing a physics/ALife simulator and a machine learning toolbox. The problem would define an artificial life type of task aimed at evolving a walking behaviour of a multi-legged creature on a weak-gravity micro-planet. For the physical simulation [ODE](http://www.ode.org/) (or similar) can be used. For the neural network architecture definition PyBrain is a suggested [possability](http://www.youtube.com/watch?v=AOzkN8dHnjk).

### Global optimization test sets 

![](File:rastrigin.gif)
![](File:rosenbrock.png)

**Mentors**: [Francesco Biscani](http://www.bluescarni.info), [Dario Izzo](http://www.dmmm.uniroma1.it/~izzo/)

**Brief description**: The wide arsenal of algorithms provided by PaGMO brings forward the need to be able to test the quality and efficiency of each one of them in a reliable, reproducible and scientifically sound way. This, a known problem in global optimisation, is often achieved via the selection of test sets including a large number of different global optimisation problems belonging to a given class (continuous, multi-objective, box-constrained, non-linear, mixed integer, etc.).

As PaGMO also provides the user with the possibility of implementing/inventing his own algorithms and approaches in no time, it is imperative to avoid the user the temptation to assume his implementation is working better than other algorithms. In order to fight this inevitable tendency of operation researchers, the user needs to be provided with the possibility to reliably evaluate the quality of a given algorithm by comparing it to existing implementations on different and large test sets.

**Skills required**: intellectual honesty, elements of optimisation, basic Python knowledge.

**More technical details:** The task is twofold and therefore has three points.

* Identify and implement global optimization test suites (as pagmo::problem::base derived classes) from the literature including continuous optimization tests, integer programming tests, multi-objective continuous optimization tests, constrained optimization tests, etc.
* Introduce the possibility to call an algorithm on a compatible test set and automatically produce a result report in xml/css.
* Run the implemented test suites on selected algorithms and iterate on the chosen logged details.

### Implementation of bio-inspired state of the art meta-heuristic algorithms 

![](File:ant.jpg)![](File:Fish.jpg)![](File:bee.jpg)![](File:monkey.jpg)

**Mentors**: [Dario Izzo](http://www.dmmm.uniroma1.it/~izzo/), [Francesco Biscani](http://www.bluescarni.info)

**Brief description**: Recent developments in the flourishing field of bio-inspired algorithms clearly indicate the potential of the approach. Monkeys, school of fishes, bees, ants, glow-worms, fireflies, moths are endless source of inspirations to university groups spread all over the world. While of possibly limited effectiveness in some global optimisation problems, these algorithms are undoubtedly very very cool and fascinating, and PaGMO needs them all (especially taking into account the often relatively low entry barrier of their functioning).

**Skills required**; sense of humor, C++ or Python knowledge, experience on heuristic optimization / artificial intelligence.

**More technical details:** The implementation of the most recent meta-heuristics as classes derived from pagmo::algorithm is the main aim of this project. These would include bee colony, glowworm, firefly, ant colony, monkey search, Cuckoo search and their extensions (when possible) to integer, multiobjective, constrained optimization. Also the extension of the currently available meta-heuristics in PaGMO (genetic strategies, particle swarm, harmony search, etc.) will be considered. The different algorithms performance should be tuned on selected test sets. All algorithms will be coded in c++ and exposed in python.
