### Mikola Lysenko

I lead the Patches team at [Socket](https://socket.dev). Our goal is to fix every vulnerability in every vulnerable version of every open source dependency. So far we have fixed every vulnerability in RubyGems.

[Homepage](https://mikolalysenko.github.io/) · [Games](https://mikolalysenko.github.io/#games) · [Demos and articles](https://mikolalysenko.github.io/#voxels) · [0fps.net](https://0fps.net) · [X](https://x.com/MikolaLysenko) · [LinkedIn](https://www.linkedin.com/in/mikola-lysenko-018963b6/)

### How fast can you finish *Super Mario Bros.*?

I built [**RatNES**](https://github.com/mikolalysenko/ratnes), an NES emulator in [Rattle](https://github.com/anthropics/rattle), to find out. [Our public tool-assisted replay](https://github.com/mikolalysenko/ratnes/blob/main/runs/README.md) takes **3,416 frames** from Start. [Elián did it in **3,389 frames**](https://github.com/mikolalysenko/ratnes/blob/main/docs/optimality.md#the-3389-frame-replay). A single replay shows a time is possible. [Proving it’s the fastest](https://github.com/mikolalysenko/ratnes/issues/25) means ruling out every shorter run.

Our replay uses [HappyLee’s route](https://tasvideos.org/1715M) through the 1-1 bonus room and MrWint’s [smb-opt](https://github.com/MrWint/smb-opt). Thanks to the [TAS researchers and movie authors](https://github.com/mikolalysenko/ratnes/blob/main/runs/README.md#publication-credits), [100thCoin](https://github.com/100thCoin/AccuracyCoin) and the [NES hardware testers](https://github.com/mikolalysenko/ratnes/blob/main/docs/test-roms.md#benchmark-credits) who made this work possible.

### Recent projects

- [**RatNES**](https://github.com/mikolalysenko/ratnes) models the NES one CPU cycle at a time. [Explore replays for Mario, Zelda, Battletoads and Contra](https://github.com/mikolalysenko/ratnes/blob/main/runs/README.md) · [The NES on one sheet (PDF)](https://raw.githubusercontent.com/mikolalysenko/ratnes/main/docs/media/nes-formal-spec.pdf)
- [**Sentar**](https://github.com/mikolalysenko/ratnes/tree/main/tools/sentar) looks for button presses that could produce a video. In [the LeKukie example](https://github.com/mikolalysenko/ratnes/releases/tag/sentar-examples-2026-12-27), two different input sequences produced identical video and audio.
- [**Signed Distance Physics**](https://github.com/mikolalysenko/sdf-avbd) simulates contact between shapes defined by functions. [Try the WebGPU demo](https://mikolalysenko.github.io/sdf-avbd/demo/) · [Benchmark results](https://mikolalysenko.github.io/sdf-avbd/results/)
- [**ratdis**](https://github.com/mikolalysenko/ratdis) is a Redis-compatible cache. [**ratgnix**](https://github.com/mikolalysenko/ratgnix) is an HTTP reverse proxy and load balancer. Both are experiments in Rattle.
- [**NovaStar COEX**](https://github.com/mikolalysenko/novastar-coex) lets me control an LED wall from Home Assistant.

### AI-assisted game hacks

- [Shrek Trigger](https://mikolalysenko.github.io/shrek-trigger/) · *Chrono Trigger* · [GitHub](https://github.com/mikolalysenko/shrek-trigger)
- [Secret of Goku](https://mikolalysenko.github.io/secret-of-goku/) · *Secret of Mana* · [GitHub](https://github.com/mikolalysenko/secret-of-goku)
- [Super Mario World II — The World Warrior](https://mikolalysenko.github.io/smw-street-fighter/) · *Super Mario World × Street Fighter* · [GitHub](https://github.com/mikolalysenko/smw-street-fighter)
- [Final Seinfeld 7](https://mikolalysenko.github.io/final-seinfeld-7/) · *Final Fantasy VII* · [GitHub](https://github.com/mikolalysenko/final-seinfeld-7)

Shrek Trigger and Secret of Goku use your own copy of the original SNES game.

### Geometry, graphics and scientific computing

- **Voxel terrain** · [Greedy meshing](https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/) · [Smooth voxel terrain](https://0fps.net/2012/07/10/smooth-voxel-terrain-part-1/) · [Naive Surface Nets](https://0fps.net/2012/07/12/smooth-voxel-terrain-part-2/) · [Isosurface demo](https://mikolalysenko.github.io/Isosurface/) · [Level of detail](https://0fps.net/2018/03/03/a-level-of-detail-method-for-blocky-voxels/) · [Lighting](https://0fps.net/2018/02/21/voxel-lighting/)
- **3D reconstruction** · I used space carving to [turn 8-bit Mario sprites into a printable model](https://0fps.net/2012/09/18/turning-8-bit-sprites-into-printable-3d-models/). [*Make* featured the project](https://makezine.com/article/digital-fabrication/3d-printing-workshop/fun-3d-projects/).
- **Conway’s Game of Life on curved surfaces** · [MeshLife demo](https://mikolalysenko.github.io/MeshLife/) · [Part 1](https://0fps.net/2012/11/19/conways-game-of-life-for-curved-surfaces-part-1/) · [Part 2](https://0fps.net/2012/11/28/conways-game-of-life-for-curved-surfaces-part-2/)
- **WebGL** · I created [regl](https://github.com/regl-project/regl) and co-founded [stack.gl](https://stack.gl). [Introducing regl](https://mikolalysenko.github.io/regl-presentation/) · [stackgl modules](https://github.com/stackgl) · [glslify](https://github.com/glslify/glslify) · [headless-gl](https://github.com/stackgl/headless-gl)
- **Tensor scans** · I started [scijs](https://github.com/scijs) and wrote [ndarray](https://github.com/scijs/ndarray) and [cwise](https://github.com/scijs/cwise). In May 2013 I wrote about [multidimensional arrays in JavaScript](https://0fps.net/2013/05/22/implementing-multidimensional-arrays-in-javascript/) and [cache-oblivious scans over arrays with different strides](https://0fps.net/2013/05/28/cache-oblivious-array-operations/).
- **More at [0 FPS](https://0fps.net)** · [Collision benchmarks](https://0fps.net/2015/01/23/collision-detection-part-3-benchmarks/) · [Spacetime in multiplayer games](https://0fps.net/2014/02/26/replication-in-networked-games-spacetime-consistency-part-3/) · [Peer-to-peer search indexes](https://0fps.net/2020/12/19/peer-to-peer-ordered-search-indexes/) · [Project index](https://mikolalysenko.github.io/#open-source)

### Background

I’m a co-inventor on [seven US patents at Socket](https://mikolalysenko.github.io/#patents). The [most recent grant](https://patents.google.com/patent/US12839219B2/en), with Jonah Ghebremichael and Alexandros Kapravelos, covers combining patches while minimizing code changes.

I was an ACM ICPC World Finalist with [Michigan Tech in 2008](https://icpc.global/community/history/brochures/world-finals-2008-brochure.pdf#page=19) and [UW–Madison in 2009](https://icpc.global/community/history/brochures/world-finals-2009-brochure.pdf#page=41). In 2008 I received an [Honorable Mention for the CRA Outstanding Undergraduate Researcher Award](https://archive.cra.org/CRN/articles/jan08/awards.html).

### Research and talks

- [Socket’s LLM-based malware scanner](https://socket.dev/blog/using-gpt-at-work) · [Precomputed reachability](https://docs.socket.dev/docs/precomputed-reachability) · [How we validate a fix](https://socket.dev/blog/zero)
- [VeriPort](https://arxiv.org/abs/2606.22704) · [Instant Software Factories](https://arxiv.org/abs/2610.36254) · [ICSE 2025](https://arxiv.org/abs/2403.12196) · [ConfuGuard, ICSE 2026](https://doi.org/10.1145/3744916.3773229) · [MalwareBench, MSR 2024](https://2024.msrconf.org/details/msr-2024-data-and-tool-showcase-track/21/MalwareBench-Malware-samples-are-not-enough)
- [Delete all CVEs, NodeConf EU 2026](https://www.youtube.com/watch?v=zWTmX6cRRqo) · [AI powered malware hunting at scale, NodeConf EU 2024](https://www.youtube.com/watch?v=cxJPiMwoIyY) · [More talks](https://mikolalysenko.github.io/#talks)
