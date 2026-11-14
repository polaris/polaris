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
| [aes67-stack](https://github.com/polaris/aes67-stack) | Portable AES67 implementation in C11 that interoperates with Dante devices. The core uses no OS calls, no heap and no global state, so it can also build for Cortex-M. Runs on a BeagleBone Black (Yocto), with PTP synchronised to a Dante AVIO at 20–50 ns RMS offset. Lab setup: [bbb-aes67-lab](https://github.com/polaris/bbb-aes67-lab) |
| [vergil](https://github.com/polaris/vergil) | Low-latency audio streaming over LAN multicast in C++20. Receivers synchronise to the sender's clock without dedicated hardware and compensate for drift with DLL filters and adaptive resampling. Runs on Linux, macOS and Windows |

**Distributed systems and networking**

| Project | What it is |
|---|---|
| [hammurabi](https://github.com/polaris/hammurabi) | Distributed key-value store in C++23 based on Raft. Includes leader election, log replication, persistence, exactly-once writes and linearizable reads. The Raft core does no I/O itself, so it can be tested with deterministic network simulation and chaos tests |
| [remote](https://github.com/polaris/remote) | Typed msgpack-rpc library for C++20 on Boost.Asio coroutines. You declare a procedure once in a shared header, and the compiler checks client and server against the same signature. No IDL and no code generator |

All projects build with CMake, have CI, and are tested with sanitizers.

#### Availability

I'm open to freelance projects, preferably remote, with on-site visits by arrangement.

#### Contact

- ✉️ Email: `jan.deinhard@gmail.com`
- 💼 LinkedIn: [linkedin.com/in/…](https://www.linkedin.com/in/jandeinhard/)
