[Same set of setting](https://github.com/tejasce/stm-main/wiki/Building) applies to OSX as Linux. On OSX, however, some of the GNU tools are preferred and this page documents what was installed for repo to build OOTB on OSX.

#### Tools for building `stm-main` OOTB
*gnu make*
```
brew install make
echo "alias make='/usr/local/opt/make/libexec/gnubin/make'" >> ~/.bashrc
```
*gnu sed*
```
brew install --default-names gnu-sed
echo "alias sed='/usr/local/opt/gnu-sed/libexec/gnubin/sed'" >> ~/.bashrc
```
*realpath*
```
brew install coreutils
```
*for Qt to work from within buildenv-shell (for ROS work)*
Install [XQuartz](https://www.xquartz.org) and *libxcb*
```
brew install libxcb
```