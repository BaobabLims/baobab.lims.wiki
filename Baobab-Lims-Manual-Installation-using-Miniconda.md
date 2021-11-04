## 1.  Install Miniconda

1.1   $ wget https://repo.anaconda.com/miniconda/Miniconda2-latest-Linux-x86_64.sh
1.2  $ bash /home/baobab/Miniconda2-latest-Linux-x86_64.sh
1.3  $ source /home/baobab/.bashrc

## 2.  Create a new Python environment and activate the environment.

1.1  $ conda create –name baobab senaite python=2.7
1.2  $ conda activate baobab

You can test to see which python is in use
$ which python
/home/baobab/miniconda2/envs/baobab/bin/python

## 3.  Install System dependencies

3.1  $ sudo apt install build-essential
3.2  $ sudo apt install python2.7 python2.7-dev
3.3  $ sudo apt install libxml2 libxml2-dev libxslt1.1 libxslt1-dev
3.4  $ sudo apt install libffi-dev libcairo2 libpango-1.0-0 libgdk-pixbuf2.0-0 libpangocairo-1.0-0 libgdk-pixbuf2.0-0
3.5  $ sudo apt install zlib1g zlib1g-dev

## 4.  Download the Plone unified installer

4.1   $ wget –no-check-certificate https://launchpad.net/plone/4.3/4.3.19/+download/Plone-4.3.19-UnifiedInstaller.tgz
4.2  $ tar xzf Plone-4.3.19-UnifiedInstaller.tgz
4.3  $ cd Plone-4.3.19-UnifiedInstaller

## 5.  Install Plone

5.1  $ ./install.sh standalone --target=/home/baobab --instance=baobablims –password=admin

## 6.  Prepare buildout.cfg file

6.1  $ cd /home/baobab/baobablims
6.2  $ vim buildout.cfg
eggs = 
    Plone
    Pillow
    bika.lims
    baobab.lims
    graphite.theme
develop = 
    src/bika.lims
    src/baobab.lims
    src/graphite.theme

[versions]
zc.buildout =
setuptools =
Pillow = 5.1.0
cssselect2 = 0.2.2
soupsieve = 1.9.5
xlsxwriter = 2.0.0
werkzeug = 1.0.1

buildout.sanitycheck = 1.0.2
collective.recipe.backup = 4.0
plone.recipe.unifiedinstaller = 4.3.2
Products.DCWorkflow = 2.2.4


## 7.  Upgrade pip, setuptools and zc.buildout

7.1  prepare a requirements.txt file 

$ cd /home/baobab/baobablims
$ cat << EOF > requirements.txt
setuptools==39.2.0
zc.buildout==2.13.2
pip==19.3.1
EOF
7.2  which pip
/home/baobab/miniconda2/envs/baobab/bin/pip
7.3  $ pip install -r requirements.txt

## 8.  Run buildout

8.1  which buildout    -->   /home/baobab/miniconda2/envs/baobab/bin/buildout
8.2  PYTHONHTTPSVERIFY=0 buildout

## 9.  Start baobab

9.1  bin/instance fg
2019-09-14 09:59:44 INFO Zope Ready to handle requests
