### Hi, I'm Jan Deinhard 👋

**Freelance C/C++ engineer: embedded Linux (Yocto), real-time audio, audio networking (AES67/PTP), modern C++.**

I have more than 25 years of experience writing C++, mostly for audio products: embedded Linux, real-time systems and networked audio. I've worked at Sennheiser, UJAM and DAZN, as a software engineer and later as a solution architect.

#### What I can help with

- **Embedded Linux:** Yocto, Buildroot, board bring-up, system integration
- **Real-time audio:** low-latency pipelines, clock synchronisation, drift compensation, resampling
- **Audio over IP:** AES67, RTP/SDP/SAP, PTP (IEEE 1588), interoperability with Dante devices
- **Modern C++ (C++20/23):** async networking with Asio coroutines, refactoring and modernising legacy code, CMake/Conan, testing, CI
- **Currently learning:** Zephyr RTOS on STM32

#### Selected projects

**Audio and embedded**

| Project | What it is |
|---|---|
| [polenta-aes67](https://github.com/polaris/polenta-aes67) | AES67 stack in C++17 for Linux, work in progress. Receives, sends and plays AES67 streams and interoperates with Dante devices in AES67 mode. The portable core uses no OS headers and allocates no memory in the packet path |
| [bbb-aes67-lab](https://github.com/polaris/bbb-aes67-lab) | The embedded Linux platform for polenta-aes67 on a BeagleBone Black, with all measurements: Yocto image that includes the stack, PREEMPT_RT kernel, A/B updates (SWUpdate). PTP with hardware timestamps, synchronised to a Dante AVIO at 20–50 ns RMS offset (about 2 µs while subscribed to an audio stream) |
| [vergil](https://github.com/polaris/vergil) | Low-latency audio streaming over LAN multicast in C++20. Receivers synchronise to the sender's clock without dedicated hardware and compensate for drift with DLL filters and adaptive resampling. Runs on Linux, macOS and Windows |

**Distributed systems and networking**

| Project | What it is |
|---|---|
| [hammurabi](https://github.com/polaris/hammurabi) | Distributed key-value store in C++23 based on Raft. Includes leader election, log replication, persistence, exactly-once writes and linearizable reads. The Raft core does no I/O itself, so it can be tested with deterministic network simulation and chaos tests |
| [remote](https://github.com/polaris/remote) | Typed msgpack-rpc library for C++20 on Boost.Asio coroutines. You declare a procedure once in a shared header, and the compiler checks client and server against the same signature. No IDL and no code generator |

All C++ projects build with CMake. vergil, hammurabi and remote have CI and are tested with sanitizers.

#### Availability

I'm open to freelance projects, preferably remote, with on-site visits by arrangement.

#### Contact

- 🌐 Website: [jandeinhard.de](https://jandeinhard.de/en/)
- ✉️ Email: `jan.deinhard@gmail.com`
- 💼 LinkedIn: [linkedin.com/in/…](https://www.linkedin.com/in/jandeinhard/)
