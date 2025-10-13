# Windows Machine Setup

## Required Tools

1. [Install WPILib](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) - Use the newest version available. When installing, choose the Install for Everyone option, and Install VSCode as well.
1. [Install FRC Game Tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html)
1. [Install Java 17 from Azul](https://www.azul.com/downloads/?version=java-17-lts&os=windows&package=jdk#zulu) - Choose the right one for your computer, likely the "x86 64-bit" one.
1. [Install IntelliJ IDEA](https://www.jetbrains.com/idea/download/other.html) - Latest version, "Windows x64 (exe)"
1. [Install Git for Windows](https://git-scm.com/downloads/win) - Latest "Windows/x64 Setup"

## Optional Tools

1. [CTRE Phoenix Tuner X](https://apps.microsoft.com/detail/9nvv4pwdw27z) - This is used to configure any CTRE hardware on the robot (cancoders, pigeon2, Talon FX, etc)
1. [REV Hardware Client](https://docs.revrobotics.com/rev-hardware-client) - Used to configure REV hardware like Spark MAX, Spark FLEX, etc
1. [Balena Etcher](https://docs.limelightvision.io/docs/resources/downloads#balena-etcher-flash-tool) - Used to update Limelight Vision firmware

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

<img width="979" height="801" alt="CleanShot 2025-10-12 at 16 02 05" src="https://github.com/user-attachments/assets/4d284540-3639-4316-a3eb-2cb3e18b0387" />

<img width="812" height="522" alt="CleanShot 2025-10-12 at 16 02 29" src="https://github.com/user-attachments/assets/c059d7be-8502-40ab-9c89-0981d8567f18" />

* Trust the Documents folder, and exclude from Microsoft Defender:

<img width="788" height="301" alt="CleanShot 2025-10-12 at 16 02 45" src="https://github.com/user-attachments/assets/f57d773b-ffdc-49bc-b6e9-655ca9439f53" />

* After it opens, you'll need to update and plugins that need updating, from the Gear icon on the top bar:

<img width="565" height="504" alt="CleanShot 2025-10-12 at 16 03 03" src="https://github.com/user-attachments/assets/31310ee7-857b-4ff0-b58d-83fbfff9c811" />

* Enable auto-update and click update.  After you apply this, you will be prompted to restart the IDE.

<img width="993" height="747" alt="CleanShot 2025-10-12 at 16 03 22" src="https://github.com/user-attachments/assets/3b8325f9-cb72-4727-b945-fc5684a82197" />

* After the restart, go back into Plugins and we will install a couple missing ones:

<img width="510" height="410" alt="CleanShot 2025-10-12 at 16 03 41" src="https://github.com/user-attachments/assets/e597697b-6440-41b8-9e98-bfcc823bffcf" />

* Search for and Install the FRC plugin - if prompted to restart, don't yet.

<img width="1222" height="506" alt="CleanShot 2025-10-12 at 16 03 58" src="https://github.com/user-attachments/assets/6699b5be-c1b9-4243-bf58-4e7884117198" />

* Search for and install the "google-java-format" plugin:

<img width="1221" height="464" alt="CleanShot 2025-10-12 at 16 04 18" src="https://github.com/user-attachments/assets/6e3951b2-8368-43b9-bf27-88632c75bdc5" />

* From the text in the README.md is a set of instructions you will need to put into Custom VM Options:

```
--add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.code=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.file=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.parser=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.tree=ALL-UNNAMED
--add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED
```

<img width="1714" height="963" alt="CleanShot 2025-10-12 at 16 04 37" src="https://github.com/user-attachments/assets/0873980a-1785-40e7-82c3-1a31986f8652" />

* Save the VM options file, and now restart the IDE.

<img width="958" height="298" alt="CleanShot 2025-10-12 at 16 04 59" src="https://github.com/user-attachments/assets/bfa83afb-e178-41e6-93bb-94b21eb16560" />

* From the top bar Gear Icon, select Settings, and go to Tools | Actions on Save, and enable Reformat Code and Optimize Imports:

<img width="1223" height="912" alt="CleanShot 2025-10-12 at 16 05 18" src="https://github.com/user-attachments/assets/59b91b58-3c9e-45d2-a96e-72ae004c90d2" />

* This formatting setting also needs to be set for all future projects, so from the File menu, find `New Projects Setup` and `Settings for New Projects` and enable the same two settings:

<img width="711" height="599" alt="CleanShot 2025-10-12 at 20 04 50" src="https://github.com/user-attachments/assets/042ac810-321a-4a87-94a8-ceb9dfb59f62" />

* Also enable google-java-format under Other Settings

<img width="973" height="716" alt="CleanShot 2025-10-12 at 22 41 07" src="https://github.com/user-attachments/assets/d32737ff-5b4b-4877-b3e6-5d6ac5b226ce" />


* Setup is complete!