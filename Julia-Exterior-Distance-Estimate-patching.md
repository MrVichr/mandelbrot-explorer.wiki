# Standard formula
There is the "standard" formula for estimating exterior distance to Julia fractal:
```
upper bound: (exp(G)-1/exp(G))*|f|/|f'|*2^iter or simply 2*ln(f)*|f|/|f'|
lower bound: ((1-1/exp(2*G))*|f|/|f'|*2^(iter-2) or simply 1/2*ln(f)*|f|/|f'|
```
where _f_ is the value after _iter_ iterations, f' is d/dz f, G=ln(|f|)/2^iter

# Algorithm "None"
It works well as long as the Julia fractal has interior, or is a filament. If the Julia set becomes disconnected, the distance estimate starts to have poles, most obviously at the point 0+0i.
![20_00_none](https://user-images.githubusercontent.com/37626959/210186185-3ea2b870-9975-4cab-b7ef-25639709bf68.png)
![2125_00_none](https://user-images.githubusercontent.com/37626959/210186190-c4fa5503-20c9-4e0b-bfba-4c53755e4a6d.png)
![075_0109_none](https://user-images.githubusercontent.com/37626959/210186193-65cbd0c3-777b-4f9d-b727-495817125cf3.png)
![05_15_none](https://user-images.githubusercontent.com/37626959/210186194-6aae65fd-0e6d-4e52-8ded-328ac754b709.png)
All images are at c=-2, c=-2.125, c=0.75+0.109375i, c=0.5+1.5i

# Algorithm "Always"
I've "invented" a fix that breaks the computation into 3 steps:

0. identify the value and iteration number, that gets the closest to point 0 during iteration.
1. Use the standard formula to estimate distance for the point after closest approach to 0.
2. Scale the estimate backward 1 step. The standard scaling would be r=d/(2*|f_0|). The fixed scaling is the positive root of r^2+2|f_0|r-d=0 (where r is the backward-scaled distance, d is the estimated distance, f_0 is the point of closest approach to 0).
3. Scale the estimate backward all the way to the beginning. The scale factor is more or less just f'_0 , with corrections for exp(G) not being 1+G.
![20_00_always](https://user-images.githubusercontent.com/37626959/210186320-3e0117c6-d177-4f08-a841-ff9fb238d111.png)
![2125_00_always](https://user-images.githubusercontent.com/37626959/210186325-9ec678b8-2fa6-494d-a899-c4ea96f23281.png)
![075_0109_always](https://user-images.githubusercontent.com/37626959/210186329-e3962ebe-b833-496e-9c29-e49abe485994.png)
![05_15_always](https://user-images.githubusercontent.com/37626959/210186333-fa793f61-8272-4002-b007-f9b56b741214.png)

# Algorithm "Conditional"
The pole around 0 seems to be gone, but there are discontinuities at points where the index of f_0 changes. Also it affects the distance estimate even far from the fractal, where the standard formula works fine. So the next step is to only apply the correction if a) the Julia fractal is disconnected, b) |f_0| is smaller than some bound. The bound that seems to work best is sqrt(2*DE[c]), where DE[c] is the distance estimate at point c (the parameter).
![2125_00_condi](https://user-images.githubusercontent.com/37626959/210186424-93fb6cfb-66d5-42d3-9942-320336de5182.png)
![075_0109_condi](https://user-images.githubusercontent.com/37626959/210186428-c2ac05cb-039f-4272-bbcb-d0508a3a61fd.png)
![05_15_condi](https://user-images.githubusercontent.com/37626959/210186431-ec107df5-0f7b-4fbe-b415-039fb897cde7.png)

# Algorithm "Blend"
Clearly, this still has some issues. So the last step is to take a weighted average of the standard and patched formula, or only standard formula if it's in a safe place. The weight goes linearly from 0:1 if |f_0|=0, to 1:0 if |f_0|=bound.
![2125_00_blend](https://user-images.githubusercontent.com/37626959/210186470-abd03c48-5b1f-4384-a32f-6040d0267015.png)
![075_0109_blend](https://user-images.githubusercontent.com/37626959/210186473-03864394-5cf6-42eb-9c70-90ad87983e42.png)
![05_15_blend](https://user-images.githubusercontent.com/37626959/210186475-6593e25c-3b2e-4dd3-8927-58b48c85f46e.png)

# Summary
It's still not perfect, but IMHO quite an improvement over the standard formula.

I believe a similar technique can be used to fix the poles and zeros of interior distance estimate. That is a subject of a future study.
