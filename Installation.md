# Installing QT-LIB

Checkout the project and include _qt-lib-1.0.0-jar-with-dependencies.jar_ in your Java project directories. You are now ready to use the QT library functions.

# Installing QT-GEN

Check out the entire repository. 

``svn co https://github.com/dice-project/DICE-Quality-Testing/``

Start MATLAB from the DICE-Quality-Testing folder.

``
cd qt-gen/; addpath(genpath(pwd))
``

QT-GEN is now ready for use. For an example, run:

``
qt_gen_main
``

The example reads _wc2014-100.json_ and generates the new trace _wc2014-generated.json_. The number of messages included in the new trace can be defined through the _nMessages_ parameter in _qt_config.xml_.