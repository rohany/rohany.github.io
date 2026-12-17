+++
title = "Home"
+++

# About

I am currently a member of the technical staff at Anthropic working on applied formal methods. I recently
completed a PhD in computer science at Stanford University, focusing
on compilers and parallel programming systems. I was advised by [Alex Aiken](http://theory.stanford.edu/~aiken/)
and [Fredrik Kjolstad](http://fredrikbk.com/). During my PhD, I was also a part-time
researcher at NVIDIA working with [Michael Garland](https://mgarland.org/)
and [Mike Bauer](https://lightsighter.org/). 
Before that, I was a software engineer at 
[Cockroach Labs](https://www.cockroachlabs.com/). I completed my undergraduate
at Carnegie Mellon University, where I was advised by [Sam Westrick](http://www.cs.cmu.edu/~swestric/)
and [Umut Acar](http://www.umut-acar.org/).

Outside of work, you can find me lifting weights, playing [tennis](https://clubtennis.stanford.edu/), 
[cooking](https://www.instagram.com/brohanstercooks/) and (over) eating.

My resume is available [here](rohan_resume.pdf).

(New) I wrote a new blog post about a recent experience using LLM's for formal verification of proofs [here](https://rohany.github.io/blog/llm-verification-experience/).

I've started a blog, which is available [here](https://rohany.github.io/blog/). I have a variety of articles:
* Technical articles about prior research projects ([warp specialization](https://rohany.github.io/blog/warp-specialization/), [distributed computing](https://rohany.github.io/blog/legate-blog/), [using LLMs for verification](https://rohany.github.io/blog/llm-verification-experience/))
* My experiences as a PhD student ([the academic job hunt](http://rohany.github.io/blog/job-search/))
* Advice for PhD students and other young researchers ([building prototypes](https://rohany.github.io/blog/prototypes/), [picking research problems](http://rohany.github.io/blog/research-ideas/))

# Research

I'm broadly interested in programming languages and computer systems. My research focuses on the intersection of these fields,
in the topic of parallel computing. I've been involved in a variety of research directions, including programming systems for modern
distributed and accelerated machines, compilation of dense and sparse tensor algebra, and parallel functional languages.
See my publications and blog for more information.

Some links to software projects I have taken a part in developing, some more than others:

* The Legate ecosystem ([Legate Core](https://github.com/nv-legate/legate.core), [cuNumeric](https://github.com/nv-legate/cunumeric/), [Legate Sparse](https://github.com/nv-legate/legate.sparse))
* [DISTAL/SpDISTAL](https://github.com/rohany/taco/tree/DISTAL)
* [TACO](https://github.com/tensor-compiler/taco)
* [Legion](https://gitlab.com/StanfordLegion/legion/)
* [CockroachDB](https://github.com/cockroachdb/cockroach)

## Publications

* [Preprint] On the Duality of Task and Actor Programming Models. **Rohan Yadav**, Joseph Guman, Sean Treichler, Michael Garland, Alex Aiken, Fredrik Kjolstad, Michael Bauer ([PDF](publications/actor-task-duality.pdf))

* Partitioning Unstructured Sparse Tensor Algebra for Load-Balanced Parallel Execution. International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS) 2027.
Atharva Chougule, Alexander J Root, Rubens Lacouture, Bobby Yan, **Rohan Yadav**, Fredrik Kjolstad ([PDF](publications/asplos2027-nacho.pdf))

* Parallel and Accelerated Dependent Partitioning. Proceedings of the Workshop on the Parallel Applications Workshop, Alternatives to MPI+X (PAW-ATM) 2026.
Rohan Chanani, Alex Aiken, Michael Bauer, **Rohan Yadav** ([PDF](publications/dependent-partitioning-pawatm26.pdf))

* Optimal Software Pipelining and Warp Specialization for Tensor Core GPUs. Proceedings of the Symposium on Operating System Design and Implementation (OSDI) 2026. Rupanshu Soi, **Rohan Yadav**, Fredrik Kjolstad, Alex Aiken, Maryam Dehnavi, Michael Garland, Michael Bauer ([PDF](publications/twill.pdf))

* KDRSolvers: Scalable, Flexible, Task-Oriented Krylov Solvers. Proceedings of the Workshop on the Parallel Applications Workshop, Alternatives to MPI+X (PAW-ATM) 2025.
David Zhang, **Rohan Yadav**, Alex Aiken, Fredrik Kjolstad, Sean Treichler ([PDF](publications/kdrsolvers-pawatm25.pdf))

* Task-Based Tensor Computations on Modern GPUs. ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI) 2025.
**Rohan Yadav**, Michael Garland, Alex Aiken, Michael Bauer ([PDF](publications/pldi2025-cypress.pdf))

* Automatic Tracing in Task-Based Runtime Systems. International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS) 2025.
**Rohan Yadav**, Michael Bauer, David Broman, Michael Garland, Alex Aiken, Fredrik Kjolstad ([PDF](publications/asplos2025-tracing.pdf))

* Composing Distributed Computations Through Task and Kernel Fusion. International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS) 2025.
**Rohan Yadav**, Shiv Sundram, Wonchan Lee, Michael Garland, Michael Bauer, Alex Aiken, Fredrik Kjolstad ([PDF](publications/asplos2025-fusion.pdf))

* Legate Sparse: Distributed Sparse Computing in Python, Proceedings of the International Conference on Supercomputing (SC) 2023.
**Rohan Yadav**, Wonchan Lee, Melih Elibol, Manolis Papadakis, Taylor Lee-Patti, Michael Garland, Alex Aiken, Fredrik Kjolstad, Michael Bauer ([PDF](publications/sc2023-legate-sparse.pdf), [60 Minute Talk Video](https://www.dropbox.com/scl/fi/j155jok490maryfkmwgxi/MIT-CSAIL-FastCodeSeminar-RohanYadav-10-17-23.mp4?rlkey=6x1yl180s8i5m3qet25fe12i6&dl=0), [SC 2023 slides](slides/legate-sparse-SC-23.key))

* Automated Mapping of Task-Based Programs onto Distributed and Heterogeneous Machines, Proceedings of the International Conference on Supercomputing (SC) 2023.
Thiago S. F. X. Teixeira, Alexandra Henzinger, **Rohan Yadav**, Alex Aiken ([PDF](publications/sc2023-automap.pdf))

* SpDISTAL: Compiling Distributed Sparse Tensor Computations, Proceedings of the International Conference on Supercomputing (SC) 2022.
**Rohan Yadav**, Alex Aiken, Fredrik Kjolstad ([PDF](publications/sc2022-spdistal.pdf), [SC 2022 slides](slides/SpDISTAL-SC-22.key)).

* DISTAL: The Distributed Tensor Algebra Compiler, ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI) 2022.
**Rohan Yadav**, Alex Aiken, Fredrik Kjolstad ([PDF](publications/pldi2022-distal.pdf), [PLDI 2022 Talk Video](https://www.youtube.com/watch?v=1dYngihnfFU&list=PLyrlk8Xaylp4aGsN5wVcECG736A2JeMon&index=23), 
[PLDI 2022 slides](slides/DISTAL-PLDI-22.key), [60 minute talk slides](slides/DISTAL-long-talk.key)).

* Compilation of Sparse Array Programming Models,
ACM SIGPLAN Conference on Systems, Programming, Languages, and Applications (SPLASH/OOPLSA) 2021.
Rawn Henry, Olivia Hsu, **Rohan Yadav**, Stephen Chou, Kunle Olukotun, Saman Amarasinghe, Fredrik Kjolstad
([PDF](publications/ooplsa2021-sparse-arrays.pdf), [video](https://www.youtube.com/watch?v=sY_jEfaP8f4)).

* Disentanglement in Nested-Parallel Programs, 
ACM SIGPLAN Symposium on Principles of Programming Languages (POPL) 2020.
Sam Westrick, **Rohan Yadav**, Matthew Fluet, Umut A. Acar ([PDF](publications/popl2020-disentanglement.pdf), [video](https://www.youtube.com/watch?v=e3iQYBo1nQ0)).

* Disentanglement, Theory and Practice. 
Undergraduate Thesis.
**Rohan Yadav** ([PDF](publications/senior_thesis.pdf)).

* Brief Announcement: A Parallel Algorithm for Subgraph Isomorphism, 
ACM Symposium on Parallel Algorithms and Architectures (SPAA) 2019. 
**Rohan Yadav**, Umut A. Acar ([PDF](https://dl.acm.org/citation.cfm?id=3323170)).

## Degree Thesis

* *PhD Thesis*: Building Composable Distributed And Accelerated Software ([PDF](publications/thesis.pdf))

## Other writings

* Extensions to the Weft race-detection algorithm ([PDF](reports/weft++.pdf)).
* My application statement for the NVIDIA Graduate Fellowship ([PDF](reports/nvidia-fellowship-proposal.pdf)).
* My qualifying examination report on distributed task-based runtime systems ([PDF](reports/quals.pdf)).
* Blog post about online schema changes in CockroachDB ([link](https://www.cockroachlabs.com/blog/online-primary-key-changes/)).
* Blog post about `cockroach demo`, a demo database for CockroachDB ([link](https://www.cockroachlabs.com/blog/get-started-geo-partitioning-data-with-our-command-line-cockroachdb-demo/)).
* Some RFC's for major features in CockroachDB:
  * [Primary Key Changes](https://github.com/cockroachdb/cockroach/blob/master/docs/RFCS/20180413_alter_primary_key.md)
  * [Enums and Infrastructure for User Defined Types](https://github.com/cockroachdb/cockroach/blob/master/docs/RFCS/20200331_enums.md)
  * [User Defined Schemas](https://github.com/cockroachdb/cockroach/blob/master/docs/RFCS/20200501_user_defined_schemas.md)

# Teaching

At Carnegie Mellon, I served as a teaching assistant
for [Principles of Functional Programming](http://www.cs.cmu.edu/~15150/), and 
a multiple time head teaching assistant for
[Parallel and Sequential Algorithms and Data Structures](https://www.cs.cmu.edu/~15210/).
At Stanford, I've been a CA for [Programming Languages](https://web.stanford.edu/class/cs242/)
and [Compilers](https://web.stanford.edu/class/cs143/).

Additionally, I contributed to the starting and development of the
[Diderot](http://www.umut-acar.org/diderot) project, a new educational 
platform developed at Carnegie Mellon that is used by over 500 students and faculty daily.
I used to develop and manage the cloud infrastructure for the project.

<!---
# News

* **July 2023** I've returned as research intern at NVIDIA.

* **June 2023** Our papers on Legate Sparse and AutoMap were accepted to SC 2023!

* **December 2022** I was awarded an NVIDIA Graduate Fellowship!

* **November 2022** I was invited to give a talk on DISTAL at Google Research!

* **June 2022** I'm starting as a research intern at NVIDIA.

* **June 2022** Our paper on SpDISTAL was accepted to SC 2022!

* **February 2022** Our paper on DISTAL was accepted to PLDI 2022!

* **December 2021** I was invited to give my talk on [DISTAL](talks/tensor-computations.key) at [Cerebras Systems](https://cerebras.net/)!

* **November 2021** I presented a talk about some recent research at the Oxford Tensor Computations Seminar. ([video link](https://www.youtube.com/watch?v=P2Tt2yhnWk8), [slides](talks/tensor-computations.key))

* **September 2021** Our paper, Compilation of Sparse Array Programming Models was accepted to OOPLSA '21.

* **September 2020** I've started a PhD at Stanford University!

* **May 2020** Cockroach Labs raised an [86.6$ million Series D](https://www.datanami.com/2020/05/05/cockroach-snags-87-million-to-grow-cloud-database-biz/)!

* **October 2019:** Our paper, Disentanglement in Nested-Parallel Programs was accepted to POPL '20.

* **July 2019:** I joined Cockroach Labs as full time software engineer.

* **June 2019:** I presented a talk on our paper "Brief Announcement: A Parallel Algorithm for Subgraph Isomorphism" at [SPAA '19](https://spaa.acm.org/2019/) ([slides](talks/spaa-ba-talk.pdf)).

* **May 2019:** I began working as a software engineering intern at Cockroach Labs.

* **May 2019:** I completed my undergraduate at Carnegie Mellon University.

* **May 2019:** I presented my undergraduate senior thesis, entitled Disentanglement, Theory and Practice at Carnegie Mellon's Meeting of the Minds Conference.

* **March 2019:** Our paper, A Parallel Algorithm for Subgraph Isomorphism was accepted as a Brief Announcement at SPAA '19.
-->
