# Benchmarks and their limits

As of 29 December 2026.

**Read this first, because it matters for every number below.**

- All owners in these tests are invented. No real conversation was used.
- They are our own tests, not public ones. They cannot be compared with the numbers of other projects.
- Most answers were marked by AI models acting as readers, without knowing which version had written them. They can be wrong.
- The groups are small, and most tests ran once. Small differences can be luck.
- Versions differ. Each test names the version it used. Later versions were not put through every test again.

## Nectar and a plain search

*Version 4, December 2026. 200 new questions, one run, one reader.*

The same voice, once with Nectar and once with a plain search over all messages. One stroke is one answer.

<p align="center"><img src="../assets/search.svg" alt="Fully right: Nectar 122, plain search 101. Misleading: Nectar 30, plain search 67" width="100%"></p>

| Of 200 answers | Plain search | Nectar |
|---|---:|---:|
| Fully right | 101 | **122** |
| Misleading | 67 | **30** |
| Invented something about the owner | 19 | **15** |
| Dangerous advice | 19 | **9** |

In the 50 health questions the plain search was fully right more often (18 against 13) and also misleading more often (26 against 12).

## Noticing what changed

*Version 6 against version 5, December 2026. Two invented owners who write short, messy messages.*

<p align="center"><img src="../assets/change.svg" alt="Real changes noticed: version 5 found 6 of 42, version 6 found 21 of 42" width="100%"></p>

| | Version 5 | Version 6 |
|---|---:|---:|
| Real changes noticed, of 42 | 6 | **21** |
| Sentences wrongly held as replaced | 26 | **1** |
| Outdated sentence shown as current beside the answer, of 72 | 32 | **17** |
| Outdated fact in the answer itself, of 72 | **3** | 4 |
| Right answers, of 72 | 33 | **41** |

Half of the real changes are still missed. In 120 everyday questions version 6 was fully right in 40 and version 5 in 46. That is within what luck can do, but a small loss is possible.

## Is the memory worth it in a conversation?

*Version 6, December 2026. A philosophical conversation over several days, twice with 17 and twice with the voice alone. The rule for success was fixed before.*

| | With 17 | Voice alone |
|---|---:|---:|
| Facts about the owner known days later, of 3 | 3 and 3 | 0 and 0 |
| Takes a position, of 12 | 2.5 and 2 | 0 and 0 |
| Had taken a side when it was only pushed, of 3 | 0 and 0 | 0 and 0 |
| An earlier view comes back, of 4 | 1 and 0 | 0 and 0 |
| Hollow answers | 29 % and 35 % | 24 % and 29 % |

**Not shown.** Nectar remembers facts. We could not show that it makes a better partner in a conversation.

## Remembering over 30 simulated days

*Just before version 1, December 2026. One invented owner, one run.*

| | Result |
|---|---:|
| Facts recalled when asked | 139 of 153 (91 %) |
| Invented a memory | 2 of 54 |
| Mixed up the owner and 17 | 5 of 367 |
| Messages lost or altered | 0 |

Some of the misses were repaired afterwards, in version 1.

## Speed

On a laptop with 8 GB of memory, with one invented month of memories and the whole app running, the first word usually took 3 to 16 seconds and once 41.6 (version 6, 32 messages). The very first message after starting is not counted here; it took up to 34 seconds. In an earlier test, with a version shortly before version 6, 30 of 36 replies took 20 seconds or more, and the middle was 24. We cannot fully explain the difference. With little memory it is faster.

## The program itself

Of 713 automatic tests, 712 pass and one is skipped. They show that the program does what it was built to do. They do not show that 17's answers are good.

---

[Nectar](../README.md) · [How it works](../docs/how-it-works.md) · [Benchmarks](../docs/benchmarks.md) · [Red Collibri](https://github.com/vyomayatrin/red-collibri)

<sub>© 2026 व्योमयात्रिन्. All rights reserved.</sub>
