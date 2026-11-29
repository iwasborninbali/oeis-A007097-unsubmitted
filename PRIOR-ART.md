# Prior art and credit

On 2026-11-13, `https://oeis.org/search?q=id:A007097&fmt=text` returned one entry with Ordowski's 2015 conjecture. The reviewed answer cites Mario Cipolla (1902), *La determinazione asintotica dell’n-esimo numero primo*, Rendiconti dell'Accademia delle Scienze Fisiche e Matematiche di Napoli, series 3, 8, 132–166, for the nth-prime expansion, and Christian Axler, *New estimates for the nth prime number*, arXiv:1706.03651 (2017), for a modern presentation. It reports that a 2020 MathOverflow argument was explicitly withdrawn. It describes Pierre Dusart, *Estimates of Some Functions Over Primes without R.H.*, arXiv:1002.0442 (2010), as providing nth-prime estimates; Robert G. Batchko, *A prime fractal and global quasi-self-similar structure in the distribution of prime-indexed primes*, arXiv:1405.2900 (2014), as concerning iterated prime-indexed sequences; and Dominique Manchon, *Une remarque sur l'arborification de Matula*, arXiv:2602.03150 (2026), as concerning Matula arborification. These descriptions follow the reviewed answer and the papers were not independently re-read here. Priority for the deduction has not been established exhaustively.

## Search of 15 November 2026 (independent agent, `verification/agent-2026-11-15/REPORT.md`)

Ordowski's conjecture (A007097, 26 Mar 2015) is still stated as a conjecture in the entry. MathOverflow question 357765
(17 Apr 2020) asks for its proof or disproof; no resolution was posted there. Axler (JIS 22, 2019, Article 19.4.2;
arXiv:1706.03651) and Cipolla's expansion supply the analytic input; Broughan and Barnett (JIS 12, 2009) treat
prime-indexed primes but not this product. No earlier proof or disproof was found on OEIS, arXiv, MathOverflow, Math
Stack Exchange or through web-indexed zbMATH queries; the search is not exhaustive.


## Search of 29 November 2026 (the guide, before submission)

- OEIS: `https://oeis.org/search?q=id:A007097&fmt=text`, revision #212 of 7 Feb 2026: the conjecture of 26 Mar 2015 is
  still there as a conjecture; no comment or link about a proof or disproof.
- MathOverflow 357765 (read through the Stack Exchange API): no answer; last activity 10 Feb 2021; the comments of
  9 and 10 Dec 2020 record that the earlier disproof claim was wrong and that the note "disproved" was removed from the
  OEIS entry.
- Stack Exchange API searches for "A007097", "Ordowski conjecture", "primeth recurrence" on Mathematics and on
  MathOverflow: one more question about the sequence, Mathematics 4119019 (27 Apr 2021, growth rate of a(n) by a
  numerical fit); it does not touch the product of logarithms. Nothing else on the conjecture.
- arXiv API, `all:"primeth recurrence" OR all:A007097`: no result (the API searches titles and abstracts only).
- Not searched: MathSciNet, zbMATH. The search is not exhaustive.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

**Claim sheet.** Ordowski's conjecture of 26 Mar 2015 in A007097 is false: with P(n) = log a(1) ... log a(n),
P(n) = C a(n) log log a(n) (1 + O(1/log a(n))), C > 0. Fingerprints: P(n)/a(n) = 0.3255, 0.5123, 0.5686, 0.6186 at
n = 5, 8, 9, 10. Sentinels (withheld from the agent): MathOverflow 357765, Mathematics Stack Exchange 4119019, the
n-th prime expansion (Cipolla; Axler, arXiv:1706.03651), the literature on prime-indexed primes.

**Passes.** (1) A ChatGPT agent, blind brief: `prior-art/2026-11-29-chatgpt/` (`TASK.md`, `REPORT.md` verbatim,
`IDENTIFIERS.md`: 56 identifiers, 52 resolve; the four that do not are three pages that refuse scripts and a history
page). It found the sentinels (its F3, F15, F5, F16) and two things we did not have (below). (2) The guide: 16
queries on the open indexes, `prior-art/2026-11-29-guide/search-log.md`; they list the two questions we knew and
nothing else that bears on the product.

**Findings resolved by the guide** (each opened and read on 29 Nov 2026):

| Work | Place | What it says | First public |
|---|---|---|---|
| Aphelli, answer 3941807 to Mathematics Stack Exchange question 3941664 (read through the Stack Exchange API) | the whole answer | a(n+1) = 2 prod(1 + delta_k) prod log a(k), the first product diverges, and a(n+1) = 2 P(n) (log a(n+1)/log a(1))^(1+o(1)). This settles a shifted form of the conjecture and leaves the original one undecided: P(n)/a(n) = (log a(n))^(o(1)) | 9 Dec 2020 |
| Left to Solve, problem `oeis-a007097` (lefttosolve.com/p/oeis-a007097; pull request 20378 of `lefttosolve2/open-math-agents`, by the GitHub user marcusbuffett with an AI agent) | the problem page; the pull request's dates from the GitHub API | "Open problem refuted, checked by Lean": the ratio P(n)/a(n) cannot tend to 1, because each step multiplies it by at least 1 + 1/(16 log a(n+1)). The refutation only; no asymptotic | created 28 Nov 2026 04:55 UTC, merged 10:19 UTC |
| This repository (`proof.md`) | first commit | the refutation and the asymptotic with the log log factor | repository public since 12 Nov 2026 21:44 UTC; `proof.md` committed 12 Nov 21:27 UTC |

Reported by the agent and not opened by the guide (reports): B. Żmija, A note on primes with prime indices,
arXiv:1909.12139, and P. Miska, J. T. Tóth and B. Żmija, arXiv:1908.10421 (asymptotics and distribution of
iterated prime-indexed primes; the identifiers resolve to these titles); Alexandrov's "Eratosthenes progressions"
(arXiv:math/9811096, math/0204167); the Matula-number literature; Sousselier's "hyperprimes". None is reported to
treat the product of logarithms.

**Verdict: `partly-known`.**
- The refutation: found by us first (public 12-13 Nov 2026) and independently, two weeks later, by an AI agent on the
  Left to Solve platform, whose proof is checked by Lean. Its page says "I found no earlier refutation"; it did not
  know of this repository. Neither is in the OEIS.
- Earlier human work on the same product: Aphelli (2020), which stops one logarithmic factor short of deciding it.
  Our write-up must cite it; before this search it did not.
- The asymptotic P(n) ~ C a(n) log log a(n): `not-found` in the sources and queries listed, as of 29 Nov 2026.

**What follows.** The link to this repository is still worth submitting (the entry still says "Conjecture", and the
asymptotic is not elsewhere), after `proof.md` and the README credit Aphelli's answer and name the independent
Lean-checked refutation. The entry's draft is re-read on the day (LITERATURE-SEARCH.md 9): the platform's people may
submit their own link.

**Limits.** Google Scholar, Semantic Scholar and MathSciNet were not reached by either pass. The agent could not
open oeis.org directly and read the entry from the `oeis/oeisdata` mirror; the guide read the live entry this morning
(revision #212). The Lean proof was not compiled or audited by us.
