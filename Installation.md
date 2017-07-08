# Getting started with QT-LIB

You can automatically retrieve the JAR from Maven Central. You will need to add this dependency to your _pom.xml_ file:

```
<dependency>
    <groupId>com.github.dice-project</groupId>
    <artifactId>qt-lib</artifactId>
    <version>1.0.0</version>
</dependency>
```

Alternatively, checkout the project and include _qt-lib-1.0.0-jar-with-dependencies.jar_ in your Java classpath. 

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

