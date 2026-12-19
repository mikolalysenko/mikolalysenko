### Mikola Lysenko

I lead the Patches team at [Socket](https://socket.dev). I work on what happens between finding a vulnerability and shipping a fix.

In [Socket Patch](https://github.com/SocketDev/socket-patch/pull/2153), I changed a Rust CLI so it can finish even when nobody is there to press a key. [This test](https://github.com/SocketDev/socket-patch/blob/f62d1ca7c5635b3d7409933110950cd50ac30ddf/crates/socket-patch-cli/tests/cli/list_tty.rs#L708-L767) simulates terminals launched by Codex and Claude Code. In [Permission Matrix](https://github.com/mikolalysenko/permission-matrix), I test whether a file policy behaves consistently across tools and distinguish blocked operations from broken tests.

- [Our original GPT-3 scanner](https://socket.dev/blog/using-gpt-at-work) · [Precomputed reachability](https://docs.socket.dev/docs/precomputed-reachability)
- [How we validate a fix](https://socket.dev/blog/zero) · [VeriPort](https://arxiv.org/abs/2606.22704) · [Instant Software Factories](https://arxiv.org/abs/2610.36254)
- [Signed Distance Physics](https://github.com/mikolalysenko/sdf-avbd) · [Live demo](https://mikolalysenko.github.io/sdf-avbd/demo/) · [Benchmark results](https://mikolalysenko.github.io/sdf-avbd/results/)
- Research: [ICSE 2025](https://arxiv.org/abs/2403.12196) · [ConfuGuard, ICSE 2026](https://doi.org/10.1145/3744916.3773229) · [MalwareBench, MSR 2024](https://2024.msrconf.org/details/msr-2024-data-and-tool-showcase-track/21/MalwareBench-Malware-samples-are-not-enough)
- Talks: [Delete all CVEs, NodeConf EU 2026](https://www.youtube.com/watch?v=zWTmX6cRRqo) · [AI powered malware hunting at scale, NodeConf EU 2024](https://www.youtube.com/watch?v=cxJPiMwoIyY) · [more](https://mikolalysenko.github.io/)
- Open source: created [regl](https://github.com/regl-project/regl) · founded [scijs/ndarray](https://github.com/scijs/ndarray) · co-founded [stack.gl](https://stack.gl) and [glslify](https://github.com/glslify/glslify) · maintain [headless-gl](https://github.com/stackgl/headless-gl)
- Writing: [0fps.net](https://0fps.net) · [LinkedIn](https://www.linkedin.com/in/mikola-lysenko-018963b6/)
