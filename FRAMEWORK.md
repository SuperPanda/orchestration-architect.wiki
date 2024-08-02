
# INSTRUCTIONS TO TERMINAL AI: I want to be able to use jinja2 OR similar
# to generate templated values for subvolumes
# in the following it should make subvol `@OA999_Container-Base` from the snapshot
# `@OA999_Container-Initial`.
# The container will be turned into the role `container` which will take:
#   Storage Configurations Parameters:
#
#              Precedence of Variables
#               ----------------------
#               ( Lowest to Higher )
#
#  Omit (lowest) -> Role defaults (<role_name>_<param_name>) -> In `<role_name>` object
#                -> `<role_name>_<param_name>` input variable 
#                -> `-e <role_name>_<role_param>=<role_param_value>`
#
#                
#     Project: Orchestration Architect
#            
#                     Framework
#                     =========
#
#     Roles
#     -----
#     Roles are constructed as category R with:
#     objects at minimal include: 'absent', 'present', 'info' (identity) morphisms,
#     which identifies a `tasks/<role_state>yml` task (e.g. `present.yml`) that 
#     is routed via the auto generated `main.yml` task when the role is called,
#     with the `configuration variables` packaged into a <role_name>_params object,
#     defined by the role's parameters defined in the `vars/specifications/<version>/roles.yml`
#     by default.
#
#     Tasks
#     -----
#     Role task files (i.e. `roles/<role_name>/tasks/*.yml`) content (tasks) represent the morphisms
#     to be at the provided `<role_name>_state`. Functors are currently applied at boundaries
#     of composability. These allows subsystems like storage and network roles, to be
#     the concatentation of the various storage roles: loop_device, partition, btrfs_subvolumes,
#     filesystem, mount_table, etc. etc.
#     These subsystem roles allows for composable blocks, to have customisable
#       blocks, that can be used as part of the bigger systems.
#
#     -----------
#     Collections
#     -----------
#     
#     `Meta` Collection
#     -----------------
#
#     The `Meta` Collection Consists of Role and Playbooks required to bootstrap,
#     modify and execute the elements of the system itself.
#     
#     Meta Collection Components
#     ==========================
#     Introduction
#     ------------
#
#     Overview
#     --------
#
#     Meta Template
#     -------------
#
#
#     Role: `Meta.meta_role`
#     ----------------------
#
#     `meta_template`
#     ---------------
#
#     `
#
#     ``Meta.meta_role``: 
#    
#     
#
#     `OAXXX` Collection (Units of Composable System Planes partitioned by regeneration.
#     -------------------
#          
#     `OA000` System Bootstrap, Installation or Recovery Media.
#     `OA001` System Master Control Node: LiveUSB, Applications, Containers, ...
#             - OA001 Design is to provide a LUKS-encrypted persistent LiveUSB,
#               that is able to provision systems via PXE Boot Live Images,
#               and Generate Other Systems, generates secure and configurable
#               systems and stores the secrets and system user specifications.
#             - The `OA001_<Component>` Collection generates a local repository,
#               manages version control, and holding the master blueprints.
#             - The `OA001_<Component>` is used to provision `OA002` and `OA999`
#               systems. And must be able to generate `OA000` images.
#       `OA002` Live Hypervisor that runs entirely on RAM. Configured in the 
#               image used to provision the device, and lock down is restricted
#               to a guest for basic lockdown nspawn style login. `OA002`
#               should container a nested hypervisor guest. The goal is to
#               allow for iterative prototyping and testing variants.
#               System design is directed towards allowing live updates, via
#               snapshot cloning the base system, and running updates to create
#               base system' and by reapplying the playbooks and configuration,
#               such that derived system ---> derived system', via
#               
#
#               SNAPSHOT: STORAGE(PARENT) -> STORAGE(CHILD)
#               INSTALL: SYSTEM(X) -> SYSTEM(X')
#
#
#
#                  BOOTSTRAP: Image -> Image'     # Changes an Image
#                  BUILD:  Image -> Container     # Builds a Container#                  
#                  SNAP: Container -> Image   # Clones reflink clone
#                  SNAP(UPDATE): Image -> Image'
#                  BUILD(UPDATE): 
#
#              BOOTSTRAP: Image -> (Snapshot Image -> Image)
#           
#                      BOOTSTRAP                                                    SNAP(C')
#       init---------------------------> base ---------------------------> container------>derived
#         |     B: (init -> base)         |                                 ^   | |         |   
#         |                               | SNAP(UPDATE(base'))             |___| |         | 
#         |  < major            minor  >  |                                UPDATE |         v
#         |  < update           update >  | [NEW IMAGE]          Container: Container -> Container'
#         |     <X>.y.z       x.<Y>.z     |                                       | 
#         --------------                  | SNAP(base, base')                     | [NEW OVERLAY]
#                      |----------------->|                                       |
#                                         v     INSTALL(base')                    |
#                                       base' -----------------> container'-->x<--
#             SHOW FUNCTORS                                           ^       | Overlay
#             BETWEEN CONTAINER <-> STORAGE                           |       | (Diff
#                                                                     |       |  container
#             SHOW NATURAL TRANSFORMATION                             |-------|  container')
#             BETWEEN BARE METAL, CONTAINER,                                    (container)
#                 VIRTUALISATION, AND SWITCHING                                   
#                 COMPONENTS.
#
#                                QUICKLY BENCHMARK SYSTEM ARCHITECTURE
#                                QUICKLY GENERATE AND PROVISION SYSTEMS
#                                QUICKLY BOOT A BARE METAL IMAGE
#                                SYSTEM GENERATION PIPELINE WITH LIVE UPDATES IN MIND
#                                
#
#
#
#     
#
