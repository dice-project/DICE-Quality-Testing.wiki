# QT-LIB

Sample topologies are provided in the [examples folder](https://github.com/dice-project/DICE-Quality-Testing/tree/master/qt-lib/src/main/com/github/dice-project/qt/examples). In particular:

* BasicExclamationTopology.java: a variant of the classic WordCount exclamation topology where QT injects automatically tuples parsed from _test.json_. In the release this is a file integrated in the QT jar file. The change this file, change the JSON file name in the Maven _pom.xml_ file
* ExclamationTopology.java: This is a variant of the BasicExclamationTopology that cyclically increases the QT load until matching a predefined criterion, such as reaching a target bolt capacity as seen from the StormUI or the DICE Monitoring Platform (DMON).

Run 
``
mvn package
``
to build the target topology. This can be submitted to a Storm testbed as usual. The Maven _pom.xml_ file is configured to build by default ExclamationTopology, change

_com.github.dice-project.qt.examples.ExclamationTopology_

inside _pom.xml_ to

_com.github.dice-project.qt.examples.BasicExclamationTopology_

to build _BasicExclamationTopology_.

# QT-GEN

An example is provided in both source code and binary distributions. 

In the source code distribution, after adding the qt-gen folders to the path, run:
``
qt_gen_main
``

The example reads _wc2014-100.json_ and generates the new trace _wc2014-generated.json_. The number of messages included in the new trace can be defined through the _nMessages_ parameter in _qt_config.xml_.
