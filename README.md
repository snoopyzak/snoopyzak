## Hi, I'm Snoopy 👋

Software engineering student at **[1337](https://1337.ma)**, part of the **[42 Network](https://42.fr)**, in Morocco.

I like working close to the machine: memory, processes, threads, sockets, and the tools that build and run software. At 42 everything is project-based and peer-reviewed, with no lectures. Every 42 project below was built from scratch, against a strict coding standard, and defended in front of other students.

- 🔧 **Focus:** systems programming in C / C++, UNIX, concurrency, networking
- 🐳 **Also into:** DevOps and infrastructure (Docker, Nginx, monitoring, CI)
- 🧩 **Also building:** full-stack web apps in TypeScript, React and Spring Boot
- 🏁 **Latest:** [*Duskwarden*](https://github.com/snoopyzak/duskwarden) (a dark fantasy daily planner for Android, [get the APK](https://github.com/snoopyzak/duskwarden/releases/latest)), [*No-Clip Kitty*](https://github.com/snoopyzak/noclip-kitty) (a cat lost in endless rooms, [play it here](https://snoopyzak.github.io/noclip-kitty/)), [*Grainfall*](https://github.com/snoopyzak/grainfall) (a falling-sand sandbox in C++ that runs in the browser, [play it here](https://snoopyzak.github.io/grainfall/)), [*Buzzline*](https://github.com/snoopyzak/buzzline) (live multiplayer quiz battles in Spring Boot and React) and [*Flowboard*](https://github.com/snoopyzak/flowboard) (real-time collaborative boards)

---

### 🛠️ Tech

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### ⭐ Featured

| Project | What it is | Highlights |
| --- | --- | --- |
| [**Grainfall**](https://github.com/snoopyzak/grainfall) · [▶ play](https://snoopyzak.github.io/grainfall/) | A falling-sand physics sandbox: C++20 running in the browser | 20 elements and their chemistry (lava + water → stone, fire spreading through forests, chain-reacting gunpowder), a cache-friendly cellular automaton at ~1,000 ticks/s, a 55 KB engine build with zero-copy rendering, worlds shared as compressed URLs, tests under ASan/UBSan, deployed on GitHub Pages |
| [**Duskwarden**](https://github.com/snoopyzak/duskwarden) · [⬇ APK](https://github.com/snoopyzak/duskwarden/releases/latest) | A dark fantasy daily planner for Android | Finish tasks to earn XP and climb seven ranks; reminders that ring with the app closed and survive a restart, quick add (`gym 6pm tomorrow !!`), checklists, notes and a focus timer; works offline with no accounts, ads or tracking; MIT |
| [**No-Clip Kitty**](https://github.com/snoopyzak/noclip-kitty) · [▶ play](https://snoopyzak.github.io/noclip-kitty/) | A cat sneaking through five levels of endless rooms, made with Godot 4.8 | Pause the tape and everything stops except the cat; layouts are random every run, enemies hear you, and a bot plays the levels to test them; runs in the browser and on Windows |
| [**Buzzline**](https://github.com/snoopyzak/buzzline) | Live quiz battles: the host is on the big screen, players join from their phones with a PIN | Spring Boot 4 (Java 25) WebSocket game engine with server-timed rounds and reconnects, JWT cookie auth, PostgreSQL + Flyway, React 19 big-screen and phone UIs, Nginx with a strict CSP, Prometheus + Grafana, all in Docker Compose; integration tests play real games over real sockets |
| [**Flowboard**](https://github.com/snoopyzak/flowboard) | Real-time collaborative boards you can share with a link | React 19 + Fastify + WebSockets in TypeScript: live cursors, invite links and QR codes, guest accounts, themes, reactions and confetti; scales horizontally through Postgres `LISTEN/NOTIFY` (two replicas behind Nginx) |
| [**ft_transcendence**](https://github.com/snoopyzak/ft_transcendence) | *Rent Right*, a property rental platform (team of 5) | 4 Spring Boot microservices (REST and gRPC), React + TypeScript, PostgreSQL + Flyway, Nginx gateway, Prometheus/Grafana and ELK, Docker Compose, CI. **My role:** Product Owner, database schema and migrations for every service, monitoring and status page |
| [**webserv**](https://github.com/snoopyzak/webserv) | An HTTP/1.1 server in C++98 (team of 3) | non-blocking `epoll` event loop, CGI with timeouts, multipart and chunked uploads, sessions, Nginx-style config |

### 📂 More projects

**Systems & UNIX**

| Project | What it is | Highlights |
| --- | --- | --- |
| [**minishell**](https://github.com/snoopyzak/minishell) | A bash-like shell (team of 2) | tokenizer and parser, pipes, redirections, heredocs, `$VAR` expansion, signals, built-ins |
| [**philosophers**](https://github.com/snoopyzak/philosophers) | The dining philosophers problem | POSIX threads, mutexes, deadlock avoidance, no races under ThreadSanitizer |
| [**minitalk**](https://github.com/snoopyzak/minitalk) | Inter-process messaging | data sent bit by bit using only `SIGUSR1` / `SIGUSR2` |

**Algorithms & graphics**

| Project | What it is | Highlights |
| --- | --- | --- |
| [**push_swap**](https://github.com/snoopyzak/push_swap) | Sorting with two stacks | chunk-based algorithm, ~580 ops for 100 numbers and ~5100 for 500 |
| [**fract-ol**](https://github.com/snoopyzak/fract-ol) | Fractal explorer | Mandelbrot, Julia and Burning Ship, zoom at the cursor, MiniLibX |

**C++**

| Project | What it is | Highlights |
| --- | --- | --- |
| [**cpp-modules**](https://github.com/snoopyzak/cpp-modules) | The ten C++98 modules | OOP, polymorphism, exceptions, casts, templates, STL, Ford–Johnson sort |

**Foundations**

| Project | What it is |
| --- | --- |
| [**Libft**](https://github.com/snoopyzak/Libft) | My own C standard library, reused in every later project |
| [**ft_printf**](https://github.com/snoopyzak/ft_printf) | `printf` from scratch with variadic arguments |
| [**get_next_line**](https://github.com/snoopyzak/get_next_line) | Buffered line reader that handles many file descriptors at once |

**Other side projects**

| Project | What it is |
| --- | --- |
| [**EmberDB**](https://github.com/snoopyzak/emberdb) | A Redis-compatible in-memory database in C++20: `epoll` server speaking RESP, append-only persistence, pub/sub, transactions |
| [**Conveyor**](https://github.com/snoopyzak/conveyor) | A PostgreSQL-backed background job queue with retries, cron schedules and a live dashboard |

---

### 📫 Reach me

[![LinkedIn](https://img.shields.io/badge/Snoopy-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/)
[![X](https://img.shields.io/badge/@snoopyzak-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/snoopyzak)
[![GitHub](https://img.shields.io/badge/@snoopyzak-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/snoopyzak)
