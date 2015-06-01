Installing PyQT 5 (http://pyqt.sourceforge.net/Docs/PyQt5/installation.html)

Install Mercurial:

    sudo apt-get install mercurial

Install Flex and bison:

    sudo apt-get install flex bison

Get latest SIP:
    
    hg clone http://www.riverbankcomputing.com/hg/sip

Prepare SIP:

    python build.py prepare

Configure SIP:

    python configure.py

Make sure Python-dev is installed:

    sudo apt-get install python-dev

Build SIP:

    sudo make
    sudo make install

Make sure Qt 5+ is installed: (see https://wiki.qt.io/Install_Qt_5_on_Ubuntu)
Note: use fake email address

Download and extract PyQT 5; enter directory:

    python configure.py

if error, try 
 
    python configure.py --qmake ~/Qt/5.4/gcc_64/bin/qmake 

Then build and install:

    make 
    make install

Install QT4 Designer:

    sudo apt-get install python-qt4 qt4-designer

Install .ui to .py file converter: 

    sudo apt-get install python-qt4 qt4-designer
