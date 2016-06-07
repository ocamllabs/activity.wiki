## Agenda for first platform discussion ##

Scheduled for 17:00 BST (UTC+1) on Weds 8th June. Fortnightly future meetings on Wednesdays at 16:00 BST (UTC+1).

### OCaml platform ###

The OCaml Platform focusses on providing the tooling to assemble, build, test and document a set of packages suitable to a particular problem domain. Example domains include the Core standard library from Jane Street, the Ocsigen client and
server web framework that compiles OCaml into JavaScript, the Mirage unikernel operating system, Docker and Reason.

For a detailed background of previous platform definitions and submissions to the OCaml Workshop, please see below: 

OCaml Platform submission 2014: https://github.com/ocamllabs/papers/blob/master/OCaml14-Platform/submitted.pdf
OCaml Platform submission 2015: https://github.com/ocamllabs/papers/blob/master/OCaml15-Platform/abstract.pdf

----



### OPAM2
Building on additions from the 1.2 branch that provided more flexibility and UI improvements, OPAM 2.0 strives to be more flexible and robust while supporting more use-cases and workflows.

#### Metadata Changes

* Removing compiler definitions: moving from "switches" towards "sandboxes". 
  - has led to more expressive package definitions
  - easy maintenance with only a single file format to care about
  - opens up new UI possibilities: no packages with special "compiler" status, define a switch including more packages etc.

#### Data layout
Lots of effort has been put into reinforcing different components and making them independent. The way in which OPAM loads and updates its state, locks the appropriate parts and manages files has been rewritten.

* File Formats: General file formats are unchanged, but now easier to handle and extend. `opam` package definition files have lots of extensions:
  - can include `url` and `description`
  - delimited strings allowed
  - new fields: `setenv:`, `extra-sources:`, `build-subdir:`, `provides:`, `synopsis:`, `description:`, and external use `x-foo:` fields
  - dependencies can be defined conditionally depending on variables set in the switch and the current package - allowing use of generic opam files for multiple package versions
  - upon installation a package can create a `<pkg>.config` file that indicates a dependency on a system file. The system file will then be checked by opam and the package marked for reinstallation if it changes
  - The `remove:` field is, in general, no longer needed since opam now tracks the files installed by every package.

* Opam root layout: 
  - local repo mirrors still in `~/.opam/repo/`, but don't include a given selection of repositories, enabling each switch to define its own selection of repositories and universe of available packages
  - no more caching of packages in `~/.opam/packages/` as the definitions can now be switch-specific. Only a generic cache of archives, by hash, is stored globally
  - switch directories can now be defined anywhere, using the `opam local` command that defines a "sandbox" switch for use in a given project locally. Current state of the switch is in a readable file `switch-state` there

#### Example new workflows

* local sandboxes
* build/run test/doc
* distributing a pre-defined setup
* creating binary packages

#### Tooling

* better JSON output
* rewritten API with 6 smaller libraries (instead of 2), having fewer dependencies and smaller, contained modules. State loading is also decoupled (global, repositories and switch) and clearer
* tools for automatic migration of the repo are provided, extending linting tool, packages can be checked for correct behaviour using command wrappers
* opam switch export can now include compiler and package definitions, allowing easier sharing of custom installations

#### Windows Support

#### Cross Compilation

----

### Develop
IDE improvements and focus
* Merlin

### Build
A cohesive build system

* Assemblage
  - Is this a viable option/project to continue with as it currently stands?
* Topkg (and associates)
* Carcass
* ocamlbuild
* Jenga (Jane Street)
* CommonML/Jengaroot (Reason)

### Test
* Bulk builds (Docker)
* CISO

### Docs
* odoc (Jane Street)
  - current status
  - can it easily be used with other workflows e.g. by Reason?
* ocamldoc

