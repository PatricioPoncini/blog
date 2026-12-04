---
title: 'Rust fever: A fad or a real shift?'
summary: 'Discord, Cloudflare, Android, Linux, GitHub and now Laravel. A look at the companies that migrated to Rust, the results they got according to their own sources, and what they had to pay for it.'
date: '2026-12-04'
draft: false
tags:
  - Rust
  - Go
  - Performance
  - Backend
  - MemorySafety
---

## Contents
- [The scene: Laravel is now Rust too](#the-scene-laravel-is-now-rust-too)
- [The benchmark detail nobody looks at](#the-benchmark-detail-nobody-looks-at)
- [Who has already migrated](#who-has-already-migrated)
- [Why now](#why-now)
- [What Rust offers that the others don't](#what-rust-offers-that-the-others-dont)
- [What it costs](#what-it-costs)
- [Should you migrate?](#should-you-migrate)
- [Conclusion](#conclusion)

## The scene: Laravel is now Rust too
On December 1, 2026, Taylor Otwell wrote on the official blog: "Today we are releasing the first beta of Laravel Rust". It is not a library or a binding. It is Laravel, the PHP framework, redesigned for Rust and built end to end on Axum and Tokio. The plan is to call it stable after about six to eight weeks of feedback.

Before anyone panics, Laravel PHP is not going away. The announcement makes it clear: Laravel PHP is still fully maintained and supported.

What did make noise was the number that came with the announcement: **1,774 requests per second versus 97 for Laravel PHP**, with the same app on the same instance size. 18 times more.

This topic is close to home. In a previous role I built a rankings and rewards system for an online gaming platform from scratch in Rust, so I know firsthand what Rust offers and also what it costs.

Laravel is not the first. It is the latest in a list that already includes Discord, Cloudflare, Microsoft, Google, the Linux kernel, OpenAI and GitHub. This post is an attempt to separate the hype from the data: What each of them migrated, with what results according to their own sources, and what they paid for it.

Sources: [Introducing Laravel for Rust](https://laravel.com/blog/introducing-laravel-for-rust) · [Laravel Rust and Laravel Cloud for every framework](https://laravel.com/blog/laravel-rust-and-laravel-cloud-for-every-framework)

## The benchmark detail nobody looks at
The 18x is real, but the full [benchmark post](https://laravel.com/blog/laravel-rust-benchmark) is worth reading, because it tells a lot more than that number.

The setup: Each app runs on a Pro 4 GiB Laravel Cloud instance, with MySQL, and a load generator (k6) ramps from 1 to 2,000 requests per second over 20 minutes. Traffic is read-only: 80% goes to the paginated `/api/v1/chirps` list and 20% to the `/api/v1/chirps/:id` detail. The reported number is **the best 10-second window**, not a sustained average.

And the most interesting detail: They did not only compare Rust against PHP. They compared seven frameworks.

| Framework | Language | Req/s (best window) | p99 (ms) | RAM |
|---|---|---|---|---|
| Laravel Rust | Rust | **1,774** | **137** | 179M |
| Rocket | Rust | 1,623 | 213 | 146M |
| Beego | Go | 1,596 | 940 | 159M |
| Laravel Go | Go | 1,294 | 299 | 380M |
| Rails | Ruby | 253 | 283 | 252M |
| Django | Python | 183 | 987 | 147M |
| Laravel PHP | PHP | 97 | 2,707 | 481M |

Look at the table again. Beego, a Go framework, is within 10% of Laravel Rust in throughput. The real jump is not between Rust and Go, it is between **compiled and interpreted languages**. Moving from PHP to any of the top four already multiplies throughput by more than 13.

Where Rust does pull ahead is in tail latency (p99 of 137 ms versus 299 for Laravel Go) and in resource usage under normal load. At a sustained 50 requests per second, Laravel Rust uses **4.2% CPU**, Laravel Go 7.2% and Laravel PHP 52.4%.

Keep that table in mind, it comes back later.

## Who has already migrated
Every one of these cases is told by the companies themselves. One thing usually gets lost in the news: Almost none of them "moved everything to Rust". They rewrote **one specific component** where the previous language was hurting them.

### Discord (2020): Go's garbage collector
The case that started the conversation. In [Why Discord is switching from Go to Rust](https://discord.com/blog/why-discord-is-switching-from-go-to-rust), Jesse Howarth tells the story of the Read States service, the one that tracks which messages you have read in each channel.

The service was on Go 1.9.2 and had latency spikes every two minutes. The cause: Go forces a garbage collection at least every 2 minutes, even when it is not needed, and that GC had to scan a huge LRU cache. They tried Go 1.8, 1.9 and 1.10 with no improvement.

They rewrote it in Rust and, according to the post, latency, CPU and memory were all better in the Rust version. They were also able to grow the cache to 8 million Read States, something that made the problem worse in Go.

### Cloudflare (2022): Goodbye NGINX
Cloudflare replaced its NGINX-based proxy (written in C, extended with Lua) with Pingora, written in Rust. In [How we built Pingora](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/) they share the numbers:

- Pingora uses about 70% less CPU and 67% less memory than the previous service, under the same traffic load.
- It opens a third as many new connections per second as the previous service.
- For one large customer, connection reuse went from 87.1% to 99.92%, that is, 160 times fewer new connections to their origin.
- It serves over a trillion requests a day.

Careful with the quick reading. Cloudflare attributes the savings to several factors. One is that the Rust code runs more efficiently than the old Lua. Another is that the new architecture shares connections across threads, which NGINX's worker model did not allow. The language helps, but it is not the only reason.

And why Rust and not C? According to Cloudflare, because Rust can do what C does, but in a memory-safe way and without giving up performance.

### Microsoft: From "no more C/C++" to "it's a research project"
Microsoft is the best example of how announcements and reality get mixed up.

- **September 2022.** Mark Russinovich, Azure CTO, posted that it was time to stop starting new projects in C/C++ and use Rust wherever a language without a garbage collector is needed ([The Register](https://www.theregister.com/2022/09/20/rust_microsoft_c/)).
- **April 2023.** At BlueHat IL they explained that the Win32 GDI graphics interface was being ported to Rust, with 36,000 lines so far and behind a feature flag. DWriteCore, the font engine, had about 152,000 lines of Rust ([The Register](https://www.theregister.com/2023/04/27/microsoft_windows_rust/)).
- **December 2025.** Galen Hunt, Distinguished Engineer, wrote on LinkedIn that his goal was to eliminate every line of C and C++ from Microsoft by 2030, aiming for "1 engineer, 1 month, 1 million lines of code" with AI. Days later he edited the post to clarify that Windows is **not** being rewritten in Rust with AI, and that his team's work is a research project ([The Register](https://www.theregister.com/2025/12/24/microsoft_rust_codebase_migration), [InfoWorld](https://www.infoworld.com/article/4111553/microsoft-is-not-rewriting-windows-in-rust.html)).

### OpenAI Codex CLI (2025): A binary without Node
In June 2025 OpenAI announced it was rewriting Codex CLI, its terminal coding agent, which was built on React, TypeScript and Node. The reasons, according to [InfoQ](https://www.infoq.com/news/2025/06/codex-cli-rust-native-rewrite):

- Zero-dependency install. The previous version required Node v22+, which was a blocker for many users.
- Native security bindings. They already used Rust for sandboxing on Linux.
- No runtime garbage collection, which means lower memory usage.
- An extensible protocol so extensions can be written in other languages.

Notice that performance is not the first reason. The first one is **distribution**, shipping a single binary that works without installing anything else.

### Android (2025): The metric that matters
If one data point explains why governments and large companies are moving, it is this one. In [Rust in Android: move fast and fix things](https://blog.google/security/rust-in-android-move-fast-fix-things/) (November 13, 2025), Jeff Vander Stoep reports:

- Memory safety vulnerabilities fell below **20% of all** Android vulnerabilities for the first time.
- In C/C++ the historical density is close to 1,000 memory safety vulnerabilities per million lines. For Rust they estimate **0.2 per million**, more than 1000 times fewer. The estimate comes from about 5 million lines of Rust and a single near-miss caught before release.
- For medium and large changes, Rust's rollback rate is **about 4 times lower** than C++.
- Rust changes spend **25% less time in code review** and need 20% fewer revisions.

The last two points surprised me the most. Rust is not only safer, it also makes the team **move faster**. It contradicts the idea that safety always costs speed.

### The Linux kernel (2025): No longer an experiment
Rust entered the kernel as an experiment. In December 2025, at the Maintainers Summit, that experiment was declared over. [LWN](https://lwn.net/Articles/1049831/) summed it up by saying that Rust in the kernel is no longer experimental, that it is now a core part of the kernel and is here to stay. Miguel Ojeda sent the "rust: conclude the Rust experiment" patch.

### GitHub Copilot (2026): 800,000 lines written by agents
The most recent case and, to me, the most revealing. In [Migrating the GitHub Copilot runtime to Rust, using Copilot](https://github.blog/ai-and-ml/migrating-the-github-copilot-runtime-to-rust-using-copilot/) (September 2026), GitHub explains how it rewrote the Copilot agent runtime, previously TypeScript on Node.js, into more than 800,000 lines of production Rust across 128 pull requests. And the striking part is that AI agents wrote most of the code.

The results, from their SDK benchmark against a local stub server (it measures runtime overhead, not model latency):

| Scenario | TypeScript | Rust (out-of-process) | Rust (in-process) |
|---|---|---|---|
| Client + session + one turn | 5.25 s | 1.33 s | 292 ms |
| 10 concurrent clients | 12.34 s | 4.18 s | 742 ms |
| Lifecycles per second | 7.55 | 57.45 | 120.0 |
| Peak memory (10 clients) | 1,383 MB | 247 MB | 126 MB |

And something they point out themselves, worth keeping in mind: This is not a claim that every large TypeScript program should become Rust.

## Why now
Rust has been around since 2015. Why is the wave happening now? Several forces are pushing in the same direction.

**1. Memory safety, now with government pressure.** The Android data shows the size of the problem. In C and C++, memory handling errors (buffer overflows, use-after-free) made up more than 20% of vulnerabilities, and Rust cuts them by three orders of magnitude. The US CISA, in its [Product Security Bad Practices](https://www.cisa.gov/resources-tools/resources/product-security-bad-practices) guidance, recommends that software manufacturers publish a memory safety roadmap by the end of 2025. It is not a law, but when a cybersecurity agency sets a date, customers start asking ([memory safe roadmaps guide](https://www.cisa.gov/case-memory-safe-roadmaps)).

**2. No garbage collector, no pauses.** That is Discord's problem. A GC works fine until you have a huge in-memory structure and a latency budget to protect.

**3. The infrastructure bill.** 70% less CPU at Cloudflare, 4.2% versus 52.4% at Laravel, 126 MB versus 1,383 MB at GitHub. At scale, that is money.

**4. Distribution.** A static binary, no runtime, no "install Node 22 first". That is what Codex was after.

**5. AI agents lowered the cost of rewriting.** This is the new factor. Rewriting a large system in another language used to be a multi-year project almost nobody could justify. GitHub did it with agents writing most of the code, and Microsoft's goal is literally "one engineer, one month, one million lines". On top of that, the Rust compiler is strict. If the agent writes something unsafe, it does not compile, and that immediate feedback is exactly what an agent needs to correct itself. I already wrote about tools being redesigned for agents in the [tgrep](/en/blog/tgrep) post.

**6. Maturity.** When Linux and Android run it in production, it stops being a bet. In the [2025 State of Rust Survey](https://blog.rust-lang.org/2026/03/02/2025-State-Of-Rust-Survey-results), which gathered 7,156 responses in its tenth edition, they also note that the trend of organizations looking to hire more Rust developers is confirmed.

## What Rust offers that the others don't
Rust's promise fits in one sentence: **The performance of C with the safety of a garbage-collected language, but without a garbage collector**. It gets there with three ideas:

- **Ownership:** Every value has a single owner. When the owner goes out of scope, the memory is freed. No manual `free`, no GC.
- **Borrow checker:** You can lend a value, but the compiler checks that there is never a mutable reference and other references to the same data at the same time. That removes use-after-free and data races at compile time.
- **No `null`, no exceptions:** A missing value is an `Option` and errors are a `Result`. The compiler forces you to handle both cases (or to say explicitly that you don't care, with `unwrap`, which comes back later).

A general comparison:

| | Rust | C / C++ | Go | Java / Kotlin | TypeScript / Node | PHP / Python |
|---|---|---|---|---|---|---|
| **Memory** | Ownership, no GC | Manual | GC | GC | GC | GC / ref counting |
| **Memory safety** | Guaranteed (outside `unsafe`) | No | Yes | Yes | Yes | Yes |
| **Data races** | Compile error | Possible | Possible (runtime detector) | Possible | Single thread by default | Depends on runtime |
| **GC pauses** | No | No | Yes, short | Yes | Yes | Yes |
| **Deploy** | One binary | One binary | One binary | JVM | Node | Interpreter |
| **Learning curve** | High | High | Low | Medium | Low | Low |
| **Compile time** | Slow | Slow | Very fast | Medium | N/A | N/A |

Go shows up as the most direct competitor, and it makes sense. It also compiles to a binary and it is also fast. The difference is in two rows: Go has a GC, and Go does not catch data races at compile time.

## What it costs
Now, the fine print.

### It is hard
The borrow checker is exactly what makes Rust safe, and also what is hardest to learn. In the latest official survey they note that: "Concerns persist about the language becoming more and more complex".

### It compiles slowly
In the same survey, about the main productivity problems, they mention that: "Resource usage (slow compile times and storage usage) is still up there". The Laravel benchmark puts a number on it. A cold build on Laravel Cloud takes a median of **3 minutes and 1 second with Rust, versus 27 seconds with PHP**. You pay that on every deploy and every CI run.

### Go is enough for a lot of cases
Go back to the Laravel table. Beego does 1,596 req/s versus 1,774 for Laravel Rust. If your problem is that PHP, Python or Ruby don't give you the throughput, Go already gives you almost all of the jump, with a much shorter learning curve and much faster builds.

### TypeScript chose Go, and it had reasons
When Microsoft decided to rewrite the TypeScript compiler as native code (I covered it in [TypeScript 7.0](/en/blog/typescript-7)), it did not pick Rust. Ryan Cavanaugh explained it in the [Why Go?](https://github.com/microsoft/typescript-go/discussions/411) discussion:

- It was a **port**, not a rewrite. They approached it as a port that keeps the existing behavior, because they needed the new compiler to behave exactly like the old one.
- Idiomatic Go closely resembles the coding patterns TypeScript already had, so they could translate it file by file.
- The garbage collector was not a problem. According to Cavanaugh, the downsides of a GC are not very relevant in that codebase.

The result was huge anyway. According to [Anders Hejlsberg's announcement](https://devblogs.microsoft.com/typescript/typescript-native-port/), compiling VS Code (1.5 million lines) went from 77.8 s to 7.5 s, 10.4 times faster, with roughly half the memory.

The lesson: Rust forces you to think about memory differently. If your code is already designed around a GC and what you want is to port it without redesigning it, Rust can be the worst option, not the best.

### Memory-safe does not mean bug-free
On November 18, 2025, Cloudflare had what they themselves called their worst outage since 2019, with almost six hours of failures, from 11:20 to 17:06 UTC. The [postmortem](https://blog.cloudflare.com/18-november-2025-outage/) describes the chain:

1. A permissions change on a ClickHouse database made a query return duplicate rows.
2. The features file used by the bot detection system doubled in size.
3. The proxy, written in Rust, had a limit of 200 features (they used about 60). The new file exceeded it.
4. The code returned an error, and that error was handled with `unwrap`. The result was this panic: `thread fl2_worker_thread panicked: called Result::unwrap() on an Err value`.

Rust did exactly what it promised. The `Result` forced a decision about what to do with the error, and the decision was `unwrap`, which crashes the program (panic) on an error. Rust eliminates a whole category of bugs, the memory ones. Logic bugs are still yours.

### Rewriting has its own cost
While you rewrite you are not shipping features, and every undocumented behavior of the old system is a regression waiting to happen. AI agents make writing the code cheaper, but not the work of verifying that the new system does the same as the old one.

## Should you migrate?
Looking at the cases, a pattern repeats. Rust makes sense when:

- **The GC really hurts**, with measurable p99 latency spikes from GC pauses (Discord).
- **Infrastructure is a significant cost** and one service accounts for most of it (Cloudflare, GitHub).
- **The code is security-critical**, such as parsers, networking, sandboxes or operating systems (Android, Linux).
- **You ship a binary** to users who should not have to install a runtime (Codex).

And it probably doesn't when:

- Your service is a CRUD that spends most of its time waiting on the database.
- What you need is a faithful port of a system designed around a GC (TypeScript).
- Your team has no time to learn, and Go already solves 90% of the problem.

And if it does, nobody migrated everything at once. The intermediate options are the ones the successful cases used:

- **Rewrite a single service**, the hottest one (Discord with Read States).
- **Write only new code in Rust** and let the old code age out (Android's strategy, and what Russinovich asked for in 2022).
- **Replace one infrastructure component** without touching the rest (Cloudflare with the proxy).

## Conclusion
Rust fever is neither a fad nor a religion. It is the sum of three things that happened at the same time: The pressure to eliminate memory bugs, the cost of infrastructure, and AI agents that made rewriting stop being a multi-year project.

But the same data that explains the wave also puts it in perspective. In the Laravel benchmark, Go is within 10% of Rust. TypeScript, one of the biggest ports of recent years, chose Go on purpose. And Cloudflare went down because of an `unwrap` in perfectly memory-safe Rust code.

The useful question is not "why not Rust?", but **"what problem do I have?"**. If it is the GC, memory safety or the cloud bill, Rust is probably the best answer available today. If it is something else, the jump you need might be much smaller.

**Thanks for reading, see you in the next one!** 👋
