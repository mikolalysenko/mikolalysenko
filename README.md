## Mikola Lysenko

[Homepage](https://mikolalysenko.github.io/) · [Games](https://mikolalysenko.github.io/#games) · [Demos and articles](https://mikolalysenko.github.io/#voxels) · [0fps.net](https://0fps.net) · [X](https://x.com/MikolaLysenko) · [LinkedIn](https://www.linkedin.com/in/mikola-lysenko-018963b6/)

### Background

I’m a founding engineer at [Socket](https://socket.dev), where I lead the [Patches team](https://github.com/SocketDev/socket-patch). We backport security fixes to the versions of open source packages developers already use. Our patches cover [100% of known, patchable RubyGems CVEs](https://socket.dev/blog/zero) reviewed before December 1, 2026.

I like solving hard problems. Right now I’m interested in using formal methods and artificial intelligence to write and verify software. I also coach students for [Math Kangaroo](https://mathkangaroo.org/mks/).

- I built Socket’s [LLM-based malware scanner](https://socket.dev/blog/using-gpt-at-work) and co-invented [precomputed reachability](https://docs.socket.dev/docs/precomputed-reachability). I’m a co-inventor on [seven US patents at Socket](https://mikolalysenko.github.io/#patents), [most recently](https://patents.google.com/patent/US12839219B2/en) with Jonah Ghebremichael and Alexandros Kapravelos. Six more US applications are published.
- I maintain [611 npm packages](https://www.npmjs.com/~mikolalysenko), including ndarray, regl and many of the stack.gl and scijs modules. They were downloaded more than 4.3 billion times in 2026. The scijs, stack.gl, gl-vis, glslify and regl organizations hold another 47 published by other contributors.
- As Chief Scientist at Codemao, I led Box3, a multiplayer voxel platform that reached 10,000 daily users, and built its game engine. Before that, I wrote [Plotly’s WebGL backend](https://github.com/gl-vis).

<details>
<summary>Education and honors</summary>

BS in computer science at Michigan Tech. Doctoral studies in computer science and mechanical engineering at UW–Madison.

ACM ICPC World Finalist with [Michigan Tech in 2008](https://icpc.global/community/history/brochures/world-finals-2008-brochure.pdf#page=19) and [UW–Madison in 2009](https://icpc.global/community/history/brochures/world-finals-2009-brochure.pdf#page=41). [CRA Outstanding Undergraduate Researcher Award, Honorable Mention](https://archive.cra.org/CRN/articles/jan08/awards.html) (2008).

</details>

### Recent projects

- [**RatNES**](https://github.com/mikolalysenko/ratnes) is a cycle-by-cycle NES emulator written in [Rattle](https://github.com/anthropics/rattle). [Replays and credits](https://github.com/mikolalysenko/ratnes/blob/main/runs/README.md) · [NES specification](https://raw.githubusercontent.com/mikolalysenko/ratnes/main/docs/media/nes-formal-spec.pdf)
- [**Sentar**](https://github.com/mikolalysenko/ratnes/tree/main/tools/sentar) reconstructs possible controller inputs from [gameplay recordings](https://github.com/mikolalysenko/ratnes/releases/tag/sentar-examples-2026-12-27).
- [**Signed Distance Physics**](https://github.com/mikolalysenko/sdf-avbd) simulates contact between shapes defined by functions. [Try the WebGPU demo](https://mikolalysenko.github.io/sdf-avbd/demo/) · [Benchmark results](https://mikolalysenko.github.io/sdf-avbd/results/)
- [**ratdis**](https://github.com/mikolalysenko/ratdis) is a Redis-compatible cache. [**ratgnix**](https://github.com/mikolalysenko/ratgnix) is an HTTP reverse proxy and load balancer. Both are experiments in Rattle.
- [**NovaStar COEX**](https://github.com/mikolalysenko/novastar-coex) lets me control an LED wall from Home Assistant.

### Game mutations

I used AI to rework four classic games. In *Super Mario World* you can play as any of twelve *Street Fighter* characters, special moves included.

- [Shrek Trigger](https://mikolalysenko.github.io/shrek-trigger/) · *Chrono Trigger* · [GitHub](https://github.com/mikolalysenko/shrek-trigger)
- [Secret of Goku](https://mikolalysenko.github.io/secret-of-goku/) · *Secret of Mana* · [GitHub](https://github.com/mikolalysenko/secret-of-goku)
- [Super Mario World II — The World Warrior](https://mikolalysenko.github.io/smw-street-fighter/) · *Super Mario World × Street Fighter* · [GitHub](https://github.com/mikolalysenko/smw-street-fighter)
- [Final Seinfeld 7](https://mikolalysenko.github.io/final-seinfeld-7/) · *Final Fantasy VII* · [GitHub](https://github.com/mikolalysenko/final-seinfeld-7)

Shrek Trigger and Secret of Goku use your own copy of the original SNES game.

### Geometry, graphics and scientific computing

- **Voxel terrain** · [Greedy meshing](https://0fps.net/2012/06/30/meshing-in-a-minecraft-game/) · [Smooth voxel terrain](https://0fps.net/2012/07/10/smooth-voxel-terrain-part-1/) · [Naive Surface Nets](https://0fps.net/2012/07/12/smooth-voxel-terrain-part-2/) · [Isosurface demo](https://mikolalysenko.github.io/Isosurface/) · [Level of detail](https://0fps.net/2018/03/03/a-level-of-detail-method-for-blocky-voxels/) · [Lighting](https://0fps.net/2018/02/21/voxel-lighting/)
- **3D reconstruction** · I used space carving to [turn 8-bit Mario sprites into a printable 3D model](https://0fps.net/2012/09/18/turning-8-bit-sprites-into-printable-3d-models/). The model was featured on the cover of [*Make*](https://makezine.com/article/digital-fabrication/3d-printing-workshop/fun-3d-projects/). [*Ultimate Guide to 3D Printing 2014*, p. 54](https://makezine.com/volume/make-2014-guide-to-3d-printing/).
- **Conway’s Game of Life on curved surfaces** · [MeshLife demo](https://mikolalysenko.github.io/MeshLife/) · [Part 1](https://0fps.net/2012/11/19/conways-game-of-life-for-curved-surfaces-part-1/) · [Part 2](https://0fps.net/2012/11/28/conways-game-of-life-for-curved-surfaces-part-2/)
- **WebGL** · I created [regl](https://github.com/regl-project/regl) and co-founded [stack.gl](https://stack.gl). [Introducing regl](https://mikolalysenko.github.io/regl-presentation/) · [stackgl modules](https://github.com/stackgl) · [glslify](https://github.com/glslify/glslify) · [headless-gl](https://github.com/stackgl/headless-gl)
- **Scientific computing** · I started [scijs](https://github.com/scijs), wrote [ndarray](https://github.com/scijs/ndarray) and [cwise](https://github.com/scijs/cwise), and described [array layouts](https://0fps.net/2013/05/22/implementing-multidimensional-arrays-in-javascript/) and [cache-oblivious tensor scans](https://0fps.net/2013/05/28/cache-oblivious-array-operations/) in 2013.
- **More at [0 FPS](https://0fps.net)** · [Collision benchmarks](https://0fps.net/2015/01/23/collision-detection-part-3-benchmarks/) · [Spacetime in multiplayer games](https://0fps.net/2014/02/26/replication-in-networked-games-spacetime-consistency-part-3/) · [Peer-to-peer search indexes](https://0fps.net/2020/12/19/peer-to-peer-ordered-search-indexes/) · [Project index](https://mikolalysenko.github.io/#open-source)

### Research and talks

- [VeriPort](https://arxiv.org/abs/2606.22704) · [Instant Software Factories](https://arxiv.org/abs/2610.36254) · [ICSE 2025](https://arxiv.org/abs/2403.12196) · [ConfuGuard, ICSE 2026](https://doi.org/10.1145/3744916.3773229) · [MalwareBench, MSR 2024](https://2024.msrconf.org/details/msr-2024-data-and-tool-showcase-track/21/MalwareBench-Malware-samples-are-not-enough)
- [Delete all CVEs, NodeConf EU 2026](https://www.youtube.com/watch?v=zWTmX6cRRqo) · [AI powered malware hunting at scale, NodeConf EU 2024](https://www.youtube.com/watch?v=cxJPiMwoIyY) · [More talks](https://mikolalysenko.github.io/#talks)
