# pipehat: healthcare interop in one Rust binary

pipehat reads and writes every release of HL7 v2, FHIR and C-CDA, and converts between them the
way HL7's own implementation guides say.

MIT or Apache-2.0. One binary. No JVM or database server. 0.x.

```console
$ tr '\r' '\n' < glucose.hl7
MSH|^~\&|LAB|HOSP|EHR|HOSP|20261113084500||ORU^R01|MSG0004|P|2.5.1
PID|1||4001^^^HOSP^MR||SAMPLE^FAKE||19600606|F
PV1|1|O
OBR|1||FL0004|2345-7^Glucose^LN
OBX|1|NM|2345-7^Glucose^LN||95|mg/dL^mg/dL^UCUM|70-99|N|||F

$ pipehat q "OBX.where(OBX-3.1 = '2345-7').5" glucose.hl7
95

$ pipehat q --as fhir "Observation.value" glucose.hl7
{"value":95,"unit":"mg/dL","system":"http://unitsofmeasure.org","code":"mg/dL"}

$ pipehat fhir to-fhir glucose.hl7 --out glucose.ndjson | jq -c '{messages, resources, fhir_errors}'
{"messages":1,"resources":9,"fhir_errors":0}
```

One synthetic HL7 v2 message, queried with FHIRPath as v2, then as the FHIR R4 it converts to,
then written out as a FHIR Bundle of nine resources. Real output of pipehat 0.1.0 (commit
1d91537).

## Build from source

No release yet. You need Rust 1.95 or newer.

```sh
git clone https://github.com/pipehat-org/pipehat && cd pipehat
cargo build --release --locked -p pipehat-cli
export PATH="$PWD/target/release:$PATH"
```

Then run the [quickstart](https://github.com/pipehat-org/pipehat/blob/main/docs/guide/quickstart.md)
or read the [guide](https://github.com/pipehat-org/pipehat/blob/main/docs/guide/README.md).

## 01 Types: every release has types

Most libraries pick a popular release and treat the rest as strings. pipehat generates Rust
types from the definitions HL7 publishes for each release of each standard.

| Standard | Releases | What is typed |
|---|---|---|
| HL7 v2 | 2.1 to 2.9.1 | Segments, data types, message structures, events and code tables. The parser is zero-copy. |
| FHIR | R4, R4B, R5 | Resources, search parameters and operation outcomes. Each official example of each release parses and serializes exactly. |
| C-CDA | R1.0 to 5.0.0 | A typed view of each template, on generated CDA types, and the Companion Guides. |
| FHIRPath | N1 2.0.0 | Over the FHIR types, and over HL7 v2 messages with `pipehat q`. |

## 02 Bridges: two sets of types and a guide make a bridge

HL7 also publishes implementation guides that say how to move from one standard to another.
Once both sides are typed, a guide is a mapping table that pipehat runs. Where a guide has no
row, pipehat uses a hand rule that cites the HL7 text it comes from.

| Bridge | Guide | Command | Measured |
|---|---|---|---|
| HL7 v2 to FHIR R4 | HL7's v2-to-FHIR guide, 1.0.0, as the feed arrives | `pipehat fhir to-fhir` | 325 of the 345 v2.5.1 fields that the guide maps have an executable row |
| FHIR R4 to HL7 v2 | The same guide with its rows run backwards, to 2.5.1, 2.7, 2.8.2 or 2.9.1 | `pipehat fhir to-v2` | |
| C-CDA to FHIR R4 | HL7's C-CDA on FHIR guide, 2.0.0 | `pipehat cda to-fhir` | 12 of 12 mapping pages; 417 CC0 examples with 0 validation issues |
| FHIR R4 to C-CDA 5.0.0 | The same guide in reverse | `pipehat cda from-fhir` | 21 of 37 CC0 examples pass ONC's validator with no error |

## 03 Speed: durable at nearly 10,000 messages a second

The HL7 v2 engine writes each message to disk before it acknowledges it. These numbers are with
seven repair rules running and 30% of the traffic needing a repair. A change to a hot path has
to pass a benchmark gate.

| Senders | Acknowledged messages per second |
|---:|---:|
| 1 | 1,340 |
| 8 | 9,754 |
| 64 | 37,528 |

One sender waits on one disk sync per message; more senders share them.

- **Throughput:** 9,754 messages a second stored, repaired and acknowledged, from 8 senders.
- **Latency:** ACK p99 under 2 ms at 8 senders, in every recorded run (1.80 to 1.84 ms).
- **Memory:** 36 MiB peak resident memory of `pipehat serve` at 8 senders.
- **Repairs:** the seven rules cost 0.7 to 4.3% of throughput against plain pass-through.
- **Push:** FHIR Subscription push latency p99 of 8.7 ms, with 1,000 Subscriptions.

Engine: 2026-11-30, commit 15012ac, median of three runs, each a fresh `pipehat serve` on an
AMD Ryzen 9 9950X with a local NVMe disk, synthetic traffic only. Record:
[bench/RESULTS-engine.md](https://github.com/pipehat-org/pipehat/blob/main/bench/RESULTS-engine.md).
Subscriptions: 2026-12-11, commit 652aed6b. Comparisons with other servers and crates are in
[pipehat-performance](https://github.com/pipehat-org/pipehat-performance).

## 04 Repairs: your bytes stay your bytes

Real feeds are messy, so pipehat repairs them with rules written in TOML, not scripts. If no
rule changes a message, it leaves exactly as it arrived.

```toml
# Some senders omit the patient class; default to outpatient.
[[repair]]
id    = "default-patient-class"
at    = "PV1-2"
do    = "set_if_empty"
value = "O"
```

- **Rules meet samples first.** `pipehat repair check` runs the rules over your sample messages
  and fails on a rule that never fires, unless you mark it.
- **One pass is final.** A rule set that could change a message differently on a second pass
  never loads.
- **Every edit is on record.** `pipehat replay` shows each stored message as byte-identical, or
  lists each edit: rule, field, before and after.

## 05 Parts: one binary, and a crate for each part

Each part works alone, and each is also a Rust library crate. All of them are in the one binary.

- **HL7 v2 engine:** MLLP in and out, repair rules in TOML, a durable message store, routing and
  replay.
- **FHIR server:** R4, R4B and R5: search, client writes, history, time travel with `_at`, SMART
  App Launch, Bulk Data and Subscriptions.
- **Terminology:** `$expand`, `$validate-code`, `$lookup`, `$subsumes` and `$translate`, over
  FHIR packages and the code systems you load.
- **Patient matching:** `Patient/$match` scores candidate records, uncertain pairs wait in a
  review queue, and `$merge` joins records and can undo it.
- **SQL on FHIR:** ViewDefinitions and SQL over NDJSON, or over the store at any point in time,
  on the command line and over HTTP.
- **C-CDA:** checks a document against the templates it claims, then converts it to FHIR.

## 06 Twin: a v2 feed in, a FHIR replica out

Point a hospital's HL7 v2 feed at pipehat, and connect pipehat to the hospital's FHIR API as a
backend service. What you get is a hospital twin: a FHIR server that stays current with the
hospital. The feed says when something changes, the API answers when asked, and pipehat uses
each for its job.

```text
hospital HL7 v2 feed --MLLP--> pipehat: channel (store, repair, ACK)
                                        v2 to FHIR R4 (HL7's v2-to-FHIR rows)
                                        FHIR store (append-only, _at, $explain, search) --> your apps (FHIR R4 API)
hospital FHIR API   <--heal---- pipehat
```

The feed drives the twin. Heal reads the hospital's FHIR API only for what the feed missed.
Where both have a value, the feed's value wins.

- **The feed starts today.** A v2 feed has no history before the day it was turned on. Heal
  reads the earlier record from the FHIR API when the feed shows a new patient.
- **The feed leaves things out.** A lab result names the patient and the test, but not the
  insurance. Heal fills gaps when change events or a dangling reference show something missing.
- **Heal asks much less.** On the open demo, heal reached the same end state as per-patient
  polling with 4,428 queries instead of 152,549.
- **Every element has a source.** `$explain` traces an element back to its v2 field and message
  bytes, and `_at` reads the twin at any point of the feed.

On PhysioNet's open MIMIC-IV demo, 100 patients become 235,663 v2 messages. All 21 checks,
across 9 FHIR resource types, pass an element-by-element diff against the FHIR edition of the
same patients (2026-12-12). Run it yourself from the
[hospital-twin repository](https://github.com/pipehat-org/hospital-twin), or read the
[twin guide](https://github.com/pipehat-org/pipehat/blob/main/docs/guide/twin.md).

## 07 Proof: tested against suites other people wrote

Each result below comes from a dated record with the pipehat commit it ran on. A number changes
only when its record runs again.

| Suite | Result | Record |
|---|---|---|
| Inferno US Core 6.1.0, FHIR API | 453 of 453 | 2026-12-13 |
| Inferno SMART App Launch | 40 of 40 | 2026-12-13, and granular scopes 118 of 118 |
| Inferno Bulk Data export | 40 of 40 | 2026-12-13, and Backend Services 8 of 8 |
| HL7 tx-ecosystem, terminology | 800 of 800 | 2026-12-13 |
| SQL on FHIR shared tests | all | R4, R4B and R5, on each change |

The outside suites' records are in
[pipehat-conformance](https://github.com/pipehat-org/pipehat-conformance). The
[guide](https://github.com/pipehat-org/pipehat/blob/main/docs/guide/README.md#measured) lists
every measured result with its date and commit.

## 08 Boundary: what pipehat is not, yet

pipehat is 0.x and runs on one node. It is not ready for production; try it and tell us what
breaks. Every example message on this site is synthetic, and pipehat runs on your own
infrastructure, so real patient data stays under your control.

Use something else if you need:

- JavaScript transformers or Mirth channels.
- A release build for Windows or Alpine (musl).
- HL7 v2 to FHIR R4B or R5. The v2 conversion writes R4.
- A heal that has read a real hospital's FHIR API. So far it has read a simulated source.

You are responsible at 0.x for:

- One writer node without clustering.
- TLS and authentication before you open the API beyond loopback.
- Encryption for the data directory.

## 09 Start: three minutes from build to replay

After the build, paste these lines into bash or zsh in an empty directory. 200 synthetic
messages go through a channel with seven repair rules, and `replay` shows what each rule did.

```sh
pipehat init demo && cd demo
pipehat repair check rules/
pipehat repair explain --show-values rules/ rules/corpus/legacy-registration.hl7
pipehat bench sink --listen 127.0.0.1:6662 --save out.bin &
pipehat serve --config pipehat.toml --data-dir data/ &
pipehat bench corpus --count 200 --dirty 0.3 --out traffic.bin
pipehat bench run --target 127.0.0.1:6661 --corpus traffic.bin --duration 2 --rate 100
kill %2 && wait %2
kill %1 && wait %1
pipehat replay --config pipehat.toml --data-dir data/ --since today --show-values
```

---

© 2026 Nathan Sutton. pipehat is open source under the MIT or Apache-2.0 license, at your
option. HL7, CDA and FHIR are registered trademarks of Health Level Seven International.
pipehat is not affiliated with or endorsed by HL7.

[GitHub](https://github.com/pipehat-org/pipehat) ·
[License](https://github.com/pipehat-org/pipehat/blob/main/LICENSE-MIT) ·
[Security](https://github.com/pipehat-org/pipehat/blob/main/SECURITY.md) ·
[llms.txt](https://pipehat.org/llms.txt)
