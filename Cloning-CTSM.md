# 2. File Structure and Cloning CTSM

## 2.1 File Structure

If you don't have a git working directory set up already on Cheyenne, do so now. It is a best practice to keep projects in their own work directory within this git working directory. 

`cd /glade/work/$USER/  # go to your work directory on Glade`


`mkdir git               # create a new folder that will be the parent for future projects using CLM/CTSM`


`cd git                  # go to the newly created git folder`

## 2.2 Cloning CTSM

From your newly created git folder, clone the CLM/CTSM code. The following code will point to the latest CTSM release:

`# Check out the latest release branch and create a new branch for your project`

`git clone -b release-clm5.0 [https://github.com/ESCOMP/CTSM.git](https://github.com/ESCOMP/CTSM.git) ctsm_rcew` 

`cd ctsm_rcew   # A new directory was created for your project`

`# Check to see the branches you have now created. There should be a master (or main) as well as a ctsm_rcew branch. The ctsm_rcew branch should have a star next to it meaning that is the active branch or branch you are working in.`

`git branch'   

`# If no new branch, create your own.`


`git checkout -b ctsm_rcew`


`ls   # Explore the contents of the new directory`

Notice that there is a folder within your project direcotry named manage_externals. This contains a very important script, checkout_externals, which downloads all of the components required for building and running CTSM. These include: CLM (land model component), CISM (sea-ice component), RTM (river routing component), MOSART (river routing component), CIME (contains scripts and tools for running CESM), CMEPS (Earth prediction option of CIME), FATES (dynamic vegetation option of CLM), and PTCLM (point simulation option of CLM). More information about checkout_externals can be found in the README_EXTERNALS.rst file in your project folder. 

To checkout the externals:

`./manage_externals/checkout_externals`

It is also a good idea to create separate folders for different projects in your git directory. You can either re-clone ctsm for each proect or do a recursive copy of another project.

For example, I have several projects that live in my git folder.

`cd /glade/work/katiem/git`
`ls`
ctsm  ctsm_py  ctsm_sits ctsm_rcew`