The following are instructions for setting up the dependencies used by the SAVI project.

First, gather the required libraries. They are:

* Jason: [http://jason.sourceforge.net/wp/](http://jason.sourceforge.net/wp/)
Download jason and run its configuration tool located in libs/jason-x.x.jar to provide the path to the Java JDK. Setting system environment variables will not work.

* Processing: [https://processing.org/download/](https://processing.org/download/)
Download version 3.4.

* Mason: [https://cs.gmu.edu/~eclab/projects/mason/mason.19.jar](https://cs.gmu.edu/~eclab/projects/mason/mason.19.jar)

Next, build your project in your IDE of choice (such as Eclipse or IntelliJ). Add the jar files for Jason, Processing, and Mason to the project build path. These will include the jar files in:
* processing jar files located in processing-3.4/core/library
* jason-2.3.jar located in jason-2.3/libs
* mason.19.jar

Finally, set your project run configuration. The main program, which runs the simulator and a control station is located in savi.jason_processing.SAVI_Controller. The SAVI_Controller main method will set up the simulation as well as start the command station process (see line 72 of SAVI_Controller.java). To run only the command station, the main is located in savi.commandStation.CommandStationCore.