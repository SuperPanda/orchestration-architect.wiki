# ORCHESTRATION ARCHITECT FRAMEWORK [Pending Review]

## Introduction to Orchestration Architect

### Purpose
The Orchestration Architect framework is designed to facilitate the dynamic generation, orchestration, provisioning, and management of systems. By treating systems as composable planes, this framework leverages concepts from category theory and abstract compositional topology to create a flexible and scalable architecture that is both robust and innovative.

### Objectives
- **Minimize Third-Party Dependencies**: Focus on documenting and mastering low-level tools available by default.
- **Critical Evaluation**: Identify valuable components within standardized practices and implement them with custom solutions.
- **Custom Implementation**: Avoid reliance on external libraries or frameworks; instead, build useful primitives independently.
- **Category Theory Principles**: Use category theory to guide system design, ensuring continued growth and the resolution of challenges.
- **Emergence through Application of Universal Properties**: Utilize category theory to ensure that constructions can seamlessly transition between representations, fostering innovation and deeper understanding.
- **Systematic Introspection**: Use internal representations and models to build upon the system itself, enabling self-reflection and continual improvement.
- **Self-Bootstrapping, Self-Documenting, Self-Healing**: Ensure the system is capable of regenerating, documenting, and maintaining itself across different levels of operation.

---

## Project Structure

### Code and File Structure
- **Roles**: Stored in `/root/orchestration_architect/roles/...`, each role is organized by namespace.
- **Playbooks**: Located in `/root/orchestration_architect/playbooks/<PLAYBOOK_COLLECTION_NAME>/<playbook>.yml`, playbooks are grouped into collections that match the role namespaces.
- **Specifications**: Found at `/root/orchestration_architect/dev/vars/specifications/0.8.1/{roles,templates,playbooks}.yml`, these files define the structure and parameters for generating roles, playbooks, and templates.
- **Templates**: Managed within `/root/orchestration_architect/templates/...`, used for generating task files, configurations, and documents.

### Repository Structure
- **Branches**:
  - `<version>-initial`: Base branch with initial setup.
  - `<version>-seed`: Contains the initial system configurations.
  - `<version>-pristine`: Maintains a clean state for regeneration and updates.
  - `<version>-dev`: Development branch for iterative updates.
  - `<version>-documents`: Holds project documentation for the specified version.

Each branch follows a strict versioning and branching strategy to ensure minimal code changes while maintaining system integrity through incremental updates.

### Specifications Configuration Variables
The specification and configuration files are the core of the system. These files define the roles, playbooks, and templates used to generate and configure system components.

The specification files are typically found in:
```
<repo>/vars/specifications/<version>/{roles,playbooks,templates}.yml
```
These can be modified to extend functionality, especially when working on the meta collection.

---

## System Components and Collections

### Roles
Roles are fundamental to the Orchestration Architect framework, functioning as the primary building blocks for system configuration and orchestration.

- **States**: Defined by minimal objects such as 'absent', 'present', and 'info' (identity) morphisms.
- **Tasks**: Represented by YAML files (`tasks/<role_state>.yml`, e.g., `present.yml`) that define the morphisms required to transition a role between states.
- **Configuration Variables**: Managed through `<role_name>_params` objects, with a precedence hierarchy to resolve conflicts.

#### Role Task Precedence
Variables are resolved in the following order:
1. **Role Defaults**: `<role_name>_<param_name>`
2. **Input Variables**: `<role_name>_<param_name>` passed to the role.
3. **Defined Objects**: Parameters within the `<role_name>` object.
4. **Command Line Overrides**: `-e <role_name>_<role_param>=<role_param_value>`

### Collections
Collections group related system components, ensuring they work together cohesively.

- **Meta Collection**: Contains components required to bootstrap, modify, and manage system components, including the core system components themselves.
- **System Planes Collection**: Partitioned by regeneration, including:
  - **OA000**: System Bootstrap, Installation, or Recovery Media.
  - **OA001**: System Master Control Node.
  - **OA002**: Live Hypervisor.
  - **OA999**: Test Bench for prototyping and work in progress.

---

## Meta Components

### Meta Role
Defines and manages core roles within the system. Each role is associated with specific tasks and configuration parameters, ensuring they can self-update and interact effectively with other roles.

### Meta Template
Specifies the templates and fragments used for generating tasks, configurations, and documents. Templates are processed through a preprocessor that handles live updates, synchronization, and boundary definitions.

### Meta Orchestrator
Manages paths, environments, and dynamic configuration for the system. It integrates with other meta components to ensure that the system remains flexible and easily configurable.

### Meta Playbook
Defines playbooks needed to bootstrap, modify, and manage system roles, ensuring that tasks are executed in the correct order and that system integrity is maintained.

---

## Composition of Higher Order Systems

### System Planes Collection

#### `OA000`: System Bootstrap
Focuses on generating bootable ISO images for system recovery and installation. It handles LUKS key management and ensures that systems can be restored or rekeyed efficiently.

#### `OA001`: System Master Control Node
A LUKS-encrypted persistent LiveUSB capable of provisioning systems via PXE Boot Live Images. It generates local repositories, manages version control, and provisions other systems like `OA002` and `OA999`.

#### `OA002`: Live Hypervisor
Runs entirely on RAM and is configured for iterative prototyping and testing. It allows live updates through snapshot cloning and ensures that derived systems are kept up-to-date with minimal disruption.

#### `OA999`: Test Bench
A prototyping environment for developing and testing new components. It includes composable execution containers (e.g., `systemd-nspawn`, `QEMU`, `LXC`, `libvirt`).

### Components and Usage
- **OA000**: Manages system bootstrap, installation, or recovery media.
- **OA001**: Acts as the system master control node, providing a persistent, encrypted LiveUSB capable of provisioning other systems.
- **OA002**: Operates as a live hypervisor entirely on RAM, supporting iterative prototyping and testing.
- **OA999**: Functions as a test bench, including containers and CI/CD pipeline tools.

---

## Theoretical Underpinnings

### Objects and Morphisms

- **Objects**: Represent system states, such as a locked/unlocked LUKS device or a mounted/unmounted BTRFS filesystem. Objects correspond to the desired configurations within the system, and task files are named according to the desired state (e.g., `roles/tasks/unlocked.yml`).
- **Morphisms**: Define the transitions between different states of an object. For example, a morphism may represent the transition of a storage volume from unencrypted to encrypted or manage the lifecycle of a BTRFS subvolume.
- **Functors**: Map objects and morphisms from one context (category) to another, abstracting complex operations. For example, functors can map a storage path to a LUKS-encrypted path when the LUKS role is active.
- **Natural Transformations**: Represent interactions between roles, such as how the state of a LUKS container (locked/unlocked) affects the accessibility of a BTRFS subvolume. These transformations demonstrate the impact of one role on another within the system.

### Composability and Idempotency

- **Composability**: Roles are designed to be composed together in a sequence, allowing for complex configurations to be built from simpler, reusable components.
- **Idempotency**: Ensures that roles and tasks can be executed multiple times without changing the outcome beyond the initial application. This is a key feature in both Ansible and the design of the framework.

### Design Decisions

- **Fail Fast**: Enforce strict assertions for expected parameters, with the option to reduce strictness if necessary. The goal is to prevent unexpected behavior by failing early.
- **Routing via `main.yml`**: Each role’s `main.yml` acts as a router, directing Ansible to the appropriate task files based on the system’s state. This mechanism ensures modularity and clear state management.
- **Standardized Data Formatting**: Roles are designed to format and pass data consistently, ensuring that each state transition receives the necessary context for accurate execution.
- **Info State**: Used to gather and display the system’s current configuration and state based on the provided parameters. This state provides a starting point for developing new roles and ensures a predictable interface for other states.

---

## Bootstrapping and System Updates

### Process Overview
The bootstrapping and update process for Arch-based containers is critical for maintaining system integrity while allowing for dynamic updates and enhancements. Below is the process flow and lifecycle of an Arch-based container within the Orchestration Architect framework.

```plaintext
========================================
CONTAINER UPDATE PIPELINE (ARCH-BASED)
========================================

   SNAPSHOT: STORAGE(PARENT) -> STORAGE(CHILD)
   INSTALL:  SYSTEM(X) -> SYSTEM(X')

   BOOTSTRAP:     Image -> Image'         # Changes an Image
   BUILD:         Image -> Container      # Builds a Container                  
   SNAP:          Container -> Image      # Clones with a reflink clone
   SNAP(UPDATE):  Image -> Image'         # Applies updates to create new

 image
   INSTALL(BASE')                         # Installs the base image to the container

Pipeline Flow:
--------------
                  BOOTSTRAP                                                        SNAP(C')
   init ---------------------------> base ---------------------------> container -----------> derived
     |     B: (init -> base)          |                               ^        |         |
     |                                | SNAP(UPDATE(base'))           |________|         |
     |  < major             minor >   |                               UPDATE              |
     |  < update            update >  | [NEW IMAGE]                                   [NEW OVERLAY]
     |     <X>.y.z       x.<Y>.z      | SNAP(base, base')                                
     --------------                   |                                                  
                  |-----------------> | INSTALL(base')                               
                                      v
                                    base' -----------------> container' --> x <----|
                                                                                     |
                                                    Overlay (Diff container')        |
                                                                                     |
                                                                Cloned & Updated ----|

Key Concepts:
-------------
* **BOOTSTRAP:** Initial setup, creating the base image (`init -> base`).
* **SNAP:** Create a snapshot of the container as an image (`Container -> Image`).
* **SNAP(UPDATE):** Apply updates to create a new image (`Image -> Image'`).
* **INSTALL(BASE'):** Deploy the new base image to the container.

Processes:
----------
1. **Bootstrap Process:** Start with the initial image and create a base image, which will be the starting point for all containers.
2. **Build Process:** Convert the base image into a functional container that can be used for development, testing, or production.
3. **Snapshot Process:** Create a snapshot of the current container state, allowing for quick rollback or update.
4. **Snap(UPDATE) Process:** Apply updates to the base image, creating a new version of the image that can be deployed.
5. **Install Process:** Install the updated base image to create or update a container, using overlays to manage differences between versions.
```
NOTES:
* Major and minor updates showcase the functional relationships between different system states.
* Focus on benchmarking system architecture and rapid system provisioning.

### Installation Updates Progression

```plaintext
   BOOTSTRAP: Image -> (Snapshot Image -> Image)
           
           BOOTSTRAP                                    SNAP(C')
    init---------------------------> base ---------------------------> container---------->derived
    |           B: (init -> base)     |                                     ^          ^        |
    |                                 | SNAP(UPDATE(base'))                 |__________|        |
    |                                 |                                     UPDATE               |
```

This process ensures that the system is continuously updated, with the ability to roll back or apply new changes as needed, maintaining system integrity and allowing for rapid development and deployment.

---

## Advanced Topics

### Terminal AI Integration
Terminal AI is a sister project to Orchestration Architect, focusing on integrating intelligent systems into terminal-based UIs. It ensures that API budgets are maintained and that tools remain efficient and user-friendly.

### Distributed Intelligence
Orchestration Architect supports decentralized and resilient intelligence systems, allowing for flexible and scalable system management.

### Terminal-Based UI Compositing
This section explores the integration of terminal-based UI elements with the Orchestration Architect framework, allowing for dynamic, real-time updates and system monitoring.

### Self-Reflection and Fractal-Inspired Design
Inspired by fractal patterns and self-reflection, the framework is designed to be resilient and adaptable, capable of self-examination and iterative improvement. This concept is applied throughout the system, from role design to the overall architecture.

---

## Documentation and Live Updates

### Boundary Definitions
To ensure clarity and consistency, the documentation uses specific tags:

- **Section Start**: `@SECTION_START: <section_name>`
- **Section End**: `@SECTION_END: <section_name>`
- **Open Boundary**: `@OPEN_BOUNDARY: <boundary_name>`
- **Close Boundary**: `@CLOSE_BOUNDARY: <boundary_name>`

### Dynamic Content Generation
Sections of the documentation are generated dynamically based on tags and boundary definitions, enabling seamless updates and the integration of live code previews.

---

## Integration with Git and Btrfs

### Git Workflow Integration
1. **Central Git Repository**: Use your live USB as the central repository with a bare Git setup.
2. **Local Repository on System**: Clone this repository to your local system where you do development.
3. **GitHub Mirroring**: Set up a post-update hook in your bare repository to push changes to GitHub whenever you push to the live USB.

### Btrfs Subvolumes for Repositories
Use Btrfs subvolumes to manage your repositories and overlay file systems, particularly when using `systemd-nspawn` or similar tools.

1. **Create a Btrfs Subvolume for Your Git Repository**:
   ```bash
   btrfs subvolume create /mnt/btrfs/orchestration_architect_repo
   ```

2. **Overlay the Subvolume to a Web Server**:
   ```bash
   mount -o subvol=orchestration_architect_repo /dev/sdX1 /var/www/git
   ```

3. **Run a CGI Git Web Server**: Configure `gitweb` or similar tools to serve your repository over HTTP.
