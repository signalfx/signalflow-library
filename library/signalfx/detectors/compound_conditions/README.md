# Compound Conditions

The `compound_conditions` module composes static and historical conditions into a detector using
boolean expressions. Static leaves are created with `static_condition`, `static_range_condition`,
or `static_expression_condition`. Historical leaves are `mean_std_conditions` and
`growth_rate_conditions`, re-exported from `against_periods`; historical orientations are `above`,
`below`, and `out_of_band`. Wrap each leaf with `cond`, combine leaves with `and_expr` or `or_expr`,
and pass the tree to `detect_expr`.

`and_expr` fires when all leaf fire conditions are true and clears when any leaf's own clear
condition is true. `or_expr` fires when any leaf fires and clears when all leaves' clear conditions
are true. A leaf's clear condition depends on its type:

- Static, range, and expression leaves clear when `not(fire_stream)` becomes true. `fire_lasting`
  also applies to the fire stream, so a brief dip does not clear the alert.
- Historical `above` and `below` leaves clear at their clear threshold (`clear_top` or `clear_bot`);
  no lasting duration is applied to clear.
- Historical `out_of_band` leaves clear when the signal is inside the inner clear band; no lasting
  duration is applied to clear.

If any historical leaf has `orientation='out_of_band'`, `detect_expr` uses `mode='split'` for the
whole combined detector. While the detector is not alerting, only the combined fire condition is
used. Once it is alerting, only the combined clear condition is used, even if fire lasting is still
true. This matches Function-type Historical Anomaly out-of-band behavior, where the alert recovers
as soon as the signal returns inside the inner band. Static-only trees and historical `above` /
`below` trees keep the default paired mode. A static range with `threshold_mode='out_of_band'` is
an expression leaf and does not by itself enable split mode.

For a simple static condition, `above` fires when the stream is greater than its threshold and
clears when its duration-filtered fire condition becomes false. `below` uses the inverse
comparisons. This preserves the lasting behavior of the existing custom threshold detector.

For one static condition that contains multiple comparisons, use `static_expression_condition`.
It accepts the fire predicate and applies `fire_lasting` once to the complete predicate. The
condition clears when that duration-filtered fire condition becomes false. Threshold streams in
the predicate are used directly. To draw plot-to-plot thresholds on the detector chart, pass
their source streams and chart orientation using `thresholds`; the library supplies the chart
annotations.

```python
from signalfx.detectors.compound_conditions import compound_conditions

signal = data('service.request').mean().publish(label='A')
static = compound_conditions.static_condition(
    signal, 1.0, 'above', condition_identifier='condition_1', signal_label='A')
historical = compound_conditions.mean_std_conditions(
    signal, condition_identifier='condition_2', signal_label='A')
expression = compound_conditions.and_expr([
    compound_conditions.cond(static), compound_conditions.cond(historical)])
compound_conditions.detect_expr(expression).publish('combined detector')
```

Historical out-of-band leaves use the same clear behavior in a compound detector. This mixed
`and_expr` example shows that the presence of the out-of-band leaf makes split mode apply to the
whole detector:

```python
out_of_band = compound_conditions.mean_std_conditions(
    signal,
    orientation='out_of_band',
    fire_lasting=lasting('5m', 0.8),
    condition_identifier='condition_1',
    signal_label='A')
static = compound_conditions.static_condition(
    signal, 1.0, 'above', fire_lasting=lasting('5m', 0.8),
    condition_identifier='condition_2', signal_label='A')
expression = compound_conditions.and_expr([
    compound_conditions.cond(out_of_band),
    compound_conditions.cond(static)])
compound_conditions.detect_expr(expression).publish('historical out-of-band detector')
```

Use `static_range_condition` for static range thresholds. It adds chart annotations for both
bounds. Its mode names follow the library convention: `within_range` and `out_of_band`.

```python
in_range = compound_conditions.static_range_condition(
    signal, 100, 200, 'within_range',
    fire_lasting=lasting('5m', 0.8),
    condition_identifier='condition_1',
    signal_label='A')
expression = compound_conditions.cond(in_range)
compound_conditions.detect_expr(expression).publish('range detector')
```

For plot-to-plot thresholds, include the plot stream and the comparison direction in
`thresholds`. For example, `A > threshold(B)` passes `B` as an above/outside threshold:

```python
above_plot = compound_conditions.static_expression_condition(
    signal, signal > threshold(other_signal),
    thresholds=[{'stream': other_signal, 'orientation': 'above', 'trigger': 'outside'}],
    condition_identifier='condition_1',
    signal_label='A')
expression = compound_conditions.cond(above_plot)
compound_conditions.detect_expr(expression).publish('plot threshold detector')
```
