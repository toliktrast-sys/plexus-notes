# How low can the busiest link go? Three exact results on Orange's routing benchmark

A routing change can reduce congestion. The harder question is whether a better routing still exists. On three original instances from Orange's [EURO/ROADEF 2026 Keep the Flow! benchmark](https://zenodo.org/records/19219524), Plexus found routes that lowered the busiest-link load, and a matching exact lower bound for the peak on each instance.

| Instance | Direct-routing baseline | Peak with Plexus | Relative reduction | Switching cost / budget |
|---|---:|---:|---:|---:|
| setA-01 | 100.00% | **92.94%** | **7.06%** | 49 / 51 |
| setA-02 | 109.81% | **90.31%** | **17.76%** | 63 / 63 |
| setA-03 | 100.00% | **94.35%** | **5.65%** | 52 / 53 |

Peak means the largest ratio of traffic load to link capacity over all links and time periods. The baseline uses direct segment routing, without added waypoints. Each reduction is relative to that instance's own baseline. Both sides use the same original topology, link weights, capacities, and traffic inputs.

## A feasible route and a matching lower bound

The official checker accepted all three routes. That establishes feasibility under the recorded benchmark setup, including the switching budgets. A separate exact calculation answers the optimality question in the certified routing model:

- **setA-01: `649407/698750`.** A route-based linear-programming dual gives a lower bound equal to the achieved peak; a separate calculation on a group of demands reaches the same bound.
- **setA-02: `3106577/3440000`.** One demand alone imposes a bottleneck no route for it can avoid. Its bound matches the peak of the full feasible solution.
- **setA-03: `241783/256250`.** Here the useful obstruction comes from a group of demands. Taking their route choices together gives a lower bound that no single-demand bound reaches in this calculation. It matches the achieved peak exactly.

Why can a subset of demands prove anything about the whole network? Removing traffic cannot increase the load on any link. If the selected demands alone must put at least a given load on some link relative to its capacity, adding the remaining traffic cannot make the full problem's peak smaller. A full route at that same bound closes the gap.

These are independent benchmark results, not an official competition ranking. The certified objective here is the largest load-to-capacity ratio. The next question is how much the other heavily loaded links can improve while keeping that peak fixed.

*Anatoliy · Plexus*
