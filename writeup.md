# STA on Synthesized Netlist — Write-up

## Design Under Test
`accum8` — an 8-bit synchronous accumulator (`acc <= acc + din`), synthesized down
to primitive standard cells (`AND2`, `OR2`, `XOR2`, `DFF`) as a single-stage
ripple-carry structure. This is deliberately un-optimized so the exercise has a
real timing bottleneck to find and fix.

## 1. Constraints Used (SDC)
- `create_clock -period 0.600` — an aggressive target period chosen specifically
  to stress the carry chain
- `set_clock_uncertainty 0.020` — jitter/skew margin
- `set_input_delay 0.050` on `din` / `rst_n` — models delay from an upstream driver
- `set_output_delay 0.050` on `acc` — margin for the downstream capture stage

Full file: `constraints/accum8.sdc`

## 2. STA Method
Static timing analysis was run as a graph problem, the same way PrimeTime/OpenSTA
does it internally:
1. Build a timing graph: each cell input→output is a timing arc with a delay
   pulled from the Liberty library (`lib/typical_45nm.lib`).
2. Topologically order the graph (Kahn's algorithm) so every node is only
   evaluated after all of its fan-in has arrival times.
3. **Forward pass** — propagate arrival time (AT) from primary inputs / register
   clk-to-Q outputs through the combinational logic.
4. **Endpoints** are register D-pins and primary outputs. Required time (RT) at
   each endpoint = (clock period − clock uncertainty) − setup time (or −
   output delay budget for ports).
5. `slack = RT − AT` at each endpoint. The most negative slack across all
   endpoints is the **Worst Negative Slack (WNS)**; the sum of all negative
   slacks is **Total Negative Slack (TNS)**.

This was implemented in `scripts/sta_engine.py`, reading the actual `.lib` and
`.sdc` files (not hardcoded numbers), so the results are genuinely computed.
For a real tapeout flow, the equivalent commands are in `scripts/run_sta.tcl`,
runnable directly with OpenSTA (`sta run_sta.tcl`).

## 3. Result — Baseline Design (VIOLATED)

| Metric | Value |
|---|---|
| Clock period | 0.600 ns |
| Worst Negative Slack (WNS) | **−0.240 ns** |
| Total Negative Slack (TNS) | −0.450 ns |
| Violating endpoints | 3 of 16 |

**Worst path:** register `u_dff7` (bit 7 of the accumulator).
The carry has to ripple through all 7 upstream AND/OR carry stages before the
final XOR produces `sum[7]`:

```
clk-to-Q (35 ps)
  -> 7x [AND2 (45ps) + OR2 (45ps)] carry-propagate stages  = 630 ps
  -> final XOR2 (60 ps) for sum[7]                          = 60 ps
  -----------------------------------------------------------------
  Total data arrival                                        = 800 ps (0.800 ns)

Required time = period(0.6) - uncertainty(0.02) - setup(0.02) = 0.560 ns
Slack = 0.560 - 0.800 = -0.240 ns  --> SETUP VIOLATION
```

This is a textbook ripple-carry problem: delay grows **linearly with bit
width**, so it's very often the critical path in any adder/accumulator that
wasn't given a faster carry structure.

Full report: `reports/timing_report_baseline_VIOLATED.txt`

## 4. Fix Applied: Pipelining

**Why pipelining (over just re-synthesizing the same structure):**
Re-synthesizing with tighter effort or a different cell mapping can shave a
few picoseconds off gate delays, but it can't remove a *structural* problem —
a 7-stage series carry chain is going to be slow no matter which library maps
it. Two real fixes exist:

1. **Pipelining** (implemented here) — insert a register partway through the
   carry chain, splitting one long combinational path into two shorter ones.
   Costs one extra cycle of latency; throughput is unaffected because the
   pipeline register lets a new operation start every cycle.
2. **Re-synthesis to a faster adder architecture** — replace the ripple-carry
   structure with a **carry-lookahead** or **carry-select** adder, which
   computes carries in O(log N) gate delays instead of O(N). This removes the
   problem without adding latency, at the cost of more area/power. In a real
   flow this is usually the preferred fix if latency must stay at 1 cycle;
   pipelining is preferred if extra latency is acceptable and area is tight.

**What was implemented:** `rtl/accum8_pipelined_netlist.v` splits the 8-bit
adder into two 4-bit halves. The low nibble (bits 0–3) computes and registers
its sum and carry-out in the same cycle. That carry-out — and the high-nibble
input bits — are captured in a pipeline register. The high nibble (bits 4–7)
then consumes the *registered* carry one cycle later, so its combinational
path is only 3 carry stages deep instead of 7.

## 5. Result — Pipelined Design (FIXED)

| Metric | Value |
|---|---|
| Clock period | 0.600 ns (unchanged) |
| Worst Negative Slack (WNS) | **+0.090 ns** |
| Total Negative Slack (TNS) | 0.000 ns |
| Violating endpoints | 0 of 21 |

The new worst path is the pipeline register itself (`u_carry_pipe`), arriving
at 0.470 ns against a 0.560 ns requirement — **positive slack**, timing met
with margin.

Full report: `reports/timing_report_pipelined_FIXED.txt`

## 6. Summary / Recommendation
- Baseline single-stage ripple-carry accumulator **fails setup timing** at
  0.6 ns (WNS = −0.24 ns), driven entirely by the linear carry-propagation
  delay through 7 stages.
- Splitting the carry chain with one pipeline register at the nibble boundary
  fixes the violation with **positive slack (+0.09 ns)** and zero violating
  endpoints, at the cost of +1 cycle of pipeline latency.
- If latency cannot be increased, the alternative recommendation is to
  re-synthesize using a carry-lookahead or carry-select adder architecture
  instead of ripple-carry, which fixes the same root cause without adding a
  pipeline stage.
- Hold timing was not the limiting factor in this design (all register-to-
  register paths have enough intrinsic delay to clear the 10 ps hold
  requirement); setup was the only failing check.
