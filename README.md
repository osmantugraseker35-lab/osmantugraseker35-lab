[![Osman Tuğra Şeker · CEO, Otunar Company · Rust, TypeScript, WebAssembly](kart/ots-premium.png)](https://osmantugraseker35-lab.github.io/?lang=en)

I build developer tools in Rust and TypeScript. In your browser, you can run code in Turkish, schedule a school week, or find a regex that can freeze an app.

**[All projects](https://osmantugraseker35-lab.github.io/?lang=en)** · [Türkçe](README.tr.md)

## What would code look like in Turkish?

I built **Hece**, a statically typed language with Turkish keywords. Its Rust compiler targets WebAssembly. Here, `eşle` maps a function over a list and `yaz` prints the result.

```
sabit sayılar = [1, 2, 3, 4]
yaz(sayılar.eşle(x -> x * x))
```

**[Try Hece in your browser](https://osmantugraseker35-lab.github.io/turkish-lang/?lang=en)** · [Compiler source](https://github.com/osmantugraseker35-lab/turkish-lang)

Which Turkish keyword would you add to Hece? [Suggest a keyword with a code example](https://github.com/osmantugraseker35-lab/turkish-lang/issues/new)

## School Timetable & Regex Doctor

<a href="https://osmantugraseker35-lab.github.io/school-timetable/?lang=en"><img src="kart/school-timetable.jpg" width="49%" alt="School Timetable: free school timetable maker"></a>
<a href="https://osmantugraseker35-lab.github.io/regex-doctor/?lang=en"><img src="kart/regex-doctor.jpg" width="49%" alt="Regex Doctor: finds regexes that hang"></a>

**[School Timetable](https://github.com/osmantugraseker35-lab/school-timetable)** · I wrote a SAT solver in Rust to schedule classes around teacher availability. In a simulation with 12 classes and 27 teachers, it found a schedule with **zero gaps for teachers in 3.2 seconds** on one CPU core. [Test setup and OR-Tools comparison](https://github.com/osmantugraseker35-lab/school-timetable#time)

**[Regex Doctor](https://github.com/osmantugraseker35-lab/regex-doctor)** · Finds JavaScript regexes that can freeze an app. It suggests a faster rewrite only when it can prove that matches and capture groups stay the same. [How the proof works](https://github.com/osmantugraseker35-lab/regex-doctor/blob/main/docs/design.md)

## More projects

**[flowchartmaker](https://github.com/osmantugraseker35-lab/flowchartmaker)** · Run a flowchart step by step on Windows, Linux or Android. [Download a release](https://github.com/osmantugraseker35-lab/flowchartmaker/releases)

<a href="https://osmantugraseker35-lab.github.io/pg-lock-check/?lang=en"><img src="kart/pg-lock-check.jpg" width="49%" alt="PG Lock Check: shows what a Postgres migration locks"></a>
<a href="https://osmantugraseker35-lab.github.io/e-invoice-checker/?lang=en"><img src="kart/e-invoice-checker.jpg" width="49%" alt="E-Invoice Checker: Turkish e-invoice XML viewer"></a>

**[PG Lock Check](https://github.com/osmantugraseker35-lab/pg-lock-check)** · Runs a migration in an embedded PostgreSQL database and shows which tables it locks and when it releases each lock.

**[E-Invoice Checker](https://github.com/osmantugraseker35-lab/e-invoice-checker)** · Opens Turkish e-invoice XML files, checks totals and electronic signatures, and exports the results to Excel.

**[Python Rewind](https://github.com/osmantugraseker35-lab/python-rewind)** · Record a Python run, then step backwards through it in a single HTML file to see where a value changed. [Try it](https://osmantugraseker35-lab.github.io/python-rewind/?lang=en)

- **Developer tools** · [Structural Merge](https://github.com/osmantugraseker35-lab/structural-merge) · [API Diff](https://github.com/osmantugraseker35-lab/api-diff) · [Project Launcher](https://github.com/osmantugraseker35-lab/project-launcher)
- **Data and distributed systems** · [Raft Playground](https://github.com/osmantugraseker35-lab/raft-playground) · [Collab Editor](https://github.com/osmantugraseker35-lab/collab-editor) · [Pure Python SQL](https://github.com/osmantugraseker35-lab/pure-python-sql) · [Webhook Delivery](https://github.com/osmantugraseker35-lab/webhook-delivery) · [Static Search](https://github.com/osmantugraseker35-lab/static-search)
- **Fabrication and 3D printing** · [Cutstock](https://github.com/osmantugraseker35-lab/cut-stock) · [Print Check](https://github.com/osmantugraseker35-lab/print-check) · [25 scale models](https://github.com/osmantugraseker35-lab/scale-models)
