Team Project Sync

Machine Test: Git & GitHub (Day 3) – Remote Repository Connection, Cloning & Synchronization

	
Student Name	Ajosh Varghese
Batch Name	____________________
Machine Test Title	Remote Repository Connection, Cloning & Synchronization
Repository	team-project-sync
Repository Link	https://github.com/ajoshvarghese94/team-project-sync


Completed Tasks
Task	Description	Commands Used
1	Create remote repository	Created team-project-sync on GitHub (public, with README.md)
2	Clone the repository	git clone <repository-url>, cd team-project-sync, pwd, ls, git status, git remote -v
3	Local change and push	nano project-notes.txt, git add project-notes.txt, git commit -m "Add project notes", git push origin main
4	Update made on GitHub	Edited README.md on GitHub, then git status, git pull origin main
5	Second local clone	git clone <repository-url> team-project-review, pwd, git remote -v, git branch --show-current, git log --oneline -5
6	Fetch vs pull	git fetch origin, git status, git log --oneline --all -5, git pull origin main
7	Remote configuration checks	git remote -v, git remote get-url origin, git branch -vv, git status

Explanations
Task 2: Why does git clone create a new folder and set up origin?

git clone creates a new folder named after the repository, to hold the downloaded files and the full history. It also sets up a remote called origin that points to the GitHub URL, so we can use git push and git pull without typing the URL each time.

Task 5: How is the second clone different from the first?

The second clone is a separate folder with its own copy of the files and its own .git history, but it connects to the same GitHub repository. Changes made in one folder do not appear in the other until they go through GitHub using push and pull. It is like two teammates working on the same project.

Task 6: What does git fetch update, and why does it not merge?

git fetch downloads the new commits from GitHub and updates the remote-tracking branch (origin/main). It does not change our working files or our local branch. It does not merge automatically, so we can first check what changed and then decide whether to merge. git pull is fetch plus merge in one step.

Task 7: What does each command display?
git remote -v lists the remotes with their fetch and push URLs.
git remote get-url origin prints only the URL of origin.
git branch -vv lists local branches with the latest commit and the remote branch each one tracks, for example main [origin/main].
git status shows the current branch and whether it is up to date with the remote.

What is the purpose of origin? It is the default name for the remote repository we cloned from. It is a short name for the URL.

Can a local repository have more than one remote? Yes. For example, origin and backup can both be added.

Screenshots

Task 1: Repository created on GitHub (with README.md)

![Task 1](Task1.png)

Task 2: First clone and git remote -v

![Task2](Task2.png)

Task 3: Local commit pushed successfully

![Task 3](Task3.png)

Task 4: GitHub-side README update pulled into the local project

![Task 4](Task4.png)


Task 5: Second clone and remote configuration

![Task 5](Task5.png)

Task 6: git fetch followed by git pull

![Task 6](Task6.png)

Task 7: Remote configuration checks

![Task 7](Task7.png)

Interview and Concept Question Answers

1. What is the difference between git clone and git remote add origin?
git clone downloads an existing remote repository to our computer, with all files and history, and sets up origin automatically.
git remote add origin <url> only connects an existing local repository to a remote URL. It does not download anything.

2. Does cloning copy only the latest files, or does it also bring repository history?

It brings the full history: all commits, branches, and tags, along with the latest files. We can run git log right after cloning and see all the earlier commits.

3. What is the difference between git fetch and git pull?
git fetch only downloads the new changes from the remote. It does not change our working files or branch.
git pull does a fetch and then merges the changes into our current branch.

git pull = git fetch + git merge.

4. If a teammate updates GitHub, how do you bring those changes into your local project?

Run git pull origin main. This downloads the new commits and merges them. Or we can run git fetch origin first to look at the changes, and then merge them.

5. What happens if you run git clone again into a folder that already exists?

If the folder already exists and is not empty, Git shows an error: "destination path already exists and is not an empty directory", and nothing is cloned. If the folder is empty, the clone works. To fix it, use a different folder name or delete the old folder.

6. What does origin mean? Is it a special Git keyword or a conventional remote name?

origin is only a conventional name, not a special keyword. Git uses it as the default name when we clone. We can rename it (git remote rename origin <new-name>) or use any other name for a remote, such as backup.

7. What is the difference between a local repository and a remote repository?
Local repository: stored on our own computer. We can work without internet, and only we can see it.
Remote repository: stored on a server like GitHub. It is shared, and the whole team can access it.

We send changes between them using git push and git pull.

8. Why should you run git pull before starting work on a shared project?

To get the latest changes made by teammates, so we start from the newest version. This avoids working on old code, and it reduces merge conflicts and rejected pushes later.

9. What is a merge conflict, and when might it occur during pull?

A merge conflict happens when Git cannot merge changes automatically, usually because two people changed the same lines of the same file. It can occur during git pull, because pull merges the remote changes into our local work. Git marks the conflict in the file, and we must fix it by hand, then git add and commit.

10. How can you check which remote URL is connected to your local repository?

Run git remote -v (shows all remotes with their URLs), or git remote get-url origin (shows only the URL of origin).

Bonus Practical Answers

Q1. Clone a repository into a custom folder name using one command

git clone <repository-url> my-custom-folder

Q2. Add a second remote named backup and verify both remotes

git remote add backup <backup-repository-url>
git remote -v

The output shows both origin and backup.

Q3. Change the URL of the origin remote and verify the updated URL

git remote set-url origin <new-url>
git remote get-url origin

Q4. Download remote updates without merging them

git fetch origin

Q5. Connect a project created with git init to an existing GitHub repository

git init -b main
git add .
git commit -m "Initial commit"
git remote add origin <repository-url>
git push -u origin main

Why this is different from cloning: with git init, we start with a local project and link it to GitHub ourselves using git remote add origin, and the history starts fresh. With git clone, Git downloads the project, brings the existing history, and sets up origin automatically.

Workflow Demonstrated

Create Remote → Clone to Local → Modify → Commit → Push → Update on GitHub → Fetch → Pull → Verify in Second Clone

Summary

In this test I created a GitHub repository, cloned it to my computer, made a change and pushed it, edited a file on GitHub and pulled the update, worked from a second clone, and learned the difference between git fetch and git pull. I also checked the remote configuration and learned how connecting an existing project differs from cloning.