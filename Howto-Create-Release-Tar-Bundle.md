THIS TEXT IS MOST CERTAINLY OBSOLETE.<br>
COPIED FROM SourceForge.<br>
ORIGINALLY CREATED THERE BY Jim Mankovich AGES AGO.

* Tag the `ipmitool` source files you want to release.
* Checkout the `ipmitool` source based on the tag:
  ```bash
  git checkout -b ipmitool-1.8.16 IPMITOOL_1_8_16
  ```
* Change configure.ac ipmitool version number to match above tag.
  ```autoconf
  configure.ac:AM_INIT_AUTOMAKE([ipmitool], [1.8.16])
  ```
* `./bootstrap`
* `./configure`
* `make`
* `make clean`
* `make dist` - this will create the two tar bundles:
  * iipmitool-1.8.16.tar.bz2  
  * ipmitool-1.8.16.tar.gz
* Create a README.txt file from the ChangeLog containing only the changes applied since the last release
* Upload ipmitool-1.8.16.tar.bz2  ipmitool-1.8.16.tar.gz and README.txt to Releases on GitHub and make the ipmitool-1.8.16.tar.bz2 file the default released bundle.

