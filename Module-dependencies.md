The following list shows the dependencies of each Kvasir module:

### Mpl 
* none

### Cmsis
* none

### Interrupt
* none

### Tags
* none

### Atomic
* Cmsis

### Register 
* Mpl

### Io
* Register
 * Mpl

### SystemClock
* Tags
* Mpl

### Startup
* Register
  * Mpl
* Interrupt
* SystemClock
  * Tags
  * Mpl

### Sm
* Register
 * Io
   * Mpl

### Chip
The chip files are collections of processor dependent predefinitions. Depending on the file in question many dependences are possible. However at least the following are required:
* Io
 * Register
   * Mpl 
* SystemClock
 * Tags
 * Mpl
