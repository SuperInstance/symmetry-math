# symmetry-math (JavaScript)

Mathematics of symmetry groups: cyclic, symmetric and dihedral groups, orbits and stabilizers, Burnside's
lemma and 2D transforms. No runtime dependencies.

This is the npm package. The Python package of the same name is in the [repository root](https://github.com/SuperInstance/symmetry-math)
and has its own API.

```bash
npm install symmetry-math
```

```javascript
const s = require('symmetry-math');

const d4 = s.dihedralGroup(4);
console.log(d4.order);                    // 8
console.log(s.isAbelian(d4));             // false
console.log(s.orbit(d4, 0).size);         // 8
console.log(s.stabilizer(d4, 0).order);   // 1

// Burnside: 2-colour necklaces of 4 beads under C4, from the fixed points of each rotation
console.log(s.burnsideLemma(4, [16, 2, 4, 2]));  // 6

console.log(s.transformPoint(s.rotation2D(Math.PI / 2), [1, 0]));  // [0, 1] up to rounding
```

Known limitation: `classifyPattern` is not reliable. Its rotation test rotates by a full turn, so it reports
rotational orders 2, 3, 4 and 6 for any input.

## License

MIT
