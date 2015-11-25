The dilution of sugar inside the apple juice will cause the volume to increase. This computation will provide the final volume of the solution.

## Equation
The final volume will be computed using the formula : density = mass / volume. In the final solution, we will know the density, since we've computed it and we will know the mass since it will be the initial plus the addition of sugar. Therefore volume = mass / density.

## Example

```javascript
var 
  // Juice characteristics
  volumeInL = 22.5,
  og = 1.036,
  abv = 11,
  ye = 0.75,
  chaptizeSugarKg = 4.4,

  // Computation
  fg = (4 * abv)/(525 * ye) + 1, // equation taken in part from Chapitalization section.
  initialMassKg = og * volumeInL,
  finalMassKg = initialMassKg + chaptizeSugarKg,
  finalVolumeInL = finalMassKg / fg ;

console.log(finalVolumeInL.toFixed(2));  // 24.92 L
```

