The dilution of sugar inside the apple juice will cause the volume to increase. This computation will provide the final volume of the solution.

## Equation
The final volume will be computed using the formula : density = mass / volume. In the final solution, we will know the density, since we've computed it and we will know the mass since it will be the initial plus the addition of sugar. Therefore volume = mass / density.

## Example

```javascript
var 
  // Juice characteristics
  volumeInL = 22.5,
  og = 1.036,
  chaptizeSugarKg = 4.4,
  fg = 1.111
  // Computation
  initialMassKg = og * volumeInL,
  finalMassKg = initialMassKg + chaptizeSugarKg,
  finalVolumeInL = finalMassKg / fg 

console.log(finalVolumeInL.toFixed(2));  // 24.94 L
```

