Pectic Enzymes are a way to convert a natural apple enzyme called Pectine. This enzyme is known to cause cloudiness and a haze when cooled. This is only for esthetic reasons. It will clarify the cider, therefore, do not add this if this is not your goal.

## Equation
[Northern Brewer](https://www.northernbrewer.com/documentation/cider.pdf) recommends ½ tsp per gallon or 528.34PPM using 1 tsp = 4.0g for pectic enzyme.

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
