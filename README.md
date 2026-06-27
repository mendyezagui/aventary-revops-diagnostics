# Aventary RevOps Diagnostics

Open-source diagnostics that score the integrity of your sales pipeline — and
run **entirely on your own machine**. Your pipeline data never leaves your
laptop. No upload, no server, no storage. Read the code and confirm it yourself.

> We don't want your data. Run these yourself, on your pipeline, and only call
> us if the number scares you.

## Why this exists

Pipeline data — account names, deal sizes, close dates — is the most sensitive
thing a revenue team owns. So these tools never ask for it. They're short,
dependency-free Python scripts you run locally. Each one reads a CSV, prints a
report, and makes **zero network calls**. There's no `requests`, no `urllib`, no
sockets anywhere in this repo — `grep` for them.

Want proof it stays on your machine? Turn off your wifi, then run any of these.
They still work.

## The diagnostics

| Skill | Question it answers | Status |
|-------|--------------------|--------|
| **[Pipeline X-Ray](skills/pipeline-xray/)** | How much of my reported pipeline is defensible? (0–100 Integrity Score) | ✅ Live |
| **[Forecast Stress Test](skills/forecast-stress-test/)** | How much can I actually expect to book vs. what I'm quoting? | ✅ Live |
| **[Routing Leak Finder](skills/routing-leak-finder)**   | Which paid-for leads quietly went nowhere? (0–100 Routing Health Score) | ✅ Live   |
| **[Signal Loss Detector](skills/signal-loss-detector)** | What churn/upsell signals are buried in my conversations?               | ✅ Live   |
| **[Executive Scorecard](skills/executive-scorecard)**   | One rollup verdict: are we ready to put AI in front of a customer?      | ✅ Live   |

## Quick start

Requires only Python 3.8+ (no `pip install`). Export your **open opportunities**
from your CRM as a CSV, then:

```bash
# How clean is my pipeline?
python3 skills/pipeline-xray/scripts/pipeline_xray.py your_pipeline.csv

# How much can I actually expect to book?
python3 skills/forecast-stress-test/scripts/forecast_stress_test.py your_pipeline.csv

# Which leads went nowhere?
python3 skills/routing-leak-finder/scripts/routing_leak_finder.py your_leads.csv

# What churn/upsell is buried in our conversations?
python3 skills/signal-loss-detector/scripts/signal_loss_detector.py your_notes.txt

# One rollup: are we ready for AI?
python3 skills/executive-scorecard/scripts/executive_scorecard.py \
  --pipeline opps.csv --leads leads.csv --notes tickets.csv
```

No file handy? Try the included synthetic dataset:

```bash
python3 skills/pipeline-xray/scripts/pipeline_xray.py sample-data/sample_pipeline.csv
```

### Run them as a Claude or Codex skill

Each folder under `skills/` is a self-contained agent skill (`SKILL.md` +
script). Drop the folder into your Claude Code / Codex skills directory, or
hand the repo to an agent and say "run the pipeline x-ray on my export."

## Expected columns

The scripts auto-map common CRM column names (Salesforce, HubSpot, Pipedrive).
Best results with: Opportunity/Deal name, Account, Owner, Stage, Amount, Close
date, Created date, Last activity date. Missing a column? The report tells you
which — and that gap is itself a finding.

## Honest about what these are

These score pipeline **hygiene and forecast realism — not win-probability**. A
stalled deal can still close; a clean deal can still lose. They quantify how
much of your reported number is *defensible*, and where it leaks. Closing those
gaps is real work. That's the [Aventary](https://aventary.com) engagement.

## ⭐ If this saved you an awkward forecast call

Star the repo — it's how other RevOps teams find it. That's the only thing we'll
ask for.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, tear the methodology apart.

---

Built by [Aventary](https://aventary.com) · RevOps & Salesforce operators.
