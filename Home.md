# ShArgsUtils Wiki

You need to include the header into your project:
```c
#include "include/shargsutils.h"
```
Additionally, you need to link against libshargsutils.a with ld, for example by ld -lshargsutils.

## Using the API
First of all, you need to understand the basic concept about this API: Arguments can be grouped into two subgroups: flags and modesetters.
Flags are any arguments that are not followed by another argument (think --verbose, --help, etc.) Modesetters on the other hand are arguments, that are followed by another argument, for example a --output <outputfile> or --setvar <value>. The library requires you to specify the amount of "special" arguments (i.e. arguments that are either a flag or the first argument in a modesetter pair) while initializing (for mallocing purposes). Although there is no enforcement by the library or anything and you can name the "signal" arguments anything you'd like, I'd recommend sticking to the naming convention of --<name> to make inputs easier to distinguish and to avoid collisions with modesetter values.

### Functions

```c
void shargutils_initialize(int optionscount, int argc, char** argv);
```
The int *optionscount* is the aforementioned count of "special" arguments that are being used as identifiers. If you pass an incorrect number you will either waste memory (if you provide a number larger than subsequent calls to register special arguments) or you will cause undefined behaviour (most likely segfault, if you provide a number smaller than subsequent calls to register special arguments). The other two arguments take in the program arguments and the argument count. I strongly advise to directly transmit the input from int main(int argc, char** argv) into the *argc* and *argv* parameters of this function without messing with them previously (if you wish to process command-line arguments, you may use this software however you see fit, it's free software, after all).

```c
void shargutils_cleanup(void);
```
Call this whenever you're done, otherwise you'll have a memory leak of potentially x bytes, depending on how many arguments are passed.

```c
SHARGUTILS_ARGUMENT shargutils_register_argument(char** argument);
``` 
This registers a special argument as discussed in the introduction into the pattern recognition. The argument *argument* is a pointer to a c string which is the spelled-out version of the argument (for example, *argument* could be a reference to char* somestring = "--test"). This function returns a SHARGUTILS_ARGUMENT (which is an int) which is a handle for the special argument. Hold on to it, otherwise you can't really use the other functions of this library! 

```c
SHARGUTILS_BOOLEAN shargutils_get_flag_set(SHARGUTILS_ARGUMENT key);
```
This returns a SHARGUTILS_BOOLEAN (essentially an int, 0 is false, 1 is true) whether the argument *key* could be found in the list of arguments you passed to this library in the initialization function. *key* is the SHARGUTILS_ARGUMENT you get when you registered the argument you want to check against.

```c
char* shargutils_get_value_for_key(SHARGUTILS_ARGUMENT key);
```
This returns the value that follows the argument *key*. If none could be found or *key* is followed by another reserved argument, the char* returned by this function is NULL, so be sure to check for NULL, or your program might crash!

### A little demo program to show the functionality:

```c
#include "include/shargsutils.h"

int main(int argc, char** argv) {
  
  printf("This is the test program, hooray!\n");

  char* aflag = "--somecoolflag";
  char* amode = "--setsomemode";
  //we're checking for two custom arguments -> shargutils_initialize's first argument should be 2

  SHARGUTILS_ARGUMENT aflag_handle;
  SHARGUTILS_ARGUMENT amode_handle;

  shargutils_initialize(2, argc, argv);
  
  aflag_handle = shargutils_register_argument(&aflag);
  amode_handle = shargutils_register_argument(&amode);

  SHARGUTILS_BOOLEAN isaflagset = shargutils_get_flag_set(aflag_handle);

  if(isaflagset) printf("--somecoolflag was set, hooray!\n");

  char* custommode = shargutils_get_value_for_key(amode_handle);

  if(custommode != NULL) printf("--setsomemode received the following mode: %s\n", custommode);

  return 0;
}
```

Now, if we run this test program with the arguments
```shell
./testprogram --invalidflag --invalidmodeargument test123
```
the program will only output
```shell
This is the test program, hooray!
```

and terminate. If we run the test program again, but with the arguments
```shell
./testprogram --setsomemode amode --somecoolflag
```
The program will output
```shell
This is the test program, hooray!
--somecoolflag was set, hooray!
--setsomemode received the following mode: amode
```

Please note that you may pass --setsomemode mode and --somecoolflag in arbitrary order, as long as mode follows --setsomemode. This gives you a fairly flexible way to organize arguments.

If you have any questions about this library, please be sure to open an issue or tag me on twitter, I check github and twitter regularly. Anyways, I hope my tiny library made your day a bit better! :)