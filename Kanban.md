```
# Id: OA.Wiki.Kanban
# File: ./Kanban.md
# Title: Kanban
# Description: Kanban for Orchestration Architect related projects
# Repo: /srv/git/orchestration-architect.wiki.git
# Branch: master
```
---
# Kanban
## Project: Orchestration Architect (Version 0.8.0)
### State of Development
#### Active Development
##### Task: Document Tools **008_DOCUMENT_TOOLS**
###### Task Description
The task is to write a user guide for the tools provided in '0.8.0-tools'.
These include:
- **extract-tags** Find tags and display and save to file.
- **explore-file**: Operations to navigate, view, copy and mark or extract regions in a file.
- **monitor-outline**: Live Ansible YAML Outline Viewer
- **fzf-copy-files-to-clipboard**
- **fzf-ansible-docs** Ansible Documentation Fuzzy Finder. Use with 'execute-script'
- **execute-script**: Instructions on calling a script, and oneshot vs repeated executions
##### Task: Patch Pristine Playbook **002_PRISTINE_PATCH**
Create a playbook (playbooks/Code_Pipeline/Patch_Pristine.yml) Code Pipeline collection to generate a patch, such that:
- The patch is generated from a diff.
- The diff compares the latest commiit on 0.8.0-pristine branch against the bootstrap workspace
- This diff occurs at the end of the execution of a bootstrap playbook.
- The generated diff is commited as a patch on 0.8.0-pristine

**Rationale**:
To ensure universal properties from category theory, and to make adjunctions easier. The git flow is as follows:
<version>-initial is an branch (the initial object) which contains an empty commit.
The <version>-seed branch contains the minimal amount of code that which is created from the initial branch.
The <version>-pristine branch is the bootstrap process output, on the seed files and is created from the initial branch.
A functor is established between the seed branch and pristine branch by cloning the seed branch, bootstrapping the seed, 
and generating a diff between the output of the bootstrap workspace after running the bootstrap process against
the pristine branch. 
This allows for rewriting the history, as the patches can be squashed, or branches can be started again using the initial empty branch, and by selectively (or picking parts of the seed to be added in a certain sequence), can regenerate the history of the pristine branch. Using the universal properties it should allow for clear illustration of how the system manages to be able to build itself, and since the bootstrap process itself verifies the core functionality, with additional clarity with the
pristine branches commits being separate from the seed, it allows for the changes to the seed to show the effect on the output clearly.
The <version>-dev branch will always be rebased ontop of the pristine branch, so that optional components or other branches that hold separate content and setup optic categories, and different branches can be used for different things allowing the separation of content.

**Notes**:
- Remove ```tasks/meta_role/tasks/main.yml``` as it should be generated in bootstrap.
- Toggle the trigger bootstrap playbook to build pristine environment using Git rather than RSync

After the Trigger Bootstrap playbook clones the 0.8.0-seed to the freshly generated bootstrap workspace, and runs the Bootstrap Workspace Playbook; in bootstrapped workspace, I need to:
```
cd <bootstrap directory>
git checkout -b <result-of-bootstrap-pipeline>
git add .
git commit -m "<SOME MESSAGE FOR THE DIFF THAT WILL BE DISCARDED ANYWAY>"
git remote add comparison-remote
git fetch comparison-remote
git diff comparison-remote/<version>-pristine <result-of-bootstrap-pipeline> > /tmp/orchestration_architect/<version>/patches/bootstrap-<commit hash of the <version>-seed used to seed the workspace>.patch
```

Once verified the patch should be applied to the repo.
```
rm /tmp/orchestration_architect/<version>/pristine
git clone --bare /srv/git/orchestration_architect.git /tmp/orchestration_architect/<version>/pristine
git apply /tmp/orchestration_architect/<version>/patches/bootstrap-<commit hash of the <version>-seed used to seed the workspace>.patch>
git push origin <version>-pristine
```



##### Task: Create Deployment Pipe for Progressive Web Application **003_PIPELINE-PWA**
#### Backlog
##### Task: Validate OA001_LiveUSB and OA001_LiveUSB_Provision Playbook Collection **004_MIGRATE_LIVEUSB_BOOTSTRAP**
##### Task: Validate OA002_Hypervisor Playbook Collection **005_MIGRATE_HYPERVISOR**
##### Task: Migrate roles to '0.8.0-dev' **
##### Task: Migrate the Utility Playbook Collections **006_MIGRATE_UTILITIES**
##### Task: Integrate Miscallenous Playbook and Roles
Add git capabilities into neovim configuration
##### Task: Cleanup And Release Prototype Terminal UI Dynamic Rendering Engine
Provides the basis of the UI Architect to Cleanly and Rapidly Develop Terminal Applications that provide
the interface supporting animations, drawing, modelling, viewing and interacting with the system,
as well as allowing for designing parts of the system, or exploring different components (code, infrastructure, documentation).

#### Completed Tasks
##### Task: Bootstrap Workspace Playbook **001_BOOTSTRAP_PLAYBOOK**
###### Task Description
The task is to Establish the playbooks/Meta/Bootstrap_Workspace.yml playbook in the '0.8.0-seed' codespace.

The playbook will perform the bootstrap operations on the bootstrap workspace.

The purpose of the bootstrap playbook is to convert a seeded workspace into a pristine workspace. 

The playbook is required to:
- Bootstrap the workspace /tmp/orchestration_architect/0.8.0/bootstrap_workspace/ from a detached clone of 0.8.0-seed to bootstrap 0.8.0-pristine

The Bootstrap Workspace playbook is call post-execution of playbooks/Meta/Trigger_Bootstrap_Workspace.yml

###### Related Tasks
- **002_PRISTINE_PATCH**: The Bootstrap Playbook Task (**001_BOOTSTRAP_PLAYBOOK**) is needed to transform the workspace so patch can be generated against the post-execution workspace.

##### Task: Initial Terminal AI Functionality **007_TERMINAL_AI**
###### Task Description
The task is to write a simple terminal script that can be used to:
- Setup required environment variables during execution
- Support one-shot and repeated one-shot messages to GPT
- Support tailing of conversations
- Add documentation for terminal-ai-extract

Update the `terminal-ai-conversation` filename to be more accurate. 
Update Documentation for Scripts.
