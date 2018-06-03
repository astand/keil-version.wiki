Welcome to the keil-version wiki!

This utility is used for performing simple automatic version control.

To achieve the functionality you should do a few simple steps:

1 Build (or download .exe) exe file - mdkversion.exe.

2 Put the mdkversion.exe to the Keil utility directory (or other user directory, it does not so matter).
E.g. - ..\Keil_v5\ARM\ARMCC\bin\

3 Bind mdkversion in the IDE like on the picture (Tools -> Customize Tools Menu)

![](https://github.com/astand/keil-version/blob/master/wiki/pics/binding.png?raw=true)
 
4 Open your Keil project.

5 Go to : Project - Option for target - User. 

![](https://github.com/astand/keil-version/blob/master/wiki/pics/user.png?raw=true)

6 Now each time when you build your project special config file will update version numbers according to rules that defines by command line parameters - [Command Line Parameters](https://github.com/astand/keil-version/wiki/MDKversion-Command-Line-Parameters)