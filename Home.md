### Welcome to the TripManagement wiki!

##Git commands:

Open gitbash and navigate to your project path or open it there.

clone this repository with:
git clone https://github.com/xyleninja/TripManagement.git

Always Pull before you work, so there wont be conflicts. Pull gets you the most recent commit:
git pull origin master

Now you can work with it. Please don't change anything on the "master"-branch, open a new Branch with:
git branch yourBranchName

Switch to this branch:
git branch yourBranchName

Add/Change files for with your project.

Check what changed with:
git status

Add the changes with:
git add . (for all changes)
git add filename|foldername (for a specific file or folder)

If you are sure it works you can commit the changes with:
git commit -m "Your message(reason, type of change)"

Use "[Bugfix],[Update],[DELETED],[CREATED]" in the message to know exactly what it is on first sight. Not really needed but it looks more professional 🥇 

Finally push and share your version with all others with:
git push origin yourBranchName

It probably asks your for authentication, just enter your gitHub username and password.

Now all others can pull the changes with:
git pull origin yourBranchname

on gitHub you can create a PullRequest so it can be merged into the master branch.