# Sign into GitHub

* If you don't already have a GitHub account, go to GitHub and signup.
* On Teams, request to be added to the 2026_Programmers team.
* If you have an account, make sure you're logged in on your browser

* Go to Settings from the Gear icon on the top right bar
* Go to Version Control | GitHub
* Hit the "+" icon to add an account, and choose "Login with GitHub"

<img width="982" height="723" alt="CleanShot 2025-10-12 at 16 30 28" src="https://github.com/user-attachments/assets/fe5835ab-ec06-42f9-a551-339fb0b04ec3" />

* You will go through some redirects on the web and your account will be added to IntelliJ IDEA once you accept/complete.

# How to Build and Deploy

* The first time after you have opened a new project / checked out cocde, you will need to open the Gradle window and find both the `build` and `deploy` options - they're hidden in the gradle elephant icon:

<img width="465" height="494" alt="CleanShot 2025-10-12 at 15 54 49" src="https://github.com/user-attachments/assets/ef1c54c3-7634-4fff-b863-fabe430d214d" />

* Expanding `Tasks | build` and `Tasks | deployutils` will reveal the targets:

<img width="406" height="756" alt="CleanShot 2025-10-12 at 15 54 23" src="https://github.com/user-attachments/assets/d264b5ed-4c09-447f-9ffa-a41f4b8769f0" />

* Right click on `build` and choose `Run 'Build Robot'

<img width="504" height="669" alt="CleanShot 2025-10-12 at 15 56 28" src="https://github.com/user-attachments/assets/7f937b62-c931-4bfc-b0b1-5fae0a1a9b5c" />

* The first time, you need to be internet connected.  It will download dependancies, and at the end you should see "BUILD SUCCESSFUL":

<img width="1249" height="335" alt="CleanShot 2025-10-12 at 15 57 13" src="https://github.com/user-attachments/assets/c1b56489-6780-43e8-8b7d-793bb190358f" />

* You can do the same with Right Click `deploy` when you are connected to a robot.

* From now on, the Build and Deploy options will be present in your top bar, and you just need to choose them from the Drop Down and hit the Run button:

<img width="1401" height="366" alt="CleanShot 2025-10-12 at 15 59 01" src="https://github.com/user-attachments/assets/55689e88-2981-4c04-84d4-2c553206cc93" />

