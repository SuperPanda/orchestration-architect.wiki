```
# Slice: OA.Wiki.Kanban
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
##### Task: Bootstrap Workspace Playbook **001_BOOTSTRAP_PLAYBOOK**
Complete the playbooks/Meta/Bootstrap_Workspace.yml playbook in the '0.8.0-seed' workspace.
The playbook is required to:
- bootstrap the bootstrap workspace /tmp/orchestration_architect/0.8.0/bootstrap_workspace/ from a detached clone of 0.8.0-seed to bootstrap 0.8.0-pristine
Additional Context:
- The Bootstrap Workspace playbook is called by playbooks/Meta/Trigger_Bootstrap_Workspace.yml.

##### Task: Patch Pristine Playbook **002_PRISTINE_PATCH**
Create a playbook (playbooks/Code_Pipeline/Patch_Pristine.yml) Code Pipeline collection to generate a patch, such that:
- The patch is generated from a diff.
- The diff compares the latest commiit on 0.8.0-pristine branch against the bootstrap workspace
- This diff occurs at the end of the execution of a bootstrap playbook.
##### Task: Create Deployment Pipe for Progressive Web Application **003_PIPELINE-PWA**
#### Backlog
##### Task: Validate OA001_LiveUSB and OA001_LiveUSB_Provision Playbook Collection **004_MIGRATE_LIVEUSB_BOOTSTRAP**
##### Task: Validate OA002_Hypervisor Playbook Collection **005_MIGRATE_HYPERVISOR**
##### Task: Migrate roles to '0.8.0-dev' **
##### Task: Migrate the Utility Playbook Collections **006_MIGRATE_UTILITIES**
##### Task: Integrate Miscallenous Playbook and Roles
Add git capabilities into neovim configuration
