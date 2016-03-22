##Canopy Posts  

**Membership protocol for Mirage:** Andreas: SWIM is a scalable membership protocol based on gossip principles. Aim is to create a Mirage SWIM (mirage-swim) task to run alongside an application task and keeps track of cluster state. The application task can query the SWIM task about the cluster state. Early days, but works on OSX running SWIM task (no application task).

**Ocaml-pbkdf 0.1.0:** Alfredo: Password based key derivation functions over nocrypto. Ocaml-pbkdf released, supporting both PBKDF1 and PBKDF2.

**NUC wifi with own DCHP:** Christiano: Had issues with hostel network so set up nuc1 wifi on charrua dchp server.

**MirageOS Dashboard:** Joel: Aim of the project is to create a dashboard (mirage-dashboard) that shows data about: most used libraries, releases, commits since last release, top contributors, build status (release, current…), dependencies etc.

**Bye-bye camlp4:** ThomasG: Working towards the goal of compiling mirage-www without camlp4. Mirage command-line tool no longer forces a dependency to camlp4 anymore and CoW is also camlp4 free - with a release of cow.2.0.0.

**Intel NUC box resource:** ThomasL: Machine running Docker VM for a Mirage dev environment.

**AFL + MirageOS:** Mindy: AFL now supported on OCaml programs - including MirageOS libraries.

**Better errors and logging:** ThomasL: Making changes to Mirage to get proper error messages and logging.

---

##11th: first day (Friday)

**Engil** setting up irmin blog

Pioneer Projects  
Hackathon Projects  
Unikernel for managing contacts - a buddy list and a chat program like Jackline  

**Drup + Haesbert** - working on functoria

Meeting at Juice Stand 57 - the place to meet new arrivals, with more French spoken in the last couple of days than in the previous decade.

---

##12th: second day (Saturday)

###From IRC:

**ThomasG:** Removed autoload of camlp4, cleaned up ocamlbuild tags  
**Leonidas(Marek?):** broken laptop - nearly had to hack on his smartphone, but was rescued by lobo with a x61s thinkpad.  

---

##13th: third day (Sunday)

**Hannes:** TLS, telnet server  
**Andreas:** cluster of unikernels  
**ThomasG:** Irmin, general fixing of things  
**Marek:** OCaml at uni, now pushing his company, wants to work on log stuff  
**Engil:** Canopy, Irmin yesterday  
**Patrik:** dps c code to ocaml, huge background in microprocessors  
**Alfredo:** Bitocin, password based key-derivation project  
**Sonia:** New to OCaml and programming, helping Alfredo  
**Cristiano:** Wrote DCHP server for Mirage, former OpenBSD dev. Came to work on DCHP and implementation of IPSEC. Wants help with writing regression tests.  
**Edgar:** runs ocaml meetups in silicon valley. Works at HREF, working on some GCC? R1y ocaml?  
**Jeremios:** New to OCaml, building a switch with Mirage  
**Azul:** dps privacy preserving social protocol. Add a mirage server for this protocol. Has already fixed bugs in mirage.  
**ThomasL:** Did original ARM port of Mirage and lwt visualisation tool. Plans to fix all possible misleading error messages available for above and a library for logging  
**Mindy:** Worked on Mirage for a few years. Working here on the NAT library for qubes-mirage-firewall, which replaces the Qubes firewall virtual machine, and on deploying Mirage to EC2.  
**Joel:** Contractor, does stuff in JS and GO. Nsw in OCaml.   
**Jena:** Working on syslog: in memory store with Irmin  
**Ximin:** studying ocaml-otr and ocaml-tls  

###From IRC:

**Joel:** Wrote dashboard for Mirage  
**ThomasL:** Make all projects depend on mirage-platform. Stop testing against 4.01.  

Package to stab tuareg in the face? Hahahaha

---

##14th: fourth day (Monday)

**Hannes:** Worked on the ?? server. Wants to get camltop on the running unikernel  
**Airline guy:** Here on vacation, also interested in Mirage. Learning lwt, working on an onioncat implementation?  
**Joe:** working on some small projects, looking for one to get stuck into.  
**Andreas:** Implementation of SWIM protocol, cluster of unikernels where each can query the other to get information. Also interested in OCaml from mirage-tls. Worked on the syslog parser (on xen)  
**Sonia:** PKD functions, wrote ~30 lines of crypto so far  
**Cristiano:** Author of DCHP library, set up an alternative network here, found somebody to write tests. Today hoping to work on new release of the DCHP library. Project: upd checksum - Mindy did that…  
**Mindy:** Working on network (refactoring the NAT library) and would like to collaborate with people on EC2 scripts  
**Angelos:** Now implementing the server side of webdev - a good excuse to understand better some libraries  
**Marek:** Working on syslog (tests, fixes)  
**Alfredo:** Got... ?? working. Interested in reviews, intends to work on KDF stuff.  
**David:** Checksum people?  
**Ximin:** infinityO. High level abstractions or ?? Yesterday worked on Emacs and looked at Hannes’ Jackline  
**ThomasL:** Working on errors, added logging on the TCP layer  
**JGJL?:** Works on network, now parsing TCP/IP with ??  
**Jena:** New to OCaml, helped with regression tests on DCHP  
**Edgar:**   
**Joel:** Worked on some libraries but new to OCaml. Got a unikernel running a  webpage  
**ThomasG:** removed IPvG ?(not ipv6?) from Irmin ?  
**Azul:** Now managed to handle the parsing of a json file  
**Engil:** worked on Canopy bugs, added some misleading errors to the stack traces page  

###From IRC: 

Some issues with nuc1 machine rebooting  
**Andreas:** Mirage-swim  
**ThomasG:** Added missing dependency to mirage-types-lwt, cleaned up library dependencies - don’t require sexplib or lwt.syntax, and general tidying.  

---

##15th: fifth day (Tuesday)

**Hannes*:** Implemented something speaking the telnet protocol, received some help from David and Thomas. Need help from people understanding telnet.  
**ThomasG:** Helped improving error messages. Got ~20 tickets on the git module.  
**Joe:** Worked on…??  
**??(Andreas?):** Worked on syslog and OCaml. Added CI with Travis, will work on it again today.  
**??(JGJL?):** ICHP support on TCP/IP for Mirage  
**??(Jena):** Worked on regression tests, today hacking on same thing.  
**??:** Worked on emacs and managed to interact with some C code. Willing to take on the DNS project which needs some maintenance.  
**Ximin:** Worked on the Jackline notification system.  
**Azul:** Managed to make OCaml interact with C, C++. Last full day today, working on the private information retrieval today.  
**Engil:** Worked on Canopy. Asks (?) for measuring the changes and summarising the work on canopy.  
**Angelos:** Worked with XML and XML light.  
**ThomasL:** Worked on errors and logging, did a post on canopy.  
**Mindy:** Caught up with sleep, wants to fix some things in the TCP/IP stack broken after a merge.  