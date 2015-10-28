Tannin is the astringent and leather tasting component found in fruit skins. The problem with apple juice is that not all apples contains enough Tannins. 

## Equation
The required amount of tannins depends on the quantity that is already in your apple juice. One may find apple juice which already has enough and do not need correction. For this reason, this step will assume that your juice has **no** tannin.

Using [BeerBrew.com](https://beerbrew.com/adjusting-finished-cider-1/) as a reference, they suggest 160 PPM as the maximum amount of tannin one might want in its cider. Therefore, we ask the user for a value on a range of 0 to 10 and multiply this with the maximum amount.

## Example

```javascript
var 
  // Juice characteristics
  volumeInL = 23,
  tanninLvl = 4.0, // [0 to 10]
  // Computation
  ppm = (tanninLvl / 10) * 160,
  tanninG = ppm * volumeInL / 1000; // /1000 for mg to g

console.log(tanninG.toFixed(2)); // 1.47
```


