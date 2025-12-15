# StellaSolver 

A Mac/Linux/QT6 replacement for solve-field 

## Source Code 

Firstly you will need to source code for this, from the following GitHub location.

[https://github.com/rlancaste/stellarsolver](https://github.com/rlancaste/stellarsolver) 

The developer (NOT ME), indicates they have prebuilt PKG files for the Mac, so you may want to try those. I however like building code on my own machine....

I do have QT6 and XCode already installed - so there may be some extra "discovery" for people who do not have a development environment.

I am building using a Mac M2-Silicon; December 2025.

## Mods 

I changed the CMakeLists.txt to update the MAC OSX Build 


from 

**(CMAKE_OSX_DEPLOYMENT_TARGET 10.15)** 

to 

**set(CMAKE_OSX_DEPLOYMENT_TARGET "14.0" CACHE STRING "" FORCE)**



## Build the Library and Flags 

```bash
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=RelWithDebInfo -DUSE_QT5=Off -DBUILD_TESTER=Off ..
```

so **make -j 4** and **make install** 

That is the Library Build.

There are a few QT5 -> QT6 deprication warnings but nothing that looks too serious. So I ignored them and carried on.


## Build the App 

As I have installed the library to */usr/local/....* I chose to remove the **build** folder - you could however create a fresh folder/directory. 

```bash
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr/local -DCMAKE_BUILD_TYPE=RelWithDebInfo -DUSE_QT5=Off -DBUILD_TESTER=ON $DIR ..
```

Now those with sharp eyes will have noticed that this is the same set of commands. I suspect the CMakeFiles.txt is checking if the library is there the first time; If missing it needs to build the library. The 2nd time - it finds the library - so it creates the Application. Very clever use of cmake. 



# I have the App now what ?

Run it !!

How ?? (Assuming you are in the **build** folder from before.

**./StellarSolverTester.app/Contents/MacOS/StellarSolverTester** 

And you should see 

![](app.png)

First this looks great - but how does it perform ??

# Getting going 

We need to do only a few small steps.

## Index Files

I am making the assumption you know what **IndexFiles** are... A super easy way of getting them is using Kstars (again I am assuming you know how to do this).

I have the index files I need for my Scope/CCD Combination downloaded in a folder called **~/Dev/Astro/Index_Files**; I used this in the **astronomy.cfg** setup with the *solve-field* setup I am currently using. 

This is what I did to setup the Index files.

![](Idx_setup.png)

## Make sure we are using **internal** 

At the bottom of the main screen - we have options for the common extract and solving programs. Make sure they are all turned to **internal**
 
![](internal.png)

If you have a very power M4 you can turn up **Small Scale Solving** to something more power hungry.

You can also vary the **All Stars** to other values to try and help/tune/fix/hack the plate solving.

# Lets Plate Solve 

Workflow 

  - Load Image 
    -  ![](loadimg.png)
    - Start Source Extraction
  - Start Solving 

Timing ... 
I had a moderate image around Orion; Widefield.

These are the output of extraction. **0.448 seconds** !! Finding 4,174 stars !!!!

```text
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Starting Internal StellarSolver Star Extractor with the 5-AllStars profile . . .
Stars Found before Filtering: 4373
Removing the stars with a/b ratios greater than 1.5
Stars Found after Filtering: 4174
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Internal Extractor  success! Got 4174 stars
Star Extraction took a total of: 0.448 second(s).
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
```

I now press the **Solve button**

It is solved with the output of, in **0.305seconds**

```
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Solve Log Odds:  76.2491
Number of Matches:  18
Solved with index:  4112
Field center: (RA,Dec) = (88.9111, 5.95849) deg.
Field center: (RA H:M:S, Dec D:M:S) = (05:55:38.670, +05:57:30.553).
Field is: (3923.72, -65.6533) deg from search coords.
Field size: 270.915 x 184.96 arcminutes
Pixel Scale: 3.93087"
Field rotation angle: up is -60.4 degrees E of N
Field parity: negative

+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Internal Extractor w/ StellarSolver  took a total of: 0.305 second(s).
+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
```

Total plate solving time.... 0.8seconds !!
No internet required !!


## Impressions are 

**WOW**.

Try it ... you have nothing to loose.

### Caveat

I am not a developer of this software, I may be telling you to go about things incorrectly.


