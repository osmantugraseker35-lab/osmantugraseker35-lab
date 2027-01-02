# Osman Tuğra Şeker

I build developer tools and educational software in **Rust and TypeScript**. You can run [Hece](https://osmantugraseker35-lab.github.io/turkish-lang/?lang=en) in your browser, step through a diagram in [Flowchart Maker](https://github.com/osmantugraseker35-lab/flowchartmaker), or replay a Python program with [Python Rewind](https://osmantugraseker35-lab.github.io/python-rewind/?lang=en).

**Türkçe** · [Hece ile Türkçe kod yaz](https://osmantugraseker35-lab.github.io/turkish-lang/?lang=tr) · [Akış şemasını adım adım çalıştır](https://github.com/osmantugraseker35-lab/flowchartmaker/blob/main/README.tr.md) · [Ders programı oluştur](https://osmantugraseker35-lab.github.io/school-timetable/?lang=tr)

[All projects](https://osmantugraseker35-lab.github.io/) · [Tüm projeler](https://osmantugraseker35-lab.github.io/tr/) · [Engineering notes](#engineering-notes) · [Contribute](#contribute) · [Contact](mailto:osmantugraseker35@gmail.com?subject=Project%20inquiry)

## Code review tools

<table>
<tr>
<td width="50%" valign="top">
<a href="https://osmantugraseker35-lab.github.io/regex-doctor/?lang=en"><img width="100%" src="kart/regex-doctor.jpg" alt="Regex performance comparison"></a>
<br><strong>Regex Doctor</strong><br>
Find slow JavaScript regexes and compare equivalent rewrites.
</td>
<td width="50%" valign="top">
<a href="https://osmantugraseker35-lab.github.io/pg-lock-check/?lang=en"><img width="100%" src="kart/pg-lock-check.jpg" alt="PostgreSQL migration lock report"></a>
<br><strong>PG Lock Check</strong><br>
Preview which tables a migration locks and when it releases them.
</td>
</tr>
<tr>
<td align="center"><a href="https://osmantugraseker35-lab.github.io/regex-doctor/?lang=en">Check a regex</a> · <a href="https://github.com/osmantugraseker35-lab/regex-doctor">Code</a> · <a href="https://github.com/osmantugraseker35-lab/regex-doctor/blob/main/docs/design.md">Method</a></td>
<td align="center"><a href="https://osmantugraseker35-lab.github.io/pg-lock-check/?lang=en">Check SQL</a> · <a href="https://github.com/osmantugraseker35-lab/pg-lock-check">Code</a> · <a href="https://github.com/osmantugraseker35-lab/pg-lock-check#ci-threshold">CI setup</a></td>
</tr>
</table>

**For teams** · [Discuss CI integration](mailto:osmantugraseker35@gmail.com?subject=CI%20integration) with an example of a change you want to catch in review.

## Education and scheduling

<table>
<tr>
<td width="50%" valign="top">
<a href="https://osmantugraseker35-lab.github.io/turkish-lang/?lang=en"><img width="100%" src="https://raw.githubusercontent.com/osmantugraseker35-lab/turkish-lang/a4162df8b178497559803ad010dcafa9946fd567/docs/paylasim.jpg" alt="Turkish Lang playground for Hece"></a>
<br><strong>Hece</strong><br>
Write programs with Turkish keywords and run them in the browser.
</td>
<td width="50%" valign="top">
<a href="https://osmantugraseker35-lab.github.io/school-timetable/?lang=en"><img width="100%" src="kart/school-timetable.jpg" alt="Weekly school timetable"></a>
<br><strong>School Timetable</strong><br>
Build a weekly schedule with fewer gaps for teachers.
</td>
</tr>
<tr>
<td align="center"><a href="https://osmantugraseker35-lab.github.io/turkish-lang/?lang=en">Run Hece</a> · <a href="https://github.com/osmantugraseker35-lab/turkish-lang">Code</a></td>
<td align="center"><a href="https://osmantugraseker35-lab.github.io/school-timetable/?lang=en">Plan a week</a> · <a href="https://github.com/osmantugraseker35-lab/school-timetable">Code</a> · <a href="https://github.com/osmantugraseker35-lab/school-timetable#time">Benchmark</a></td>
</tr>
</table>

**For schools** · [Discuss a pilot](mailto:osmantugraseker35@gmail.com?subject=School%20timetable%20pilot) with a class count and one scheduling rule. Please omit personal data.

## Desktop browser

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/osmantugraseker35-lab/kivrelis"><img width="100%" src="kart/kivrelis.jpg" alt="Kivrelis customization panel open beside a web page"></a>
</td>
<td width="50%" valign="top">
<strong>Kivrelis</strong><br>
Restyle a Firefox-based browser from a toolbar panel: colours, tab style, corners and layout. Development snapshot, source only.
<br><br>
<a href="https://github.com/osmantugraseker35-lab/kivrelis">Code</a> · <a href="https://github.com/osmantugraseker35-lab/kivrelis/releases">Releases</a>
</td>
</tr>
</table>

## Engineering notes

| Project | What the tests show |
| --- | --- |
| [PG Lock Check](https://github.com/osmantugraseker35-lab/pg-lock-check/actions/runs/53087052696) | Lock tests passed on PostgreSQL 14–19. Separate Windows and Linux jobs also passed. |
| [Regex Doctor](https://github.com/osmantugraseker35-lab/regex-doctor/blob/dfcfdbadfb77207fd9ec0695d8107ea7c0e284bd/README.md#measurements) | Of 23,704 npm patterns, 20,639 were proven linear and 297 remained undecided. |
| [Webhook Delivery](https://github.com/osmantugraseker35-lab/webhook-delivery/blob/8a02d4c061aefc04b836d0196becc6ff69dfae82/README.md#how-it-works) | In a local v0.3 test, delivery fell from 7,273 to 6,837 events/s as clients rose from 64 to 256. |

<details>
<summary>How intake and delivery changed under load</summary>

On one Windows 11 machine (i5-11400F), the client, server and receiver shared resources. The per-endpoint concurrency limit was 64.

| Clients | Accepted/s | Delivered/s | p99 latency |
| ---: | ---: | ---: | ---: |
| 64 | 7,661 | 7,273 | 19.5 ms |
| 256 | 11,999 | 6,837 | 36.9 ms |

At 256 clients, intake rose while delivery fell. For capacity planning, measure completed deliveries and queue growth alongside intake. These figures describe a local benchmark. The [v0.4 comparison](https://github.com/osmantugraseker35-lab/webhook-delivery#how-it-works) reports 7–16% lower performance at 64 or more clients after encryption was added.

Run `cargo run --release --example yuk` in [Webhook Delivery](https://github.com/osmantugraseker35-lab/webhook-delivery) to benchmark your checkout. Record the version and hardware alongside the results.

</details>

<details>
<summary>How to review a database migration</summary>

1. Run the [CLI](https://github.com/osmantugraseker35-lab/pg-lock-check#usage) on a test schema. Check which statements hold locks until commit.
2. Review `STOP` findings. Add `--strict` to fail CI on warnings too.
3. Rehearse on staging with representative data and concurrent queries. The [embedded database](https://github.com/osmantugraseker35-lab/pg-lock-check#what-it-cannot-know) cannot predict production lock waits.

[CI configuration](https://github.com/osmantugraseker35-lab/pg-lock-check/blob/179075bc57be6d11f874aabd59a06f7adbed0683/.github/workflows/ci.yml) · [Live PostgreSQL tests](https://github.com/osmantugraseker35-lab/pg-lock-check/blob/179075bc57be6d11f874aabd59a06f7adbed0683/test/gercek.test.ts)

</details>

## Contribute

Try a demo and share a small example with the expected and actual result. Use fictional data in public issues.

- **Code review** · [Report a missed regex case](https://github.com/osmantugraseker35-lab/regex-doctor/issues/new?body=What%20I%20tried%0A%0AWhat%20I%20expected%0A%0AWhat%20happened%0A%0ASmall%20example%20using%20made-up%20data%0A%0A) · [Share a migration example](https://github.com/osmantugraseker35-lab/pg-lock-check/issues/new?body=What%20I%20tried%0A%0AWhat%20I%20expected%0A%0AWhat%20happened%0A%0ASmall%20example%20using%20made-up%20data%0A%0A)
- **Education** · [Suggest a Turkish keyword](https://github.com/osmantugraseker35-lab/turkish-lang/issues/new) · [Describe a scheduling rule](https://github.com/osmantugraseker35-lab/school-timetable/issues/new?body=What%20I%20tried%0A%0AWhat%20I%20expected%0A%0AWhat%20happened%0A%0ASmall%20example%20using%20made-up%20data%0A%0A)

For a code change, open a pull request in the relevant repository. Link the issue, explain the user-visible change and include a regression test or steps to verify it.

<details>
<summary>More projects</summary>

- **Apps** · [Flowchart Maker](https://github.com/osmantugraseker35-lab/flowchartmaker) · [E-Invoice Checker](https://github.com/osmantugraseker35-lab/e-invoice-checker) · [Python Rewind](https://github.com/osmantugraseker35-lab/python-rewind) · [Kivrelis](https://github.com/osmantugraseker35-lab/kivrelis) (Firefox-based browser, source only)
- **Developer tools** · [Structural Merge](https://github.com/osmantugraseker35-lab/structural-merge) · [API Diff](https://github.com/osmantugraseker35-lab/api-diff) · [Project Launcher](https://github.com/osmantugraseker35-lab/project-launcher)
- **Data and distributed systems** · [Raft Playground](https://github.com/osmantugraseker35-lab/raft-playground) · [Collab Editor](https://github.com/osmantugraseker35-lab/collab-editor) · [Pure Python SQL](https://github.com/osmantugraseker35-lab/pure-python-sql) · [Webhook Delivery](https://github.com/osmantugraseker35-lab/webhook-delivery) · [Static Search](https://github.com/osmantugraseker35-lab/static-search)
- **Fabrication and 3D printing** · [Cutstock](https://github.com/osmantugraseker35-lab/cut-stock) · [Print Check](https://github.com/osmantugraseker35-lab/print-check) · [25 scale models](https://github.com/osmantugraseker35-lab/scale-models)

</details>

<details>
<summary>Walkthroughs and resources</summary>

- **Hece** · [Watch N queens](kart/turkish-lang.gif) · [Suggest a keyword](https://github.com/osmantugraseker35-lab/turkish-lang/issues/new)
- **School Timetable** · [Watch the solver reduce gaps](kart/school-timetable.gif)
- **Regex Doctor** · [Watch a comparison](kart/regex-doctor.gif)
- **Flowchart Maker** · [Download a release](https://github.com/osmantugraseker35-lab/flowchartmaker/releases)
- **Python Rewind** · [Try the debugger](https://osmantugraseker35-lab.github.io/python-rewind/?lang=en)
- **E-Invoice Checker** · [Open the viewer](https://osmantugraseker35-lab.github.io/e-invoice-checker/?lang=en)

</details>
