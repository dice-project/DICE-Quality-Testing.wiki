# Installing QT-LIB

Checkout the project and include _qt-lib-1.0.0-jar-with-dependencies.jar_ in your Java classpath. 

You are now ready to use the QT library functions.

# Compiling QT-LIB

Checkout the project and run from the _trunk/_ directory

``mvn package``

The _qt-lib-1.0.0-jar-with-dependencies.jar_ file is now available under the _target/_ directory.

# Installing QT-GEN

Check out the entire repository. 

``svn co https://github.com/dice-project/DICE-Quality-Testing/``

Start MATLAB from the DICE-Quality-Testing folder.

``
cd qt-gen/; addpath(genpath(pwd))
``

QT-GEN is now ready for use. 

