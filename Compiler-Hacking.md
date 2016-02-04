##17th February - Pembroke College

It's time for the twelfth Cambridge OCaml compiler-hacking session! We are back at Pembroke College, in the centre of Cambridge.

If you're planning to come along, it'd be helpful if you could indicate interest via Doodle and sign up to the mailing list to receive updates:

_**Where**_: N7, [Pembroke College](https://www.google.co.uk/maps/place/Pembroke+College/@52.2018741,0.1177328,17z/data=!3m1!4b1!4m2!3m1!1s0x47d870a2a3162b45:0x178705666a5d2498), Cambridge CB2 1RF. Head through the entrance on Trumpington Street, and we'll be there at the Porter's Lodge to direct you.

_**When**_: 7pm, Wednesday 17th February.  

_**Who**_: anyone interested in improving OCaml. Knowledge of OCaml programming will obviously be helpful, but prior experience of working on OCaml internals isn't necessary.

_**What**_: fixing bugs, implementing new features, learning about OCaml internals

_**Wiki**_: https://github.com/ocamllabs/compiler-hacking/wiki

We're defining "compiler" pretty broadly, to include anything that's part of the standard distribution, which means at least the standard library, runtime, tools (ocamldep, ocamllex, ocamlyacc, etc.), camlp4, ocamlbuild, the documentation, and the compiler itself. We'll have suggestions for mini-projects for various levels of experience, but feel free to come along and work on whatever you fancy.

Drinks and finger buffet will be provided.

---

##30th November - Pembroke College

It's time for the eleventh Cambridge OCaml compiler-hacking session! This time we're heading to central Cambridge, to enjoy all that Pembroke College has to offer. 

If you're planning to come along, it'd be helpful if you could **indicate interest [via Doodle](http://doodle.com/poll/r5u7gzk5qqbq52u4)** and sign up to the [mailing list](http://lists.ocaml.org/listinfo/cam-compiler-hacking) to receive updates:

_**Where**_: Outer Parlour, [Pembroke College](https://www.google.co.uk/maps/place/Pembroke+College/@52.2018741,0.1177328,17z/data=!3m1!4b1!4m2!3m1!1s0x47d870a2a3162b45:0x178705666a5d2498), Cambridge CB2 1RF. Head through the entrance on Trumpington Street, and we'll be there at the Porter's Lodge to direct you.

_**When**_: 6pm, Monday 30th November

_**Who**_: anyone interested in improving OCaml. Knowledge of OCaml programming will obviously be helpful, but prior experience of working on OCaml internals isn't necessary.

_**What**_: fixing bugs, implementing new features, learning about OCaml internals

_**Wiki**_: https://github.com/ocamllabs/compiler-hacking/wiki

We're defining "compiler" pretty broadly, to include anything that's part of the standard distribution, which means at least the standard library, runtime, tools (ocamldep, ocamllex, ocamlyacc, etc.), camlp4, ocamlbuild, the documentation, and the compiler itself. We'll have suggestions for mini-projects for various levels of experience, but feel free to come along and work on whatever you fancy.

Drinks and finger buffet will be provided. 

---

##Write Up

What a success!! We were all able to enjoy the beauty and history of Pembroke College whilst working hard on the compiler. Rest assured - all of those extra cheese scones went to a good home at Jimmy's Shelter :) 

We had a range of abilities and familiarity with OCaml this time, and it was a great collaborative group atmosphere. 

**Beginners**

* Thomas Haggett was finally enticed to the dark side that is OCaml, and contributed support for SmartOS/Illumos. He is by no means a beginner, but new to OCaml.

* Gemma Gordon pitched in by submitting her first PR to [ocaml.org](http://ocaml.org/) from scratch. Assistance was certainly required (!) but we did come across some holes in the onboarding documentation that could be addressed.

**Intermediate/Advanced**

**flambda**

* [flambda] opam switch:
  https://github.com/ocaml/opam-repository/pull/5208
  https://github.com/ocaml/opam-repository/pull/5209

* [flambda] Irmin tests' compilation never complete
  https://github.com/OCamlPro/flambda-task-force/issues/95

* [flambda] compilation of irmin-skeleton is ~25% slower
   https://github.com/OCamlPro/flambda-task-force/issues/96

* [flambda] Compilation does not terminate (#97)
   https://github.com/OCamlPro/flambda-task-force/issues/97

* [flambda] slow compilation of tsdl
   https://github.com/OCamlPro/flambda-task-force/issues/98

**Attempting to type algebraic effects**

**OPAM security signing infra**

* Hannes continued some testing and patches for a signed repository library, to-be-integrated into opam.  This is in sort-of alpha-stage, early testers, comments and feedback welcome (still needs test cases and proper library documentation) at https://github.com/hannesm/conex

**Misc**

* David Sheets was working on refactoring the OCaml source pprint to eliminate objects/classes. We think it was compiling before he left...

* Armael got to work on improving the performance of record functional update.

* Although 5000 miles away, Runhang helped tracking compiler performance regression and testing flambda against tsdl. 