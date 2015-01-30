# Setup
First, download the toolkit `git clone https://github.com/ibogun/vot-toolkit.git`
## Mac OS X (10.10)
Add to the path `addpath(genpath($TOOLKIT_HOME))` where `$TOOLKIT_HOME` is the folder with the files.
Then, lets create new folder for the tracker via `mkdir my_tracker`, `cd my_tracker`

Run `run_test`  which will download the dataset so it will take a while. I named the tracker `sample` and chose option 3 (vot 2014) which would create a bunch of files. The error will show saying that the tracker is not configured, we will return to that later. Next, we need to compile `trax_client`. Go to `../trax` and compile it with

`mkdir build && cd build && cmake -DBUILD_CAMSHIFT=TRUE -DBUILD_CLIENT=TRUE .. && make`

These commands will compile camshift tracker and traxclient. After compilation we need to configure the tracker by editing the file `tracker_sample.m` ( if you chose different name the file will be called `tracker_$your_tracker_name` in `$TOOLKIT_HOME/my_tracker`. Delete the line `error('Tracker not configured!');` as well as `tracker_label = [];` and change 

`tracker_command = '<TODO: set a tracker executable command>';` 

to

 `tracker_command = '$TOOLKIT_HOME/trax/build/camshift';`

In order to utilize newly compiled `traxclient` we need to set global variable specifying where to find it. It can be done by adding `set_global_variable('trax_client', '$TOOLKIT_HOME/trax/build/traxclient');` into `$TOOLKIT_HOME/my_tracker/configure.m`

Now everything is setup and `camshift` tracker can be evaluated using `run_experiments` command ( will take about 15-20 minutes)


## Octave 3.8.1

If you see the error containing `md5hash.cpp` and `uint32_t` symbols add the line `#include <stdint.h>` into the file `$TOOLKIT_HOME/utilities/md5hash.cpp` and compile again.

Also, few packages need to be installed:

`pkg install -forge general`

`pkg install -forge control`

`pkg install -forge signal`

`pkg install -forge image`


Then add the line `pkg load image` before running `run_experiments`.