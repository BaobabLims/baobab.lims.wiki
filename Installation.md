### Table of content
1. [Plone Installation](#plone-installation)
  * [Plone dependencies](#plone-dependencies)
  * [Download Plone 4.3 Unified Installer](#download-plone-43-unified-installer)
  * [Install Plone](#install-plone)
2. [Install Baobab LIMS](#install-baobab-lims)
3. [Test your installation](#test-your-installation)

### Plone Installation
This help page shows how to install Plone on Ubuntu Linux system. For an installation in an other operating system check the Plone online documentation, [here](http://docs.plone.org/4/en/manage/installing/installation.html). The installation process requires root privileges and have some basic knowledge in working with Linux command lines using a Terminal. If you are not familiar with UNIX operating system, in general, read this tutorial [Linux shell tutorial](http://linuxcommand.org/learning_the_shell.php) 

#### Plone dependencies
To run correctly, `Plone` framework requires the installation of additional system packages. Without those packages available in your system Plone will not compile.

    sudo apt-get install build-essential gcc python-dev git-core libffi-dev
    sudo apt-get install libpcre3 libpcre3-dev autoconf libtool pkg-config
    sudo apt-get install zlib1g-dev libssl-dev libexpat1-dev libxslt1.1
    sudo apt-get install gnuplot libcairo2 libpango1.0-0 libgdk-pixbuf2.0-0

#### Download Plone 4.3 Unified Installer
The product Baobab LIMS is implemented and tested with Plone 4.3.11, a version released in 2016-09-12. You can download Plone 4.3.x by visiting [Plone site](https://plone.org/download) and click on the Unified installer of your choice or use `wget` command line in your terminal with the path to the Plone version to install.

     wget --no-check-certificate https://launchpad.net/plone/4.3/4.3.11/+download/Plone-4.3.11-r1-UnifiedInstaller.tgz
   
Depending in the option used for the download, the installer would be in `~/Downloads` directory if the download has been done from the Plone site. If the second option rather used i.e, the `wget` command line, the installer should be downloaded into the current directory. 

#### Install Plone
To continue the installation, in your terminal change directory into the folder containing the downloaded file then run the following command line to unpack the archive file.

    tar -xf Plone-4.3.11-UnifiedInstaller.tgz

Change to the extracted folder `cd Plone-4.3.11-UnifiedInstaller` in your terminal, and run this next command to install Plone

    ./install.sh --target=/usr/local/Plone --build-python zeo

where `--target` parameter used to specify the path to the installation folder, `--build-python` to add and build `Python` package in your system, this is optional if `Python` already exist and finally `zeo` option to install `Plone` as a Client-Server application. Plone requires Python2.7 to work.
Run `./install.sh --help` to get the full list of the available parameters and their meaning.

### Install Baobab LIMS
In the new folder created `/usr/local/Plone` exists another folder named `zeocluster`. This folder contains `buildout.cfg` configuration file. Find, in that file, the section beginning with eggs=, and add baobab.lims and bika.lims to the existing entries. Bika LIMS is a dependency that Baobab LIMS needs to function. Some modules in Baobab LIMS reference other modules in Bika LIMS.

    eggs =
        Plone
        Pillow
        baobab.lims
        bika.lims

For developers that intend to make changes to the source code, you need first add to the section `developer =` the path to your version of Baobab LIMS that should be in your local machine. By convention it's preferable to put the source code in `zeocluster/src` of your Plone installation folder.

    developer =
        src/baobab.lims
        src/bika.lims

Use `git clone` or `fork` this project to have your own copy in your local machine. For any change that you judge interesting and useful for the community please create a Pull request to us then let us know if you want to become a collaborator in Baobab LIMS project. 

**Note** for now you need to switch to the `inventory` branch of bika.lims. This branch contains modifications needed by Baobab LIMS. In the future, a fork version of Bika LIMS will be created and used instead of using a branch.

In production mode, add Biobab LIMS to the `sources` section of your configuration file. The sources will be automatically fetched to the src folder of your Plone installation.

    [sources]
    baobab.lims = git https://github.com/hocinebendou/baobab.lims.git branch=master
    bika.lims = git https://github.com/bikalabs/bika.lims.git branch=inventory

Save the file, and then run `bin/buildout`.  Buildout will download and install all remaining dependencies.
> If you created a root installation using sudo, you will need to run buildout like this:

    sudo -u plone_buildout bin/buildout

#### Test your installation
First, you will need to start the zeoserver (this is the database process).

    bin/zeoserver start

To start a Plone client debug mode, run this command:

    bin/client1 fg

If you installed Plone using a root installation, you will need to use the following commands instead:

    sudo -u plone_daemon bin/zeoserver start
    sudo -u plone_daemon bin/client1 fg

Note any error messages, and take corrective action if required. If no errors are encountered, you can press Control+C to exit.

Open this link [http://localhost:8080/](http://localhost:8080/) in your preferred browser and start working with Baobab LIMS. Enjoy it!

In production mode, other important tools need to be installed and configured, like `Supervisorctl` and `nginx`. Plone site has this [article](http://docs.plone.org/manage/deploying/production/ubuntu_production.html) detailing the process to follow that shows how to add those tools. 