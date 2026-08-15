# Basic STA on a Synthesized Netlist — 8-bit Accumulator

VLSI internship task: run Static Timing Analysis (setup/hold) on a synthesized
gate-level netlist using SDC constraints and a Liberty timing library, find
violations, and fix them.

## What's in this repo

```
sta_project/
├── rtl/
│   ├── accum8_netlist.v              # baseline synthesized netlist (ripple-carry, VIOLATES timing)
│   └── accum8_pipelined_netlist.v    # fixed netlist (pipelined carry chain, MEETS timing)
├── lib/
│   └── typical_45nm.lib              # representative Liberty timing library
├── constraints/
│   └── accum8.sdc                    # clock + I/O delay constraints
├── scripts/
│   ├── run_sta.tcl                   # real OpenSTA script (run with: sta run_sta.tcl)
│   ├── elaborate_netlist.py          # elaborates baseline netlist -> flat gate graph (JSON)
│   ├── elaborate_pipelined.py        # elaborates pipelined netlist -> flat gate graph (JSON)
│   └── sta_engine.py                 # graph-based STA engine (arrival/required time propagation)
├── reports/
│   ├── timing_report_baseline_VIOLATED.txt
│   └── timing_report_pipelined_FIXED.txt
└── docs/
    └── writeup.md                    # full analysis: violation found, root cause, fix, results
```

## Results

| Design | WNS | TNS | Violating endpoints |
|---|---|---|---|
| Baseline (ripple-carry) | **-0.240 ns** | -0.450 ns | 3 |
| Pipelined (fixed) | **+0.090 ns** | 0.000 ns | 0 |

Root cause: an 8-bit ripple-carry adder's critical path grows linearly with
bit width. At a 0.6 ns clock period the 7-stage carry chain doesn't settle in
time. Fix: pipeline register inserted at the nibble boundary, splitting the
carry chain into two 3–4 stage segments.

See [`docs/writeup.md`](docs/writeup.md) for full path analysis and reasoning.

## How to reproduce

**Option A — with OpenSTA installed** (recommended for the "real" flow):
```bash
cd scripts
sta run_sta.tcl
```

**Option B — Python STA engine** (works anywhere, no EDA tools required):
```bash
cd scripts
python3 elaborate_netlist.py
python3 sta_engine.py elaborated.json                  # baseline: shows violation

python3 elaborate_pipelined.py
python3 sta_engine.py elaborated_pipelined.json         # fixed: timing met
```

## Tools / Methodology
- **SDC**: clock definition, clock uncertainty, input/output delays
- **STA engine**: topological arrival-time propagation + required-time
  back-propagation from a Liberty-derived timing graph — the same core
  algorithm OpenSTA/PrimeTime use
- Fix strategy evaluated: pipelining (implemented) vs. re-synthesis to a
  carry-lookahead/carry-select adder (discussed in write-up)
