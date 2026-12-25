## Hey there! 👋

I'm a C and Python developer from Italy, passionate about **open source**, **Linux** and
**systems programming**. I like building things from scratch, then testing them hard and
benchmarking them honestly. Currently looking for opportunities to work on challenging
problems and contribute to meaningful projects.

### 🚀 Featured projects

- **[WA Web Tweaks](https://github.com/rotr1926-boop/wa-web-tweaks)** — Dependency-free Manifest V3 browser extension for WhatsApp Web (Chrome/Firefox): OLED dark mode with custom palettes, deleted-message recovery, privacy blur, per-chat backgrounds and layout tweaks. Fully local, no telemetry, real-browser CDP smoke suite.

- **[mnist-c](https://github.com/rotr1926-boop/mnist-c)** — Handwritten digit recognition from scratch in C11: a small LeNet-style CNN with exact backpropagation and Adam, trained on MNIST (**98.9% test accuracy**), CLI (`train`/`eval`/`predict`) and an SDL2 drawing GUI where you write a digit with the mouse and watch it predict.

- **[mini-chess](https://github.com/rotr1926-boop/mini-chess)** — Complete UCI chess engine from scratch in C11: bitboards and magic attack tables, full legal rules, Zobrist hashing, alpha-beta search with transposition table, quiescence, PVS and pruning, tapered evaluation, perft-verified and responsive `stop`/`quit`, plus **mini-chess-gui**: a polished SDL2 graphical board to play against the engine with the mouse.

- **[mini-redis](https://github.com/rotr1926-boop/mini-redis)** — Redis-compatible in-memory server written in C11: single-threaded `epoll` event loop, binary-safe RESP2, strings/lists/hashes, millisecond TTL expiry and AOF persistence (`everysec`/`always`/`no`, atomic rewrite). Works with real `redis-cli` and `redis-benchmark`; differential-tested against Valkey.

- **[mini-regex](https://github.com/rotr1926-boop/mini-regex)** — Linear-time regex engine in C11: Thompson NFA compiled to a Pike VM with capture groups, no backtracking, grep-like CLI. Differential-tested on thousands of cases against Python `re`; immune to catastrophic backtracking.

- **[mini-httpd](https://github.com/rotr1926-boop/mini-httpd)** — Static HTTP/1.1 server in C11: worker threads with one `epoll` loop each, fully non-blocking I/O, `sendfile(2)`, keep-alive and pipelining, byte ranges, ETag/304, hardened path confinement. Benchmarked against nginx with `wrk`.

- **[mini-shell](https://github.com/rotr1926-boop/mini-shell)** — POSIX-style shell in C11: hand-written lexer/parser, quoting and expansion, globbing, pipelines, redirections, builtins and real interactive job control (`Ctrl-C`, `Ctrl-Z`, `jobs`, `fg`, `bg`, `wait`).

- **[procmon](https://github.com/rotr1926-boop/procmon)** — `htop`-style Linux process monitor in stdlib-only Python: curses TUI with process tree, CPU% deltas, memory, open FDs and safe signals, plus scriptable `--once` and `--json` output. Reads `/proc` directly.

- **[the-game-of-life](https://github.com/rotr1926-boop/the-game-of-life)** — Bit-parallel Conway's Game of Life in C11: toroidal bit-packed grid, configurable rules, strict RLE loader, ncurses UI and benchmarks (~2.1 billion cells/s). Inspired by antirez's tutorial, re-implemented from scratch.

- **[xor-neural-network](https://github.com/rotr1926-boop/xor-neural-network)** — Dependency-free C++17 MLP from scratch: arbitrary architectures, backprop, momentum/L2, CLI trainer, versioned model files and real datasets (XOR, UCI Iris, 8×8 handwritten digits).

- **[myalloc](https://github.com/rotr1926-boop/myalloc)** — Custom `mmap`-backed memory allocator in C11: bump allocation, segregated free lists, boundary-tag coalescing, large-allocation path and debug canaries, with a randomized stress suite and benchmarks against glibc.

### 🧩 More

- **[Advent of Code 2026](https://github.com/rotr1926-boop/aoc2026)** and **[2025](https://github.com/rotr1926-boop/aoc2025)** — algorithm practice in Python.
- **[dotfiles-i3](https://github.com/rotr1926-boop/dotfiles-i3)** — i3 window manager config, status-bar scripts and session save/restore.
- **[dotfiles-shell](https://github.com/rotr1926-boop/dotfiles-shell)** — bash, fish, tmux and Neovim configuration.

### 💻 Tech stack

- **Languages:** C, Python, C++, JavaScript
- **Systems:** Linux, `epoll`, sockets, POSIX processes/signals, `mmap`, pthreads, ncurses, SDL2, `make`
- **Algorithms:** bitboards, alpha-beta search, neural networks/backprop, NFA/Pike VM, hashing
- **Web / Extensions:** Vanilla JS, HTML, CSS (Manifest V3, no dependencies)
- **Practices:** unit/integration tests, differential testing, ASan/UBSan/TSan, CI with GitHub Actions, real benchmarks

### 🎯 Currently

Looking for opportunities to work on challenging problems, contribute to open source
projects, and apply my C/Python skills in a professional setting.

---

*All projects are open source under the MIT License. Feel free to explore, fork and contribute!*
