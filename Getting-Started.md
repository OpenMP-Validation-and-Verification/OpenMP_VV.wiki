This site is to have all the instructions that are required for someone that is not familiarized our environment, or the project.

[TOC]

# ORNL Cluster
We are currently working on summitdev. A development node for the future cluster in ORNL. We also have access to Titan.

## Access request
In order to access summitdev first we need to request access to the cluster. To do this, there is an application process that requires filling in and signing a form in front of a notary. This is done assuming that ORNL team have already given you permission to make this request.

Follow these steps: 

1. Fill in [this form](https://www.olcf.ornl.gov/support/getting-started/olcf-user-account-application/). Here is the information to be used in the form (Please double check in case any of this has changed)
    1. **Project PI:** David Bernholdt
    2. **Project:** GEN010sollve
    3. **Description:** Create 2 or 3 lines where you explain the OpenMP V&V project we are working on. Please verify this with your PoC.
    4. **Will there be publishable data as a result of this work?** yes
    5. **Will you use or generate proprietary data (i.e. does it have intellectual property, license, or patent considerations)?**: NO
    6. **Will you use or generate sensitive or restricted information? This includes areas such as military, space craft, nuclear, chemical, or biological weapons, and missiles.**: NO
2. You will receive a confirmation email. This email explains what are the steps to follow.
3. After the project PI approves the application, you will receive an RSA token by mail. This token is a physical device that generates numbers that you will later use for connecting to the cluster.
4. With the RSA token there is a second form, and instructions on how to fill it out. This form needs to be signed in front of a notary, who should sign and stamp the form as well. You need your RSA token, a document, and the form.
5. Mail the form back to the address that is indicated in the instructions.
6. Once the form arrives at ORNL, you will receive a confirmation. You have to wait some time until they enable your account.
7. Once your account is enable you will receive an email with your username, and instructions on how to connect to the cluster.

## First time connection
Once you have your RSA token, and your username, connect to any of the gateway nodes:

* **Dtn:** dtn.ccs.ornl.gov - Data Transfer Nodes
* **Home:** home.ccs.ornl.gov - Run Tmux/Screen Sessions

For example: ``` ssh my_user@home.ccs.ornl.gov ```

Once logged the following steps are required:

1. You will be requested to enter the RSA pin.
2. You will be asked for a 4 to 6 digits pin.
3. You will be asked to enter the 4 to 6 digit pin you chose followed by the 6 pin in your RSA.

You can find more information about this process [here](https://www.olcf.ornl.gov/kb_articles/authenticating-to-olcf-systems/)

## Accessing summitdev
Connection to ORNL summit dev is done through ssh. First you need to connect to **home.ccs.ornl.gov** followed by summitdev. You must have your RSA token with you in order to access summitdev.

```
#!bash

> ssh my_user@home.ccs.ornl.gov
Enter PASSCODE: <PINCODE+RSACODE> (e.g. 1234987654 assuming PIN = 1234 and RSA = 987654
> ssh summitdev
Enter PASSCODE: <PINCODE+RSACODE>
> You are now in summitdev

```
# Our project
Here are the instructions to get starting with our project. 

## Obtaining our code.
First thing you want to do once you have access is to clone our git repository. Create a folder on your home directory to host our files, then clone the repository.

```
#!bash

> mkdir SOLLVE
> cd SOLLVE
> git clone git@bitbucket.org:crpl_cisc/sollve_vv.git
> cd sollve_vv
```

Now you should have access to our repository. Test cases are located in ```libomptarget/test/offloading```.

## Compiling and running
These instructions are for compiling and running the code in summitdev. However, running on a different environment should be similar, assuming there is support for OpenMP 4.5 and offloading on your machine. 

### Required modules:

```module load cuda/8.0.61-1```

### Makefile to compile them all

There is a Makefile that will compile all the tests at once. This makefile is located inside ```libomptarget/test/offloading```. 

Here is how to use this makefile 

```
#!bash

> make help
OpenMP Offloading Validation Suite

Do make CC=ccompiler CXX=cppcompiler [VERBOSE=1] [LOGS=1] [rule] (e.g. make CC=clang CXX=clang++ all), where rule may be one of:
  all
    Build and run all the OpenMP tests.
  clean
    Remove all executables from bin/ directory
  compilers
    Shows available compiler configuration
```

You need to load the particular module of the compiler you intend to use. This makefile will create a folder called **bin** with the compiled binaries.

### GCC
```
#!bash

module load gcc/7.1.1-20170802
#Makefile
make CC=gcc CXX=g++ all

#Manual compilation C
gcc  -O3 -fopenmp -foffload="-lm" -lm file_to_compile.c -o binary_file.o
#Manual compilation C++
g++  -O3 -fopenmp -foffload="-lm" -lm file_to_compile.cpp -o binary_file.o

```

### CLANG
```
#!bash

module load clang/20170502
#Makefile
make CC=clang CXX=clang++ all

#Manual compilation C
clang -O3 -fopenmp -fopenmp-targets=nvptx64-nvida-cuda file_to_compile.c -o binary_file.o
#Manual compilation C++
clang++ -O3 -fopenmp -fopenmp-targets=nvptx64-nvida-cuda file_to_compile.cpp -o binary_file.o
```