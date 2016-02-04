As per commit [42bf5f3b1507ac36cd90bd536180a354e5aa3340](https://github.com/OlympusMonds/lithospheric_modelling_recipe/commit/42bf5f3b1507ac36cd90bd536180a354e5aa3340) partial melting should work much better.

The problem is how we think about partial melt in the Underworld system. Here are the things we can do:
* Density change due to melting
* Visc change due to melting
* Energy change due to melting

Here are things we cannot do (at the moment):
* Melt extraction (melt is always stuck inplace)
* Depletion ("restite" keeps the same rheology as before melting)

We must think of these things together. Before the above mentioned commit, we have all three capabilities turned on, and we also limited our melt percentage in the mantle to around 8 percent. On the face of things, this seems reasonable - we know the melt can't build up to much higher than 8% in the mantle (even that is a bit high), and we know that melting stuff causes a density change, visc change, and energy absorption.

But this caused a problem. With the melt limit on, the amount of thermal energy being absorbed was artificially limited (because the energy part of the melt equation has a change-in-melt/change-in-time which is forced to 0 at the melt limit). If we turned off the melt limit, we would see crazy behavior in the melt. What to do?

Let's have a look here:
![](http://i.imgur.com/lKWaScI.png)
This is a set of experiments where all the permutation of the melt effects are tested. Notably, all the left hand column have the melt density effect turned on, while the right hand column does not. All the experiments with density effects behave much more erratically, and do not show natural results.

Let us think back to the limitations - all melt has to stay in-place. If that is the case, why would we expect a density change? We shouldn't, and so in this commit to the LMR, it is removed. 