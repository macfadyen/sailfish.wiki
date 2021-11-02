Welcome to the sailfish wiki!

in sailfish.h create an enum for gravity with options: none, planar, pointmasslist

this enum should be passed to advance_rk to call different gravity solvers

Setups should be generalized to run with either solver at any order

Write a set of scripts to automate running suites of test problems for convergance testing  

implement slope limiting

implement troubled cell indicator

compile for openmp

run tests on Google doc