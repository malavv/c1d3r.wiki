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

## Test
**Juice**
* Volume in L : 23
* Juice PH : 4

**Computing**

```javascript
// PPM are mg/L
var 
  // Juice characteristics
  volumeInL = 23,
  juicePh = 4.0,
  // Computation
  recommendedInPpm = 100.5, // From the table
  additionInPpm = recommendedInPpm / 0.57, // Correct for the disponibility of SO2
  potMetaInG = additionInPpm * volumeInL / 1000; // /1000 for mg to g

console.log(potMetaInG.toFixed(2)); // 4.06
```



