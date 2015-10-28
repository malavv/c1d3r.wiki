Potassium metabisulfite is a necessary preservative and sanitization agent used in wine and cider making. It creates sulfur dioxide which helps killing wild yeast, bacteria, and mold. It is also a potent antioxidant which helps which the preservation of the cider.

## Equation
Table of required PPM of SO2 per PH. Only 57% of the potassium metabisulfite will be converted to SO2. 

| PH    | PPM SO2 |
| ----- |:-------:|
| 2.9   |    9    |
| 3.0   |   10.5  |
| 3.1   |   13    |
| 3.2   |   13.8  |
| 3.3   |   21    |
| 3.4   |   26    |
| 3.5   |   32    |
| 3.6   |   40    |
| 3.7   |   51    |
| 3.8   |   64    |
| 3.9   |   80    |
| 4.0   |  100.5  |

From this table was generated a model that can be used instead.

```ppm = 52.7ph^3 - 459ph^2 + 1352.6ph - 1338.6 // R^2 = 0.9992```
## Example

```javascript
function ppmPerPh(ph) {
  return 52.7*(ph*ph*ph) - 459*(ph*ph) + 1352.6*ph - 1338.6;
}
var 
  // Juice characteristics
  volumeInL = 23,
  juicePh = 4.0,
  // Computation
  recommendedInPpm = ppmPerPh(juicePh), // 100.6
  additionInPpm = recommendedInPpm / 0.57, // Correct for the disponibility of SO2
  potMetaInG = additionInPpm * volumeInL / 1000; // /1000 for mg to g

console.log(recommendedInPpm.toFixed(2)); // 4.06
```



