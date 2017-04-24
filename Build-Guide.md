# Building this project from sources
## Using IntelliJ

### Step 1
Download and install the following pre-requisite software.
* Java Development Kit 8 (JDK)
    * Download from http://www.oracle.com/technetwork/java/javase/downloads/index.html
* IntelliJ IDE
    * Download from https://www.jetbrains.com/idea/

### Step 2
Open IntelliJ and choose "Check out from Version Control" > "GitHub" on the splash screen.

Alternatively select "File" > "New" > "Project from Version Control" > "GitHub" from the main toolbar.

### Step 3
Enter the following as the "Git Repository URL":

    https://github.com/mbh95/tactics460.git

Choose a directory to save the project in and give the directory any name you like.

### Step 4
Choose to open the project you just created and a Gradle import window should appear.

On this window uncheck "Create separate module per source set" and press "OK" to continue.

### Step 5
Leave all three modules checked on the next Gradle window and press "OK".

### Step 6
Create a new Gradle run configuration for your project.

(Click the drop down arrow in the top right next to the "Make Project" button and select "Edit Configurations...". Next press the green '+' icon in the top left corner of the configuration window and choose "Gradle")

Name it something like "Desktop Launcher", choose ":desktop" as the Gradle project, and type "run" into the Tasks field.

### Step 7
Create another Gradle run configuration.

Name it something like "Texture Packer", choose ":core" as the Gradle project, and type "run" into the Tasks field.

### Step 8
Run the texture packer configuration to generate the game's sprite atlas files.

### Step 9
Run the desktop launcher configuration to play the game!
