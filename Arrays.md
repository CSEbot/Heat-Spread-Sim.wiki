**3. Arrays**

We have 2 2d arrays for this project.
* heatArray
* heatArrayAfter
Using a for loop, both arrays have data allocated for size given by the user.

One of them is then initialized using a nested for loop, and the starting heat square is set using the another nested for loop. After that the heatArrayAfter is set equal to heatArray so they both are initialized.

The heatArray will be the array that the equations use to find out the transformation factor as well as the dial factor. Once the transformation factor has been calculated, heatArrayAfter will then be set to the final result of the calculation.

After the equation has ran for every point, the whole of heatArray will be set to heatArrayAfter, so that it is ready for the next loop.