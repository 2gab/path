<div align="center">
<table><tr>
<td><a href="https://github.com/2gab">⌂</a></td>
<td>path</td>
<td><a href="https://github.com/2gab/songs">songs</a></td>
<td><a href="https://github.com/2gab/notebook">notes</a></td>
<td><a href="https://github.com/2gab/cheatsheet">cheats</a></td>
</tr></table>
</div>

# my learning path

pick an area. build the thing at the end. that's the whole method.

## the key

- **levels** — set your own per area: ○ learning · ◐ solid · ● deep
- **order** — resources top to bottom, the sequence i'd repeat; each phase builds on the one before (hardware can run in parallel once you have c and electronics)
- **✓** — mark what you actually did
- **built →** — many areas carry a build-it-yourself project in the steps (NAND2Tetris, Build Your Own Lisp…); link what you made. a build that runs beats any certificate
- **the rule** — the build is the test. if you can make it, you learned it.

## the map

- **phase 0 · foundations** — english · math · physics
- **phase 1 · how computers work** — computer architecture · c · algorithms · assembly
- **phase 2 · the system you live in** — systems & os · linux · networking · software craft
- **phase 3 · languages & data** — rust · python · lisp · web · databases · compilers
- **phase 4 · ai, scale & ship** — machine learning · ai & agents · distributed systems · devops & infra
- **phase 5 · hardware** — embedded & electronics · signal processing · pcb & hardware design · mechanical cad · robotics · plc & automation · hardware hacking
- **phase 6 · frontier & cross-cutting** — theory & formal methods · security · design

---

# phase 0 — foundations
*the language and the "why" under everything. ongoing; start here, keep coming back.*

## english
the language the whole path is written in — every book, course, doc, and paper here is English. progress comes from using it, not from grinding grammar.

1. grammar — English Grammar in Use, Raymond Murphy (book) — the self-study gold standard (start at Essential/Intermediate for the right level)
2. vocabulary — English Vocabulary in Use, McCarthy & O'Dell, Cambridge (book) — structured core vocab by level. the same series has targeted books for the usual pain points: Phrasal Verbs in Use · Collocations in Use · Idioms in Use
3. input (receptive — listen & read to understand) — content you'd enjoy anyway, in English: movies, series, games, YouTube, Twitch on what you love. compelling beats educational — you absorb more from a show you can't stop watching than from any lesson. English audio + English subtitles, as much as you can
4. speaking (productive — produce the language) — AI voice chat (ChatGPT / Claude voice, or Speak, built for speaking) — unlimited conversation and pronunciation feedback, any time, zero pressure
   the one gap: AI adapts to your mistakes, real people don't — if you ever need to perform with humans, add one real channel then
5. writing (productive — produce text) — writing in English isn't the same as writing well. clarity as a craft: The Elements of Style (Strunk & White) or On Writing Well (Zinsser); then write real things and get AI feedback on the drafts

the structure: grammar + vocabulary (the blocks) → input (receive) → speaking & writing (produce) — each step earns the next
cross-links → everything (the language of the whole path)
proof: using it — reading, writing, and shipping in English (no build artifact)

## math foundations
the language under ML, graphics, control, and algorithms — learned for building, not for exams.

0. Portal da Matemática — OBMEP / IMPA (portaldaobmep.impa.br, free, PT) — rebuild the base: arithmetic → algebra → functions → geometry → trig, olympiad-style
1. 3Blue1Brown — "Essence of Linear Algebra" + "Essence of Calculus" (free) — the visual intuition first
2. How to Prove It — Velleman (book) — proof technique: the foundation discrete math and algorithms both assume (shared with algorithms)
3. Mathematics for Computer Science — MIT 6.042 (free) — discrete math: logic, proofs, combinatorics, graphs
4. Linear Algebra — Gilbert Strang, MIT 18.06 (free) — the workhorse of ML, graphics, control
5. Calculus — MIT 18.01 (single) + 18.02 (multivariable) (free) — the depth behind the intuition, for ML/DSP/control
6. Introduction to Probability — Blitzstein, Harvard Stat 110 (free) — probability & statistics, done right

practice (the "do it"): Project Euler (projecteuler.net, free) — math problems solved with code; the build-is-the-test, applied to math
reference: Mathematics for Machine Learning — Deisenroth (free, the ML-focused cut)
interactive: Brilliant.org — learn math by solving
cross-links → algorithms (prove) · ml (invent) · dsp (signals) · robotics (control)
built → <...>

## physics foundations
the "why" under the hardware — mechanics, EM, waves, heat. (scoped to what IoT/robotics needs, not a physics degree.)

0. basic physics — Portal da OBMEP, Física (portaldaobmep.impa.br, free, PT) — kinematics, forces, energy, basic electricity; olympiad-style (same IMPA source as the math base)
1. classical mechanics — MIT 8.01SC Classical Mechanics (OCW Scholar, Fall 2016, free) — forces, motion, energy; official MIT video + problem-solving (the base of robotics and mechanical design)
2. electromagnetism — MIT 8.02 Physics II: Electricity and Magnetism (OCW, Spring 2019, free) — fields, circuits, EM waves (the base of electronics, PCB, sensors, RF)
3. waves & oscillations — the physics of signals (ties DSP) and resonance (ties EMC)
4. thermodynamics & heat — components heat up, enclosures trap it, thermal sensors read it — the hardware reality
5. how sensors work — piezo · thermal · optical · capacitive — the physics behind the numbers a sensor reads

for intuition: The Feynman Lectures (free, feynmanlectures.caltech.edu), read alongside, for the "why" · PhET sims (free, interactive), play with the physics
reference: University Physics — Young & Freedman · needs calculus (see math)
cross-links → math · embedded/electronics (E&M) · robotics (mechanics) · dsp (waves) · pcb (signal integrity)
built → <...>

---

# phase 1 — how computers actually work
*from a single gate to code running, in the language of the machine.*

## computer architecture
how a computer works — from a single gate up to code running.

1. Code: The Hidden Language of Hardware and Software — Charles Petzold, 2nd ed (book) — relays → logic → computer, the mental model
2. nandgame (nandgame.com) — build it yourself from a relay up, in the browser
3. Turing Complete (steam) — gamified, build a CPU from gates
4. NAND2Tetris — The Elements of Computing Systems, Nisan & Schocken (nand2tetris.org + Coursera) — NAND → ALU → CPU → assembler → VM → compiler → OS → Tetris
5. Ben Eater, "Building an 8-bit breadboard computer" (eater.net/8bit) — the same idea in real chips and wires
6. Inside the Machine — Jon Stokes (book) — the bridge from your toy CPU to a real modern one: pipelining, superscalar, caches, branch prediction (concepts are timeless; the chip examples are ~2007-era)

reference (modern & deep): Computer Organization and Design — Patterson & Hennessy (RISC-V ed.) · or CS61C (Berkeley, free) — the current machine, component by component, in full detail
next → systems / os
built → <...>

## c
the substrate — pointers, memory, and no one holding your hand.

1. CS50 — Harvard (free) — weeks 0–5 are C, the gentlest on-ramp (optional)
2. Modern C — Jens Gustedt (free) — learn modern, correct C (C11/C17)
   premium alt: C Programming: A Modern Approach — K. N. King (the gold-standard textbook)
3. build real things — snaptoken "kilo" text editor → a shell → your own malloc — where pointers and memory finally click
4. reference — Beej's Guide to C (free, friendly) · K&R (the canonical classic)

tools: gdb · Valgrind · AddressSanitizer (-fsanitize=address) — find memory bugs and learn why
the real danger: C's traps are undefined behavior — learn to spot it as you go
cross-links → systems/os · embedded · networking (Beej)
built → <...>

## algorithms
data structures, algorithm design, and complexity — the foundation under everything, and the prereq for inventing your own.

1. Grokking Algorithms — Aditya Bhargava (book) — the gentle, illustrated on-ramp
2. VisuAlgo (visualgo.net, free) — see data structures and algorithms run
3. The Algorithm Design Manual — Steven Skiena (book) — learn to *design* algorithms, not memorize them
4. a rigorous course (pick one) — Princeton Algorithms (Sedgewick, free) · MIT 6.006 (free)
5. the math to invent & prove — discrete math + proof technique ("How to Prove It", Velleman) — design new algorithms and prove they actually work
6. practice by problem-solving — Codeforces · Advent of Code (not LeetCode-grinding — you're becoming a designer, not an interviewee)

reference: CLRS · Programming Pearls — Bentley (elegant problem-solving)
the lens: Big-O / complexity — why one solution scales and another dies
cross-links → c (implement) · databases · ml (invent) · formal methods (prove)
built → <...>

## assembly & low-level
talking to the machine in its own language — and reading what the compiler really wrote.

1. Human Resource Machine — Tomorrow Corp (game) — gentle, assembly-like on-ramp
2. CS:APP ch.3 "Machine-Level Programming" — Bryant & O'Hallaron — modern x86-64, the clearest text
   free alt: x86-64 Assembly Language Programming with Ubuntu — Ed Jorgensen (free pdf)
3. Compiler Explorer — godbolt.org (tool) — watch your C turn into assembly, live
4. TIS-100 / Shenzhen I/O — Zachtronics (games) — assembly puzzles; Shenzhen I/O bridges to microcontrollers
5. crackmes.one + Ghidra (free) — read real assembly, reverse-engineering practice

next → embedded / electronics
built → <...>

---

# phase 2 — the system you live in
*the OS, the shell, the wire — and the craft of writing it well.*

## systems & os
how programs actually run on the machine, and how to build the thing under them.

1. Computer Systems: A Programmer's Perspective (CS:APP) — Bryant & O'Hallaron (book) — the bridge from gates to real software: memory, linking, processes
2. Operating Systems: Three Easy Pieces (OSTEP) — Arpaci-Dusseau (ostep.org, free) — concepts: virtualization, concurrency, persistence
3. The Linux Programming Interface (TLPI) — Michael Kerrisk (man7.org) — the reference for programming against the OS: syscalls, processes, files, IPC, sockets
4. MIT 6.1810 + xv6 — pdos.csail.mit.edu/6.1810 (labs free) — read and modify a real small Unix kernel
5. Writing an OS in Rust — Philipp Oppermann (os.phil-opp.com, free) — build a kernel from scratch, in Rust

built → <...>

## linux
the system you live in — from the shell down to how it actually boots.

1. The Linux Command Line — William Shotts (free, linuxcommand.org) — live in the shell
2. OverTheWire: Bandit — overthewire.org/wargames/bandit — learn the shell through a game
3. Linux Journey — linuxjourney.com (free) — structured interactive path
4. How Linux Works — Brian Ward (book) — boot, processes, filesystems
5. Arch Linux + the Arch Wiki — install by hand, read the best docs on earth
6. The Linux Programming Interface (TLPI) — Kerrisk — the systems-programming reference
7. Linux From Scratch (free) — build your own distro from source — the deep end (big time sink)

writing robust bash: BashGuide (mywiki.wooledge.org) · Google Shell Style Guide · ShellCheck (lint your scripts, learn why)
kernel branch (optional): Linux Kernel Development — Robert Love · Linux Device Drivers (LDD3, free)
built → <...>

## networking
how bytes cross the wire — from the app on top down to the packet.

1. Julia Evans zines — wizardzines.com — "How DNS/HTTP/TCP works", fun, visual on-ramp
2. Computer Networking: A Top-Down Approach — Kurose & Ross (book) — the canonical model, app → physical
3. Wireshark (wireshark.org) + Practical Packet Analysis — Chris Sanders — see real packets live (the "godbolt" of networking)
4. Beej's Guide to Network Programming — beej.us (free) — write socket code in C, hands-on
5. CS144 "Intro to Computer Networking" — Stanford (free) — build a working TCP from scratch

reference: TCP/IP Illustrated — W. Richard Stevens (the deep one)
play/tools: Cisco Packet Tracer / GNS3 — build virtual networks
where MQTT lives: an application protocol on top of TCP — this area is the stack under it
built → <...>

## software craft
not what you build — how. the taste that separates code that lasts from code that rots.

1. The Pragmatic Programmer — Hunt & Thomas, 20th anniv. ed (book) — the timeless foundation: DRY, orthogonality, good habits
2. A Philosophy of Software Design — John Ousterhout (book) — the real enemy is complexity; deep modules, how to tame it
3. Refactoring — Martin Fowler, 2nd ed (book) — improve code safely, backed by tests
4. Refactoring Guru (refactoring.guru, free) — design patterns + code smells, visual and modern
5. Test-Driven Development by Example — Kent Beck (+ "what to test, not just how") — tests as design
6. Working Effectively with Legacy Code — Michael Feathers — characterization tests + taming code with no tests
7. practice — code katas (Exercism · codewars)

principles: KISS · YAGNI · DRY · SOLID — defaults, not dogma (know when they help and when they don't)
skip as gospel: "Clean Code" (Martin) — influential but dated/contested; the picks above are better
cross-links → every language you use
built → <...>

---

# phase 3 — languages & data
*the tools you build with, and where the data lives.*

## rust
systems programming without the footguns — ownership, not garbage collection.

1. The Rust Programming Language ("the Book") — doc.rust-lang.org/book (free) — the canonical start
2. Rustlings — rust-lang/rustlings (free) — learn by fixing small broken programs
3. Command-Line Rust — Ken Youens-Clark (O'Reilly) — rebuild cat / grep / wc as real CLI tools, where ownership clicks
4. Programming Rust — Blandy, Orendorff & Tindall (O'Reilly) — go deep: ownership, lifetimes, concurrency
5. Rust for Rustaceans — Jon Gjengset (book) + "Crust of Rust" (youtube) — advanced idioms

for systems/embedded depth: Rust Atomics and Locks — Mara Bos (free, marabos.nl/atomics) — low-level concurrency, done right
cross-links → Embedded Rust (embedded) · Writing an OS in Rust (systems/os)
built → <...>

## python
the glue — automation, data, AI, and quick tools that just work.

1. Automate the Boring Stuff with Python — Al Sweigart (free) — the practical on-ramp: files, scripts, automation
2. build real tools — a CLI (Typer/Click), a scraper, a bot — where Python stops being tutorials
3. CheckiO / Codingame (Python) — gamified practice on the side
4. Fluent Python — Luciano Ramalho, 2nd ed — write Python *well*: the data model, idioms
5. Effective Python — Brett Slatkin — 90 concrete best practices

modern toolchain: uv (packages/projects) · ruff (lint + format) · mypy (types) · pytest (tests)
cross-links → ai/agents (Python is the glue there)
built → <...>

## lisp
code as data — the most elegant idea in programming, and the one that rewires how you think.

1. The Little Schemer — Friedman & Felleisen — think recursively, the gentle+deep on-ramp (dialogue)
2. SICP — Abelson & Sussman (MIT, free) + the 1986 MIT lectures (free) — the mind-expander: abstraction, build interpreters
   gentler alt: How to Design Programs (HtDP, free, Racket)
3. Build Your Own Lisp — buildyourownlisp.com (free) — build a Lisp interpreter in C
4. a production Lisp — pick one and go deep: Emacs Lisp (the most-used Lisp in the wild, if Emacs is the editor) · Practical Common Lisp (free) + "On Lisp" (Graham, advanced macros) · Clojure for the Brave and True (JVM/industry)
5. Paul Graham — "Beating the Averages" + essays — why Lisp is more powerful

cross-links → compilers & languages (interpreters)
built → <...>

## web
the one platform everyone has — learn it deep, pick frameworks just-in-time.

1. how the web works — MDN (developer.mozilla.org) — the durable platform: DOM, events, fetch, semantics
2. CSS — "CSS for JS Developers" (Josh Comeau) or web.dev "Learn CSS" (free) — layout, flexbox, grid, responsive
   games: Flexbox Froggy · Grid Garden · CSS Diner — learn selectors & layout by playing
3. JavaScript — "Eloquent JavaScript" (free) + javascript.info — the language, properly
4. TypeScript — the TS Handbook (free) + "Total TypeScript" (Matt Pocock) — types that catch bugs
5. build a real project — Frontend Mentor challenges + ONE framework
6. the framework's docs — just-in-time, when the project needs it

a sane default: Astro (content/docs) · Svelte (interactive) · React/Next (big ecosystem, jobs)
cross-links → design (ux/ui)
built → <...>

## databases
the paradigm many skip — declarative, set-based, and under every real project.

1. SQLBolt (free) + SQL Murder Mystery (free) — learn SQL by doing, then by playing (also: Select Star SQL)
2. data modeling — normalization, keys, relationships — design schemas, not just query them (learn on PostgreSQL)
3. CMU 15-445 Database Systems — Andy Pavlo (free, youtube) — how a database works inside: storage, indexes, query execution, transactions
4. Build Your Own Database — cstack "Let's Build a Simple Database" (free) — build a sqlite clone in C

reference/deep: Database Internals — Alex Petrov · The Art of PostgreSQL
other models (when a project needs them): Redis (key-value) · document stores
next → distributed data: Designing Data-Intensive Applications (DDIA) — Kleppmann
built → <...>

## compilers & languages
how languages work — and how to build your own.

1. Crafting Interpreters — Bob Nystrom (free) — build two interpreters, tree-walking then bytecode; the best there is
2. Writing an Interpreter in Go → Writing a Compiler in Go — Thorsten Ball — build it step by step, test-first
3. SICP (the metacircular evaluator) + Build Your Own Lisp — the Lisp angle
4. PLAI — Programming Languages: Application and Interpretation (free) — type systems, semantics, the theory

reference: the Dragon Book (Compilers — Aho, Lam, Sethi, Ullman) — the encyclopedic classic
cross-links → lisp · c · rust
built → <...>

---

# phase 4 — ai, scale & ship
*models, many machines, and getting it into production.*

## machine learning
not just using models — understanding them deep enough to improve and invent.

1. Mathematics for Machine Learning — Deisenroth et al. (free) — linear algebra, calculus, probability: the prerequisite to invent
2. An Introduction to Statistical Learning (ISL, free) — classical ML + generalization theory (bias-variance, overfitting) — the foundation under deep learning
3. fast.ai "Practical Deep Learning" P1→P2 + Karpathy "Zero to Hero" (free) — top-down, then build a GPT from scratch
4. Dive into Deep Learning — d2l.ai (free) — code + math + exercises
5. local AI & efficiency — llama.cpp · Ollama · quantization · LoRA/QLoRA · distillation/compression — run and shrink models on your own hardware
6. read → reproduce → extend papers — Papers with Code · arXiv · Keshav's 3-pass method — reproduce one, then improve it: the path to inventing
7. practice — Kaggle · TensorFlow Playground

reference: Deep Learning — Goodfellow · Deep Learning: Foundations and Concepts — Bishop (2024)
the edge: local AI is systems work — it rewards a rare mix of ML with C/assembly/embedded/perf that most practitioners don't have
cross-links → algorithms (invent + prove) · python · c/systems (the edge) · ai/agents
built → <...>

## ai & agents
understand how the model works, then build with it well. (the fundamentals last; the tooling churns.)

1. 3Blue1Brown — "Neural Networks" (free) — the visual intuition
2. Andrej Karpathy — "Neural Networks: Zero to Hero" (free) — build a neural net → a GPT from scratch
3. Build a Large Language Model (From Scratch) — Sebastian Raschka (book) — build an LLM in PyTorch, step by step
4. building with LLMs — Anthropic docs + DeepLearning.AI (free) — context engineering (prompts, examples, tools, memory — where "prompt engineering" went), RAG, and evals (how you know it's good)
5. Anthropic — "Building Effective Agents" — agent patterns: simple primitives over frameworks
6. Gandalf — Lakera (free game) — learn prompt injection by playing (AI × security)

context engineering = the modern "prompt engineering": a skill inside building, not a field — it's mostly writing good specs
ai safety: the alignment problem — worth understanding when you build agentic systems
frameworks: primitives first; LangChain/LlamaIndex just-in-time (they churn)
cross-links → python · security (prompt injection) · databases (RAG)
built → <...>

## distributed systems
many machines, one system — and all the ways that goes wrong. (a home server, an IoT fleet, anything at scale.)

1. Designing Data-Intensive Applications (DDIA) — Martin Kleppmann (book) — the map: replication, partitioning, consistency, consensus
2. Raft — raft.github.io + thesecretlivesofdata.com/raft (interactive) — consensus made understandable: leader election, log replication
3. MIT 6.824 — Robert Morris (free lectures + labs) — build Raft and a sharded KV store from scratch (labs in Go — a good excuse to pick Go up just-in-time; it's built for exactly this)
4. the classic papers — Lamport "Time, Clocks, and the Ordering of Events" · MapReduce · GFS · Dynamo · Spanner — logical clocks, and how the big systems work
5. Jepsen — Kyle Kingsbury (aphyr.com) — break distributed systems to find consistency bugs

reference: Distributed Systems — van Steen & Tanenbaum (free)
the hard truths: CAP · the 8 fallacies of distributed computing · partial failure · there is no "now"
cross-links → databases (DDIA) · networking · devops (run them)
built → <...>

## devops & infra
ship it, run it, and make it reproducible — the gap between "works on my machine" and "runs in production."

1. Docker — "Docker Deep Dive" (Poulton) + docs — containers: build, ship, isolate
2. Nix / NixOS — nix.dev + "Nix Pills" — reproducible builds & dev environments, declarative (complements Docker: Nix builds it, Docker ships it)
3. CI/CD — GitHub Actions — automate test → build → deploy
4. deploy a real app, end to end — containerize → CI/CD → ship to a VPS or a PaaS (Fly.io / Railway) — the "do it" that makes the rest click
5. Infrastructure as Code — OpenTofu / Terraform — declare infra instead of clicking it
6. observability — the three pillars: metrics (Prometheus + Grafana) · logs (Loki) · traces (OpenTelemetry)
7. Kubernetes — only when scale demands it — "Kubernetes the Hard Way" (Hightower, free) to understand it; most projects ship fine without it

the why: The Phoenix Project (novel) + Accelerate (Forsgren — DORA metrics) · Site Reliability Engineering (Google, free)
the rule: reach for the simplest thing that ships — K8s is usually over-engineering
cross-links → linux · networking · databases · security (secrets, supply chain) · DORA metrics
built → <...>

---

# phase 5 — hardware
*the physical track — can run in parallel once you have C and electronics.*

## embedded & electronics
from electrons on a breadboard to firmware running on a chip.

1. Make: Electronics — Charles Platt (book) — electronics by building and breaking
2. Falstad (falstad.com/circuit) + All About Circuits (free) — interactive sim + free textbook
3. Arduino → Arduino-ESP32 → ESP-IDF — the bridge: easy API first, then the pro SDK (FreeRTOS, components)
4. Wokwi (wokwi.com) — simulate ESP32/Arduino in the browser, no hardware needed
5. Random Nerd Tutorials + Espressif docs — a real ESP32/IoT target
6. Making Embedded Systems — Elecia White, 2nd ed (book) — firmware engineering: interrupts, real-time, architecture
7. The Embedded Rust Book (free) — bare-metal Rust on MCUs — ties Rust

reference: Practical Electronics for Inventors — Scherz & Monk (digital-friendly) · The Art of Electronics — Horowitz & Hill (the deep analog bible)
games/asm: Shenzhen I/O · Azeria Labs (ARM)
built → <...>

## signal processing (dsp)
turn messy sensor signals into clean data — filtering, Fourier, sampling. (sensor inputs, and hardware hacking.)

1. 3Blue1Brown — "But what is the Fourier Transform?" (free) — the visual intuition for the heart of DSP
2. The Scientist and Engineer's Guide to DSP — Steven Smith (dspguide.com, free) — the practical bible: sampling, filters, FFT, spectrograms
3. Think DSP — Allen Downey (free) — DSP in Python, hands-on: build FFTs and filters by coding
4. sampling & ADC — Nyquist, aliasing, quantization — how a real sensor becomes numbers (ties embedded)
5. filters — FIR / IIR design — clean noise out of a signal
6. embedded DSP — CMSIS-DSP (ARM) / on the ESP32 — run it on the microcontroller, in real time
7. build a real project — a tone detector · an FFT on a vibration log (predictive maintenance) · a simple SDR receiver (GNU Radio) — where it clicks

reference: Understanding Digital Signal Processing — Richard Lyons
tools: Python (numpy/scipy) · GNU Radio (SDR/radio)
cross-links → math (Fourier) · embedded (ADC, real-time) · ml (features / anomaly detection) · security (hardware hacking: side-channel · SDR/RF · signal RE — own/authorized gear)
built → <...>

## pcb & hardware design
design your own boards — schematic to layout to a board you can bring up.

1. KiCad — kicad.org (free, open) — the EDA tool: schematic capture + PCB layout
2. reading datasheets — the core skill: pinouts, electrical limits, reference circuits (never assume — read at source)
3. simulate the circuit — LTspice / ngspice — validate it before you commit to copper
4. Getting to Blinky — Contextual Electronics / Chris Gammell (free) — your first real board, schematic → layout → fab, start to finish
5. ESP32 hardware design guidelines — Espressif — design a board around a real IoT chip
6. layout for real — Phil's Lab (youtube) — power, decoupling, ground planes, EMC-aware layout
7. get it made — JLCPCB / PCBWay + DFM rules — order it, SMT assembly, design for what the fab can build
8. bring it up — multimeter → oscilloscope → logic analyzer — the board arrived; now find the shorts, check the rails, flash it, make it work

the deep end: signal integrity — Eric Bogatin (when boards get fast)
cross-links → embedded & electronics · c/firmware (bring-up) · EMC
built → <...>

## mechanical cad & 3d design
model the physical parts — enclosures for boards, chassis for robots. (CAD, not Blender.)
sketch the concept on paper before you model it — napkin-level is enough; the goal is thinking through the form, not art

1. mechanical fundamentals — fits & tolerances · fasteners (screws, heat-set inserts) · mechanisms (507 Mechanical Movements, free) — how physical parts work and join
2. OpenSCAD — openscad.org (free) — code-based CAD; great for simple parametric parts
3. Fusion 360 (free for hobby/startup) — Product Design Online (Kevin Kennedy, youtube, free) — powerful parametric CAD for complex parts and assemblies
   open alt: FreeCAD (free, open-source)
4. design for 3D printing — tolerances, overhangs, supports + a slicer (PrusaSlicer / Cura) — make parts that actually print
5. enclosure design — standoffs, snap-fits, connector cutouts, heat-set inserts — a case that fits your PCB (ties pcb & hardware design)
6. mechanical for robots — joints, linkages, gears, bearings, servos/actuators — the body your control code moves (ties robotics)

other methods (when you scale): resin (SLA) · laser cut · CNC · injection molding for production
note: CAD (precise, manufacturable), not Blender (3D art/renders — a separate skill)
cross-links → pcb & hardware design · robotics · embedded
built → <...>

## robotics
make the physical world move on purpose — control, perception, and planning.

1. control theory — Brian Douglas (youtube, free) + Feedback Systems (Åström & Murray, free pdf) — feedback, PID, stability: the spine (and any embedded control loop)
2. Modern Robotics — Lynch & Park (free book + Coursera) — kinematics, dynamics, motion planning
3. ROS 2 — docs.ros.org (free) — the industry-standard framework: nodes, topics, the ecosystem
4. Gazebo / Webots (free simulators) — simulate a robot before building one
5. build a real robot — ESP32 / Raspberry Pi + motors + sensors — line-follower → arm → mobile robot
6. perception & SLAM — OpenCV (vision) + Probabilistic Robotics (Thrun) — how a robot sees and locates itself

cross-links → embedded (the body) · ml (perception, RL control) · c/systems (real-time) · plc
built → <...>

## plc & industrial automation
the logic that runs factories — ladder diagrams, controllers, and the floor.

1. RealPars — realpars.com (free) — the best on-ramp to industrial automation and PLCs
2. ladder logic + IEC 61131-3 — the PLC languages: ladder, structured text, function block
3. OpenPLC (free, open-source) — runs on ESP32 / Raspberry Pi — learn PLC on hardware you already have
4. Factory I/O (game/sim) — program PLCs against a 3D factory, learn by playing
5. a vendor platform via its free simulator — Siemens TIA + PLCSIM · Allen-Bradley + Emulate — the ones industry uses, no expensive hardware to start
6. industrial protocols — Modbus · OPC-UA · Profinet / EtherNet/IP — how the floor talks
7. SCADA / HMI — supervisory control and operator panels

safety & security: functional safety (IEC 61508/61511) · OT/ICS security (ties security)
cross-links → embedded · networking · security (OT/ICS) · robotics
built → <...>

## hardware hacking
break into hardware to understand and defend it — firmware, buses, signals, silicon. (own / authorized gear only.)
where embedded + security + dsp converge.

1. microcorruption (free, in-browser) — an embedded-exploitation CTF, no hardware needed — the fun on-ramp
2. Practical IoT Hacking — Chantzis et al. (book) — the practical map: attacking (and hardening) IoT devices end to end
3. bus sniffing & debug — logic analyzer + Bus Pirate — read SPI/I2C/UART, find JTAG/SWD (how you get in)
4. firmware extraction & RE — dump the flash → binwalk → Ghidra — pull firmware and read it (ties assembly)
5. RF / SDR — RTL-SDR / HackRF + GNU Radio (ties dsp) · Flipper Zero — capture and analyze radio, on your own devices
6. side-channel & fault injection — The Hardware Hacking Handbook (van Woudenberg & O'Flynn) + ChipWhisperer (open-source) — power analysis & glitching, the deep end

practice on a cheap junk target — an old router, a dead smart bulb — the real hands-on, for a few bucks
the defensive payoff: secure boot · flash/NVS encryption · locked JTAG — what you design into your own boards so this fails against you
the line: only your own devices or ones you're authorized to test — understand attacks to build hardware that resists them; defensive first.
cross-links → embedded (secure boot) · pcb · dsp (side-channel, SDR) · assembly (firmware RE) · security (methodology)
built → <...>

---

# phase 6 — frontier & cross-cutting
*the rigorous foundations, and the two things that touch everything you build.*

## theory of computation & formal methods
what can be computed at all, and how to prove your code actually does what you say.

theory — the limits
1. Introduction to the Theory of Computation — Michael Sipser (book) — automata, computability, complexity: what's possible and what's not
2. The Annotated Turing — Charles Petzold — computability via Turing's original paper, gently
3. P vs NP & NP-completeness — the line between tractable and hopeless

formal methods — the proof (pick the tool for the job)
4. Natural Number Game — leanprover (free) — learn Lean by playing — the gentlest way into proof assistants
5. Lean — Mathematics in Lean / Theorem Proving in Lean 4 (free) — prove math and programs (the correctness side)
6. TLA+ — Learn TLA+, Lamport (learntla.com, free) — specify and model-check whole systems before building them (the architecture side; ties distributed systems)
   going deep in program proofs instead? → Software Foundations — Pierce (Coq, free)

reference: Types and Programming Languages (TAPL) — Pierce · Computational Complexity — Arora-Barak (free draft)
why it's not abstract: TLA+ caught real design bugs at AWS; Lean is proving real mathematics now — it's "prove the design" made real
cross-links → algorithms (complexity, prove) · compilers (type systems) · distributed systems (TLA+)
built → <...>

## security
understand how things break, so you can defend them. (legal targets only.)

**foundations**
1. Security Engineering — Ross Anderson, 3rd ed (free) — think about threats systemically
2. OWASP — Top 10 + ASVS + threat modeling (Shostack) — vulns and how to defend
3. MITRE ATT&CK — the shared language of attacker tactics (red and blue both speak it)

**red team** — offense, to find holes first (authorized, scoped, legal targets)
4. PortSwigger Web Security Academy (free) — the best hands-on web attacks
5. methodology — PTES + OWASP WSTG — how to run an authorized pentest: scope, rules of engagement, the report
6. Practical Ethical Hacking — TCM/Heath Adams · Penetration Testing — Georgia Weidman — the pentest path (→ OSCP cert)
7. practice (pick one or two) — picoCTF · OverTheWire · TryHackMe / Hack The Box

**blue team** — defense
8. detection & logging · DFIR · secure code review / auditing · blue-team playbooks

purple = the bridge: red's findings feed blue's defenses
crypto: Cryptopals (free) · memory-safety: pwn.college (free, legal) — write safer C by knowing how it breaks
the line: practice only on authorized, legal targets. the goal is the authorized assessment + the report — never an unauthorized attack, never an autonomous engine.
cross-links → linux · networking · c/assembly · dsp (hardware hacking)
built → <...>

## design (ux/ui)
make it clear, usable, and good-looking — the taste that makes software feel right.

1. Refactoring UI — Wathan & Schoger (book) — practical visual design for developers: spacing, color, hierarchy, type
2. The Design of Everyday Things — Don Norman — the foundation: affordances, how people actually use things
3. Don't Make Me Think — Steve Krug — usability, made obvious
4. Practical Typography — Butterick (free) + Laws of UX (lawsofux.com, free) — type and the psychology of interfaces
5. accessibility — WCAG basics: contrast, keyboard, screen readers — good design works for everyone (not an add-on)
6. design games — Can't Unsee · method.ac (color · kerning · bézier) — train your eye by playing
7. practice — redesign real things · keep a swipe file of designs you love · Frontend Mentor (build what you design)

tool: Penpot (open-source design) · Figma
cross-links → web (implement it)
built → <...>
