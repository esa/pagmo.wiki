A quickstart for PyGMO is posted [here](http://pagmo.sourceforge.net/pygmo/quickstart.html). Some [tutorials](http://pagmo.sourceforge.net/pygmo/tutorials/index.html) and [examples](http://pagmo.sourceforge.net/pygmo/examples/index.html) are also available.
If you just want to check the correct installation of PyGMO, you may type:

    import PyGMO
    print PyGMO.__version__
    print PyGMO.__extensions__
    PyGMO.run_test(n_trials=5)
which will produce a long screen output logging the detected PyGMO dependencies, the installed version and the results of 5 runs of algorithms on problems.
