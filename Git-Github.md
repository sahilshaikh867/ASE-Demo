# **Git & GitHub Practical 01 – From Installation to Collaborative Development**

**Level:** Beginner to Intermediate\
**Platform:** AWS EC2\
**Operating system:** Amazon Linux 2023\
**Project:** CloudStack – Cloud & DevOps Website\
**Tools:** Git, GitHub, Linux CLI, GitHub CLI

In this practical, we will create a website on our AWS Linux server, manage its source code using Git, upload it to GitHub, create branches, modify files, resolve merge conflicts and understand how developers collaborate in real-world IT companies.

We will start from absolute zero. No previous Git knowledge is required.

## **1. Complete practical roadmap**

| Stage | Practical                                       |
| ----- | ----------------------------------------------- |
| 01    | Understand Git and GitHub                       |
| 02    | Install Git on Amazon Linux                     |
| 03    | Configure Git username and email                |
| 04    | Create a GitHub account and repository          |
| 05    | Install GitHub CLI and configure authentication |
| 06    | Create an HTML, CSS and JavaScript project      |
| 07    | Initialize a local Git repository               |
| 08    | Understand staging and commits                  |
| 09    | Connect local and remote repositories           |
| 10    | Push project files to GitHub                    |
| 11    | Modify files and track changes                  |
| 12    | Perform Git pull                                |
| 13    | Perform Git fetch                               |
| 14    | Clone a GitHub repository                       |
| 15    | Create and manage branches                      |
| 16    | Merge branches                                  |
| 17    | Create pull requests                            |
| 18    | Resolve merge conflicts                         |
| 19    | Perform Git stash                               |
| 20    | Understand Git restore, reset and revert        |
| 21    | Create Git tags and releases                    |
| 22    | Understand .gitignore                           |
| 23    | Practice a real-world development workflow      |
| 24    | Troubleshooting and assignments                 |

# **Stage 01 – Understand Git and GitHub**

## **What is Git?**

Git is a distributed version control system used to track changes in source code.

It allows developers to maintain different versions of an application, collaborate with other developers, recover previous code and identify who modified a particular file.

## **What is GitHub?**

GitHub is an online platform that hosts Git repositories and provides collaboration features such as pull requests, issues, code reviews and GitHub Actions.

| Git                           | GitHub                                   |
| ----------------------------- | ---------------------------------------- |
| Version control software      | Online repository hosting platform       |
| Installed on a local machine  | Accessible through the internet          |
| Can work offline              | Remote operations require internet       |
| Tracks file changes           | Stores and shares repositories           |
| Provides commits and branches | Provides pull requests and collaboration |

GitHub itself is not installed on Linux. We install **Git** and optionally **GitHub CLI (**`gh`**)** to interact with GitHub directly from the terminal.

## **Git architecture**

## **Important Git terminology**

| Term              | Meaning                                                                   |
| ----------------- | ------------------------------------------------------------------------- |
| Repository        | Project and its version history                                           |
| Working directory | Files you are currently editing                                           |
| Staging area      | Changes selected for the next commit                                      |
| Commit            | Saved snapshot of staged changes                                          |
| Branch            | Independent line of development                                           |
| HEAD              | Reference to your current checkout                                        |
| Origin            | Conventional name of the remote repository                                |
| Push              | Upload local commits                                                      |
| Pull              | Fetch and integrate remote changes                                        |
| Fetch             | Download remote updates without integrating them into your working branch |
| Clone             | Download a repository and its history                                     |
| Merge             | Combine development histories                                             |
| Pull request      | Request to review and merge changes                                       |

# **Stage 02 – Install Git on Amazon Linux 2023**

## **Step 1: Connect to your AWS EC2 server**

Connect using SSH or EC2 Instance Connect.

Verify the operating system:

```
cat /etc/os-release
```

Expected:

```
Amazon Linux 2023
```

Check the current user:

```
whoami
```

Expected for a standard Amazon Linux EC2 instance:

```
ec2-user
```

## **Step 2: Update system packages**

```
sudo dnf update -y
```

## **Step 3: Install Git**

```
sudo dnf install git -y
```

Install supporting utilities:

```
sudo dnf install -y nano curl
```

## **Step 4: Verify Git installation**

```
git --version
```

Expected output:

```
git version 2.x.x
```

Check Git installation location:

```
which git
```

Expected:

```
/usr/bin/git
```

View available Git commands:

```
git --help
```

# **Stage 03 – Configure Git**

## **Step 5: Configure your username**

Replace `Your Name` with your actual name.

```
git config --global user.name "Your Name"
```

## **Step 6: Configure your email**

Use the email associated with your GitHub account or your GitHub-provided private commit email.

```
git config --global user.email "your-email@example.com"
```

These details will appear in your commit history.

## **Step 7: Configure the default branch**

```
git config --global init.defaultBranch main
```

Configure Nano as the default Git editor:

```
git config --global core.editor nano
```

Configure pull to use merge rather than rebase:

```
git config --global pull.rebase false
```

## **Step 8: Verify Git configuration**

```
git config --global --list
```

Expected output:

```
user.name=Your Name
user.email=your-email@example.com
init.defaultbranch=main
core.editor=nano
pull.rebase=false
```

Check the configuration file:

```
cat ~/.gitconfig
```

Git configuration levels:

| Level  | Scope                   | Option     |
| ------ | ----------------------- | ---------- |
| System | All users on the server | `--system` |
| Global | Current Linux user      | `--global` |
| Local  | Current repository      | `--local`  |

# **Stage 04 – Create a GitHub account and repository**

## **Step 9: Create a GitHub account**

Visit [github.com](https://github.com/?utm_source=chatgpt.com).

If you already have an account, simply sign in.

Otherwise, create an account, verify your email address and enable two-factor authentication.

## **Step 10: Create a new repository**

Open [github.com/new](https://github.com/new?utm_source=chatgpt.com).

Configure the repository:

| Setting         | Value                             |
| --------------- | --------------------------------- |
| Repository name | `git-github-practical`            |
| Description     | Git and GitHub hands-on practical |
| Visibility      | Public                            |
| Add README      | No                                |
| Add .gitignore  | No                                |
| Add license     | No                                |

Click **Create repository**.

We are creating an empty repository because we will develop our project locally and upload it manually.

Your repository URL will look like:

```
https://github.com/YOUR-USERNAME/git-github-practical.git
```

Do not upload passwords, AWS credentials, private keys or confidential files to this public repository.

# **Stage 05 – Install GitHub CLI and authenticate**

GitHub no longer accepts normal account passwords for Git operations over HTTPS. We need to authenticate using an authorized method.

For this practical, we will use GitHub CLI browser-based authentication so that students do not have to manually enter a token every time they push code.

## **Step 11: Install GitHub CLI**

Install the DNF configuration manager:

```
sudo dnf install -y 'dnf-command(config-manager)'
```

Add the official GitHub CLI package repository:

```
sudo dnf config-manager --add-repo https://cli.github.com/packages/rpm/gh-cli.repo
```

Install GitHub CLI:

```
sudo dnf install gh -y
```

This follows the official GitHub CLI DNF4 installation method.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **Step 12: Verify installation**

```
gh --version
```

Expected output:

```
gh version 2.x.x
```

## **Step 13: Authenticate with GitHub**

```
gh auth login
```

Select the following options when prompted:

| Question                                  | Select                   |
| ----------------------------------------- | ------------------------ |
| Where do you use GitHub?                  | GitHub.com               |
| Preferred protocol                        | HTTPS                    |
| Authenticate Git with GitHub credentials? | Yes                      |
| Authentication method                     | Login with a web browser |

The terminal will display a temporary one-time code.

Open the following URL in your computer's browser:

[https://github.com/login/device](https://github.com/login/device?utm_source=chatgpt.com)

Enter the code, sign in and authorize GitHub CLI.

Return to your EC2 terminal.

Expected output:

```
Authentication complete.
Logged in as YOUR-USERNAME
```

## **Step 14: Configure Git authentication**

```
gh auth setup-git
```

Verify authentication:

```
gh auth status
```

Check your authenticated GitHub username:

```
gh api user --jq '.login'
```

Store the username in a temporary shell variable:

```
GITHUB_USER=$(gh api user --jq '.login')
```

Verify:

```
echo "$GITHUB_USER"
```

We will use this variable in subsequent commands.

**Important:** Run Git and GitHub CLI commands as your normal Linux user, not with `sudo`. On a headless EC2 server, GitHub CLI may store credentials in a local configuration file if a secure credential store is unavailable. Use an individual training instance rather than a shared Linux account.

# **Stage 06 – Create an attractive website project**

We will create a small CloudStack website with separate HTML, CSS and JavaScript files.

## **Step 15: Create the project directory**

```
mkdir -p ~/git-practicals/git-github-practical
```

```
cd ~/git-practicals/git-github-practical
```

Check the current directory:

```
pwd
```

Create project files:

```
touch index.html style.css script.js README.md .gitignore
```

Verify:

```
ls -la
```

Project structure:

```
git-github-practical/
├── index.html
├── style.css
├── script.js
├── README.md
└── .gitignore
```

## **Step 16: Create the HTML file**

```
nano index.html
```

Paste the following code:

```

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">
    <title>CloudStack | DevOps</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <nav>
        <h2>CloudStack.</h2>
        <span>● Development Environment</span>
    </nav>

    <main>
        <section class="hero">

            <span class="label">CLOUD & DEVOPS</span>

            <h1>Code. Collaborate.<br>Deploy.</h1>

            <p>
                Learn modern software development
                using Git, GitHub and AWS.
            </p>

            <button onclick="showMessage()">
                Explore Platform
            </button>

            <p id="message"></p>

        </section>

        <section class="services">

            <article class="card">
                <h2>Git</h2>
                <p>Manage source code and version history.</p>
            </article>

            <article class="card">
                <h2>GitHub</h2>
                <p>Collaborate with developers worldwide.</p>
            </article>

            <article class="card">
                <h2>AWS</h2>
                <p>Deploy applications on cloud infrastructure.</p>
            </article>

        </section>
    </main>

    <footer>
        CloudStack | Application Version 1.0
    </footer>

    <script src="script.js"></script>

</body>
</html>

```

Save using `Ctrl + O`, press `Enter`, then `Ctrl + X`.

## **Step 17: Create the CSS file**

```
nano style.css
```

Paste:

```

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background: #0b1120;
    color: #f8fafc;
    font-family: Arial, sans-serif;
    line-height: 1.6;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 24px 8%;
    border-bottom: 1px solid #334155;
}

nav h2 {
    color: #38bdf8;
}

nav span {
    color: #4ade80;
    font-size: 12px;
}

.hero {
    padding: 80px 8%;
    background: radial-gradient(
        ellipse at top right,
        #164e63,
        #0b1120 70%
    );
}

.label {
    color: #38bdf8;
    letter-spacing: 3px;
    font-size: 12px;
}

h1 {
    font-size: clamp(42px, 7vw, 85px);
    line-height: 1.1;
    margin: 25px 0;
}

.hero p {
    color: #94a3b8;
    margin-bottom: 25px;
}

button {
    background: #38bdf8;
    color: #0b1120;
    padding: 14px 25px;
    border: none;
    border-radius: 8px;
    font-weight: bold;
    cursor: pointer;
}

button:hover {
    background: #7dd3fc;
}

.services {
    display: grid;
    grid-template-columns: repeat(
        auto-fit, minmax(220px, 1fr)
    );
    gap: 20px;
    padding: 40px 8%;
}

.card {
    background: #172033;
    padding: 30px;
    border: 1px solid #334155;
    border-radius: 12px;
}

.card h2 {
    color: #38bdf8;
    margin-bottom: 10px;
}

.card p {
    color: #94a3b8;
}

.card:hover {
    border-color: #38bdf8;
}

#message {
    margin-top: 20px;
    color: #4ade80;
}

footer {
    padding: 25px;
    text-align: center;
    color: #94a3b8;
    border-top: 1px solid #334155;
}

```

Save and exit.

## **Step 18: Create JavaScript**

```
nano script.js
```

Paste:

```
function showMessage() {
    document.getElementById("message").textContent =
        "Welcome to CloudStack DevOps Platform!";
}
```

Save and exit.

## **Step 19: Create README.md**

```
nano README.md
```

Paste:

```
# CloudStack DevOps Platform

A beginner-friendly project for learning Git,
GitHub and AWS.

## Technologies

- HTML5
- CSS3
- JavaScript
- Git
- GitHub
- Amazon Linux 2023

## Features

- Responsive website
- Modern user interface
- Interactive JavaScript button
- Version-controlled source code

## Application Version

Version 1.0

## Author

DevOps Learning Team
```

## **Step 20: Create .gitignore**

```
nano .gitignore
```

Paste:

```
.env
.env.*
*.pem
*.key
*.log
node_modules/
.DS_Store
__pycache__/
```

This prevents matching untracked files from being accidentally staged.

## **Application preview**

iframe

## **Step 21: Test the project on EC2**

Install Python if it is not already available:

```
sudo dnf install python3 -y
```

Check whether port 8090 is available:

```
sudo ss -tulpn | grep ':8090'
```

If there is no output, start the development web server:

```
python3 -m http.server 8090 --bind 0.0.0.0
```

Add an inbound rule to your EC2 security group:

| Type       | Port | Source |
| ---------- | ---- | ------ |
| Custom TCP | 8090 | My IP  |

Open your browser:

```
http://YOUR-EC2-PUBLIC-IP:8090
```

After testing, press `Ctrl + C` in the terminal to stop the server.

We are testing the website before uploading it to GitHub. GitHub stores the source code; it does not automatically deploy this application to EC2.

# **Stage 07 – Initialize a local Git repository**

## **Step 22: Initialize Git**

Make sure you are inside the project directory:

```
cd ~/git-practicals/git-github-practical
```

Execute:

```
git init
```

Expected output:

```
Initialized empty Git repository in
/home/ec2-user/git-practicals/git-github-practical/.git/
```

## **Step 23: Check hidden Git files**

```
ls -la
```

You will see a new hidden directory:

```
.git
```

Inspect it:

```
ls -la .git
```

The `.git` directory stores repository metadata, references, configuration and commit history.

Never manually delete this directory unless you intentionally want to remove the local Git repository and its history.

## **Step 24: Check Git status**

```
git status
```

Expected output:

```
On branch main

No commits yet

Untracked files:
    .gitignore
    README.md
    index.html
    script.js
    style.css
```

Untracked means the files exist in the project directory but Git is not yet tracking them.

# **Stage 08 – Staging and committing files**

## **Understand the Git file lifecycle**

## **Step 25: Add an individual file**

```
git add index.html
```

Check status:

```
git status
```

Only `index.html` will be staged. The other files will remain untracked.

## **Step 26: Add all project files**

```
git add .
```

Check:

```
git status
```

Expected:

```
Changes to be committed:
    new file: .gitignore
    new file: README.md
    new file: index.html
    new file: script.js
    new file: style.css
```

## **Step 27: Review staged changes**

```
git diff --cached --stat
```

View complete staged changes:

```
git diff --cached
```

Press `q` if Git opens a scrollable viewer.

## **Step 28: Create your first commit**

```
git commit -m "Initial commit: Create CloudStack website"
```

Expected output:

```
[main (root-commit) abc1234]
Initial commit: Create CloudStack website
5 files changed
```

The commit ID will be different on your server.

## **Step 29: Check commit history**

```
git log
```

For a shorter output:

```
git log --oneline
```

Example:

```
abc1234 Initial commit: Create CloudStack website
```

Check status:

```
git status
```

Expected:

```
On branch main
nothing to commit, working tree clean
```

At this point, your project is version-controlled locally, but it has not been uploaded to GitHub.

# **Stage 09 – Connect local Git with GitHub**

## **Step 30: Verify the remote repository exists**

If you have opened a new SSH session, recreate the username variable:

```
GITHUB_USER=$(gh api user --jq '.login')
```

Verify the repository:

```
gh repo view "$GITHUB_USER/git-github-practical"
```

## **Step 31: Add the remote repository**

```
git remote add origin \
  "https://github.com/$GITHUB_USER/git-github-practical.git"
```

Explanation:

| Component        | Purpose                           |
| ---------------- | --------------------------------- |
| `git remote add` | Registers a remote repository     |
| `origin`         | Name assigned to the remote       |
| Repository URL   | Location of the GitHub repository |

## **Step 32: Verify the remote**

```
git remote -v
```

Expected:

```
origin https://github.com/YOUR-USERNAME/git-github-practical.git (fetch)

origin https://github.com/YOUR-USERNAME/git-github-practical.git (push)
```

Check the current branch:

```
git branch
```

Expected:

```
* main
```

The asterisk indicates your current branch.

# **Stage 10 – Push project files to GitHub**

## **Step 33: Perform your first push**

```
git push -u origin main
```

Explanation:

| Argument   | Purpose                     |
| ---------- | --------------------------- |
| `git push` | Upload local commits        |
| `-u`       | Configure upstream tracking |
| `origin`   | Remote repository name      |
| `main`     | Branch being uploaded       |

Expected output:

```
Enumerating objects...
Writing objects...
To https://github.com/...
 * [new branch] main -> main

branch 'main' set up to track 'origin/main'.
```

## **Step 34: Verify files on GitHub**

Open:

```
https://github.com/YOUR-USERNAME/git-github-practical
```

You should see all five project files and the rendered README.

You can also verify from the terminal:

```
gh repo view
```

Check tracking information:

```
git branch -vv
```

Because we configured the upstream branch, future pushes can simply use:

```
git push
```

**You have successfully uploaded your first Git project from AWS EC2 to GitHub.**

# **Stage 11 – Modify files and push updates**

## **Step 35: Modify the website**

```
nano index.html
```

Find:

```
CloudStack | Application Version 1.0
```

Replace with:

```
CloudStack | Application Version 2.0
```

Save and exit.

## **Step 36: Check modified files**

```
git status
```

Expected:

```
Changes not staged for commit:
    modified: index.html
```

## **Step 37: Compare changes**

```
git diff
```

Example:

```
- CloudStack | Application Version 1.0
+ CloudStack | Application Version 2.0
```

The minus sign represents removed content. The plus sign represents added content.

## **Step 38: Update the README version**

```
sed -i 's/Version 1.0/Version 2.0/g' README.md
```

Check both changes:

```
git diff --stat
```

## **Step 39: Stage, commit and push**

```
git add index.html README.md
```

```
git commit -m "Update CloudStack application to version 2.0"
```

```
git push
```

Verify:

```
git log --oneline
```

Example:

```
def5678 Update CloudStack application to version 2.0
abc1234 Initial commit: Create CloudStack website
```

Refresh the GitHub repository to see the updated files.

# **Stage 12 – Git pull**

Git pull downloads remote changes and integrates them into the current local branch.

## **Step 40: Modify a file directly on GitHub**

Open your GitHub repository in the browser.

Navigate to `README.md`, click the pencil icon to edit the file, and add the following content at the bottom:

```
## Deployment Environment

This project is maintained on AWS EC2
using Amazon Linux 2023.
```

Click **Commit changes**, select the option to commit directly to `main`, and enter:

```
Add deployment environment documentation
```

Commit the changes.

For this beginner exercise, we are allowing direct commits to `main`. In a professional project, changes normally go through pull requests.

## **Step 41: Check the local README**

Return to your EC2 terminal:

```
cat README.md
```

The new deployment section is not yet available locally.

## **Step 42: Pull the remote changes**

```
git pull origin main
```

Expected output:

```
Updating abc1234..def5678
Fast-forward
 README.md | ... 
```

Verify:

```
cat README.md
```

The deployment environment section should now appear.

Check history:

```
git log --oneline -5
```

# **Stage 13 – Git fetch**

Git fetch downloads remote commits and updates remote-tracking references without automatically changing your working files.

## **Difference between fetch and pull**

**Git Fetch**

Downloads updates without integrating them into local main.

**Git Pull**

Downloads and integrates changes using our configured merge strategy.

## **Step 43: Create another remote change**

On GitHub, edit `README.md` again and add:

```
## Version Control

Git fetch allows developers to review remote
changes before integrating them.
```

Commit directly to `main`.

## **Step 44: Fetch remote changes**

On EC2:

```
git fetch origin
```

Check status:

```
git status
```

Expected:

```
Your branch is behind 'origin/main' by 1 commit,
and can be fast-forwarded.
```

Check your local file:

```
cat README.md
```

The latest section will not appear yet.

## **Step 45: Compare local and remote commits**

```
git log main..origin/main --oneline
```

Compare file changes:

```
git diff main origin/main
```

View the remote version of the README without modifying your local file:

```
git show origin/main:README.md
```

## **Step 46: Integrate the downloaded changes**

```
git merge --ff-only origin/main
```

Verify:

```
cat README.md
```

The new section should now be available.

| Command     | Downloads changes | Integrates into current branch |
| ----------- | ----------------- | ------------------------------ |
| `git fetch` | Yes               | No                             |
| `git pull`  | Yes               | Yes                            |
| `git merge` | No                | Yes                            |

# **Stage 14 – Git clone**

Git clone creates a new local copy of an existing remote repository.

We will simulate another developer working on the same project using a separate directory on the same EC2 server.

## **Step 47: Create a second developer workspace**

```
mkdir -p ~/git-practicals/developer-2
```

```
cd ~/git-practicals/developer-2
```

## **Step 48: Clone the GitHub repository**

```
GITHUB_USER=$(gh api user --jq '.login')
```

```
git clone \
  "https://github.com/$GITHUB_USER/git-github-practical.git"
```

Enter the cloned repository:

```
cd git-github-practical
```

Verify:

```
ls -la
git remote -v
git log --oneline
```

Unlike `git init`, Git clone automatically downloads the existing commit history and configures the remote.

## **Step 49: Modify a file from Developer 2**

```
echo "Application maintained by the DevOps team." > team.txt
```

```
git add team.txt
git commit -m "Add DevOps team information"
git push
```

## **Step 50: Synchronize Developer 1**

Return to the original project:

```
cd ~/git-practicals/git-github-practical
```

Check whether the new file exists:

```
ls
```

Pull changes:

```
git pull
```

Verify:

```
cat team.txt
```

Expected:

```
Application maintained by the DevOps team.
```

This simulates how two developers collaborate using GitHub. Both workspaces use your current GitHub account, so this is not a simulation of separate user permissions.

# **Stage 15 – Git branches**

Branches allow developers to work on new features without immediately changing the main application.

## **Step 51: List existing branches**

```
git branch
```

List remote branches:

```
git branch -r
```

List all branches:

```
git branch -a
```

## **Step 52: Create a development branch**

```
git branch develop
```

Check:

```
git branch
```

Expected:

```
  develop
* main
```

## **Step 53: Switch to the development branch**

```
git switch develop
```

Verify:

```
git branch --show-current
```

Expected:

```
develop
```

## **Step 54: Create a new feature**

```
nano about.html
```

Paste:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>About CloudStack</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <section class="hero">
        <h1>About CloudStack</h1>
        <p>
            CloudStack helps students learn
            AWS, Linux and DevOps technologies.
        </p>
        <a href="index.html" style="color: #38bdf8">
            Return to Home
        </a>
    </section>
</body>
</html>
```

Save and exit.

## **Step 55: Commit the feature**

```
git add about.html
```

```
git commit -m "Add About Us page"
```

## **Step 56: Verify branch isolation**

Check the current files:

```
ls
```

You should see `about.html`.

Switch to main:

```
git switch main
```

Check files:

```
ls
```

The `about.html` file will disappear because it exists only in the develop branch.

Switch back:

```
git switch develop
```

```
ls
```

The file will reappear.

## **Step 57: Push the development branch**

```
git push -u origin develop
```

Verify:

```
git branch -a
```

Expected:

```
* develop
  main
  remotes/origin/develop
  remotes/origin/main
```

Open GitHub and use the branch selector to switch between `main` and `develop`.

# **Stage 16 – Git merge**

## **Understand branch merging**

Development changes are integrated into the main branch after completion.

## **Step 58: Switch to main**

```
git switch main
```

Synchronize main:

```
git pull --ff-only origin main
```

## **Step 59: Merge develop into main**

```
git merge --no-ff develop -m "Merge develop into main"
```

We use `--no-ff` to explicitly create a merge commit so students can see the merge in Git history.

Verify:

```
ls
```

The `about.html` file should now exist in main.

## **Step 60: Push merged changes**

```
git push origin main
```

## **Step 61: View the branch history**

```
git log --oneline --graph --all --decorate
```

Example:

```
*   a1b2c3d (HEAD -> main) Merge develop into main
|\
| * d4e5f6g (develop) Add About Us page
|/
* h7i8j9k Add DevOps team information
```

## **Step 62: Delete the merged branch**

Delete the local branch:

```
git branch -d develop
```

Delete the remote branch:

```
git push origin --delete develop
```

Verify:

```
git branch -a
```

Deleting a merged branch does not remove its commits from main's history.

# **Stage 17 – Feature branches and pull requests**

A pull request allows developers to propose changes, request code reviews and merge approved code into another branch.

## **Step 63: Create a feature branch**

```
git switch main
git pull --ff-only
```

Create and switch to a branch in one command:

```
git switch -c feature/contact-page
```

## **Step 64: Create a contact page**

```
nano contact.html
```

Paste:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Contact CloudStack</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <section class="hero">
        <h1>Contact Us</h1>

        <p>Connect with our DevOps learning team.</p>

        <p>Email: contact@example.com</p>

        <a href="index.html" style="color: #38bdf8">
            Return to Home
        </a>
    </section>

</body>
</html>
```

Save and exit.

## **Step 65: Commit and push the feature**

```
git add contact.html
```

```
git commit -m "Add contact page"
```

```
git push -u origin feature/contact-page
```

## **Step 66: Create a pull request using GitHub CLI**

```
gh pr create \
  --base main \
  --head feature/contact-page \
  --title "Add contact page" \
  --body "Adds a new contact page to CloudStack."
```

Expected output:

```
https://github.com/YOUR-USERNAME/git-github-practical/pull/1
```

The pull request number may differ.

## **Step 67: Review the pull request**

List open pull requests:

```
gh pr list
```

View the current pull request:

```
gh pr view
```

Review changed files:

```
gh pr diff
```

You can also open the pull request URL in your browser and inspect the **Conversation**, **Commits** and **Files changed** sections.

## **Step 68: Merge the pull request**

For this training repository, merge your own pull request:

```
gh pr merge --merge --delete-branch
```

In an actual organization, another authorized developer or reviewer would normally approve the changes before merging.

## **Step 69: Synchronize your local repository**

```
git switch main
```

```
git pull --ff-only origin main
```

```
git fetch --prune
```

Verify:

```
ls
```

Expected project files include:

```
README.md
about.html
contact.html
index.html
script.js
style.css
team.txt
```

## **Real-world pull request workflow**

1. Developer pulls the latest main branch.
2. Developer creates a feature branch.
3. Developer writes and tests the code.
4. Developer commits and pushes changes.
5. Developer creates a pull request.
6. Team reviews the code and automated checks.
7. Authorized reviewer merges the approved changes.
8. Other developers synchronize their repositories.

# **Stage 18 – Git merge conflicts**

A merge conflict occurs when Git cannot automatically reconcile incompatible changes.

We will intentionally create a conflict and resolve it.

## **Step 70: Create a common file**

```
git switch main
```

```
echo "Application environment: Development" > environment.txt
```

```
git add environment.txt
git commit -m "Add environment configuration"
git push
```

## **Step 71: Create the first feature branch**

```
git switch -c feature/environment-update
```

Modify the file:

```
echo "Application environment: Testing" > environment.txt
```

Commit:

```
git add environment.txt
git commit -m "Set testing environment"
```

## **Step 72: Modify the same file on main**

```
git switch main
```

```
echo "Application environment: Production" > environment.txt
```

```
git add environment.txt
git commit -m "Set production environment"
```

## **Step 73: Attempt to merge**

```
git merge feature/environment-update
```

Expected error:

```
Auto-merging environment.txt

CONFLICT (content): Merge conflict in environment.txt

Automatic merge failed; fix conflicts
and then commit the result.
```

## **Step 74: Identify the conflicting file**

```
git status
```

Expected:

```
Unmerged paths:
    both modified: environment.txt
```

View the file:

```
cat environment.txt
```

Expected:

```
<<<<<<< HEAD
Application environment: Production
=======
Application environment: Testing
>>>>>>> feature/environment-update
```

Explanation:

| Marker         | Meaning                             |
| -------------- | ----------------------------------- |
| `<<<<<<< HEAD` | Beginning of current branch content |
| `=======`      | Separator                           |
| `>>>>>>>`      | End of incoming branch content      |

## **Step 75: Resolve the conflict**

```
nano environment.txt
```

Remove all conflict markers and replace the entire file with:

```
Application environment: Production
Testing environment is maintained separately.
```

Save and exit.

## **Step 76: Complete the merge**

```
git add environment.txt
```

```
git commit -m "Resolve environment configuration merge conflict"
```

```
git push origin main
```

Verify:

```
git status
git log --oneline --graph --all -10
```

Remove the merged branch:

```
git branch -d feature/environment-update
```

If you encounter a merge conflict in another practical and decide not to continue merging, use:

```
git merge --abort
```

This attempts to return the repository to its pre-merge state. Do not execute it now because our merge is already completed.

# **Stage 19 – Git stash**

Git stash temporarily saves uncommitted changes so you can work on something else.

## **Step 77: Create an uncommitted modification**

```
echo "Upcoming dashboard feature" >> README.md
```

Check:

```
git status
```

You will see `README.md` as modified.

## **Step 78: Stash the changes**

```
git stash push -m "Work in progress: Dashboard feature"
```

Check:

```
git status
```

Expected:

```
nothing to commit, working tree clean
```

## **Step 79: List saved stashes**

```
git stash list
```

Expected:

```
stash@{0}: On main: Work in progress: Dashboard feature
```

Inspect the saved changes:

```
git stash show -p 'stash@{0}'
```

## **Step 80: Restore the stashed changes**

```
git stash pop
```

Verify:

```
git status
tail -n 5 README.md
```

The uncommitted changes should reappear.

Commit them:

```
git add README.md
git commit -m "Document upcoming dashboard feature"
git push
```

### **Git stash command reference**

| Command             | Purpose                                            |
| ------------------- | -------------------------------------------------- |
| `git stash`         | Save tracked uncommitted changes                   |
| `git stash -u`      | Also include untracked files                       |
| `git stash list`    | List saved stashes                                 |
| `git stash show -p` | View saved changes                                 |
| `git stash apply`   | Restore changes and retain the stash               |
| `git stash pop`     | Restore changes and remove the stash if successful |
| `git stash drop`    | Delete a specific stash                            |
| `git stash clear`   | Delete all stashes                                 |

# **Stage 20 – Git restore, reset and revert**

These commands are extremely important for application support and DevOps engineers.

| Command       | Purpose                                              |
| ------------- | ---------------------------------------------------- |
| `git restore` | Restore files or unstage changes                     |
| `git reset`   | Move branch references or adjust staging             |
| `git revert`  | Create a new commit that reverses an existing commit |

## **Step 81: Restore an unwanted file modification**

Modify a tracked file:

```
echo "Incorrect documentation" >> README.md
```

Check the difference:

```
git diff README.md
```

Discard the uncommitted change:

```
git restore README.md
```

Verify:

```
git status
```

**Warning:** Git restore can permanently discard uncommitted modifications.

## **Step 82: Remove a file from staging**

Modify the README again:

```
echo "Temporary documentation update" >> README.md
```

Stage it:

```
git add README.md
```

Check:

```
git status
```

Unstage the file:

```
git restore --staged README.md
```

Check again:

```
git status
```

The file remains modified, but it is no longer staged.

Discard the temporary change:

```
git restore README.md
```

## **Step 83: Practice Git reset safely**

We will use a separate temporary branch to avoid modifying main's published history.

```
git switch -c practice/reset
```

Create a file:

```
echo "Reset practical" > reset-demo.txt
```

Commit it:

```
git add reset-demo.txt
git commit -m "Temporary reset demonstration"
```

Check history:

```
git log --oneline -3
```

Perform a soft reset:

```
git reset --soft HEAD~1
```

Check:

```
git status
```

The last commit is removed from the current branch history, but its changes remain staged.

Perform a mixed reset:

```
git reset --mixed HEAD
```

Check:

```
git status
```

The file becomes untracked because it did not exist in the previous commit.

Remove only the temporary practice file:

```
rm reset-demo.txt
```

Return to main:

```
git switch main
```

Delete the temporary branch:

```
git branch -d practice/reset
```

### **Git reset modes**

| Mode      | Moves HEAD/branch | Resets staging | Resets tracked working files |
| --------- | ----------------- | -------------- | ---------------------------- |
| `--soft`  | Yes               | No             | No                           |
| `--mixed` | Yes               | Yes            | No                           |
| `--hard`  | Yes               | Yes            | Yes                          |

Do not casually use `git reset --hard`, particularly on a shared repository. It can destroy uncommitted changes.

## **Step 84: Practice Git revert**

Create an intentionally incorrect file:

```
echo "Incorrect production configuration" > incorrect.txt
```

```
git add incorrect.txt
git commit -m "Add incorrect configuration for revert practical"
git push
```

Now assume the team has identified a problem with this commit.

Revert the latest commit:

```
git revert --no-edit HEAD
```

Push the revert commit:

```
git push
```

Verify:

```
git log --oneline -4
```

```
ls
```

The incorrect file will be removed, but the original commit and its reversal will both remain in Git history.

**Industry recommendation:** Use `git revert` to undo already-published commits on shared branches because it preserves history.

# **Stage 21 – Git tags and GitHub releases**

Tags identify important application versions in Git history.

## **Step 85: Create an annotated tag**

```
git tag -a v2.0.0 -m "CloudStack version 2.0 release"
```

## **Step 86: List and inspect tags**

```
git tag
```

Expected:

```
v2.0.0
```

Inspect:

```
git show v2.0.0
```

## **Step 87: Push the tag to GitHub**

```
git push origin v2.0.0
```

Tags are not normally pushed automatically by a regular `git push`.

## **Step 88: Create a GitHub release**

```
gh release create v2.0.0 \
  --verify-tag \
  --title "CloudStack Version 2.0" \
  --notes "Includes About page, Contact page and deployment documentation."
```

Verify:

```
gh release list
```

Open the Releases section of your GitHub repository.

### **Semantic versioning**

# **2**

**MAJOR**

Breaking changes

# **.**

# **0**

**MINOR**

Compatible features

# **.**

# **0**

**PATCH**

Compatible bug fixes

For example, `v2.1.0` introduces compatible features, while `v2.1.1` contains compatible bug fixes.

# **Stage 22 – Practice .gitignore**

## **Step 89: Create sample sensitive and temporary files**

We will use dummy values only.

```
echo "API_KEY=DEMO_VALUE_ONLY" > .env
```

```
echo "Temporary application log" > application.log
```

```
echo "Dummy private key content" > demo.pem
```

Check:

```
ls -la
```

Now execute:

```
git status
```

These files should not appear as untracked because our `.gitignore` already excludes them.

## **Step 90: Verify ignored files**

```
git status --ignored
```

Expected:

```
Ignored files:
    .env
    application.log
    demo.pem
```

Check which ignore rule applies:

```
git check-ignore -v .env
```

```
git check-ignore -v demo.pem
```

## **Step 91: Create a safe environment template**

Our `.gitignore` currently excludes `.env.*` files. Add an exception for `.env.example`:

```
echo '!.env.example' >> .gitignore
```

Create the template:

```
echo "API_KEY=YOUR_API_KEY_HERE" > .env.example
```

Commit only the safe template:

```
git add .gitignore .env.example
```

```
git commit -m "Add safe environment configuration template"
```

```
git push
```

Remove the dummy private files:

```
rm .env application.log demo.pem
```

**Important:** Adding a file to `.gitignore` does not automatically remove it if Git is already tracking it.

For an already tracked file, the command is:

```
git rm --cached FILE_NAME
```

If actual credentials have already been pushed to GitHub, removing the file is not enough. Revoke or rotate the credentials immediately because they may still exist in the repository's history.

# **Stage 23 – Real-world development workflow**

## **Step 92: Create a new professional feature**

Assume your team leader has assigned you a task:

> Add a deployment status page to the CloudStack application.

First, synchronize main:

```
git switch main
git pull --ff-only origin main
```

Create a feature branch:

```
git switch -c feature/deployment-status
```

Create the new page:

```
nano status.html
```

Paste:

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Deployment Status</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <section class="hero">
        <h1>Deployment Status</h1>

        <p>Environment: AWS EC2</p>
        <p>Operating System: Amazon Linux 2023</p>
        <p>Version Control: Git and GitHub</p>

        <p style="color: #4ade80">
            Demo Status: Operational
        </p>

        <a href="index.html" style="color: #38bdf8">
            Return to Home
        </a>
    </section>
</body>
</html>
```

This is a static demonstration status page, not an actual infrastructure monitoring system.

## **Step 93: Test the feature**

```
python3 -m http.server 8090 --bind 0.0.0.0
```

Open:

```
http://YOUR-EC2-PUBLIC-IP:8090/status.html
```

After testing, press `Ctrl + C`.

## **Step 94: Review, commit and push**

```
git status
```

```
git add status.html
```

```
git diff --cached
```

```
git commit -m "feat: Add deployment status page"
```

```
git push -u origin feature/deployment-status
```

## **Step 95: Create and merge the pull request**

```
gh pr create \
  --base main \
  --head feature/deployment-status \
  --title "feat: Add deployment status page" \
  --body "Adds a demonstration deployment status page."
```

Review:

```
gh pr diff
```

Merge:

```
gh pr merge --merge --delete-branch
```

Synchronize:

```
git switch main
git pull --ff-only origin main
git fetch --prune
```

## **Step 96: Verify the final repository**

```
git status
```

```
git log --oneline --graph --all --decorate
```

```
git branch -a
```

```
git remote -v
```

```
git tag
```

```
ls -la
```

Final project structure:

```
git-github-practical/
├── .git/
├── .gitignore
├── .env.example
├── README.md
├── index.html
├── style.css
├── script.js
├── about.html
├── contact.html
├── status.html
├── environment.txt
└── team.txt
```

# **Stage 24 – Common Git and GitHub errors**

## **Error 01: Git command not found**

```
git: command not found
```

Solution:

```
sudo dnf install git -y
```

## **Error 02: Author identity unknown**

```
Author identity unknown
Please tell me who you are.
```

Solution:

```
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

## **Error 03: Authentication failed**

```
fatal: Authentication failed
```

Check authentication:

```
gh auth status
```

Authenticate again if required:

```
gh auth login
gh auth setup-git
```

Do not use your normal GitHub account password for HTTPS Git operations.

## **Error 04: Permission denied – 403**

```
remote: Permission denied
fatal: The requested URL returned error: 403
```

Check your authenticated account:

```
gh api user --jq '.login'
```

Check the repository:

```
git remote -v
```

Verify that the authenticated account has write permission to the repository.

If authentication is valid but you lack repository permission, you must obtain access from the repository owner.

## **Error 05: Remote origin already exists**

```
error: remote origin already exists.
```

Check the existing URL:

```
git remote -v
```

If it is incorrect, update it:

```
GITHUB_USER=$(gh api user --jq '.login')
```

```
git remote set-url origin \
  "https://github.com/$GITHUB_USER/git-github-practical.git"
```

## **Error 06: Push rejected – non-fast-forward**

```
! [rejected] main -> main (non-fast-forward)
```

This usually means the remote branch contains commits your local branch does not have.

Check:

```
git status
git fetch origin
git log --oneline --graph --all -15
```

If your working tree is clean, integrate the remote changes:

```
git pull --no-rebase origin main
```

Resolve any conflicts, then:

```
git push origin main
```

Do not use force push as the default solution.

## **Error 07: Not a Git repository**

```
fatal: not a git repository
```

Check your directory:

```
pwd
ls -la
```

Navigate to the correct project:

```
cd ~/git-practicals/git-github-practical
```

## **Error 08: Source refspec main does not match any**

```
error: src refspec main does not match any
```

Check your branch and commit history:

```
git branch
git status
git log --oneline
```

If there are no commits, create the initial commit:

```
git add .
git commit -m "Initial commit"
```

Ensure the branch is named main:

```
git branch -M main
```

Push:

```
git push -u origin main
```

## **Error 09: Local changes would be overwritten**

```
Your local changes would be overwritten by merge
```

Save your current work temporarily:

```
git stash push -u -m "Save local work before pull"
```

Pull:

```
git pull
```

Restore your changes:

```
git stash pop
```

Resolve conflicts if any appear.

## **Error 10: Could not resolve host**

```
Could not resolve host: github.com
```

Check connectivity:

```
curl -I https://github.com
```

Check DNS:

```
getent hosts github.com
```

Check network routes:

```
ip route
```

If your EC2 instance is in a private subnet, verify its outbound internet connectivity through the appropriate NAT or other configured internet access mechanism.

# **Stage 25 – Git command cheat sheet**

## **Installation and configuration**

| Command                                  | Purpose                  |
| ---------------------------------------- | ------------------------ |
| `sudo dnf install git -y`                | Install Git              |
| `git --version`                          | Check version            |
| `git config --global user.name "Name"`   | Configure username       |
| `git config --global user.email "Email"` | Configure email          |
| `git config --list`                      | View configuration       |
| `gh auth login`                          | Authenticate with GitHub |
| `gh auth status`                         | Verify authentication    |

## **Repository management**

| Command                   | Purpose                            |
| ------------------------- | ---------------------------------- |
| `git init`                | Initialize repository              |
| `git clone URL`           | Clone repository                   |
| `git status`              | Check repository status            |
| `git add FILE`            | Stage a specific file              |
| `git add .`               | Stage changes in current directory |
| `git commit -m "Message"` | Commit staged changes              |
| `git log --oneline`       | View commit history                |
| `git show HEAD`           | Inspect latest commit              |
| `git diff`                | View unstaged changes              |
| `git diff --cached`       | View staged changes                |

## **Remote operations**

| Command                         | Purpose                                 |
| ------------------------------- | --------------------------------------- |
| `git remote -v`                 | List remotes                            |
| `git remote add origin URL`     | Add remote                              |
| `git remote set-url origin URL` | Update remote URL                       |
| `git push -u origin main`       | First push and tracking                 |
| `git push`                      | Upload commits                          |
| `git pull`                      | Download and integrate changes          |
| `git fetch`                     | Download remote updates                 |
| `git fetch --prune`             | Remove stale remote-tracking references |

## **Branch management**

| Command                         | Purpose                     |
| ------------------------------- | --------------------------- |
| `git branch`                    | List local branches         |
| `git branch -a`                 | List all known branches     |
| `git branch NAME`               | Create branch               |
| `git switch NAME`               | Switch branch               |
| `git switch -c NAME`            | Create and switch branch    |
| `git merge NAME`                | Merge branch                |
| `git branch -d NAME`            | Safely delete merged branch |
| `git push origin --delete NAME` | Delete remote branch        |

## **Recovery and version management**

| Command                     | Purpose                                    |
| --------------------------- | ------------------------------------------ |
| `git stash`                 | Temporarily save changes                   |
| `git stash pop`             | Restore saved changes                      |
| `git restore FILE`          | Restore tracked file                       |
| `git restore --staged FILE` | Unstage file                               |
| `git reset --soft HEAD~1`   | Undo commit while retaining staged changes |
| `git revert HEAD`           | Reverse latest commit safely               |
| `git merge --abort`         | Abort ongoing merge                        |
| `git reflog`                | View local reference movement history      |
| `git tag`                   | List tags                                  |
| `git push origin TAG`       | Upload tag                                 |

# **Stage 26 – Cleanup and security**

Unlike Docker, Git repositories do not require a running background service.

Keep your main project and GitHub repository for future practicals.

If you are finished with the temporary Python web server, make sure it has stopped:

```
sudo ss -tulpn | grep ':8090'
```

Remove the temporary port 8090 inbound rule from your AWS security group.

If you are using a temporary or shared training machine and no longer require GitHub authentication:

```
gh auth logout --hostname github.com
```

Verify:

```
gh auth status
```

Do not delete the `.git` directory or your GitHub repository if you intend to continue learning with this project.

# **Git & GitHub practical completion checklist**

# **0%**

0 of 30 tasks completed

Install Git on Amazon Linux 2023

Configure Git username and email

Create GitHub repository

Install GitHub CLI

Authenticate with GitHub

Create HTML, CSS and JavaScript project

Initialize local Git repository

Stage and commit files

Connect remote repository

Push project to GitHub

Modify and push project updates

Perform Git pull

Perform Git fetch and merge

Clone repository into another workspace

Simulate two developers

Create and switch branches

Push remote branches

Merge and delete branches

Create a pull request

Review and merge pull request

Create and resolve merge conflict

Practice Git stash

Practice Git restore

Practice Git reset

Practice Git revert

Create Git tags and releases

Configure and test .gitignore

Complete real-world feature workflow

Practice troubleshooting

Complete security and cleanup

Reset progress

# **Practical assignments for students**

| Assignment                    | Expected result                               |
| ----------------------------- | --------------------------------------------- |
| Create a personal portfolio   | HTML, CSS and JS project                      |
| Initialize Git                | Local repository created                      |
| Create a GitHub repository    | Remote repository available                   |
| Upload the portfolio          | Successful initial push                       |
| Modify files on GitHub        | Changes downloaded using pull                 |
| Perform Git fetch             | Review remote changes before merging          |
| Clone into another directory  | Simulate a second developer                   |
| Create three feature branches | Independent development                       |
| Create pull requests          | Review and merge changes                      |
| Generate a merge conflict     | Resolve conflict manually                     |
| Practice Git stash            | Save and restore unfinished work              |
| Revert an incorrect commit    | Restore application without rewriting history |
| Create a release              | Publish tag `v1.0.0`                          |
| Configure .gitignore          | Prevent sensitive files from being committed  |

# **Interview questions based on this practical**

| No. | Interview question                                          |
| --- | ----------------------------------------------------------- |
| 1   | What is Git?                                                |
| 2   | What is the difference between Git and GitHub?              |
| 3   | What is a distributed version control system?               |
| 4   | What is a Git repository?                                   |
| 5   | What is the purpose of the .git directory?                  |
| 6   | What is the staging area?                                   |
| 7   | What is a Git commit?                                       |
| 8   | What is the difference between git add and git commit?      |
| 9   | What is the difference between git init and git clone?      |
| 10  | What is the difference between git push and git pull?       |
| 11  | What is the difference between git fetch and git pull?      |
| 12  | What is origin in Git?                                      |
| 13  | What is HEAD in Git?                                        |
| 14  | What is a Git branch?                                       |
| 15  | What is the difference between git switch and git checkout? |
| 16  | What is a fast-forward merge?                               |
| 17  | What is a pull request?                                     |
| 18  | What causes a merge conflict?                               |
| 19  | How do you resolve merge conflicts?                         |
| 20  | What is Git stash?                                          |
| 21  | What is the difference between stash apply and stash pop?   |
| 22  | What is the difference between Git reset and revert?        |
| 23  | What are the three modes of Git reset?                      |
| 24  | What is the purpose of .gitignore?                          |
| 25  | What is a Git tag?                                          |
| 26  | What is the difference between a tag and a branch?          |
| 27  | How do you undo a published commit?                         |
| 28  | How do you troubleshoot a GitHub 403 error?                 |
| 29  | Why should developers avoid force pushing to main?          |
| 30  | How is Git used in a CI/CD pipeline?                        |

# **How Git and Docker work together in DevOps**

Since we have now covered both Docker and Git practicals, understand how they connect in a real software delivery pipeline.

| Technology               | Responsibility                               |
| ------------------------ | -------------------------------------------- |
| Linux                    | Operating system and execution environment   |
| Git                      | Source code version control                  |
| GitHub                   | Remote repository and collaboration          |
| Jenkins / GitHub Actions | Automated CI/CD                              |
| Docker                   | Application packaging and containerization   |
| Kubernetes               | Container orchestration                      |
| Terraform                | Infrastructure provisioning                  |
| AWS                      | Cloud infrastructure and application hosting |

## **Final practical summary**

Practical stages

# **26**

Implementation steps

# **96**

Student assignments

# **14**

Interview questions

# **30**
