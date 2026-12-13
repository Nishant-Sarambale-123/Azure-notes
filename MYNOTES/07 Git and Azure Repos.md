8. Git and Azure Repos – Complete Interview Notes
Git and Azure Repos are important topics for Azure DevOps Engineer, AWS DevOps Engineer, and CI/CD interviews. A DevOps engineer should understand how to manage source code, create branches, collaborate through pull requests, resolve merge conflicts, enforce code quality, and integrate repositories with CI/CD pipelines.

These notes cover concepts, practical Git commands, Azure DevOps examples, branching strategies, real-world workflows, and interview questions.

1. Git Fundamentals
What is Git?
Git is a distributed version control system (DVCS) used to track changes in source code and configuration files.

It helps developers:
- Track changes in files.
- Maintain different versions of source code.
- Work on multiple features simultaneously.
- Collaborate with other developers.
- Revert unwanted changes.
- Maintain code history.
- Merge changes from different branches.
Example: Suppose five developers are working on a banking application. One developer works on login, another works on payment, and another works on account management. Git allows them to work independently using separate branches and combine their changes later.
Important Git terminology
Term	Explanation
Repository	Location where project files and Git history are stored.
Working directory	Local directory where you modify files.
Staging area	Area where you prepare changes before committing.
Commit	Snapshot of changes saved in Git history.
Branch	Independent line of development.
Merge	Combines changes from different branches.
Clone	Downloads a remote repository to your local machine.
Fetch	Downloads remote changes without merging them.
Pull	Fetches and integrates remote changes.
Push	Uploads local commits to a remote repository.
HEAD	Reference to the current commit or checked-out branch.
Remote	Reference to a remote repository, commonly named origin.
Tag	Named reference to a specific commit, often used for releases.

Git architecture








blog.bytebytego.com


Git has four commonly discussed areas:
1. Working Directory – where you edit files.
2. Staging Area – where you prepare changes using git add.
3. Local Repository – where commits are stored.
4. Remote Repository – shared repository hosted on Azure Repos or GitHub.
Basic Git workflow
# Check Git version
git --version

# Configure username and email
git config --global user.name "Nishant"
git config --global user.email "nishant@example.com"

# Initialize repository
git init

# Check repository status
git status

# Add a specific file
git add app.py

# Add all modified files
git add .

# Commit changes
git commit -m "Initial application commit"

# View commit history
git log

# Add remote repository
git remote add origin <repository-url>

# Push code to remote
git push -u origin main


Git configuration levels
Level	Command	Scope
System	git config --system	All users on the machine
Global	git config --global	Current operating-system user
Local	git config --local	Current repository

Check configuration:
git config --list
git config user.name
git config user.email


Important Git commands
git clone <repository-url>
git status
git add .
git commit -m "message"
git push
git pull
git fetch
git branch
git switch <branch-name>
git switch -c <branch-name>
git merge <branch-name>
git diff
git log --oneline
git stash
git stash pop
git reset
git revert <commit-id>


Difference between Git reset and Git revert
Git Reset	Git Revert
Moves the current branch reference to another commit.	Creates a new commit that reverses an earlier commit.
Can rewrite local history.	Preserves existing history.
Can remove commits from the current branch history.	Keeps the original commit and adds a reversal.
Use carefully on shared branches.	Safer for shared branches.

Example:
# Revert a specific commit
git revert <commit-id>

# Reset to the previous commit, keeping changes staged
git reset --soft HEAD~1

# Reset to previous commit, keeping changes unstaged
git reset --mixed HEAD~1

# Discard local changes and commits after target
git reset --hard HEAD~1


Interview point: On a shared branch such as main, prefer git revert when you need to undo a commit. Avoid force-pushing rewritten history unless the team explicitly agrees.

2. Git vs GitHub vs Azure Repos
These three terms are related but serve different purposes.
Git
Git is a version control system. It tracks file changes and manages source code history.
GitHub
GitHub is a cloud-based platform that hosts Git repositories and provides collaboration, pull requests, code reviews, GitHub Actions, and other development features.
Azure Repos
Azure Repos is a source control service within Azure DevOps. It provides Git repositories and Team Foundation Version Control (TFVC).










Git

Version control system.











GitHub

Git hosting and collaboration platform.











Azure Repos

Source control service in Azure DevOps.


Feature	Git	GitHub	Azure Repos
Type	Version control system	Git hosting platform	Source control service
Repository hosting	Not inherently	Yes	Yes
Pull requests	Through hosting platforms/tools	Yes	Yes
Code reviews	Through hosting platforms/tools	Yes	Yes
CI/CD integration	Through other tools	GitHub Actions and integrations	Azure Pipelines and integrations
Issue/work management	Not built in	GitHub Issues/Projects	Azure Boards
TFVC support	No	No	Yes

Interview answer:

"Git is a distributed version control system. GitHub and Azure Repos are platforms that host Git repositories and provide collaboration features. Azure Repos integrates closely with Azure Boards and Azure Pipelines, while GitHub provides GitHub Issues, Actions, and its own collaboration ecosystem."

3. Repository Creation
A repository is a storage location for source code, configuration files, documentation, and version history.
Create an Azure Repos repository








learn.microsoft.com


Steps:
1. Sign in to Azure DevOps.
2. Open your organization.
3. Select the required project.
4. Navigate to Repos → Files.
5. Select the repository dropdown.
6. Click New repository.
7. Enter the repository name.
8. Select Git as the repository type.
9. Optionally initialize with a README file.
10. Click Create.
Clone an Azure Repos repository
Copy the clone URL from Azure Repos.
git clone https://dev.azure.com/<organization>/<project>/_git/<repository>


Move into the repository:
cd <repository>


Check the remote:
git remote -v


Create a local repository and connect it to Azure Repos
mkdir banking-application
cd banking-application

git init

echo "# Banking Application" > README.md

git add README.md
git commit -m "Initial commit"

git branch -M main

git remote add origin <azure-repos-url>

git push -u origin main


Repository best practices
- Use meaningful repository names.
- Maintain a README file.
- Add a .gitignore file.
- Never commit passwords, API keys, or tokens.
- Use branch policies on important branches.
- Keep commits small and meaningful.
- Restrict repository permissions appropriately.
Example .gitignore:
# Java
target/
*.class

# Python
__pycache__/
*.pyc

# Terraform
.terraform/
*.tfstate
*.tfstate.backup

# Secrets
.env
*.pem
*.key

# IDE
.idea/
.vscode/



4. Branching Strategies
A branch is an independent line of development within a Git repository.

Branches allow multiple developers to work on different features without directly affecting the main application code.
Why do we use branches?
- To develop features independently.
- To fix bugs without disturbing ongoing development.
- To prepare production releases.
- To support parallel development.
- To isolate experimental changes.
- To protect production-ready code.
Common branch types
Branch	Purpose
main	Production-ready code
develop	Integration branch for development
feature/*	New feature development
bugfix/*	Normal bug fixes
release/*	Release preparation
hotfix/*	Urgent production fixes

Create and switch branches
# List branches
git branch

# Create a branch
git branch feature/login

# Switch to a branch
git switch feature/login

# Create and switch in one command
git switch -c feature/payment

# Push a new branch
git push -u origin feature/payment

# Delete a local branch
git branch -d feature/login

# Delete a remote branch
git push origin --delete feature/login


Feature Branch Workflow
In this workflow, developers create separate branches for each feature.








ride-dev.tistory.com


Example:
main
 |
 |------ feature/login
 |
 |------ feature/payment
 |
 |------ feature/account


Workflow:
1. Developer pulls the latest main.
2. Creates a feature branch.
3. Makes code changes.
4. Commits the changes.
5. Pushes the feature branch.
6. Creates a pull request.
7. Reviewers review the changes.
8. Automated pipeline validates the code.
9. PR is approved and merged into main.
10. The deployment pipeline deploys the updated application.
Commands:
git switch main
git pull origin main

git switch -c feature/login

# Make code changes

git add .
git commit -m "Add login functionality"

git push -u origin feature/login


Advantages:
- Isolates development.
- Supports parallel work.
- Makes code reviews easier.
- Protects the main branch.

5. GitFlow
GitFlow is a branching model that uses multiple long-lived and short-lived branches to manage development and releases.
Main GitFlow branches
Branch	Purpose
main	Production-ready code
develop	Latest integrated development changes
feature/*	New features
release/*	Release testing and preparation
hotfix/*	Urgent production fixes









donotlimityourself.tistory.com


GitFlow example
Suppose a banking application has login, payment, and account management features.

Step 1: Create feature branch
git switch develop
git pull origin develop

git switch -c feature/login


Step 2: Develop and push
git add .
git commit -m "Implement login functionality"

git push -u origin feature/login


Step 3: Merge feature into develop

Create a PR:
feature/login → develop


After review and approval, merge the PR.

Step 4: Create release branch
git switch develop
git switch -c release/1.0.0


Perform release testing, version updates, and bug fixes.

Step 5: Merge release into main
release/1.0.0 → main


Tag the release:
git switch main
git tag -a v1.0.0 -m "Production release 1.0.0"
git push origin v1.0.0


Merge the release changes back into develop as well, so release fixes are not lost.

Step 6: Handle production hotfix
git switch main
git switch -c hotfix/payment-failure

# Fix the issue

git add .
git commit -m "Fix payment processing issue"
git push -u origin hotfix/payment-failure


Create PRs to merge the hotfix into main and back into develop.
Feature Branch Workflow vs GitFlow
Feature Branch Workflow	GitFlow
Simpler branching model	More structured branching model
Often uses main as integration target	Uses develop for integration
Suitable for continuous delivery	Often used with scheduled releases
Fewer long-lived branches	Multiple branch types
Common in modern CI/CD teams	Useful for versioned release cycles

Interview answer: "Feature branching is a simple approach where each feature is developed in its own branch and merged through a PR. GitFlow adds dedicated develop, release, and hotfix branches to manage more structured release cycles."

6. Pull Requests (PRs)
A Pull Request is a request to merge changes from one branch into another branch.

It allows developers to review, discuss, validate, and approve code before merging.

Example:
Source branch: feature/login
Target branch: main


Pull Request workflow








learn.microsoft.com


1. Developer creates a feature branch.
2. Developer commits changes.
3. Developer pushes the branch to Azure Repos.
4. Developer creates a PR.
5. Reviewers inspect the code.
6. Build validation pipeline runs.
7. Reviewers provide comments or approval.
8. Required policies are satisfied.
9. PR is completed.
10. Changes are merged into the target branch.
Create a Pull Request in Azure DevOps
1. Open Azure DevOps.
2. Select the project.
3. Navigate to Repos → Pull Requests.
4. Click New Pull Request.
5. Select the source branch.
6. Select the target branch.
7. Add a title and description.
8. Add reviewers.
9. Create the PR.
10. Wait for review and pipeline validation.
11. Complete the PR after all requirements are met.
Pull Request merge options
Azure Repos supports different merge strategies, depending on repository settings and policies.
Merge strategy	Explanation
Merge (no fast-forward)	Creates a merge commit and preserves branch history.
Squash merge	Combines all PR commits into one commit on the target branch.
Rebase and fast-forward	Replays source commits onto the target branch without a merge commit.
Rebase with merge commit	Rebases source commits and then creates a merge commit.

What is squash merge?
Suppose a developer creates five commits:
Commit 1: Initial login implementation
Commit 2: Fix login validation
Commit 3: Update error handling
Commit 4: Fix typo
Commit 5: Update test cases


With squash merge, the target branch receives one combined commit:
Add login functionality


Benefits:
- Cleaner commit history.
- Easier tracking of completed features.
- Simplifies rollback of an entire feature.
Important PR fields
- Title
- Description
- Source branch
- Target branch
- Reviewers
- Work item links
- Comments
- Build validation status
- Merge strategy

7. Branch Policies
Branch policies are rules configured on important branches to maintain code quality and prevent unauthorized or unsafe changes.

For example, an organization can protect the main branch so developers cannot directly push code into it.








learn.microsoft.com


Common Azure Repos branch policies
Policy	Purpose
Minimum number of reviewers	Requires a specified number of approvals.
Linked work items	Requires PRs to link work items.
Check for comment resolution	Requires reviewers' comments to be resolved.
Build validation	Runs a pipeline to validate PR changes.
Automatically included reviewers	Adds specified reviewers automatically.
Limit merge types	Restricts allowed merge strategies.
Required reviewers	Requires approval from specified people or groups.

Configure branch policies
1. Open Azure DevOps.
2. Navigate to Repos → Branches.
3. Find the main branch.
4. Click the three-dot menu.
5. Select Branch policies.
6. Enable minimum reviewers.
7. Configure build validation.
8. Enable comment resolution.
9. Configure required reviewers if needed.
10. Save the policies.
Example: Production branch protection
For a production main branch, an organization might configure:
- Minimum two reviewers.
- Build validation must pass.
- All PR comments must be resolved.
- Required security team approval for sensitive code.
- Direct pushes restricted.
- Only approved merge strategies allowed.
What is build validation?
Build validation automatically runs a pipeline when a PR is created or updated.

Example:
Developer creates PR
       |
       v
Azure Pipeline starts
       |
       v
Compile application
       |
       v
Run unit tests
       |
       v
SonarQube quality check
       |
       v
Build validation succeeds or fails
       |
       v
PR can be completed if all policies pass


Interview answer: "Branch policies protect important branches. We configure minimum reviewers, build validation, linked work items, comment resolution, and required reviewers. This ensures code is reviewed and validated before merging."

8. Code Reviews
Code review is the process of examining code changes before they are merged into a target branch.

It helps identify bugs, security issues, performance problems, and coding-standard violations.
What do reviewers check?
1. Code quality and readability.
2. Correct business logic.
3. Security vulnerabilities.
4. Hardcoded credentials or secrets.
5. Error handling.
6. Performance.
7. Unit test coverage.
8. Naming conventions.
9. Unnecessary code changes.
10. Documentation updates.
Example
A developer writes:
password = "Admin@123"



A reviewer identifies that the password is hardcoded and recommends storing it in a secure secret store, such as Azure Key Vault.

Another example:
def add(a, b):    return a - b



A reviewer identifies that the function name and implementation do not match.
Code review best practices
- Keep PRs small.
- Write meaningful PR descriptions.
- Add appropriate reviewers.
- Provide constructive feedback.
- Resolve all review comments.
- Use automated quality checks.
- Never approve code without reviewing it.

9. Merge Conflicts
A merge conflict occurs when Git cannot automatically combine changes from different branches.

This commonly happens when two developers modify the same lines in the same file.
Example
Developer A changes:
message = "Welcome User"



Developer B changes the same line:
message = "Welcome Customer"



When Git tries to merge these changes, it may produce a conflict.
How does a merge conflict look?
<<<<<<< HEAD
message = "Welcome User"
=======
message = "Welcome Customer"
>>>>>>> feature/customer


- <<<<<<< HEAD indicates the current branch's content.
- ======= separates the conflicting changes.
- >>>>>>> feature/customer indicates the incoming branch's content.
Resolve merge conflicts using Git
Step 1: Switch to your feature branch
git switch feature/login


Step 2: Get the latest target branch
git fetch origin


Step 3: Merge the target branch into your feature branch
git merge origin/main


Step 4: Identify conflicting files
git status


Step 5: Open the conflicting file

Review the conflicting changes and manually select the correct code.

Example resolved version:
message = "Welcome Customer"



Step 6: Stage the resolved files
git add .


Step 7: Complete the merge
git commit -m "Resolve merge conflict"


Step 8: Push the updated branch
git push origin feature/login


Resolve conflicts using rebase
git fetch origin
git rebase origin/main


Resolve each conflict, then:
git add .
git rebase --continue


To cancel the rebase:
git rebase --abort


Important: Avoid rebasing a branch that other developers are already using unless the team agrees, because rebase rewrites commit history.
Merge vs Rebase
Merge	Rebase
Combines histories	Replays commits onto another base
May create a merge commit	Usually creates a linear history
Preserves branch structure	Changes commit history
Suitable for shared branches	Useful for cleaning up private feature branches


10. Commit History
Git maintains a history of commits, allowing developers to understand what changed, when it changed, and who made the change.
View commit history
# Full commit history
git log

# Compact history
git log --oneline

# Show commit history with branch graph
git log --oneline --graph --all

# Show latest five commits
git log -5

# Show changes introduced by a commit
git show <commit-id>

# Show changes between two commits
git diff <commit-id-1> <commit-id-2>

# Show who changed each line of a file
git blame app.py


Example commit history
a12bc34 Add payment functionality
b23cd45 Fix login validation
c34de56 Add account management
d45ef67 Initial application setup


What is a good commit message?
A commit message should clearly explain the purpose of the change.

Good examples:
git commit -m "Add login API validation"
git commit -m "Fix payment timeout issue"
git commit -m "Update deployment pipeline"
git commit -m "Add Kubernetes resource limits"


Avoid unclear messages:
git commit -m "Changes"
git commit -m "Update"
git commit -m "Fix"


Amend the latest commit
If you want to modify the latest commit:
git add .
git commit --amend -m "Update login validation"


Be careful when amending commits that have already been pushed and shared with others, because this rewrites history.
Cherry-pick a commit
Cherry-pick applies a specific commit from another branch to your current branch.

Example:
git switch release/1.0
git cherry-pick <commit-id>


Use case: A bug fix is committed to the development branch, but the same fix is also needed in a release branch. Cherry-pick can apply that specific fix without merging the entire development branch.

11. Tags and Releases
What is a Git tag?
A tag is a reference to a specific commit. Tags are commonly used to identify software versions and production releases.

Example:
v1.0.0
v1.1.0
v2.0.0


Types of Git tags
Lightweight tag	Annotated tag
Simple reference to a commit	Contains metadata
Does not store a tag message	Can store a message
Suitable for temporary or simple references	Commonly preferred for releases

Create tags
# Create lightweight tag
git tag v1.0.0

# Create annotated tag
git tag -a v1.0.0 -m "Production release 1.0.0"

# List tags
git tag

# View tag details
git show v1.0.0

# Push one tag
git push origin v1.0.0

# Push all tags
git push origin --tags


Delete tags
# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0


What is semantic versioning?
Semantic versioning commonly follows this format:
MAJOR.MINOR.PATCH


Example: 2.4.3
- MAJOR (2): Incompatible or breaking changes.
- MINOR (4): New backward-compatible functionality.
- PATCH (3): Backward-compatible bug fixes.
Git tags in CI/CD pipelines
A team may configure a pipeline to build and release an application whenever a version tag is pushed.

Example:
Developer merges code into main
          |
          v
Create Git tag v1.0.0
          |
          v
Push tag to Azure Repos
          |
          v
CI/CD pipeline triggers
          |
          v
Build application
          |
          v
Run tests and security scans
          |
          v
Create Docker image
          |
          v
Push image to container registry
          |
          v
Deploy application


Example Docker image version:
banking-app:v1.0.0


This helps teams identify exactly which application version is deployed in each environment.

12. Git Permissions
Git permissions control who can access repositories and what actions they can perform.

In Azure Repos, permissions can be assigned to users and groups at different levels.
Common Azure Repos permissions
Permission	Purpose
Read	View repository code and history.
Contribute	Push code to permitted branches.
Create branch	Create new branches.
Create tag	Create repository tags.
Contribute to pull requests	Participate in PR workflows.
Complete pull requests	Complete or merge PRs.
Bypass policies when completing PRs	Complete PRs without satisfying normal policies, if explicitly permitted.
Bypass policies when pushing	Push changes that bypass branch policies, if explicitly permitted.
Manage permissions	Change repository permissions.

Permission levels and access
Azure DevOps commonly provides project-level access levels such as:
- Basic
- Stakeholder
- Basic + Test Plans
These are access levels, not Git repository permission groups. Repository permissions are configured separately.
Example: Developer and administrator permissions
Activity	Developer	Repository administrator
Read repository	Yes	Yes
Create feature branch	Yes, if permitted	Yes
Push to feature branch	Yes, if permitted	Yes
Direct push to protected main	Usually blocked	Depends on permissions and policies
Create PR	Yes	Yes
Complete PR	If permitted and policies pass	If permitted
Manage repository permissions	Usually no	Yes

Configure permissions in Azure DevOps
1. Open the Azure DevOps project.
2. Navigate to Project Settings.
3. Select Repositories.
4. Select the required repository.
5. Open the Security tab.
6. Select a user or group.
7. Configure the required permissions.
8. Save the changes.
Example: Restrict direct push to main
Suppose a company wants developers to follow a pull-request-based workflow.

Configure the repository so that:
- Developers can contribute to feature branches.
- Direct pushes to main are restricted.
- PR completion requires reviewer approval.
- Build validation must pass.
- Only authorized users can bypass policies.
Interview answer: "We use Azure Repos security permissions and branch policies together. Permissions control who can perform repository actions, while branch policies enforce conditions such as reviews and successful builds before code is merged."

13. YAML Repository Management
YAML is a human-readable data serialization format commonly used for configuration files and CI/CD pipelines.

In Azure DevOps, YAML pipeline definitions are typically stored in the source repository.
Why store YAML files in Git?
- Pipeline configuration is version-controlled.
- Changes can be reviewed through pull requests.
- Previous configurations can be restored.
- Multiple environments can use reusable templates.
- Pipeline changes are traceable.
- Teams can maintain infrastructure and application configuration together.
Common YAML files in a DevOps repository
File	Purpose
azure-pipelines.yml	Azure Pipelines definition
deployment.yaml	Kubernetes deployment configuration
service.yaml	Kubernetes service configuration
values.yaml	Helm chart configuration
Chart.yaml	Helm chart metadata
Dockerfile	Docker image build instructions
main.tf	Terraform infrastructure configuration
ansible-playbook.yml	Ansible automation playbook

Example repository structure
banking-application/
│
├── src/
│   └── application code
│
├── tests/
│   └── unit tests
│
├── Dockerfile
│
├── azure-pipelines.yml
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── helm/
│   └── banking-app/
│       ├── Chart.yaml
│       ├── values.yaml
│       └── templates/
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
└── README.md


Example Azure Pipelines YAML
Create a file named azure-pipelines.yml in the repository root.
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Build
    displayName: Build Application

    jobs:
      - job: BuildJob
        steps:
          - checkout: self

          - script: |
              echo "Building application"
              echo "Running tests"
            displayName: Build and Test


What happens when YAML is committed?
1. Developer modifies azure-pipelines.yml.
2. Developer creates a feature branch.
3. Developer commits and pushes the changes.
4. A PR is created.
5. Reviewers inspect the pipeline configuration.
6. After approval, the PR is merged.
7. Azure Pipelines uses the updated YAML definition for subsequent runs.
YAML best practices
- Store pipeline YAML in the repository.
- Use templates for reusable pipeline logic.
- Avoid hardcoding secrets.
- Use Azure Key Vault or secure pipeline variables for sensitive information.
- Use meaningful stage and job names.
- Use branch policies for pipeline changes.
- Validate YAML syntax before merging.
- Keep environment-specific values in appropriate variable groups or configuration files.
- Use separate development, testing, and production deployment controls.

14. Real-Time DevOps Scenario: Git and Azure Repos
Consider a banking application deployed on Azure Kubernetes Service (AKS) or Amazon EKS.

The development team has five developers working on different features. The company uses Azure Repos for source code management and Azure Pipelines for CI/CD.
Complete workflow








devopscube.com


Step 1: Repository creation

The DevOps team creates a repository named banking-application in Azure Repos.

Step 2: Developers clone the repository
git clone <repository-url>
cd banking-application


Step 3: Create feature branches
git switch -c feature/login
git switch -c feature/payment


Each developer works on their assigned feature branch.

Step 4: Commit and push changes
git add .
git commit -m "Implement login functionality"
git push -u origin feature/login


Step 5: Create Pull Requests

Developers create PRs:
feature/login   → main
feature/payment → main


Step 6: Code review and validation
- Reviewers check the code.
- Build validation pipeline executes.
- Unit tests run.
- SonarQube checks code quality.
- Security scanning checks vulnerabilities.
- Branch policies enforce approval requirements.
Step 7: Merge changes

After successful validation and approval, the PR is completed.

Step 8: CI/CD pipeline execution

Azure Pipelines builds the application, creates a Docker image, pushes it to the container registry, and deploys it to the Kubernetes environment.

Step 9: Release tagging
git tag -a v1.0.0 -m "Banking application release 1.0.0"
git push origin v1.0.0


This gives the team a traceable release version.

15. Important Git Troubleshooting Scenarios
Scenario 1: Developer accidentally commits code to the wrong branch
Solution: If the commit has not been pushed, create a correct branch from the current commit and move the original branch back.
# Create a branch containing the current commit
git branch feature/payment

# Switch to the correct branch
git switch feature/payment


If the commit was already pushed to a shared branch, coordinate with the team and use git revert where appropriate.
Scenario 2: Developer cannot push code to main
Possible reasons:
- Direct push is restricted.
- User does not have Contribute permission.
- Branch policies prevent direct updates.
- Authentication has failed.
Solution:
git status
git remote -v
git fetch origin


Check repository permissions and branch policies in Azure DevOps. Create a feature branch and submit a PR if direct pushes are restricted.
Scenario 3: PR shows merge conflicts
Solution:
git switch feature/login
git fetch origin
git merge origin/main


Resolve the conflicting files, then:
git add .
git commit -m "Resolve merge conflicts with main"
git push origin feature/login


Scenario 4: Developer wants to undo a merged PR
Solution: Use the Revert option on the completed PR in Azure DevOps, when available.

Alternatively, revert the merge commit or the relevant commits using Git. Review the resulting changes and submit the revert through the team's normal PR process.
git revert <commit-id>
git push origin <branch-name>


Scenario 5: Developer wants to combine multiple commits before creating a PR
Solution: Use interactive rebase on a private feature branch.
git rebase -i HEAD~3


Change pick to squash or fixup for commits that should be combined.

After saving the rebase:
git log --oneline


If the branch was already pushed, coordinate with the team before updating the remote history.
Scenario 6: Local branch is behind the remote branch
Solution:
git fetch origin
git status
git pull --rebase origin main


Resolve any conflicts if necessary.
Scenario 7: Accidentally committed a secret
Solution:
1. Immediately revoke or rotate the exposed credential.
2. Remove the secret from the current code.
3. Review whether it was exposed in remote history, logs, or artifacts.
4. Follow the organization's incident response process.
5. If required, coordinate a repository history cleanup.
Important: Simply deleting a secret in a later commit does not remove it from earlier Git history.

16. Important Git Commands – Quick Revision
Requirement	Command
Check Git version	git --version
Initialize repository	git init
Clone repository	git clone <url>
Check status	git status
Add files	git add .
Commit changes	"git commit -m ""message"""
Push changes	git push
Pull changes	git pull
Fetch remote changes	git fetch
List branches	git branch
Create branch	git branch <name>
Switch branch	git switch <name>
Create and switch branch	git switch -c <name>
Merge branch	git merge <name>
Delete local branch	git branch -d <name>
View history	git log --oneline
View differences	git diff
Undo commit safely	git revert <commit-id>
Save temporary changes	git stash
Restore stashed changes	git stash pop
Create tag	"git tag -a v1.0.0 -m ""Release"""
Push tag	git push origin v1.0.0
Apply a specific commit	git cherry-pick <commit-id>
View remote URLs	git remote -v
Rename branch	git branch -m <new-name>


17. Interview Questions and Answers
Q1. What is Git?
Git is a distributed version control system used to track source code changes, maintain version history, and support collaboration among developers.
Q2. What is Azure Repos?
Azure Repos is a source control service in Azure DevOps. It provides Git repositories and TFVC for managing source code.
Q3. What is the difference between Git and Azure Repos?
Git is the version control system, whereas Azure Repos is a Microsoft-hosted service that provides Git repository hosting and collaboration features.
Q4. What is a branch?
A branch is an independent line of development. Developers use branches to work on features or bug fixes without directly modifying the main branch.
Q5. What is a pull request?
A pull request is a request to merge changes from one branch into another. It allows reviewers to inspect code, provide feedback, and approve changes before merging.
Q6. What are branch policies?
Branch policies are rules configured on branches to enforce code quality and governance. Examples include minimum reviewers, build validation, linked work items, and comment resolution.
Q7. What is the difference between git fetch and git pull?
- git fetch downloads remote changes but does not integrate them into the current branch.
- git pull fetches remote changes and integrates them into the current branch, usually through merge or rebase depending on configuration.
Q8. What is the difference between git merge and git rebase?
Merge combines branch histories and can create a merge commit. Rebase replays commits onto another base, creating a more linear history but rewriting commit identities.
Q9. What is a merge conflict?
A merge conflict occurs when Git cannot automatically combine changes, commonly because different branches modified the same lines of a file.
Q10. How do you resolve a merge conflict?
I fetch the latest changes, merge or rebase the target branch into my feature branch, inspect conflicting files, resolve the changes, stage the files, complete the merge or rebase, and push the updated branch.
Q11. What is GitFlow?
GitFlow is a branching strategy that uses main, develop, feature, release, and hotfix branches to manage development and releases.
Q12. What is squash merge?
Squash merge combines multiple commits from a feature branch into a single commit when merging into the target branch. It helps maintain a clean commit history.
Q13. What is a Git tag?
A Git tag is a reference to a specific commit. It is commonly used to identify software releases, such as v1.0.0.
Q14. What is cherry-pick?
Cherry-pick applies a specific commit from another branch to the current branch without merging the entire source branch.
Q15. What is the difference between Git reset and Git revert?
Reset moves the branch reference and can rewrite history. Revert creates a new commit that reverses an earlier commit. Revert is generally safer for shared branches.
Q16. What happens if a developer directly pushes code to main?
If branch permissions and policies allow it, the push may succeed. If direct pushes are restricted, Git rejects the operation. The developer should use a feature branch and PR.
Q17. How do you protect the main branch?
I configure branch permissions and policies such as minimum reviewers, build validation, required reviewers, linked work items, and comment resolution. I also restrict direct pushes.
Q18. What is a bare repository?
A bare repository contains Git version-control data without a working directory. It is commonly used as a central shared repository.
Q19. What is HEAD in Git?
HEAD is a reference to the currently checked-out commit, usually through the current branch.
Q20. How do you check who modified a particular line of code?
Use:
git blame <filename>


Q21. How do you compare two branches?
git diff main..feature/login


Q22. How do you temporarily save uncommitted changes?
git stash


To restore them:
git stash pop


Q23. What is the difference between a lightweight and annotated tag?
A lightweight tag is a simple reference to a commit. An annotated tag contains additional metadata such as the tagger, date, and message.
Q24. How do Azure Repos and Azure Pipelines work together?
Azure Repos stores source code and pipeline YAML files. Azure Pipelines can trigger when code is pushed or a PR is created, validate changes, build applications, run tests, and deploy applications.
Q25. How do you manage pipeline YAML changes?
I maintain YAML files in the repository, create feature branches for changes, submit PRs, review the modifications, and use build validation to test pipeline changes before merging.

18. Practical Hands-on Checklist
Use this checklist to practice the concepts before an interview.
Git and Azure Repos practice
0/19 completed



[ ] Create a Git repository locally using git init.
[ ] Configure Git username and email.
[ ] Create a README.md file and commit it.
[ ] Create an Azure Repos Git repository.
[ ] Clone the Azure Repos repository.
[ ] Connect a local repository to Azure Repos.
[ ] Create and push a feature branch.
[ ] Make changes and create multiple commits.
[ ] Create a pull request in Azure Repos.
[ ] Add reviewers and review PR comments.
[ ] Configure minimum reviewer branch policy.
[ ] Configure build validation for a PR.
[ ] Create a merge conflict and resolve it.
[ ] Practice git merge and git rebase.
[ ] Practice git revert and git reset on a test repository.
[ ] Create an annotated Git tag and push it.
[ ] Practice cherry-picking a commit.
[ ] Configure repository permissions.
[ ] Create and commit an azure-pipelines.yml file.
Reset checklist

19. Important Topics to Prioritize for Interviews
Priority	Topic
High	Git fundamentals and commands
High	Branching strategies
High	Feature branch workflow
High	Pull requests and code reviews
High	Branch policies
High	Merge conflict resolution
High	Merge vs rebase
High	Reset vs revert
Medium	Tags and releases
Medium	Git permissions
Medium	YAML repository management
Medium	Cherry-pick and interactive rebase

Official Microsoft and Git documentation
1. Azure Repos Git overview
2. Azure Repos branch policies
3. Pull requests in Azure Repos
4. Git repository permissions
5. Official Git documentation
6. Pro Git book
My recommendation: For an AWS DevOps Engineer interview, give extra attention to Git branching, PR approvals, branch protection, conflict resolution, and Git integration with Jenkins or Azure Pipelines. These concepts apply across Azure, AWS, GitHub, GitLab, and enterprise CI/CD environments.
