# The fun begins here. So you decided to join the revolution of this mad nerds... :+1: 

This is not that easy road. Lot of things has to be done..... A lot. Here is the list of the things to be done.

- [ ] A GUI for the engine which is cross platform.
- [ ] Support basic image formats.
 - [ ] PGM
 - [ ] PPM
- [ ] Support Audio formats.
- [ ] Support Video formats.

And this list will continue to grow.

## So where to begin from

There are some pre-requisites
 - GCC compiler v4.8.4 or above
 - Valgrind v3.11.0 or above **(Don't screw up the builds... test it well... :D)**
 - Python 2

If you done with those then you can Clone this repository.

`git clone https://github.com/melvinodsa/odsatransform.git`

Now yo are ready to glow. All the code is kept in the **[Code](https://github.com/melvinodsa/odsatransform/tree/master/Code)** folder in the project root. Make a Build folder in the project root to keep the build. 
**Please note** 
> Please don't add Build folder to git. Hope you know that, was just telling the newbies.

All the header files and python scripts are kept there in the Code folder. Make some bold changes and test it. Use the build scripts that is kept in the Test folder for building the engine each time. Yeah Makefile is a kind of fancy. Will think about it later.

All the test scripts and suites are there in the [Test](https://github.com/melvinodsa/odsatransform/tree/master/Test) folder. When you make some change in the code use [compile.sh](https://github.com/melvinodsa/odsatransform/blob/master/Test/compile.sh) to recompile the code and [test.sh](https://github.com/melvinodsa/odsatransform/blob/master/Test/test.sh) contains the scripts for running the engine. If you are a windows user. Don't worry just rename those files as compile.bat and test.bat. It should just work fine. But wait almost forgot to tell about the algorithm.

All the documents related to the algorithm are kept in the [Documents](https://github.com/melvinodsa/odsatransform/tree/master/Documents) folder. Just go through the basic [algorithm](https://github.com/melvinodsa/odsatransform/blob/master/Documents/Basic_Algorithm.odg) which is given in the Documents folder. In case if you didn't understand that please go to [Other Documents](https://github.com/melvinodsa/odsatransform/tree/master/Documents/Other%20Documents) folder. There are two text files showing the basic implementation of the algorithm.
> [Forward Transformation](https://github.com/melvinodsa/odsatransform/blob/master/Documents/Other%20Documents/Test_Transformation_1.txt)

> [Reverse Transformation](https://github.com/melvinodsa/odsatransform/blob/master/Documents/Other%20Documents/Test_Reverse_Transformation_1.txt)

Now its time for serious coding.There is a documentation to all the libraries in the projects Documents/Documentation/html folder. Go [there](http://melvinodsa.github.io/odsatransform/html/index.html). If you think you don't know where to really begin the coding from still, then follow me down [here](https://gitter.im/melvinodsa/odsatransform?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge) [where some serious discussion is going on]. To understand the engine better go to this [page](https://github.com/melvinodsa/odsatransform/wiki/Libraries).

And the concluding message :dancers: 
Try to **play around** the code. When you think its ready just come back and comment your name and GitHub username in the [Collaborators](https://github.com/melvinodsa/odsatransform/issues/1) issue. I will add you to the project.