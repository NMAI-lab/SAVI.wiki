<details><summary><b>Step 1: Download & Set-up Gradle</b></summary>
<p>

<blockquote>

Follow the instructions from the Gradle site <a href=https://gradle.org/install/>here</a>. 

Ensure that the gradle executable has been set-up in your path correctly by running the following in a command prompt or terminal:

```gradle -v```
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

<details><summary><b>Step 3a: Import Gradle Project (IntelliJ Users Only)</b></summary>
<p>
<blockquote>

1. Open IntelliJ IDEA

2. If you get the <b>Welcome to IntelliJ IDEA</b> dialog, continue to Step 3. Otherwise, skip to Step 4.

3. Import Project -> Skip to Step 5.

4. File -> New -> Project From Existing Sources

5. Navigate to where the repository was cloned, select the <b>build.gradle</b> file, and click <b>Ok</b>.

6. Ensure that "Use auto-import" is checked. Select the "Use local Gradle distribution" radio button, and ensure that <b>Gradle home</b> points to the directory where Gradle was installed. Leave all other options as-is and select <b>Ok</b>.

7. Allow IntelliJ some time to index the files, download the Gradle dependencies, and set-up the project. Once this is complete, your development environment has been set up.

</blockquote>
</p>
</details>

<details><summary><b>Step 3b: Import Gradle Project (Eclipse Users Only)</b></summary>
<p>
To be completed.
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
To be completed.
</p>
</details>
