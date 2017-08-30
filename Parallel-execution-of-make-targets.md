# Introduction
GCC permits execution of make targets(recipes) in parallel. In Mbeddr, about 40% of the overall code generation time when rebuilding projects are spent on running make on the generated source files. When rebuilding projects, Mbeddr generates source and header files corresponding to the root nodes in the chosen model and then uses the Makefile generator (eg. Desktopplatform) to generate the Makefile, which is then run using the make command. The make command executes the "all" target which has dependencies defined for the all the targets intended to be run. The targets usually are groupings of related tasks, like one target to "clean" existing files, one target that compiles source files into object files and another target that links the generated object files. But, the usual "make" simply executes all of the targets one after the other. The "make" command, when running with the " -j" option, instructs the make command to execute targets in parallel. 

## ## ## Why is it important to run make commands in parallel

As previously stated, a large chunk of the code generation time in Mbeddr is spent on running the make command. And most if not all of the Makefile generators in Mbeddr create targets that compile multiple source files which can be easily run in parallel. This would be especially worthwhile when the model under consideration has a lot of root nodes which correspond to multiple source and header files. We have already confirmed our hypothesis by manually using "make -j" on source_gen folders generated from Mbeddr test models and comparing the results with the normal "make" on the same source_gen folders. The time taken for parallel makes were almost half the time taken for linear makes in those manual tests, thereby motivating the need for having parallel make in Mbeddr.

## ## ## How does the parallel make work and what are the challenges?

The "make -j" option works at the granularity of targets. This means that only targets are executed in parallel and not the tasks inside the targets themselves. Consider the example Makefile snippet.

`targeta:`

`   stat1`

`   stat2`

`targetb:`

`   stat3`

`   stat4`


In this case, "make -j" would only execute the targeta and targetb in parallel, but the statements would be linear, implying that stat1 is always executed before stat2. 
