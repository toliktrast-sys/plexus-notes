# Same vorticity, same energy, wrong velocity

A CFD regression can match the entire vorticity field and still miss a sign reversal in a local velocity component. In an exact Plexus P3 test on a periodic 4 × 4 × 4 grid, the vertical velocity at the origin was −64/139 after one step. I reversed the sign of one contribution to the velocity update as a deliberate negative control. The vertical velocity became +64/139, and the checks below still passed.

| Check | Reference step | Deliberate sign reversal |
|---|---:|---:|
| Discrete curl | Same vector in all 64 cells | Same vector in all 64 cells |
| Discrete divergence | Zero in all 64 cells | Zero in all 64 cells |
| Mean velocity | Zero | Zero |
| Sum of squared speeds | 142688/19321 | 142688/19321 |
| Vertical velocity at the origin | −64/139 | +64/139 |

The contribution alternates with the parity of the grid indices. A centered difference subtracts values at the two neighboring cells, and those two cells have the same parity. The difference cancels the alternating component. In this test that component is also orthogonal to the rest of the velocity field, so reversing its sign leaves the sum of squared speeds unchanged. The table uses the sum without the kinetic-energy factor of 1/2.

A small regression check catches the reversal: keep the sign when averaging the vertical velocity over cells whose first two indices are both even. That mean goes from −64/139 to +64/139. The class with both indices odd flips the other way. For a different stencil, first find which velocity patterns its diagnostics cannot see, then test those separately.

## Replay the two output fields

Copy this into `replay.js` and run `node replay.js`. It checks the two output fields using exact integer numerators, including curl and divergence at every cell. It does not rerun the solver or use Plexus as a dependency.

```js
// Save as replay.js and run: node replay.js
const q = [0, 1, 2, 3];
const cells = q.flatMap(x => q.flatMap(y => q.map(z => [x, y, z])));
const c = [1, 0, -1, 0], s = [0, 1, 0, -1];
// Integer numerators for velocity, with common denominator 139.
const field = sign => ([x, y]) => [
  11 * c[(x + y) & 3], -11 * c[(x + y) & 3],
  11 * s[(x - y) & 3] + sign * 32 * (2 - 2 * ((x & 1) + (y & 1))),
];
const reference = field(-1), flipped = field(1);
const diff = (f, p, i, j) => {
  const a = [...p], b = [...p];
  a[i]++; b[i]--;
  return f(a)[j] - f(b)[j]; // Denominator 2 * 139.
};
const curl = (f, p) => [[1, 2], [2, 0], [0, 1]]
  .map(([i, j]) => diff(f, p, i, j) - diff(f, p, j, i));
const sum = xs => xs.reduce((a, b) => a + b, 0);
const axes = [0, 1, 2], equal = (a, b) => a.every((v, i) => v === b[i]);
const assert = (ok, label) => { if (!ok) throw Error(label); };
assert(cells.every(p => equal(curl(reference, p), curl(flipped, p))), "curl");
for (const [f, expected] of [[reference, -64], [flipped, 64]]) {
  assert(cells.every(p => sum(axes.map(i => diff(f, p, i, i))) === 0), "divergence");
  assert(axes.every(i => sum(cells.map(p => f(p)[i])) === 0), "mean");
  assert(sum(cells.flatMap(p => f(p).map(v => v * v))) === 142688, "energy");
  assert(f([0, 0, 0])[2] === expected, "origin");
  const parity = (a, b) => sum(cells.filter(([x, y]) => (x & 1) === a && (y & 1) === b)
    .map(p => f(p)[2]));
  assert(parity(0, 0) === 16 * expected && parity(1, 1) === -16 * expected, "parity");
}
console.log("64/64 curl matches; divergence and mean zero; sum of squares 142688/19321.");
console.log("Vertical velocity at origin and even-even mean: -64/139 -> +64/139.");
```

If your solver already outputs vorticity and energy, ask what velocity error could pass both checks. That is the case worth putting in your regression suite.

*Anatoliy · Plexus*
