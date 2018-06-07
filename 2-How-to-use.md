## How to use

To achieve the functionality you should do a few simple steps:

1. Build (or download .exe) exe file - mdkversion.exe.

2. Put the mdkversion.exe to the Keil utility directory (or other user directory, it does not so matter). E.g. - ..\Keil_v5\ARM\ARMCC\bin\

3. Bind mdkversion in the IDE like on the picture (Tools -> Customize Tools Menu)

![](https://github.com/astand/keil-version/blob/master/wiki/pics/binding.png?raw=true)

4. Open your Keil project.

5. Go to : Project - Option for target - User.

![](https://github.com/astand/keil-version/blob/master/wiki/pics/user.png?raw=true)

6. Now each time when you build your project special config file will update version numbers according to rules that is defined by command line parameters (see [Command Line Parameters](https://github.com/astand/keil-version/wiki/3.-Command-Line-Parameters)). In the build window you will see report information:

![](https://github.com/astand/keil-version/blob/master/wiki/pics/versionupdated.png)

7. Sometimes Keil cannot execute mdkversion utility

![](https://github.com/astand/keil-version/blob/master/wiki/pics/processerror.png)

I don't know exact reason of it, but there is similar problem in community with other prebuild/postbuild custom utilities.
[µVISION: External program fails to execute](http://www.keil.com/support/docs/3700.htm)
