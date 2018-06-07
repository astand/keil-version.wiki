This utility allows you to control version of your project in the uVision IDE (and not only).

Base principe of the operation is the starting special pre-build procedure and manipulate with a dedicated txt file for updating version numbers. Each number of version numbers correlates to [this](https://stackoverflow.com/questions/2791121/what-every-digit-means-in-software-version-1-7-1-0-for-example) values
Updating rules can be setup by [command line parameters](https://github.com/astand/keil-version/wiki/3-Command-line-parameters). 
Path to this file is defined by first parameter from command line. If file doesn't exist mdkversion will create it and fill by initial values.