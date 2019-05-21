<details><summary><b>Step 1: Download & Set-up Gradle</b></summary>
<p>

<blockquote>

Follow the instructions from the Gradle site <a href=https://gradle.org/install/>here</a>. 

Ensure that the gradle executable has been set-up in your path correctly by running the following in a command prompt or terminal: ```gradle -v```

<b>Please restart any open IDEs so that they pick up the changes to the PATH variable.</b>
</blockquote>
</p>
</details>

<details><summary><b>Step 2: Clone Repository</b></summary>
<p>
<blockquote>

Clone the repository by running the following command:

`git clone https://github.com/NMAI-lab/SAVI.git`
</blockquote>
</p>
</details>

<details><summary><b>Step 3a: Command Line Project (No IDE)</b></summary>
<p>
<blockquote>

This project can be run from the command line using Gradle. Please skip to step 4.

</blockquote>
</p>
</details>

<details><summary><b>Step 3b: Import Gradle Project (IntelliJ Users Only)</b></summary>
<p>
<blockquote>

1. Open IntelliJ IDEA

2. If you get the <b>Welcome to IntelliJ IDEA</b> dialog, continue to Step 3. Otherwise, skip to Step 4.

3. Import Project -> Skip to Step 5.

4. File -> New -> Project From Existing Sources

5. Navigate the dialog box to where the repository was cloned, select the <b>build.gradle</b> file, and click <b>Ok</b>.

6. Ensure that "Use auto-import" is checked. Select the "Use local Gradle distribution" radio button, and ensure that <b>Gradle home</b> points to the directory where Gradle was installed. Leave all other options as-is and select <b>Ok</b>.

7. Allow IntelliJ some time to index the files, download the Gradle dependencies, and set-up the project. Once this is complete, your development environment has been set up.

</blockquote>
</p>
</details>

<details><summary><b>Step 3c: Import Gradle Project (Eclipse Users Only)</b></summary>
<p>
<blockquote>

1. Open Eclipse

2. File -> Import... -> Gradle -> Existing Gradle Project -> Click <b>Next</b>.

3. Click <b>Next</b> if you get the Welcome Screen

4. Under <b>Project root directory</b>, enter the path for the cloned repository. Click <b>Finish</b>.

5. The project has been imported successfully.

</blockquote>
</p>
</details>

<details><summary><b>Step 4: Running the Simulation</b></summary>
<p>
<blockquote>
There are two ways of running the simulation:

1. <b>Using an IDE (Eclipse / IntelliJ / etc.)</b>: You can start the simulation by running the SAVI_Controller class, located in savi/simulation.

2. <b>Using a command prompt or terminal</b>: ```gradle run```
</blockquote>
</p>
</details>

<details><summary><b>Optional: Creating a Runnable Jar File</b></summary>
<p>
<blockquote>

Creating a cross-platform JAR for the simulation can be done in one simple command: ```gradle buildJar```.

The JAR file will be located under build/libs.

</blockquote>
</p>
</details>

<details><summary><b>Additional Gradle Resources for Getting Started</b></summary>
<p>
<blockquote>

Gradle utilizes the same project structure as Maven, so you can use this resource to understand how the project is laid out: [Directory Structure](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)

An additional resource for understanding Gradle directories and files can be found [here](https://docs.gradle.org/current/userguide/organizing_gradle_projects.html).


</blockquote>
</p>
</details>
