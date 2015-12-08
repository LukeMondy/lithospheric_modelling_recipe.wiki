If you are running a model with compression, sometimes you can come across a problem where Underworld will crash with an error about under resolved cells. 

You can try adding more particles per cell (see the top of lmrNumerics.xml), which can sometimes help. However, if you are running a compression model, typically something more low-level is happening.
<fill in with details here>

## Solution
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