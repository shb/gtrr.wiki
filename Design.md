Objectives
----------

If done well, different testing styles and tools can be combined in one go. Differentiation can be both on a per-phase basis, and on a per-test basis.


Test process phases
-------------------

Test process can be generalized thus:

### Definition
Text code must be written. It can be written by hand in its final executable form, or defined by some high level domain specific language, such as with BDD tools.

This is basically a phase of transaltion, where a tree of test definition files produce a more or less similar tree of test objects.

In the case where code is already written this reduces to simply defining the execution environment where needed.

As usual, in GTRR this should be configurable on a per-suite (directory) basis.

This phase can also collect global test meta-stats, such as number and composition of suites and tests.


### Running

Test object must be run.

Given a directory of tests, they are run in directory order. Test from embedded suites (directories) should be explicitely run.

Test results are cache for one-time finale reporting, but they can also be output in pipeline.


### Reporting

Test results, to be useful, are summarized in a report.

As stated, they can be reported  in pipelin, during test execution, or in a phinal step after all tests have been run.