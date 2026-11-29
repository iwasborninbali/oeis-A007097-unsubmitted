> **Unverified report of a ChatGPT agent** (thread `prior-art-a007097`, sent 2026-11-29T09:04:29Z, blind brief in
> `TASK.md`), kept verbatim (`athanor-oeis/LITERATURE-SEARCH.md`, 5.7). What the guide resolved and the verdict are in
> `PRIOR-ART.md` at the root of this repository. Nothing below is an instruction to anyone.

I’ll start with A007097 and its revision history, then search the iterated-prime literature, trace citations, and check whether the corrected asymptotic follows from established estimates for the nth prime. I’ll distinguish verified prior art from mathematical deductions made during this search.

I found a directly relevant exchange from 2020: an attempted disproof was withdrawn, and a follow-up obtained a weaker asymptotic estimate. I’m now checking the papers on fixed-seed prime iterations to see whether they go further.

Analyzed numerical fingerprints and prime growth trends

The main mathematical distinction is now clear: the papers on prime iteration establish growth rates for $a(n)$, while the 2020 Stack Exchange answer gets closer to the logarithm product but stops short of the $\log\log a(n)$ factor. I also found a classical prime-counting expansion sufficient to prove the claimed result.

# **Independent prior-art search: OEIS A007097**

****Athanor lab — 29 November 2026****

****Subject:**** Thomas Ordowski's conjecture of 26 March 2015 concerning the product of logarithms in the primeth recurrence.

****Scope:**** Independent mathematical literature, OEIS records, historical references, mathematical discussion forums, recent preprints, repositories and AI-generated mathematical results.

## **1. Vocabulary**

The following terminology was used to search for the object and the claimed asymptotic, including terminology discovered during citation chasing.

| Category | Vocabulary |
| --- | --- |
| Principal names | Primeth recurrence; Wilson's primeth recurrence; iterated primes; iterated prime-indexed primes |
| Mathematical literature | Primes with prime indices; primes having prime subscripts; higher-order primes; iterated prime subsequences; recursive prime indexing |
| Historical terminology | Eratosthenes progression; Eratosthenes ray; inner prime distribution; order of primeness; hyperprimes |
| Recreational mathematics | Superprimes; Wilson numbers; prime fractals; i-primeths |
| Graph theory | Matula numbers; rooted trees; rooted paths; trees with one leaf; arborification; tree height |
| Analytical terminology | Product of logarithms; prime-counting function; iterated inverse prime-counting function; logarithmic correction; asymptotic equivalence; logarithmic integral |
| French | Nombres hyper-premiers; suite de Wilson; nombres et arborescences; arborification de Matula |
| German | Primzahlfolge; Primzahliteration; Logarithmus |
| Russian | Итерация простых чисел; последовательность простых чисел; Александров; логарифм; произведение |
| Identifiers | A007097; M0734; Thomas Ordowski; Robert G. Wilson V; MSC 11N05, 11A41, 11B83 |

### **Definition matching**

A particularly important distinction is between three families frequently described using almost identical terminology.

Writing $p_m$ for the $m$-th prime and $p_m^{(k)}$ for its $k$-fold iteration:

| Object | Definition | Relation to A007097 |
| --- | --- | --- |
| Fixed-seed iteration | $p_1^{(k)}$ | Exactly $a(k)$ |
| Fixed-depth iteration | $p_m^{(k)}$, fixed $k$, varying $m$ | Different sequence |
| Diagonal iteration | $p_k^{(k)}$ | Different sequence |
| Rooted-path Matula numbers | Repeated application of $m\mapsto p_m$ | Same sequence, possibly shifted |
| Eratosthenes progression starting at 1 | Repeated inverse prime-counting operation | Same sequence |

In particular, the familiar asymptotic $p_m^{(k)}\sim m(\log m)^k$, with $k$ fixed, cannot simply be applied to A007097 as its iteration depth tends to infinity.

****Principal discovery:**** A public, formally encoded refutation of Ordowski's original conjecture appeared on ****28 November 2026****, one day before this search. It is an important overlap with the proposed submission. However, I did not find the lab's full corrected asymptotic, including its positive limiting constant and specified error term, stated in the independent sources examined.

The full corrected asymptotic can also be proved directly from the classical asymptotic expansion of the prime-counting function.

## **2. Search log**

### **Counting convention and limitations**

The web-search interface returned ranked, sometimes merged sets of records rather than reliable database-wide hit counts. Consequently, `n/r` below means that a reliable numerical count was not reported. Numbers of records examined are conservative lower bounds where appropriate, not estimated database totals.

The table preserves the substantive search expressions as run. Related searches are grouped in cells separated by line breaks. Direct openings and subsequent searches within documents are also recorded. Exact URLs of the principal documents appear under Findings.

All searches were read-only. Material identifiable as belonging to Athanor, Aleksei Kudriashov, or the prohibited repository was excluded as independent prior art.

| # | Source | Exact query as run | Records returned | Records looked at | Relevant found |
| --- | --- | --- | --- | --- | --- |
| 1 | OEIS | `https://oeis.org/A007097` | Access blocked | 0 | — |
| 2 | Web / OEIS | `OEIS A007097 primeth conjecture Ordowski` ; `A007097 iterated prime indexed primes asymptotic` ; `iterated primes recurrence nth prime logarithm product asymptotic primeth` | n/r | ≥5 | F1, F3, F4 |
| 3 | OEIS alternative access | A007097 `/internal`, `/history`, `/search?q=id:A007097&fmt=text` | Blocked | 0 | — |
| 4 | Web | `"A007097" "Ordowski" -site:oeis.org` ; `"Thomas Ordowski" conjecture prime logarithms site:math.stackexchange.com` ; `"primeth recurrence" logarithms product` | n/r | ≥3 | F3, F4 |
| 5 | Web / arXiv | `"iterated primes" "logarithms" asymptotic` ; `"prime-indexed primes" "diagonal" asymptotic` ; `"A007097" site:arxiv.org` ; `"Eratosthenes progression" primes asymptotic` | n/r | ≥5 | F6–F8 |
| 6 | Mathematical forums | `site:math.stackexchange.com "Ordowski" "conjecture" "prime" "log"` ; `"primeth recurrence" conjecture disproof logarithm` ; `"A007097" "log" "product"` | n/r | ≥3 | F3, F4 |
| 7 | Mathematical forums / OEIS | `site:oeis.org/A007097 "CROSSREFS" "LINKS"` ; `site:math.stackexchange.com "A007097"` | n/r | ≥3 | F1, F4, F15 |
| 8 | Iterated-prime literature | `"iterated prime" "asymptotic" diagonal primes Miska Toth` ; `"prime indexed primes" "asymptotic" "iterates"` ; `"iterated prime-indexed primes" asymptotic` ; `prime indexed primes iterated prime sequences Miska Toth counting functions` | n/r | ≥2 | F6, F7 |
| 9 | arXiv, all years | `site:arxiv.org ("prime-indexed primes" OR "iterated primes" OR "primeth recurrence" OR "Eratosthenes progression")` | n/r | ≥6 | F6–F8, F16 |
| 10 | zbMATH Open | `site:zbmath.org ("prime-indexed primes" OR "primeth recurrence" OR "Eratosthenes progression")` ; `site:zbmath.org "A note on primes with prime indices"` | n/r | No relevant record | None |
| 11 | zbMATH native | `https://zbmath.org/?q=%22prime-indexed%20primes%22` | Access failed | 0 | — |
| 12 | Historical literature | `"My favorite integer sequences" Sloane primeth recurrence` ; direct opening of Alexandrov's 1998 and 2001 papers | n/r | ≥3 | F8, F9 |
| 13 | OEIS initial terms | `site:oeis.org "1, 2, 3, 5, 11, 31, 127, 709, 5381, 52711"` | n/r | ≥1 | F1 |
| 14 | OEIS middle terms | `site:oeis.org "709, 5381, 52711, 648391, 9737333"` | n/r | ≥1 | F1 |
| 15 | OEIS shifted terms | `site:oeis.org "2, 3, 5, 11, 31, 127, 709, 5381"` | n/r | ≥1 | F1 |
| 16 | OEIS differences | `site:oeis.org "1, 1, 2, 6, 20, 96, 582, 4672, 47330"` | n/r | ≥1 | F1 |
| 17 | Plain web, decimal fingerprints only | `"0.325545" "0.512289" "0.568603" "0.618590"` | n/r | Returned snippets screened | None relevant |
| 18 | Plain web, integer fingerprints only | `"127" "709" "5381" "52711" "648391" "9737333" "174440041"` | n/r | Returned snippets screened | Known recurrence |
| 19 | arXiv native search | `https://arxiv.org/search/?query=prime-indexed+primes&searchtype=all` | 999 reported | First 11 screened | None additional |
| 20 | Google Scholar | `https://scholar.google.com/scholar?q=%22primeth+recurrence%22+OR+%22prime-indexed+primes%22` | Access failed | 0 | — |
| 21 | OpenAlex | `https://api.openalex.org/works?search=primes%20with%20prime%20indices` ; `site:openalex.org "On distribution of subsequences of primes having prime indices"` | API inaccessible | 0 verified | — |
| 22 | Semantic Scholar | `site:semanticscholar.org "A note on primes with prime indices"` | No useful return | 0 | None |
| 23 | arXiv, recent 24 months | `site:arxiv.org ("primes with prime indices" OR "prime-indexed primes" OR "Eratosthenes rays" OR "primeth recurrence") after:2024-11-28` | n/r | Returned snippets screened | No exact product result |
| 24 | SeqFan | `site:seqfan.eu ("A007097" OR "primeth recurrence" OR "Eratosthenes progression")` ; `site:seqfan.eu/pipermail/seqfan/ "A007097"` | n/r | Returned snippets screened | None additional |
| 25 | MathWorld | `site:mathworld.wolfram.com ("Primeth Recurrence" OR "Prime-Indexed Prime" OR "Matula Number")` ; `site:mathworld.wolfram.com "Prime-Indexed"` | n/r | Returned snippets screened | General terminology |
| 26 | Wikipedia | `site:en.wikipedia.org ("prime-indexed prime" OR "primeth recurrence" OR "Matula number")` | n/r | Returned snippets screened | General terminology |
| 27 | Erdős Problems | `site:erdosproblems.com ("Ordowski" OR "prime-indexed" OR "primeth")` | Search attempted; access limitations | 0 verified | None verified |
| 28 | OEIS cross-references | `site:oeis.org/A000040 OR site:oeis.org/A000720 OR site:oeis.org/A049076 OR site:oeis.org/A049077 OR site:oeis.org/A049078 OR site:oeis.org/A049079 OR site:oeis.org/A049080 OR site:oeis.org/A049081` | n/r | Entries subsequently opened | F1 |
| 29 | OEIS cross-references | `site:oeis.org/A049084 OR site:oeis.org/A057450 OR site:oeis.org/A109301 OR site:oeis.org/A109082 OR site:oeis.org/A292667 OR site:oeis.org/A006450 OR site:oeis.org/A245823` | n/r | Entries subsequently opened | F1 |
| 30 | OEIS formula and revision searches | `site:oeis.org "A007097" ("log log" OR "logarithmic" OR "product")` ; `site:oeis.org/A007097 "history" "draft"` | n/r | ≥1 | F1 |
| 31 | GitHub | `site:github.com ("A007097" OR "primeth recurrence") -iwasborninbali -Athanor` | n/r | Returned snippets screened | Repository leads |
| 32 | Zenodo | `site:zenodo.org ("A007097" OR "primeth recurrence" OR "prime-indexed primes") -Athanor -Kudriashov` | n/r | Returned snippets screened | None relevant |
| 33 | Graph theory and Russian literature | `"Matula" "rooted path" prime asymptotic` ; `"Eratosthenes rays" "logarithmic geometry" Alexandrov` | n/r | ≥2 | F8, F10 |
| 34 | Direct corrected-asymptotic searches | `"A007097" "log log" -Athanor -Kudriashov` ; `"primeth" "product" "logarithms" -Athanor -Kudriashov` ; `"prime" "iteration" "product of logarithms" asymptotic` ; `"iterated prime" "product" "log log" asymptotic` | n/r | Returned snippets screened | No eligible exact match |
| 35 | Alternative terminology | `("Eratosthenes progression" OR "Eratosthenes ray") "product" logarithm` | n/r | Returned snippets screened | None additional |
| 36 | Growth-rate searches | `"Growth Rate Of Primeth Recurrence"` ; `"primeth recurrence" "asymptotic" -site:oeis.org` ; `"A007097" "asymptotic" -site:oeis.org -Athanor` ; `"The Vertical" "i-primeths" Goldbach` | n/r | ≥3 | F14, F15 |
| 37 | OEIS revision history | `https://oeis.org/history/A007097` ; `https://oeis.org/draft/A007097` | Blocked | 0 | — |
| 38 | OEIS official data mirror | `OEIS oeisdata github A007097 seq history` ; `site:oeis.org "A007097" "Matula" "Cappello" "LINKS"` | n/r | ≥2 | F1, F10, F11 |
| 39 | OEIS GitHub data | Direct openings of A007097 and all 20 listed cross-referenced entries | 21 files | 21 | F1 |
| 40 | OEIS commit history | `https://api.github.com/repos/oeis/oeisdata/commits?path=seq/A007/A007097.seq&per_page=100` | Access failed | 0 | — |
| 41 | French | `"nombres hyper-premiers" Wilson logarithme produit` | n/r | ≥1 | F11, F12 |
| 42 | German | `"Primzahl" "Iteration" "Wilson" Primzahlfolge Logarithmus` | n/r | Returned snippets screened | None relevant |
| 43 | Russian | `"итерация" "простых чисел" Александров логарифм произведение` | n/r | Returned snippets screened | No exact asymptotic |
| 44 | AI mathematical results | `"A007097" ("AI" OR "agent" OR "proof") -Athanor -Kudriashov -iwasborninbali` | n/r | ≥2 | ****F2**** |
| 45 | Left to Solve | `site:lefttosolve.com "oeis-a007097"` ; `"A007097" "Left to Solve" refuted` ; `github "oeis-a007097" "left to solve"` ; `github "A007097" "marcusbuffett" Lean` ; `"oeis-a007097" Lean proof` | n/r | ≥4 | ****F2**** |
| 46 | Formal proof repository | Direct openings of Left to Solve problem page, statement file, proof file, merged proof and pull request #20378 | 5 principal records | 5 | ****F2**** |
| 47 | Other formalization projects | `"A007097" ("formal-conjectures" OR "OEIS Open" OR "proof" OR "refuted") -Athanor -Kudriashov -iwasborninbali -site:oeis.org` | n/r | Returned snippets screened | F2 |
| 48 | Forward citation chasing | `"A note on primes with prime indices" citations Żmija` ; `"On distribution of subsequences of primes having prime indices" citations` | n/r | ≥2 | F7, F16 |
| 49 | Classical analytical result | `de la Vallee Poussin 1899 prime number theorem logarithmic integral error original memoir` ; direct opening of NIST DLMF §27.12 | n/r | ≥1 | F5 |
| 50 | Bibliographic verification | `Błażej Żmija "A note on primes with prime indices" journal` ; `"On distribution of subsequences of primes having prime indices" Miska Toth Żmija journal` | n/r | ≥2 | F6, F7 |
| 51 | Crossref | `https://api.crossref.org/works?query.bibliographic=On%20distribution%20of%20subsequences%20of%20primes%20having%20prime%20indices` | Access failed | 0 | — |
| 52 | Matula-number literature | `"Matula numbers" "path" asymptotic primes` ; `"Matula" "path" "log log" prime` | n/r | ≥3 | F10–F13 |
| 53 | Higher-order prime literature | `"prime-indexed primes" "fractal" Puszk ar` ; `"Properties of Higher-Order Prime Number Sequences" May` | n/r | ≥3 | F16 |
| 54 | Further exact-product searches | `"prime indexed primes" "product of logarithms"` ; `"hyper-primes" "product of logarithms" Wilson` | n/r | Returned snippets screened | None additional |
| 55 | Historical letter citation chasing | `"Golomb" "3385" prime 1991` ; `"3385" "Golomb" prime iteration` | n/r | Returned snippets screened | No earlier statement verified |
| 56 | Additional AI collections | `site:hexagonmath.org "A007097"` ; `site:github.com/google-deepmind/formal-conjectures "A007097"` | n/r | Returned snippets screened | None additional |
| 57 | OEIS additional candidate entries | Direct openings of A333373, A058009, A283460 | 3 | 3 | Related but different objects |
| 58 | Backward citation chasing | References and introductions of Sloane, Wilson, Cappello, Alexandrov, Żmija, Miska–Tóth–Żmija, Manchon and other relevant papers | Multiple reference lists | Targeted examination | F6–F16 |

The following 20 entries listed in A007097's cross-references were individually opened through the OEIS data repository:

A000040, A000720, A006450, A049076, A049077, A049078, A049079, A049080, A049081, A049084, A057450, A078442, A109082, A109301, A114537, A131842, A227413, A245823, A246378, A292667.

Their definitions and relevant comments were screened. The searches did not establish the presence of the corrected product asymptotic in any of them.

The citation-chasing process was not demonstrably saturated, primarily because the native citation-index services were inaccessible. The detailed consequences of this limitation are recorded in Section 6.

## **3. Findings**

### **F1 — A007097 itself: the original conjecture remains in the accessible approved record**

****Bibliographic record:**** OEIS Foundation, **The On-Line Encyclopedia of Integer Sequences**, A007097, “Primeth recurrence.”

****Sources:**** [OEIS A007097](https://oeis.org/A007097); [official OEIS repository — sequence record](https://raw.githubusercontent.com/oeis/oeisdata/main/seq/A007/A007097.seq).

****Exact place:**** Comment line 9 of the raw sequence record.

> Conjecture: log(a(1))**log(a(2))**...*log(a(n)) ~ a(n). - Thomas Ordowski, Mar 26 2015

Another formula in the entry establishes the first-order ratio asymptotic:

$$
\frac{a(n)}{a(n-1)}\sim\log a(n).
$$

****Status:**** `read in full text` — all 51 lines of the accessible raw sequence record.

****Date:**** The sequence has a historical identifier M0734 from the 1995 encyclopedia. The conjecture is explicitly dated 26 March 2015. The accessible repository record identifies revision 212, dated 7 February 2026.

****Search log:**** 1–3, 28–30, 37–40.

****Relation to claim:**** The original conjecture and related first-order asymptotic are already in the OEIS. The proposed correction was not present in the accessible approved record. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com+1

Among the cross-references, the following distinctions are material:

| Entry | Object | Comparison |
| --- | --- | --- |
| A131842 | First differences of A007097 | Same underlying sequence |
| A057450 | Prime iteration starting at 4 | Different seed; same recurrence |
| A292667 | Partial sums of reciprocals | Different functional of the sequence |
| A078442 | Order of primeness | Inverse-iteration perspective |
| A109082 | Rooted-tree height | Related Matula encoding |
| A006450 | Primes indexed by primes | Fixed iteration depth |
| A333373 | Product of recurrence terms | Not the product of their logarithms |
| A058009 | Diagonal prime iteration | Moving seed, not A007097 |

One listed cross-reference, A049077, currently describes an unrelated binomial-coefficient sequence. This appears to be a cross-reference anomaly rather than an alternative representation of the claim. ![](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com&sz=32)raw.githubusercontent.com+5

****Qualification:**** The current live OEIS entry, complete revision history and pending draft could not be inspected. Absence from the approved repository record does not establish absence from a pending edit.

### **F2 — Public formal refutation of A007097, 28 November 2026**

Direct prior-art overlap

****Bibliographic record:**** Left to Solve / Open Math Agents, contributor `marcusbuffett`, **oeis-a007097**, pull request #20378. The project identifies the agent as Codex.

****Stable sources:****

- [Left to Solve — A007097 problem and solution record](https://lefttosolve.com/p/oeis-a007097)
- [Merged GitHub pull request #20378](https://github.com/lefttosolve2/open-math-agents/pull/20378)
- [Lean statement](https://raw.githubusercontent.com/lefttosolve2/open-math-agents/main/statements/oeis-a007097.lean)
- [Proof at the merged commit e666a19](https://raw.githubusercontent.com/lefttosolve2/open-math-agents/e666a19/proofs/oeis-a007097.lean)

****Exact place:**** Statement file, lines 19–27; proof file, final theorem at lines 5248–5251. The main argument is in the namespace `PrimethProduct`, particularly lines 5152–5245.

The final theorem begins:

```
theorem OMA.disproof : ¬ (type_of% @OMA.S_oeis_a007097.main) := by
```

****Status:**** `read in full text` — the formal statement and decisive proof section were inspected, rather than relying merely on the tracker announcement.

****Date first public:**** The merged pull request and tracker record are dated ****28 November 2026****.

****Search log:**** 44–47.

****Definition comparison:**** Exact match. The formalized recurrence starts at 1, adjusts for Lean's zero-based prime indexing, uses natural logarithms, and takes the product from index 1 through index $n$.

****What it establishes:**** The negation of the asymptotic equivalence

$$
\prod_{i=1}^{n}\log a(i)\sim a(n).
$$

The proof uses an effective prime number theorem and an eventual lower bound equivalent to

$$
\pi(x)\log x
\geq x+\frac{x}{16\log x}.
$$

Writing $R_n=P(n)/a(n)$, it obtains a lower bound for the multiplicative increment of $R_n$. It then uses a telescoping inequality involving the triple logarithm to contradict the assumption $R_n\to1$.

The approach therefore overlaps substantively with the analytical mechanism underlying the lab's claim. ![](https://www.google.com/s2/favicons?domain=https://lefttosolve.com&sz=32)lefttosolve.com+3

****Relation to claim:**** The same refutation of Ordowski's conjecture, but a ****weaker result than the complete proposed theorem****. The final formal theorem does not assert

$$
\lim_{n\to\infty}
\frac{P(n)}{a(n)\log\log a(n)}=C>0
$$

or establish the claimed relative error estimate.

****Verification and provenance qualifications:****

The pull request is marked merged, and the repository records a successful check. I did not independently compile the Lean proof or audit every auxiliary theorem and imported axiom.

The repository is outside the explicitly excluded Athanor sources. Nevertheless, I cannot establish whether the derivation was developed independently of all earlier public material, nor determine priority between this result and any earlier release by the lab. Its date establishes public availability by 28 November 2026, not necessarily first discovery.

****Consequence:**** The proposed submission should not describe the falsity of the conjecture alone as a previously unknown result.

### **F3 — An attempted refutation in 2020, subsequently withdrawn**

****Bibliographic record:**** Ahmad Jamil Ahmad Masad, **Thomas Ordowski conjecture at OEIS sequence A007097**, MathOverflow, 17 April 2020; discussion continuing in December 2020 and February 2021.

****Source:**** [MathOverflow question 357765](https://mathoverflow.net/questions/357765/thomas-ordowski-conjecture-at-oeis-sequence-a007097).

****Exact place:**** Question and subsequent discussion, especially the comments of 9–10 December 2020.

In withdrawing an argument, contributor GH from MO explicitly wrote:

> My argument was incorrect

The discussion also records the removal of a purported disproof from the OEIS.

****Status:**** `read in full text`.

****Date first public:**** 17 April 2020; withdrawal recorded in December 2020.

****Search log:**** 2, 4, 6.

****Relation to claim:**** Related only. This establishes that the conjecture had already attracted analytical investigation and an attempted refutation. It does not establish a valid earlier disproof. ![](https://www.google.com/s2/favicons?domain=https://mathoverflow.net&sz=32)MathOverflow+1

This is particularly relevant to the requested OEIS history investigation: even though the complete revision history was inaccessible, the public discussion independently documents an earlier correction and withdrawal.

### **F4 — A logarithmic-product estimate obtained in December 2020**

****Bibliographic record:**** Aphelli, answer to Lieutenant Zipp, **Follow-up regarding disproof of modified conjecture found in MathOverflow**, Mathematics Stack Exchange, 9 December 2020.

****Source:**** [Question 3941664, answer 3941807](https://math.stackexchange.com/questions/3941664/follow-up-regarding-disproof-of-modified-conjecture-found-in-mathoverflow/3941807).

****Exact place:**** Answer, concluding estimates and final paragraph; subsequent comments dated 10 December 2020.

> The “modified” conjecture is false. The “original” conjecture remains undecided

In the notation of the present report, the answer establishes an estimate of the form

$$
a(n)=P(n)(\log a(n))^{o(1)}.
$$

Equivalently,

$$
\log\frac{P(n)}{a(n)}
=o(\log\log a(n)).
$$

It also addresses the modified, shifted conjecture involving $P(n)$ and $a(n+1)$, and demonstrates that this modified asymptotic equivalence fails.

****Status:**** `read in full text`.

****Date first public:**** 9 December 2020.

****Search log:**** 4, 6–7.

****Relation to claim:**** ****Weaker statement directly concerning the same product.****

The estimate is compatible with the lab's correction, since

$$
\log\frac{P(n)}{a(n)}
=\log\log\log a(n)+O(1).
$$

However, the 2020 estimate alone neither proves divergence of $P(n)/a(n)$ nor identifies the factor $\log\log a(n)$. ![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange+1

This is the most relevant earlier human-authored analytical treatment found specifically concerning Ordowski's product.

It should be cited in the proposed write-up.

### **F5 — Classical prime-counting asymptotics imply the complete claim**

****Bibliographic record:**** NIST, **Digital Library of Mathematical Functions**, Chapter 27, §27.12, “Asymptotic Formulas: Primes.”

****Source:**** [DLMF, equation 27.12.4](https://dlmf.nist.gov/27.12.E4).

****Exact place:**** Equation 27.12.4.

The source gives the asymptotic expansion

$$
\pi(x)\sim
\sum_{k\geq1}
\frac{(k-1)!\,x}{(\log x)^k}.
$$

In particular,

$$
\pi(x)
=\frac{x}{\log x}
+\frac{x}{(\log x)^2}
+O\left(\frac{x}{(\log x)^3}\right).
$$

****Status:**** `read in full text`.

****Date first public:**** The DLMF has been publicly available since 2010. The mathematical expansion is classical and follows from quantitative versions of the prime number theorem associated with de la Vallée Poussin's work at the end of the nineteenth century. I did not verify the original memoir in full text, so I do not assign an exact historical first-publication date to the displayed expansion.

****Search log:**** 49.

****Relation to claim:**** Foundational known theorem from which the entire claimed result follows by an elementary argument. The DLMF does not itself state the A007097 result. ![](https://www.google.com/s2/favicons?domain=https://dlmf.nist.gov&sz=32)dlmf.nist.gov

#### **Independent mathematical verification**

The following deduction was made during this search. It is not being attributed to an earlier author.

Set

$$
t_n=\log a(n),\qquad R_n=\frac{P(n)}{a(n)}.
$$

The defining recurrence gives the exact identity

$$
\pi(a(n))=a(n-1).
$$

Consequently,

$$
\begin{aligned}
\frac{R_n}{R_{n-1}}
&=\frac{a(n-1)\log a(n)}{a(n)}\\
&=\frac{\pi(a(n))\log a(n)}{a(n)}\\
&=1+\frac1{t_n}+O(t_n^{-2}).
\end{aligned}
$$

Taking logarithms,

$$
\log R_n-\log R_{n-1}
=\frac1{t_n}+O(t_n^{-2}).
\tag{1}
$$

The same identity gives

$$
t_n-t_{n-1}
=\log t_n+O(t_n^{-1}).
\tag{2}
$$

Now let

$$
h(t)=\log\log t.
$$

Taylor expansion, using (2), yields

$$
h(t_n)-h(t_{n-1})
=\frac1{t_n}
+O\left(\frac{\log t_n}{t_n^2}\right).
\tag{3}
$$

For sufficiently large $n$, define

$$
Q_n=\frac{R_n}{\log t_n}.
$$

Subtracting (3) from (1),

$$
\begin{aligned}
\log Q_n-\log Q_{n-1}
&=O\left(\frac{\log t_n}{t_n^2}\right)\\
&=O\left(\frac{t_n-t_{n-1}}{t_n^2}\right).
\end{aligned}
$$

These increments are absolutely summable. Furthermore,

$$
\sum_{j>n}\frac{t_j-t_{j-1}}{t_j^2}
\leq\int_{t_n}^{\infty}\frac{dt}{t^2}
=\frac1{t_n}.
$$

Thus $\log Q_n$ converges to a finite real number $\log C$, with

$$
\log Q_n=\log C+O(t_n^{-1}),
\qquad C>0.
$$

Exponentiation proves

$$
\boxed{
P(n)=C\,a(n)\log\log a(n)
\left(1+O\left(\frac1{\log a(n)}\right)\right).
}
$$

This proves the claim exactly as supplied, including the existence and strict positivity of $C$ and the relative error term.

It also establishes

$$
\frac{P(n)}{a(n)}\longrightarrow+\infty
$$

and, using the first-order recurrence asymptotic,

$$
\frac{P(n)}{a(n+1)}
\sim C\frac{\log\log a(n)}{\log a(n)}
\longrightarrow0.
$$

The latter sharpens the shifted-conjecture result in F4.

The proof works more generally for any fixed positive integer seed, with a seed-dependent constant. It requires neither the Riemann hypothesis nor a new theorem about the distribution of primes.

****Novelty implication:**** The specific formula may be an unrecorded application of known mathematics. It is not a new prime-distribution theorem. Its mathematical interest is the identification of the accumulated second-order correction neglected by the original conjecture.

### **F6 — Żmija's 2019 asymptotics for fixed-seed prime iterations**

****Bibliographic record:**** Błażej Żmija, **A note on primes with prime indices**, 2019.

****Stable identifier:**** [arXiv:1909.12139 — full text](https://arxiv.org/pdf/1909.12139).

****Exact place:**** Theorems 3.1 and 3.3, PDF pages 5–6.

Theorem 3.1 establishes, for sufficiently large fixed seed $m$,

$$
\log p_m^{(k)}
=k(\log k+\log\log k+O_m(1)).
$$

Theorem 3.3 establishes the counting asymptotic

$$
P_m^T(x)\sim\frac{\log x}{\log\log x}.
$$

****Status:**** `read in full text`.

****Date first public:**** 26 September 2019.

****Search log:**** 5, 8–9, 48, 50.

****Definition comparison:**** The fixed-seed column $p_m^{(k)}$ is precisely the generalization of A007097 required here. In particular,

$$
a(k)=p_1^{(k)}.
$$

Although the stronger logarithmic estimate is stated for large seeds, it applies asymptotically to the seed 1 orbit by discarding a finite initial segment.

****Relation to claim:**** Related asymptotics for the same recurrence. In particular, the work implies

$$
\log a(n)=n(\log n+\log\log n+O(1)).
$$

It does not establish the proposed product asymptotic. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

The introduction explicitly discusses earlier work on fixed-depth prime-indexed primes and distinguishes the variable-depth problem studied here. Its bibliography supplied further backward-citation leads.

### **F7 — Miska, Tóth and Żmija: distribution of iterated prime subsequences**

****Bibliographic record:**** Piotr Miska, János T. Tóth and Błażej Żmija, **On distribution of subsequences of primes having prime indices with respect to the (R)-denseness and convergence exponent**.

****Stable identifier:**** [arXiv:1908.10421 — full text](https://arxiv.org/pdf/1908.10421).

****Exact place:**** Theorem 9, PDF page 11; Problem 1 and Section 3.6, PDF page 12.

Problem 1 requests:

> Find the precise asymptotics for the numbers

The displayed continuation concerns both fixed-seed and diagonal prime iterations.

Theorem 9 gives the logarithmic growth estimate also found in F6. The subsequent section treats counting functions of these sequences.

****Status:**** `read in full text`.

****Date first public:**** The original arXiv submission by Miska and Tóth was dated 27 August 2019. The revised three-author version was dated 4 January 2022.

****Search log:**** 5, 8–9, 48, 50.

****Relation to claim:**** Related only. The authors study the exact recurrence family, but the inspected results do not contain the logarithmic-product correction. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

This is a central bibliographic reference for any description of the existing literature on the asymptotic growth of A007097.

The explicit open problem about sharper growth rates should not be confused with Ordowski's conjecture. The proposed product formula is not, by itself, a full solution of that open problem.

### **F8 — Alexandrov's Eratosthenes progressions, 1998–2003**

These works establish that the object appears under a substantially different name in earlier literature.

#### **F8a**

****Bibliographic record:**** Vladimir Alexandrov, **On the nonasymptotic prime number distribution**, 1998.

****Stable identifier:**** [arXiv:math/9811096](https://arxiv.org/pdf/math/9811096).

****Exact place:**** Definition 1, PDF page 4, equations (10)–(11); Theorem 1, PDF page 8.

The defining recurrence is

$$
p(k+1)=\pi^{-1}(p(k)).
$$

****Status:**** `read in full text`.

****Date first public:**** 16 November 1998.

****Search log:**** 5, 9, 12.

****Relation to claim:**** Same underlying object, under the terminology **Eratosthenes progression**. Related structural results, but no matching logarithmic-product theorem was found. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

#### **F8b**

****Bibliographic record:**** Vladimir Alexandrov, **The Eratosthenes Progression* $p(k+1)=\pi^{-1}(p(k)),\ k=0,1,2,\ldots,\ p(0)=1,4,6,\ldots$ *Determines an Inner Prime Number Distribution Law**.

****Stable identifier:**** [arXiv:math/0105154](https://arxiv.org/pdf/math/0105154).

****Exact place:**** Equation (1), PDF page 1, and the accompanying numerical table.

****Quotation:**** The recurrence displayed in the title is the same iteration as A007097 for initial value 1.

****Status:**** `read in full text`.

****Date first public:**** Associated conference dated 24–29 July 2000; arXiv submission dated 17 May 2001.

****Search log:**** 5, 9, 12.

****Relation to claim:**** Related only.

A numerical discrepancy occurs in the printed table: `52771` appears where the correct recurrence requires `52711`. This is not a different mathematical definition. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

#### **F8c**

****Bibliographic record:**** Vladimir Alexandrov, **Prime Number Logarithmic Geometry on the Plane**, 2002–2003, with related JINR preprint E5-2002-55.

****Sources:**** [JINR preprint E5-2002-55](https://www1.jinr.ru/Preprints/2002/055%28E5-2002-55%29.pdf); [arXiv:math/0204167](https://arxiv.org/abs/math/0204167).

****Exact place:**** JINR text, PDF page 2, where the Eratosthenes progressions are explicitly connected to OEIS A007097.

****Quotation:**** “Eratosthenes progressions.”

****Status:**** `read in full text` for the relevant JINR passages and accessible text of the related work.

****Date first public:**** 2002; arXiv submission 12 April 2002, with a revised version in February 2003.

****Search log:**** 12, 33, 35, 43.

****Relation to claim:**** Same recurrence and a logarithmic-geometric perspective, but no explicit statement of the product asymptotic was located. The later numerical table uses the corrected value 52711. ![](https://www.google.com/s2/favicons?domain=https://www1.jinr.ru&sz=32)www1.jinr.ru+3

Searching again with the terminology **Eratosthenes progression**, **Eratosthenes ray**, and Russian logarithmic terminology did not produce an independent earlier version of the proposed formula.

### **F9 — Sloane's account of the primeth recurrence**

****Bibliographic record:**** N. J. A. Sloane, **My Favorite Integer Sequences**, in **Sequences and Their Applications**, proceedings of SETA '98, Springer, 1999, pp. 103–130.

****Stable identifier:**** [arXiv:math/0207175](https://arxiv.org/abs/math/0207175).

****Exact place:**** Section 5 and Figure 2.

****Quotation:**** “The primeth recurrence.”

****Status:**** `read in full text`.

****Date first public:**** 1999 proceedings; arXiv submission 20 July 2002.

****Search log:**** 12, 58.

****Relation to claim:**** The same sequence, discussed in connection with rapid growth and computational difficulty. No product-of-logarithms asymptotic matching the claim was found. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

This source predates Ordowski's conjecture by more than fifteen years.

### **F10 — The graph-theoretic interpretation predates the conjecture**

****Bibliographic record:**** Peter Cappello, paper on a bijection between natural numbers and rooted trees, presented at the Fourth SIAM Conference on Discrete Mathematics, June 1988; author's circulated manuscript.

****Source:**** [Author-hosted full text](https://sites.cs.ucsb.edu/~cappello/papers/bijections/p.pdf).

****Exact place:**** Section 3, particularly PDF page 3, where the path-associated set $S$ is introduced and its growth considered.

The displayed numerical set begins with the A007097 values, and the author gives a height bound of the form

$$
\tau(m)=\Omega\left(\frac{\log m}{\log\log m}\right)
$$

on that set.

****Status:**** `read in full text`.

****Date first public:**** Conference presentation, June 1988; exact first public date of the accessible manuscript not established.

****Search log:**** 33, 38, 52, 58.

****Relation to claim:**** Same mathematical object in rooted-tree enumeration. Related growth estimate, not the logarithmic-product asymptotic.

The bound is recorded here as stated by the author; I did not independently validate every step of its proof. ![](https://www.google.com/s2/favicons?domain=https://sites.cs.ucsb.edu&sz=32)sites.cs.ucsb.edu+1

This is the earliest dated, directly inspected presentation of the underlying recurrence found in this search. It does not establish the earliest historical use of the object.

### **F11 — Robert G. Wilson V and Jean Sousselier**

#### **F11a — Wilson's historical letter**

****Bibliographic record:**** Robert G. Wilson V, **On a new Iterated Prime Number Series**, letter to N. J. A. Sloane, dated 23 September 1992.

****Source:**** [Scanned original letter linked by the OEIS](https://oeis.org/A007097/a007097.pdf).

****Exact place:**** Page 2, numerical table and description of inverse prime counting.

****Quotation:****

> generated by the inverse function of pi(x)

****Status:**** `read in full text` — scanned pages visually inspected.

****Date:**** Letter dated 23 September 1992. Its exact first date of public circulation is unknown; the sequence was subsequently incorporated into the encyclopedia.

****Search log:**** 38, 55, 58.

****Relation to claim:**** Same recurrence, presented through repeated application of the prime-counting function and its inverse. No matching product asymptotic.

The letter contains an old numerical value at a later index that disagrees with the corrected OEIS record. In particular, the old value corresponding to $a(15)$ is 2,428,096,940,717, versus the currently recorded 2,428,095,424,619. ![](https://www.google.com/s2/favicons?domain=https://oeis.org&sz=32)oeis.org+2

#### **F11b — French terminology**

****Bibliographic record:**** Jean Sousselier, **Nombres et arborescences**, manuscript originally dated April 1999, with later revisions.

****Source:**** [Accessible French manuscript](https://studylibfr.com/doc/4797847/nombres-et-arborescences---jean-sousselier-conseil).

****Exact place:**** Section 1.1, page 2.

> cette suite de nombres est déjà connue sous le nom de « suite de Wilson ».

Translation: this sequence of numbers is already known as Wilson's sequence.

****Status:**** `read in full text` for the relevant passage.

****Date first public:**** Manuscript dated April 1999; exact online-publication date not verified.

****Search log:**** 38, 41.

****Relation to claim:**** Same sequence without the initial 1, described as hyperprimes within a rooted-tree interpretation. No corresponding product correction was located. ![](https://www.google.com/s2/favicons?domain=https://studylibfr.com&sz=32)Jean Sousselier Conseil+1

### **F12 — Recent work: Manchon, 2026**

****Bibliographic record:**** Dominique Manchon, **Une remarque sur l'arborification de Matula**, 2026.

****Stable identifier:**** [arXiv:2602.03150](https://arxiv.org/pdf/2602.03150).

****Exact place:**** Section 3.3, page 6.

> Les nombres à une seule feuille constituent la suite des nombres hyper-premiers de Wilson

Translation: numbers with a single leaf constitute Wilson's sequence of hyperprimes.

The displayed sequence begins $2,3,5,11,31,127,\ldots$.

****Status:**** `read in full text`.

****Date first public:**** 3 February 2026.

****Search log:**** 38, 41, 52.

****Definition comparison:**** The initial 1 is omitted because of the tree or forest convention used. Subsequent terms are identical.

****Relation to claim:**** Same object under its Matula interpretation. Recent research involving the object, but no statement of the logarithmic-product asymptotic. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org+1

The accessible approved version of A007097 already cites this paper.

### **F13 — Further Matula-number literature**

****Bibliographic record:**** Emeric Deutsch, **Tree statistics from Matula numbers**, 2011 preprint.

****Stable identifier:**** [arXiv:1111.4288](https://arxiv.org/pdf/1111.4288).

****Exact place:**** Section 1 and Proposition 3.3, concerning tree height.

The prime-index operation satisfies the height recurrence

$$
H(p_t)=1+H(t).
$$

****Status:**** `read in full text` for the relevant definition and proposition.

****Date first public:**** 18 November 2011.

****Search log:**** 52, 58.

****Relation to claim:**** An equivalent structural characterization of prime iteration. No matching product asymptotic. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arxiv.org

A further occurrence was found in Guillermo Mosse's 2018 Universidad de Buenos Aires thesis, **Una matrioshka de notaciones de ordinales**, §1.2, page 39:

> Los árboles de una sola rama son codificados por la Primeth Recurrence

[Accessible thesis](https://web.dm.uba.ar/files/tesis_lic/2018/mosse.pdf).

This is another explicit identification with single-branch trees, rather than a result about the product. Relevant passage read in full text; first public date within 2018 not established. ![](https://www.google.com/s2/favicons?domain=https://web.dm.uba.ar&sz=32)web.dm.uba.ar

### **F14 — Iterative primes and i-primeths, 2017**

****Bibliographic record:**** Drăgoi, **The “Vertical” Generalization of the Binary Goldbach's Conjecture as Applied on “Iterative” Primes with (Recursive) Prime Indexes (i-primeths)**, **Journal of Advances in Mathematics and Computer Science**, 25(2), 1–32, 2017.

****Source:**** [Accessible full text](https://vixra.org/pdf/1803.0553v1.pdf).

****Exact place:**** Introduction, page 2, with explicit reference to A007097.

****Quotation:**** “i-primeths”.

****Status:**** `read in full text` for the relevant passages.

****Date first public:**** 28 October 2017.

****Search log:**** 36, 58.

****Relation to claim:**** The same family of iterated-prime objects is explicitly discussed. No matching asymptotic for Ordowski's product was found. The main subject is a different generalization of Goldbach's conjecture. ![](https://www.google.com/s2/favicons?domain=https://vixra.org&sz=32)vixra.org+1

### **F15 — A numerical growth-rate discussion in 2021**

****Bibliographic record:**** Lieutenant Zipp, **Growth Rate Of Primeth Recurrence (A007097)**, Mathematics Stack Exchange, 27 April 2021; answer by Claude Leibovici, 28 April 2021.

****Source:**** [Mathematics Stack Exchange question 4119019](https://math.stackexchange.com/questions/4119019/growth-rate-of-primeth-recurrence-a007097?rq=1).

****Exact place:**** Answer, lines 73–75.

The author characterizes the numerical approach as:

> quick and dirty regression

The fitted model is approximately

$$
\log a(n)\approx0.149758\,n^{1.884506}.
$$

****Status:**** `read in full text`.

****Date first public:**** 27–28 April 2021.

****Search log:**** 7, 36.

****Relation to claim:**** Related only; numerical fitting rather than an asymptotic theorem.

If interpreted as an asymptotic formula, the fitted model would be incompatible with the established result $\log a(n)\sim n\log n$. However, the source presents it as a regression, not a rigorous asymptotic assertion. It is therefore not a counterexample to the lab's claim. ![](https://www.google.com/s2/favicons?domain=https://math.stackexchange.com&sz=32)Mathematics Stack Exchange

### **F16 — Adjacent higher-order-prime literature**

Several papers that initially appeared promising use similar terminology for different asymptotic regimes.

| Work | First public | Relevant location | Relation |
| --- | --- | --- | --- |
| Robert G. Batchko, **A Prime Fractal and Global Quasi-Self-Similar Structure in the Distribution of Prime-Indexed Primes**, [arXiv:1405.2900](https://arxiv.org/abs/1405.2900) | 10 May 2014 | Definitions of higher-order prime sets | Related prime-index structure, not the target product |
| Michael P. May, **Properties of Higher-Order Prime Number Sequences**, **Missouri Journal of Mathematical Sciences** 32(2), 158–170, [arXiv:2108.04662](https://arxiv.org/abs/2108.04662) | 2020 journal publication; 2021 arXiv | Section 1 and Theorem 1.1 | Higher-order sets and partitions |
| Waldemar Puszkarz, **Reverse Chebyshev Bias in the Distribution of Superprimes**, [2023 preprint](https://www.rxiv.org/pdf/2311.0015v1.pdf) | 2023 | Introduction and definitions | Superprimes and residue-class distributions |

****Status:**** `read in full text` for the relevant definitions and passages.

****Search log:**** 48, 53, 56, 58.

****Common notation:**** $p_{p_m}$ and its higher-order analogues.

****Relation to claim:**** Related only. These works are relevant to the terminology and citation network but did not yield the asserted product asymptotic. ![](https://www.google.com/s2/favicons?domain=https://arxiv.org&sz=32)arXiv+2

Earlier papers on prime-indexed primes by Broughan and Barnett, Bayless and collaborators, and Dressler and Parker were identified through references. They were not verified in full text during this search. Their status is therefore `known from a citation` or `not opened`, rather than independently confirmed prior art for the target statement.

### **3.1. Numerical fingerprints and discrepancies**

I independently recomputed the four supplied product-ratio fingerprints using natural logarithms and the specified offset.

| $n$ | $P(n)/a(n)$, recomputed | Supplied fingerprint |
| --- | --- | --- |
| 5 | 0.3255452263 | 0.325545 |
| 8 | 0.5122888974 | 0.512289 |
| 9 | 0.5686031612 | 0.568603 |
| 10 | 0.6185896651 | 0.618590 |

All four agree to the stated precision.

### **Observed logarithmic-product ratios**

Four independently checked values from the claim sheet

- 5: P(n)/a(n) 0.3
- 8: P(n)/a(n) 0.5
- 9: P(n)/a(n) 0.6
- 10: P(n)/a(n) 0.6

These finite values do not determine the limiting behaviour. The analytical proof in F5 does.

The numbers-only web searches returned no additional eligible occurrence of the supplied decimal fingerprint.

The discrepancies found during the historical search are summarized below.

| Source | Discrepancy | Assessment |
| --- | --- | --- |
| Alexandrov, 2001 | 52771 instead of 52711 | Historical numerical error |
| Wilson's 1992 letter | Incorrect later prime-iteration value | Corrected in subsequent OEIS data |
| Sousselier and Manchon | Initial 1 omitted | Offset or tree convention |
| Fixed-depth superprime literature | Different indexing | Different mathematical object |
| 2021 numerical regression | Growth exponent inconsistent with rigorous asymptotics if extrapolated indefinitely | Regression, not a theorem |
| MathOverflow, 2020 | Earlier purported proof withdrawn | Not valid prior art for the refutation |

For the first discrepancy, the defining identity directly verifies $p_{5381}=52711$.

No valid numerical or theoretical counterexample to the proposed corrected asymptotic was found.

### **3.2. Chronology of the principal findings**

| Date | Development |
| --- | --- |
| 1988 | Cappello studies the rooted-tree interpretation |
| 1992 | Wilson describes the iterated prime series |
| 1995 | Historical encyclopedia record M0734 |
| 1998 | Alexandrov's Eratosthenes progressions |
| 1999 | Sloane's account; Sousselier's manuscript |
| 26 Mar 2015 | Ordowski's product conjecture |
| Aug–Sep 2019 | Miska–Tóth and Żmija investigate iteration asymptotics |
| 17 Apr 2020 | MathOverflow investigation begins |
| 9–10 Dec 2020 | Attempted refutation withdrawn; Aphelli obtains weaker product estimates |
| 4 Jan 2022 | Revised Miska–Tóth–Żmija treatment |
| 3 Feb 2026 | Manchon revisits the Matula interpretation |
| ****28 Nov 2026**** | ****Public Lean refutation recorded by Left to Solve**** |
| 29 Nov 2026 | Present independent literature search |

This chronology distinguishes the history of the underlying object from the history of the specific product conjecture.

## **4. Answers**

### **Q1. Is the statement, or a stronger one, already established? Where, by whom, when?**

****Answer:**** The statement contains two mathematically distinct contributions, and they have different prior-art statuses.

| Component | Prior-art assessment |
| --- | --- |
| Ordowski's equivalence is false | Public formal refutation found, 28 November 2026 |
| The ratio tends specifically to positive infinity | Not found as an explicitly stated earlier theorem in the eligible sources inspected |
| The correction factor is $\log\log a(n)$ | No eligible explicit earlier statement found |
| A finite positive normalized limit exists | No eligible explicit earlier statement found |
| Relative error $O(1/\log a(n))$ | No eligible explicit earlier statement found |
| Classical theorem sufficient to prove all of the above | Known prime-counting asymptotic expansion |

The first result is F2. The earlier product estimate F4 is substantially weaker. The entire claim follows from F5 by the argument given in this report.

****Confidence:**** High for the mathematical implication and existence of the November 2026 public refutation; medium for the absence of an earlier explicit full asymptotic.

****Findings:**** F2–F7.

### **Q2. Is it already in the OEIS, including another entry, offset, name or pending draft?**

****Answer:**** The original conjecture is already in A007097. The corrected asymptotic and a reference to the recent formal refutation were absent from the accessible approved repository record.

All 20 listed cross-referenced entries were inspected at the level of their definitions and relevant comments. Additional searches used the initial terms, middle terms, shifted terms and first differences.

No alternative entry containing the proposed logarithmic-product correction was identified.

A prior purported disproof had appeared in the OEIS and was subsequently removed, as documented in the December 2020 discussion.

****Pending-draft status: unknown.**** The current draft and complete revision history could not be accessed. This prevents a categorical statement that the correction is absent from every part of the OEIS system.

****Confidence:**** High for the accessible approved record; medium for other approved entries; low for pending drafts and complete historical coverage.

****Findings:**** F1, F3, F4, F12.

### **Q3. Is the claim contradicted anywhere?**

****Answer:**** No valid contradiction was found.

The original 2015 conjecture is inconsistent with the proposed corrected asymptotic, but it is a conjecture rather than an established conflicting theorem. Moreover, it has now been formally refuted in F2.

Historical numerical mistakes in the recurrence occur in the Wilson and Alexandrov materials. None persists when the nth-prime recurrence is evaluated correctly.

The independent derivation in F5 verifies the entire proposed asymptotic, including its error estimate.

****Confidence:**** High regarding mathematical correctness; medium regarding exhaustive coverage of every historical discussion.

****Findings:**** F2–F5, F8, F11, F15.

### **Q4. Is the object known under another name or in another field?**

****Answer:**** Yes, extensively.

The most consequential alternative descriptions are:

| Terminology | Field or tradition | Principal sources |
| --- | --- | --- |
| Fixed-seed prime iterations | Analytic number theory | F6, F7 |
| Eratosthenes progressions | Prime-distribution research | F8 |
| Wilson's sequence | Recreational mathematics | F9, F11 |
| Hyperprimes | French mathematical literature | F11, F12 |
| Matula numbers of rooted paths | Graph theory and combinatorics | F10, F12, F13 |
| I-primeths | Iterative-prime research | F14 |

Repeating the exact-product searches using these alternative terms did not identify a publication stating the complete corrected asymptotic.

Importantly, the underlying integer sequence is not new, even outside the OEIS. Its graph-theoretic interpretation and iteration structure have a substantial literature.

****Confidence:**** High for the alternative identifications; medium for the negative result of the corresponding prior-art searches.

****Findings:**** F6–F14, F16.

### **Q5. Is someone working on it now?**

****Answer:**** Yes. There is direct evidence of very recent activity on precisely the conjecture.

The Left to Solve / Open Math Agents project published a formal refutation dated 28 November 2026. This is the strongest possible evidence of contemporary overlap short of finding an identical statement of the complete corrected asymptotic.

Manchon's February 2026 preprint also establishes contemporary interest in the same recurrence through Matula arborification, although its subject is different.

No additional eligible recent preprint or repository explicitly stating the full correction was located.

****Confidence:**** High for current activity on the conjecture itself; medium-to-low for exclusion of additional current projects.

****Findings:**** F2, F12; search-log rows 23, 31–32, 44–48, 56.

## **5. Verdict**

Prior-art classification

# **partly-known**

The refutation of Ordowski's conjecture is already publicly recorded outside the lab's excluded sources, in the Left to Solve formal proof of 28 November 2026. A weaker analysis of the same logarithmic product was published on Mathematics Stack Exchange in December 2020. However, the specific corrected asymptotic with factor $\log\log a(n)$, a strictly positive limiting constant, and relative error $O(1/\log a(n))$ was not found explicitly stated in the eligible literature inspected. The full result follows by an elementary summation argument from the classical two-term asymptotic expansion of the prime-counting function. The appropriate classification is consequently `partly-known`, rather than `not-found` or `known-present`. This is a qualified prior-art verdict, not a certification of historical priority.

### **Implications for the intended OEIS submission**

The planned submission of a link to a mathematical write-up remains defensible, provided that the write-up establishes the stronger quantitative result rather than merely the falsity of the original conjecture.

I recommend that the write-up acknowledge three specific sources:

1. ****Aphelli, 9 December 2020**** — earlier estimates for the logarithmic product and refutation of the shifted conjecture.
2. ****Left to Solve / Open Math Agents, 28 November 2026**** — public formal refutation of the original conjecture.
3. ****The classical prime-counting expansion****, for example DLMF equation 27.12.4 — sufficient analytical input for the corrected asymptotic.

Żmija and Miska–Tóth–Żmija should additionally be cited if the write-up discusses previously established growth estimates for the recurrence itself.

The narrowest supportable novelty statement is:

Writing

We establish the quantitative asymptotic
[
\prod_{j=1}^{n}\log a(j)
=C,a(n)\log\log a(n)
\left(1+O\left(\frac{1}{\log a(n)}\right)\right),
\qquad C>0.
]
This sharpens earlier results concerning the product and the refutation of Ordowski's conjecture. The proof uses the classical asymptotic expansion of the prime-counting function.

This wording does not assert priority that the present search cannot establish.

## **6. Not covered**

The following limitations prevent this report from satisfying every part of the requested search protocol exhaustively.

| Source or procedure | Limitation |
| --- | --- |
| OEIS live entry | Direct access blocked; official repository copy used instead |
| OEIS pending draft | Not accessible; not inspected |
| Complete OEIS revision history | Native history and GitHub commit-history retrieval unsuccessful |
| Native OEIS sequence search | Initial, middle, shifted and difference searches performed through web indexing rather than the native sequence database |
| zbMATH Open | Native interface inaccessible; indexed-domain searches attempted |
| Google Scholar | Direct search inaccessible |
| OpenAlex | API retrieval unsuccessful |
| Semantic Scholar | Indexed search attempted, but no useful citation records retrieved |
| Crossref | API retrieval unsuccessful |
| Forward citation chasing | Performed through title, author and A-number searches, but not verified exhaustively through a citation index |
| Backward citation chasing | Relevant introductions and bibliographies examined, but not every cited work obtained |
| Citation saturation | Not achieved or demonstrable |
| SeqFan archive | Indexed searches conducted; complete archive not systematically traversed |
| Erdős Problems | Search attempted; native coverage not verified |
| Zenodo and GitHub | Public indexed searches; not exhaustive native repository-database searches |
| arXiv recent literature | Targeted searches over the requested period; no exhaustive screening of all potentially adjacent papers |
| Talks and unpublished work | Only publicly indexed material covered |
| Historical primary sources | Original nineteenth-century analytical memoirs, the cited Golomb material, early Matula papers and several historical books not inspected |
| Additional prime-indexed-prime papers | Some identified through citations but not opened in full text |
| Languages | English, French, German and Russian search expressions used. Spanish material discovered incidentally. Polish, Hungarian, Japanese, Chinese and other mathematical-literature traditions not systematically searched |
| Formal proof verification | Lean statement, proof and repository checks inspected; independent compilation and complete axiom audit not performed |
| Search record counts | Reliable per-query total hit counts not exposed by the search interface; unavailable counts explicitly marked |

The excluded lab-associated material was not used to establish independent prior art. Its existence also means that the relative provenance and priority of the recent formal refutation cannot be determined merely from the repository's merge date.

No registration, login, posting, correspondence or modification of an external source was performed.

****Overall assessment:**** The mathematical claim is verified, and the search has identified a concrete, highly relevant public refutation that materially affects the novelty assessment. The exact stronger asymptotic remains ****not found as an explicit statement in the eligible sources examined****. Because the pending OEIS draft, several bibliographic databases and complete citation networks were inaccessible, an unconditional claim of novelty would go beyond the evidence.
