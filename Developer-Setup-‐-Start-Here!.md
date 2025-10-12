# Windows Machine Setup

## Required Tools:

1. [Install FRC Game Tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html)
2. [Install WPILib](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) - Use the newest version available
* When installing, choose the Install for Everyone option, and Install VSCode as well
3. [Install Java 17 from Azul](https://www.azul.com/downloads/?version=java-17-lts&os=windows&package=jdk#zulu) - Choose the right one for your computer, likely the "x86 64-bit" one.
4. [Install IntelliJ IDEA](https://www.jetbrains.com/idea/download/other.html) - Latest version, "Windows x64 (exe)"
5. [Install Git for Windows](https://git-scm.com/downloads/win) - Latest "Windows/x64 Setup"

## Optional Tools:

1. [CTRE Phoenix Tuner X](https://apps.microsoft.com/detail/9nvv4pwdw27z) - This is used to configure any CTRE hardware on the robot (cancoders, pigeon2, Talon FX, etc)
2. [REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client) - Used to configure REV hardware like Spark MAX, Spark FLEX, etc

## Checkout some code

* Open the [2026_Swerve project on GitHub](https://github.com/RunnymedeRobotics1310/2026_Swerve).  This is the current code for our swerve testing robot.  On this screen you will see a green Code button, where we will get the URL to copy to our clipboard in order to check the code out on your computer:

<img width="1078" height="491" alt="2026_Swerve on GitHub" src="https://github.com/user-attachments/assets/1560f779-b096-4195-8ced-bca6d31f9c1b" />

* Click the copy symbol to copy the URL to your clipboard
* Press Windows Key + R, and type 'cmd' and hit enter.
* In the command line, type 'cd Documents' to change directories into the Documents folder, where we will keep all the code
* Check out the code by typing `git clone https://github.com/RunnymedeRobotics1310/2026_Swerve.git`
* Done!  Type `exit` to close the Command Line Terminal window.

## Open IntelliJ IDEA and configure it

* Open the code folder you checked out in the previous step:

<img width="1985" height="1625" alt="image" src="https://github.com/user-attachments/assets/a9301320-29ab-4580-89a5-1c07a5ad999c" />

<img width="1965" height="1617" alt="image" src="https://github.com/user-attachments/assets/7321d1b8-ca2f-4caa-949f-c5cfec38dcd1" />

* Trust the Documents folder, and exclude from Microsoft Defender:

<img width="1597" height="620" alt="image" src="https://github.com/user-attachments/assets/e4f8cea6-3fe0-48ca-8353-d2f3c2f0e271" />

* After it opens, you'll need to update and plugins that need updating, from the Gear icon on the top bar:

<img width="1137" height="1020" alt="image" src="https://github.com/user-attachments/assets/6f8a3dbb-0fd6-401a-a270-0e43a5272d12" />

* Enable auto-update and click update.  After you apply this, you will be prompted to restart the IDE.

<img width="1990" height="1510" alt="image" src="https://github.com/user-attachments/assets/e37ca3ed-76c2-4f87-871e-efa231eb8849" />

* After the restart, go back into Plugins and we will install a couple missing ones:

<img width="1040" height="830" alt="image" src="https://github.com/user-attachments/assets/328c2b29-fc0c-4c09-8e03-6cb6d57f1b8c" />

* Search for and Install the FRC plugin - if prompted to restart, don't yet.

<img width="2450" height="1832" alt="image" src="https://github.com/user-attachments/assets/d69ff18b-d11e-4547-b54d-051f3b4a8d01" />

* Search for and install the "google-java-format" plugin:

<img width="2455" height="1845" alt="image" src="https://github.com/user-attachments/assets/36bd877e-43aa-4413-a795-f299624f2650" />

* From the text in the README.md is a set of instructions you will need to put into Custom VM Options:

```
--add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED
```

<img width="3467" height="1942" alt="image" src="https://github.com/user-attachments/assets/0871f76c-d847-4462-8b96-50fd101cd81d" />

* Save the VM options file, and now restart the IDE.

<img width="1932" height="612" alt="image" src="https://github.com/user-attachments/assets/1744133d-164a-4bb9-a317-4d264f8270bd" />

* From the top bar Gear Icon, select Settings, and go to Tools | Actions on Save, and enable Reformat Code and Optimize Imports:

<img width="2470" height="1830" alt="image" src="https://github.com/user-attachments/assets/a6893503-223c-487c-9f77-6a83d5f361fd" />

* Setup is complete!