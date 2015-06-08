The following list shows the dependencies of each Kvasir module:

###Mpl 
* none

###Cmsis
* none

###Atomic
* Cmsis

###Register 
* Mpl

###Io
* Register
 * Mpl

###Startup
* Io
 * Register
   * Mpl

###Sm
* Register
 * Io
   * Mpl

