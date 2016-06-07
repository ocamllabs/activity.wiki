## Agenda for first platform discussion ##

Scheduled for 17:00 BST (UTC+1) on Weds 8th June. Fortnightly future meetings on Wednesdays at 16:00 BST (UTC+1).

The OCaml Platform focusses on providing the tooling to assemble, build, test and document a set of packages suitable to a particular problem domain. Example domains include the Core standard library from Jane Street, the Ocsigen client and
server web framework that compiles OCaml into JavaScript, the Mirage unikernel operating system, Docker and Reason.

### OPAM2
Support for different workflows e.g. local workflow

* Local workflow
  - lopam
  - dopam
* Docker support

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

