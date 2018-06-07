This utility allows you to control version of your project in the uVision IDE (and not only).

**Mdkversion** creates (or updates if exist) special config **version file** (using .h file is the good way). The file contains defines for [four version numbers](https://stackoverflow.com/questions/2791121/what-every-digit-means-in-software-version-1-7-1-0-for-example) like this:

`#define MDKVERSION_MAJOR       0`

`#define MDKVERSION_MINOR       0`

`#define MDKVERSION_REVISION    20`

`#define MDKVERSION_BUILD       8`

Each time when you start building your project, utility will update version numbers **based on version strategy** that is defined by [command line parameters](https://github.com/astand/keil-version/wiki/3.-Command-Line-Parameters)

See [next part](https://github.com/astand/keil-version/wiki/2-How-to-use) how to start using utility.
