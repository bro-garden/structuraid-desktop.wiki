In the UI we want to give the users the ability to use different units when submitting certain inputs, and also set up the units system for the results, drawings, and reports.

On the other side, internally and on our core project, we will stick to International Units System. We will use the following units on all the internal calculations:

- Length in milimeters (mm)
- Force in newtons (N)
- Mass in kilograms (kg)

In this scenario, we need a broad units system tool that gives us superpowers to be able to handle different units on the UI and reports, but internally communicate with our own units stated above.

# Dimension classes
We have new dimension classes living in the `src/units/` directory: `Length`, `Force`, `Stress` and `Time`. Instead of using plain number variables, we should use instances of these classes as main building blocks whenever we get any input or show any output on the UI.
```js
import Length from 'units/length';

const beamHeight = new Length(50, 'cm');
```

Each class provides functions to convert the stored value to different units:
```js
beamHeight.in() //=> 19.685
beamHeight.ft() //=> 1.64
```

Also, arithmetics are supported
```js
const beamWidth = new Length(30, 'cm')

const area = beamHeight * beamWidth //=> 150000 (squared milimeters)
```