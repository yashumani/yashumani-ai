# Post-quantum cryptography: eight rivals, one statement — decoded

**The one-line version:** On December 2, 2026, eight companies that
compete on almost everything — Amazon, Anthropic, Apple, Cloudflare,
Google, Microsoft, OpenAI, and Oracle — jointly backed the U.S.
government's guidance to move to the NIST post-quantum cryptography
(PQC) standards and to accelerate the migration as soon as possible.
The same day, the NSA told national security system owners to
immediately accelerate the same transition. This is not a breach and
it is not a panic. It is a deadline arriving early — and the real work
it demands is an inventory, not a purchase.

## The statement

Published by Anthropic on December 2, 2026 (category: Security), in
full:

> *A joint statement from Amazon, Anthropic, Apple, Cloudflare,
> Google, Microsoft, OpenAI, and Oracle:*
>
> We strongly support the guidance issued by the U.S. government
> urging organizations to move to the algorithms in the National
> Institute of Standards and Technology (NIST) Post-Quantum
> Cryptography (PQC) standards and to accelerate the migration as
> soon as possible. We are working to support organizations and
> governments in implementing this change across the internet.

Two sentences. The weight sits in the signatures and the timing.

## Why today's encryption has an expiry date

The public-key cryptography the internet runs on — RSA and
elliptic-curve schemes — rests on math problems that are hard for
classical computers: factoring large numbers, and discrete
logarithms. Shor's algorithm, running on a cryptographically relevant
quantum computer, solves both efficiently. The lock is not picked;
the math underneath it changes.

Machines at that scale do not exist yet. That is precisely why the
standards were finished first: NIST finalized the first three PQC
standards in August 2024, years ahead of the threat, so the migration
can happen before it is forced.

## Harvest now, decrypt later

The deadline is not really about the day a quantum computer switches
on. Adversaries are already collecting encrypted traffic today —
the NSA's December 2 release says so in plain words — to store it
and decrypt it once the capability exists. Data has a shelf life:
health records, state communications, trade secrets, and anything
that must stay confidential for a decade or more is exposed to a
future machine from the moment it is captured. Long-shelf-life data
is why "later" starts now, and why it migrates first.

## The standards

NIST finalized the first three PQC standards on August 13, 2024
(effective August 14, 2024, as FIPS publications):

| Standard | Algorithm | Job | Replaces |
|---|---|---|---|
| **FIPS 203** | ML-KEM (Module-Lattice-Based Key-Encapsulation Mechanism; from CRYSTALS-Kyber) | Key establishment — two parties agreeing a shared secret key | RSA and elliptic-curve key exchange |
| **FIPS 204** | ML-DSA (Module-Lattice-Based Digital Signature Algorithm; from CRYSTALS-Dilithium) | Digital signatures — the primary signature standard | RSA and ECDSA signatures |
| **FIPS 205** | SLH-DSA (Stateless Hash-Based Digital Signature Algorithm; from SPHINCS+) | Digital signatures — the conservative backup, built on hash functions instead of lattices | Signatures where trust must live longest |

ML-KEM and ML-DSA rest on structured lattice problems; SLH-DSA rests
only on the security of hash functions — a deliberately different
assumption, held in reserve in case the lattice math ever weakens.
The NSA's Commercial National Security Algorithm Suite 2.0 (CNSA 2.0)
adopts these algorithms for national security systems.

The federal timeline is already written down beyond this news cycle:
NIST IR 8547 deprecates quantum-vulnerable public-key algorithms
after 2030 and disallows them after 2035.

## The timing — and the calm read

Three things landed together:

- **The joint statement** (Dec 2, 2026): the eight companies back
  the U.S. government guidance and commit to supporting the
  migration "across the internet."
- **The NSA press release** (Dec 2, 2026): owners, operators, and
  vendors of National Security Systems are advised to "immediately
  accelerate the transition to post-quantum cryptography,"
  prioritizing CNSA 2.0. The release cites existing quantum concerns
  alongside recent disclosures from frontier AI companies about
  discoveries affecting some cryptographic systems currently in use.
- **The joint NSA–CISA–ONCD statement** (same day) chose its words
  with care: the recent advances "do not present an immediate and
  widespread threat" to the cryptography in use today — and the
  migration should be expedited anyway.

Read together: nobody credible is saying encryption broke this week.
They are saying the migration is long, the captured data is already
out there, and the start date just moved up.

Two honesty notes. The NSA did not name Anthropic, or any company,
in its release. And Anthropic — which published lattice-mathematics
research days before the statement — characterized its own results
as having no practical, real-world consequences for today's security
systems. The urgency is about the timeline, not about a break.

## The real problem: inventory

A migration of this scale is an inventory problem before it is a
technology problem. You cannot move what you have not catalogued —
and in most organisations, nobody can currently list where the
encryption actually lives: TLS libraries and certificates, VPNs and
key-exchange settings, firmware and code signing, embedded devices,
archived data, and every vendor product with cryptography baked in.

The design goal that follows from this is **crypto-agility**:
systems built so the algorithm can be swapped without rebuilding
the system. If your cryptography is hard-coded in a hundred places,
the migration is a hundred projects. If it sits behind an interface,
it is one.

## The checklist

1. **Inventory your crypto.** Every algorithm, key, certificate, and
   library — and where each one lives. This is step one because
   every later step depends on it.
2. **Flag long-shelf-life data.** Anything that must stay secret
   for ten years or more is the harvest-now-decrypt-later target
   set. It migrates first.
3. **Pilot the new standards.** Test ML-KEM and ML-DSA in one real
   system and measure what they cost — key sizes, handshake size,
   performance — on your traffic, not a benchmark.
4. **Get vendor roadmaps in writing.** PQC support dates from every
   vendor whose product terminates your encryption. A roadmap in
   writing is a commitment; a slide is not.
5. **Plan hybrid handshakes.** Run classical and post-quantum key
   exchange together during the transition, so security never drops
   below today's level while the new half earns its trust.

## Sources

- The joint statement — Anthropic, "Joint statement on transition
  to post-quantum cryptography," published December 2, 2026:
  https://www.anthropic.com/news/joint-statement-post-quantum-cryptography
- NIST Post-Quantum Cryptography project (CSRC) — the standards,
  the migration guidance, and the IR 8547 transition timeline:
  https://csrc.nist.gov/projects/post-quantum-cryptography
- Federal Register, Vol. 89, No. 157 (August 14, 2024) — issuance
  of FIPS 203, FIPS 204, and FIPS 205:
  https://www.govinfo.gov/content/pkg/FR-2024-08-14/html/2024-17956.htm
- NSA, "NSA Advises Immediate Transition to Post-Quantum
  Cryptography to Protect National Security Systems," December 2,
  2026 (press release; quoted via contemporaneous reporting by
  Schneier on Security, The Register, and Gizmodo).

*From the Decoded Series on
[@yashumani.ai](https://www.instagram.com/yashumani.ai) — AI, decoded,
with evidence.*
