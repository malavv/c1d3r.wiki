Chaptalization is the process by which one add's additional fermentation material to get a higher degree of alcohol from the fermentation process. This allows for a higher concentration of alcohol either for taste or preservation purposes.

## Equation
If you plan on keeping the cider for a long time, aiming for > 6.5 ABV is a good idea. Since most apples won't be sweet enough to push the cider that high, the cidermaker will need to add additional fermentable in the must.

Here are the formula used.
```javascript
// OG = Original Gravity
// CG = Cider Gravity
// AG = Additional Gravity
// FG = Final Gravity
// YE = Yeast Efficiency
// ABV = Alcohol By Volume

// #1   OG = CG + AG
// #2   FG = OG - (OG - 1) * YE
// #3   ABV = (OG - FG) / 131.25

// Formula #3 is coming from the Brewer's Friend Calculator.

// Solving this for AG
// AG = (4 * ABV)/(525 * YE) - CG + 1
```

## Example

```javascript
function getRequiredGravityPts(ABV, YE, CG) {
  return (4 * ABV)/(525 * YE) - CG + 1;
}
function ppg2pKgL(ppg) {
  return ppg * 2.20462 * 3.78541;
}
var 
  // Juice characteristics
  volumeInL = 23,
  og = 1.042,
  abv = 7.0,
  ye = 0.75,
  ppg = 46,
  // Computation
  requiredKgPerL = (getRequiredGravityPts(abv, ye, og) * 1000) / ppg2pKgL(ppg),
  chaptizeSugarKg = requiredKgPerL * volumeInL;

console.log(chaptizeSugarKg.toFixed(2)); // 1.74
```
