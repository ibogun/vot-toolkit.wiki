Overview and usage instructions
===============================

This document describes the structure of the VOT evaluation kit (also called the VOT toolkit) code and its basic usage. Note that in order to perform an evaluation you must have your tracker adapted to behave in a specified way that is described in the [[Integration|integration]] document. For a detailed overview of the structure check out the [[Internals|internals]] document.

Terminology
-----------

For better understanding we begin with a definition of important terms:

* _Tracker_ - An executable or a script containing a tracking algorithm that is evaluated. 
* _Sequence_ - A single sequence of images with manually annotated ground-truth positions of the object used for evaluation.
* _Annotation_ - Manual or automatic description of visual position of the object.
* _Trajectory_ - A sequence of annotations that describes the motion of the object in the sequence. In the toolkit it is saved to a file in a text format.
* _Tracker run_ - A single execution of a tracker on an entire sequence or its subset.
* _Trial_ - If a tracker fails during tracking it is reinitialized after the first point of failure.
* _Repetition_ - To properly address the potential stochastic nature of the algorithm, several trials are performed on each sequence.
* _Experiment_ - Evaluation of a tracker on a set of sequences in specific conditions. Specific experiment may change the original sequences to simulate some specific kind of circumstances (e.g. image noise, initialization error).
* _Evaluation_ - Performing a set of experiments on a specific tracker.
* _Region overlap_ - Overlap distance between two regions.

Platform support
----------------

The toolkit is written in a pure Matlab language with a strong emphasis on Octave compatibility as well as support for multiple versions of Matlab (at the moment it was tested with versions from 2011 to 2013).

The code should work on Windows, Linux and OSX, however, it is hard to verify this on all versions and system configurations. If you therefore find that there are some issues on your computer setup, submit a bug report at [Github](https://github.com/vicoslab/vot-toolkit/issues/new) as soon as possible.

Downloading resources
---------------------

A snapshot of the toolkit code is available at the VOT website, however, it can also be downloaded from the [official Github repository](https://github.com/vicoslab/vot-toolkit/), where the toolkit is being collaboratively developed.

By default the sequences are automatically downloaded by the toolkit, however, if you have to manually retrieve them check the link to the appropriate sequence bundle on the [VOT challenge website](http://votchallenge.net/).

Set up the toolkit
------------------

A quick way to get the VOT evaluation up and running requires the steps below. The more comprehensive steps are also described in details in the following subsections.

 1. Make sure that you have all the prerequisites (e.g. Matlab or Octave) and that your MEX build environment is set up.
 2. Download the toolkit code and place it to an empty _toolkit directory_. Add at least the root directory of the toolkit to the Matlab/Octave search path.
 3. Create a _working directory_ by creating a directory, moving to it in Matlab/Octave shell and executing `vot_initialize`. A working directory is a directory where the toolkit stores the sequences, results and cached data.
 4. Compile one of the sample trackers in the `tracker/examples` subdirectory of the toolkit (in the case of the Matlab example no compilation is necessary).
 5. Configure the workspace by editing the generated files in working directory (the `configuration.m` file; usually you just have to check if the experiment stack is correctly set, everything else works by default). Configure your tracker by editing the generated tracker configuration file (the file starts with prefix `tracker_`). For more information about that check the [[Integration|integration]] document.
 6. Test the tracker integration by executing `run_test` script. The first time that the you initialize the environment the script will take a while to execute because it will download the sequence data and compile the native functions.
 7. Run the evaluation by executing `run_experiments`.

Perform tracker evaluation
--------------------------

The entire evaluation is currently performed by executing the generated `run_experiments` script in Matlab or Octave. This script performs all the experiments, collects and analyses result data and creates a result package that is ready for submission.

The time required for the evaluation depends on the speed of your tracker. Because of the rigorous testing methodology the entire evaluation can take up to several days. For a more detailed explanation of the testing procedure consult the [[Internals|internals]] guide.

Perform result analysis
-----------------------

The toolkit supports generation of various reports. An example of such report can be found in a generated `run_analysis` script, however, there are few things that you have to take into account before running the analysis:

 * Ranking analysis requires two or more trackers to be analyzed together. Otherwise the function will fail with an error. If you do not have results for more than one tracker, you can obtain results for previous competitions from the [VOT homepage](http://votchallenge.net/index.html).
 * The official ranking analysis requires the per-frame annotations to be present for all the sequences in the dataset. If this is not true (usually we release all the meta-data after the challenge) then the analysis has to be made on a per-sequence basis.

View and submit the results
---------------------------

At the end of the evaluation the toolkit generates a ZIP file containing all the raw results and an overview HTML document of calculated result scores. We strongly encourage you to submit the automatically generated archive so that we can use a script to process the data that is organized in a defined structure. Alternatively, the author will have to manually generate the zip file containing the results.

In order to publish the results to the VOT on-line result repository, the ZIP file has to be submitted to the repository maintainers along with a short description of the tracker (consult the on-line instructions at the [VOT website](http://votchallenge.net)).

**Note on meta-data acquisition**: In order to get some technical statistics that will help us improve the evaluation methodology and the toolkit itself the generated ZIP file contains certain information regarding the software and hardware specifications of the computer that the experiments were performed on. These information range from the information about the operating system type to Matlab/Octave version. All the aggregated information about your computer can be verified prior to submission by checking the `manifest.txt` file in the corresponding ZIP file. 

Tips and tricks
---------------

* _Parallel execution_ - A full evaluation can be extremely time-consuming. At the moment the toolkit does not support parallel execution, however, it is possible to execute parts of the evaluation in parallel on multiple computers or on a single multi-core computer with a bit of manual work. Two parallelization strategies are described  in the [[Internals|internals]] document.
* _Clearing results_ - By default the toolkit caches already calculated trials, so that the evaluation can be stopped at any time and resumed later with as little lost data as possible. If you, however, wish to clear the already stored data there are two options. The first one is to disable caching parameter (using `set_global_variable('cache', 0)`) in your workspace `configuration.m`. The second option is to delete the appropriate directory in the results subdirectory of your working directory. This subdirectory has the same name as your tracker, so make sure that you do not delete the wrong one if you are evaluating multiple trackers.
* _Measuring execution time_ - One of the aspects of trackers performance that is being measured in the evaluation is also execution time. Of course this depends on the hardware, however, some conclusions can also be drawn from these estimates. To make them as reliable as possible it is advisable to perform experiments on a single computer or multiple computers with same the hardware specifications. It is also advisable that the computer is not being used extensively during the evaluation. At the end of the experiments the toolkit will also perform several simple benchmarks that will be included in the submission archive. These results will help us generate more reliable computational performance comparisons.

Additional configuration
------------------------

There are several non-essential parameters available that can be set in the `configuration.m` file.

* `debug` sets the debug output option (disabled by default). Using this option it is possible to get additional information regarding the progress of the evaluation, however, its usage is mainly indented for development purposes.
* `cache` sets the result caching (enabled by default). By disabling this option all the results are generated every time the evaluation is run instead of preserving results for trials that were already successfully executed.
* `pack` sets the result packaging (enabled by default). If enabled, the results of the evaluation are packed into a ZIP archive at the end of the evaluation. This file is ready to be submitted to the VOT on-line result repository.


