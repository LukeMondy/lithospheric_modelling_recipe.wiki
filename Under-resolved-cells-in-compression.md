If you are running a model with compression, sometimes you can come across a problem where Underworld will crash with an error about under resolved cells. 

You can try adding more particles per cell (see the top of lmrNumerics.xml), which can sometimes help. However, if you are running a compression model, typically something more low-level is happening.

ADD COMPLEX EXPLAINATION.

## Solution
**NOTE: You NEED [this version of Underworld](https://github.com/OlympusMonds/EarthByte_Underworld) for this to work**

To get around this problem, you can add this param to the weights struct in lmrNumerics.xml:

`<param name="allowSplittingInBoundaryInterfaceCells"> True </param>`

In context:
```
<!-- === Solver details ============================= -->
 <struct name="weights" mergeType="replace">
   <!-- === Most modified ============== -->
   <param name="maxDeletions"> 0 </param>
   <param name="maxSplits"> 100 </param>
   <param name="Inflow"> True </param>
   <!-- ================================ -->
   <param name="Type"> PCDVC </param>
   <param name="resolutionX"> 10 </param>
   <param name="resolutionY"> 10 </param>
   <param name="resolutionZ"> 10 </param>
   <param name="lowerT"> 0.6 </param>
   <param name="upperT"> 5 </param>
   <param name="Threshold"> 0.95 </param>
   <param name="CentPosRatio"> 0.01 </param>
   <param name="MaterialPointsSwarm"> materialSwarm </param>
   <param name="splitInInterfaceCells"> False </param>
   <param name="allowSplittingInBoundaryInterfaceCells"> True </param>
</struct>
```

## Effect
Here is an example of the difference in a 2D model:
![](https://raw.githubusercontent.com/wiki/OlympusMonds/lithospheric_modelling_recipe/particle_splits.0009.png)

You can see that when particle splitting in interface boundary cells is turned off, we get an odd arrangement of particles. The particles are still dense enough for the model to continue running in 2D, but in 3D the model will typically fail due to unresolved cells.