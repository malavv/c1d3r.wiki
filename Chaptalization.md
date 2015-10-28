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
var 
  // Juice characteristics
  volumeInL = 23,
  // Computation
  ppm = 528.34,
  pecticEnzymeInG = ppm * volumeInL / 1000; // /1000 for mg to g

console.log(pecticEnzymeInG.toFixed(2)); // 12.15
```
