# Taste

How we judge work in flpkit.
The lab's taste (`~/.agentworld/lab/taste.md`) applies everywhere; this file adds only what is particular to this repo.
Commands and workflow are in [AGENTS.md](AGENTS.md).

The design the README describes is the bar every change meets; each rule's reasoning lives in the README section named:

- Write by raw byte surgery, never by reserializing, and verify every write by reading the saved file back ("Why this exists").
- Detect format constants from the file; a hardcoded value is only a logged fallback ("Detect, don't assume").
- A new element is a `Format` that goes through `codec.patch`, never a hand-rolled writer ("One engine, formats as data").
- Every byte-level fact carries its evidence in a comment, confirmed by live FL Studio where a parser can't tell ("How it was verified").
- What isn't decoded yet is refused, never fabricated ("Scope, honestly").
- Zero runtime dependencies and no GPL code.
