# Installation Guide

## Legal
All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## Normal installation
### Regular install
1. Download the StarMade-Starter.jar (Get it at http://www.starmade.org/download)
2. Download the stard installer: https://github.com/Jeryia/StarD/releases/download/0.3.0/stard-install.sh
3. Place both the StarMade-Starter.jar and the stard-install.sh files in the some directory
4. Run chmod 755 ./stard-install.sh
5. ./stard-install
# Note this one will want to run as root, or ask for your sudo password as it installs init scripts, and creates a user (starmade) to run the server as.

### Standalone
1. Download the StarMade-Starter.jar (Get it at http://www.starmade.org/download)
2. Download the stard installer: https://github.com/Jeryia/StarD/releases/download/0.3.0/stard-install.sh
3. Place both the StarMade-Starter.jar and the stard-install.sh files in the some directory
4. chmod 755 ./stard-install.sh
5. ./stard-install standalone
# Note this one does not require you to run it as root in any way, but will offer to install dependencies for you as root should you want to.

## Install From Source
### Before you install 
Check to ensure you have the following dependencies installed:
* perl >= 5
* perl File::Basename module
* perl File::Path module
* perl Text::ParseWords module
* perl Config::IniFiles module
* perl Cwd
* perl Proc::Daemon module
* perl XML::Merge
* bash
* python
* java (You need this to run starmade)
* StarMade-Starter.jar (Get it at http://www.starmade.org/download)

### Installation Instructions

1. First be sure you have the above dependencies installed.

2. Download the source, and perform the following commands as yourself:
    ```
    tar -xzvf stard.tar.gz
    cd stard-<version>
    ./configure
    make
    ```

3. root is required to install as it will be creating a starmade user to run everything under as well as putting the init script in place which must be done as root:
    ```
    sudo make install
    ```
4. Put the StarMade-Starter.jar file you downloaded in /var/starmade/tools/ (get it at http://www.starmade.org/download if you don't have it already)
    ```
    sudo cp StarMade-Starter.jar /var/starmade/tools/
    sudo chmod 644 /var/starmade/tools/StarMade-Starter.jar
    ```

5. This may take a long time to start, as it will use the StarMade-Starter to download starmade. You can watch the install by looking at the /var/starmade/stard/log/stard-launcher.out
    ```
    sudo service stard start
    ```

6. Check to make sure everything looks ok:
    ```
    sudo service stard status
    ```

7. Wait about a minute, it can take a minute before starmade to collect itself, then run the following to check to see if things are running ok:
    ```
    sudo /var/starmade/stard/bin/stard_test
    ```

8. If both of those come back ok, you should be set :). If not, it is now safe to begin crying :'(

### Troubleshooting
Issue: Server won't start

First, be sure you put the Starmade-Starter.jar in /var/starmade/tools/. Then check /var/starmade/stard/log/stard-launcher.out, to see if it appears to be doing something (it may be waiting for the StarMade-Starter to finish downloading starmade.



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH