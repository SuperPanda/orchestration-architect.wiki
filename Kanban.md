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
##### [Task] Bootstrap Workspace Playbook
Complete the Bootstrap_Workspace.yml
Create a playboks/Meta/Bootstrap_Workspace.yml in the '0.8.0-seed' codespace.
This should bootstrap a bootstrap workspace from 0.8.0-seed to bootstrap 0.8.0-pristine.

##### [Task] Patch Pristine Playbook **OA-TASKS-001_PRISTINE_PATCH**
Create a playbook (playbooks/Codespace_Pipeline/Patch_Pristine.yml) Codespace Pipeline collection to generate
a patch, such that:
- The patch is generated from a diff.
- The diff compares the latest commiit on 0.8.0-pristine branch against the bootstrap workspace
- This diff occurs at the end of the execution of a bootstrap playbook.
##### [Task] Create Deployment Pipe for Progressive Web Application **OA-TASKS-002_PIPELINE-PWA**
#### Backlog
##### [Task] Validate OA001_LiveUSB and OA001_LiveUSB_Provision Playbook Collection
##### [Task] Validate OA002_Hypervisor Playbook Collection
##### [Task] Migrate roles to '0.8.0-dev'
##### [Task] Validate Customization Roles (Add git capabilities into neovim)
