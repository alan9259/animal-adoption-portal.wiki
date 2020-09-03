https://azuresprintcommon.blob.core.windows.net/content/githubdevops/challenges/teams-based/challenge1/README.html

Challenge 1: Introduction to GitHub and Azure DevOps
TAA has just handed over access to the existing codebase to you. Your challenge is to plan out the project tasks and load the code into a GitHub repository. DevOps concepts covered:

Planning
Coding
Exercise 1
In this exercise you will get to know the members of your team, decide on a team mascot and get familiar with Microsoft Teams.

Open Microsoft Teams and find your team's channel.
Introduce yourself to the rest of the team and your team coach.
As a team, choose an animal to act as your team's mascot.
Hints
Details on how you can connect to teams using the lab accounts can be found on your desk.
You can attach media to posts in Teams. Add a photo (such as your team's animal) in your introduction message. Bonus points if you use a gif.
Helpful resources
Microsoft Teams Documentation
List of Domesticated Animals
Exercise 2
Now it's time to see what the current code base looks like and then import it into your team's GitHub repository.

Sign in to GitHub using your personal account.
Nominate 1 person from your team to add the following repository into a GitHub repository for your team:
Animal Adoption Portal
(Only 1 person from your team should complete the import)
Ensure that your whole team can access the imported repository.
The repository contains TAA's existing codebase that you will be extending.

Note - this code has been built specifically for these labs and should not be adapted for production workloads.

Hints
There are multiple ways to add a repository - feel free to experiment!
Remember to use the online documentation and the helpful resources provided to find methods to complete each challenge.
For the cloned approach, please prefix your repository name with "azure-sprint-devops".
If you get stuck, talk to your coach!
Helpful resources
GitHub Repository Documentation
The difference between forking and cloning a repository
Exercise 3
Let's get the code running on your local machine.

Clone the code from the GitHub repository onto your own development machine.
Get the code running!
Hints
If you do not have a machine with .NET Core 3 SDK installed talk to the coach for assistance
If in doubt on how to run the solution, refer to the project's README.
If you get stuck, talk to your coach!
Helpful resources
Cloning a repository
Debugging a .NET Core Application
Exercise 4
Planning is an important part of the DevOps lifecycle. Azure DevOps allows you to collaborate and plan together using Azure Boards.

Looking around the web portal you ran in the previous step you will notice a few placeholders that need to be updated to match the animal your team chose.

Sign in to Azure DevOps using the credentials provided to you.
Click on the Teams project with your name and familiarize yourself with the environment.
As a team, plan how you will modify the code you cloned in the previous exercise to remove the placeholders.
Create tasks based off of your plan and assign them to the members of your team.
Demonstrate to your coach how you are planning the work using Azure Boards.
Changes:

Change the placeholder rock information (name, description & age) to have your team animal's details - AnimalAdoption.Common.Logic\AnimalService.cs
Change the images to serve up your team animal - AnimalAdoption.Web.Portal\wwwroot\images\pets\*.jpg
Change the placeholder image to a picture of your team animal - AnimalAdoption.Web.Portal\wwwroot\images\auth\placeholder.jpg
Change the placeholder name that is returned to the front end portal in the hello text - AnimalAdoption.Common.Logic\LoginService.cs
You do not need to make any code changes in this step

Hints
There is no correct way to plan for work. As different methods of planning trade-off between visibility of work, accuracy of time quoted and time spent in the planning phase, it is important to choose a planning method that works for you.
It may be useful to search through the code for "Placeholder" to ensure you have planned out the entire scope of work.
Your team coach is there to guide you and answer any Azure DevOps questions you have - call on them if you get stuck!
Helpful resources
Add work items to your board
Exercise 5
Before starting any development work it is a good time to experiment and get familiar with methods of branching that you can use during your development lifecycle.

GitHub protected branches are also worth investigating to ensure code review and the branching strategy you select is enforced for any developers who may work on the same code base in the future!

Choose a branching strategy.
Configure a branch policy to match it.
Hints
Refer to the links below for guidance and introduction to various branching strategies.
Some linked documentation may use the term master to refer to the main development branch. In the context of Git branches, these terms are equal.
Helpful resources
GitHub flow
Defining the mergeability of pull requests
Adopt a Git Branching Strategy
GitHub protected branches
How Microsoft uses Git
Git Tags
Exercise 6
Now that we have a strategy, let's proceed with following our plan!

Following your team's plan in the previous exercise, change the placeholders in the sample code using your chosen branching & peer review strategy.
Show your coach the final product to proceed to the next step!
Hints
Exercise 4 lists all the required changes, as well as the file location of where the change needs to be made.
You may have to restart the web application to be able to see your changes.
This exercise is not a test of your development skills, if you do not know C# ask your coach to help out!
Don't forget to link work items to your pull requests.
Helpful resources
Link work items