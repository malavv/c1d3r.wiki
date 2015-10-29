Correcting the PH might be required due to apple juice which is not acidic enough. Having acidity in your juice allows for a better preservation and to improve aging. It can also contribute to a nice refreshing taste. In order to lower the PH of the solution, one must add acid. The most common acid use is ascorbic acid.

## Equation
Example explanation can be found on the [University of Wisconsin](http://www.chem.wisc.edu/deptfiles/genchem/sstutorial/Text12/Tx126/tx126.html) website.

Ascorbic acid has a ```pKa = 4.10 PH``` and its ```molar mass = 176.12 g/mol```.
* ```[H+]``` being the molar concentration of H+ ions.
* ```[C6H8O6]``` being the molar concentration of ascorbic acid.

The equilibrium is
```
1. Ka = [H+][C6H7O6-]/[C6H8O6]
```

With the addition of acid, there will be an increase in ```[H+]``` represented as **dx**. Defining the added molar concentration in ascorbic acid as **mu**, it gives the following transient equilibrium :

```
Ka = dx * dx / mu - dx
mu = dx^2 / Ka + dx
```

The required increase in ```[H+]``` is known as the difference between the current concentration and the concentration that would give us the required PH. This is computed using : 

```
oPH = Original PH
fPH = Final PH
dx = 10^-fPH - 10^-oPH
```

At this point, **mu** is represented in mol of ascorbic acid per kg of water. 1 kg of water is also equivalent to 1L. Therefore the required mass of ascorbic acid is :

```
qtyInG = mu * 23 * 176.12
```

## Example

```javascript
var 
  // Juice characteristics
  volumeInL = 23,
  juicePh = 4.0,
  finalPh = 3.5,
  // Computation
  dx = Math.pow(10, -finalPh) - Math.pow(10, -juicePh)
  qtyInG = (Math.pow(dx, 2) / 7.94E-5 + dx) * volumeInL * 176.12;

console.log(qtyInG .toFixed(2)); // 3.26
```