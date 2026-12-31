I build a small paper-trading system and try to prove its ideas wrong.\
Most of them are rejected, and I write down why.

## Signal Engine

<a href="https://github.com/Ziyadahh/signal-engine">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img src="assets/hero-light.svg" width="100%" alt="The same random prices twice. With a look-ahead leak 100 becomes 387. The detector fails it on row 9. After one shift 100 becomes 82.">
  </picture>
</a>

[Signal Engine](https://github.com/Ziyadahh/signal-engine) is the part of it that others can use:
small Python modules, among them a look-ahead detector for pandas functions, an order ledger against
double orders, an emergency stop, and a comparison with random trades. The trading rules are not in
there.

[The website](https://ziyadahh.github.io/signal-engine/) shows the system itself: its record with
the falls, how it decides, its corrections, and the faults that were planted to test its own checks.

## Three things worth reading

- [The look-ahead detector](https://github.com/Ziyadahh/signal-engine/blob/main/src/signal_engine/causality/replay.py).
  It changes the later rows, runs a function again, and fails when an older value moves. Its
  first version missed a whole kind of leak, and the file says which.
- [The order ledger](https://github.com/Ziyadahh/signal-engine/blob/main/src/signal_engine/orders/ledger.py).
  An order is claimed on disk before it leaves. After a crash nothing leaves a second time by itself.
- [The rejected ideas](https://github.com/Ziyadahh/signal-engine/blob/main/docs/rejected.md).
  The trading rules that were tested and thrown out, and why.

## Signal Desk

<a href="https://ziyadahh.github.io/signal-engine/desk/">
  <img src="assets/signal-desk.gif" width="640" alt="The price of crude oil on black, as a moving picture. It begins with the finished picture: the 200-day line, amber and at 92 dollars, lies above the last price at 87 dollars, and the words say: under the line, the rule says out. Then pointers with the names of language models come in, with the small labels that they put on the price. A pointer named Judge goes over the labels: 12 are true and 5 are struck out.">
</a>

A private page of the same system. Nine language models read one chart, here the price of crude oil,
and seven of them put marks on it. Plain code strikes out every mark that is wrong: 5 of 17 in this
round. On 599 charts with hidden names the best of the four models that took part was right about
the next month 342 times, simply staying in 338 times, and the 200-day line 332 times. No clear
lead, so no model decides. The line does: it was no better, but everybody can check it by hand.

[Watch the film with sound, and step through all 17 marks](https://ziyadahh.github.io/signal-engine/desk/).
Its voice and its music are made by machine. Prices in the film: U.S. Energy Information
Administration (Dec 2026).

## What I do not claim

- No profit. The system trades paper money only.
- No edge. The page of rejected ideas also lists what the tests did to my own rules.
- No advice.
- Not every line is typed by hand. The code was written with the help of AI coding assistants. It
  is checked by tests and by faults planted on purpose. Other AI sessions, which had not written
  it, read the code and tried to break it.
