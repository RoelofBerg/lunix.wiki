Toaster is a web frontend for yocto. During a yocto build Toaster supervises the build and can give you information for debugging/understanding/optimization afterwards. Also Toaster can act as an automated build server, building several configurations.

# Prerequisite

> nano ~/.profile

Ensure that the following lines are present at the end of the file:
> export PATH=/home/lunix/lunix/bitbake/bitbake/bin/:$PATH

> export PYTHONPATH=/home/lunix/lunix/bitbake/bitbake/lib:$PYTHONPATH

# A) Install Toaster and let it watch a yocto build-procedure

## Step 1: Download toaster and prerequisites

> mkdir ~/lunix/toaster

> cd ~/lunix/toaster

> wget https://bootstrap.pypa.io/get-pip.py

> sudo python get-pip.py

> cd ~/lunix/yocto

> sudo pip install -r /home/lunix/lunix/bitbake/bitbake/toaster-requirements.txt

Django is a PHP Webframework

## Step 2: Tell toaster so start supervision

> source toaster start

## Step 3: Execute a build, toaster will watch

> MACHINE=udooneo source ./setup-environment build

> MACHINE=udooneo bitbake udoo-image-full-cmdline

# B) Get familiar with Toaster

Open the Toaster GUI in a browser: **http://127.0.0.1:8000**

By the way, the manual is at:

http://www.yoctoproject.org/docs/1.8/toaster-manual/toaster-manual.html

(Dort z.B. wie als Buildserver verwendbar)

# Exercises:

## Exercise 1: Learn about the features

Which layer offers the package "busybox" and which license does it have ? 

> Hint: In the Toaster-Browserinterface select your build in "Recent Builds" anklicken, then "recipes".

Which recipe consumed the most build time ?

Remember: Layer -> Recipe -> Task

Which task was executed at the very beginning ?

Which task (not recipe as above, task !) used the most harddisk-time (IO-time)

> Hint: Click on "Edit Columns", then sort

Which layers does your target contain ?

> Hint: Menu/Configuration -> BBLAYERS

Advanced question: When you'd want to remove one of this layers, where would you do this ?

Which name will the final image have ?

> Look into cfg variable IMAGE_NAME

Which parts form this name ?

> Hint: Use the help-button on the right.

## Exercise 2: Debugging

Inject a mistake into any .bb file, execute the build (see "step 3" above), then have a look at Toaster.

How would Toaster help you in case of a real error to find the flaw ?

## Exercise 3: Which file comes from which .bb ?

Have a look at your target file system. Detect any file you don't like. Remove it !

> Hint: Use the Yocto packages dialog to find it's .bb source and add a delete command. 
