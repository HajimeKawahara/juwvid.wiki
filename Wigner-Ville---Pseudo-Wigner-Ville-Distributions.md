## Comparison between the FFT mode and the non-unifrom FFT mode for the pseudo Wigner distribution 


```julia
using Winston;using Color;
```


```julia
include("sampledata.jl")
```

    WARNING: replacing module sampledata





    sampledata




```julia
nsample=4096;
```


```julia
xs,ys,iws,ynorms=sampledata.genfm(nsample,2*pi,2*pi/365,1.0,365.0);
```


```julia
 p = FramedPlot(
title="no noise",
xlabel="time",
ylabel="instantaneous frequency",
yrange=(0.995,1.005)
);
add(p, Curve(xs,iws/(2*pi),width=3))
```




![png](output_5_0.png)




```julia
## sn=1.0; using Distributions; d = Normal()
## ynoise=ys+rand(d,nsample)*std(ys)*sn; ## if you add Gaussian noises, use it.  
```


```julia
ynoise=ys;
```


```julia
import DSP
z=DSP.Util.hilbert(ynoise);
```


```julia
 p = FramedPlot(
title="no noise",
xlabel="time",
ylabel="data",
yrange=(-1.1,1.1)
);
add(p, Curve(xs,real(z),width=1))
```




![png](output_9_0.png)




```julia
include("jnufft.jl");
include("cohenclass.jl");
include("extif.jl");
include("juwutils.jl");
```

    WARNING: replacing module jnufft
    WARNING: replacing module cohenclass
    WARNING: replacing module extif
    WARNING: replacing module juwutils


### use FFT


```julia
finx=collect(linspace(1,nsample,nsample));
dx=xs[2]-xs[1];freqfac=1/nsample/dx/2
```




    0.0013695285744863013




```julia
tfrpf=cohenclass.tfrpwv(z,NaN,NaN,NaN,NaN,NaN,0);
```

    Single pseudo Wigner Ville
    Use fft.



```julia
imagesc(real(tfrpf[end:-1:1,:]));ylim(710,750)
```




![png](output_14_0.png)




```julia
indf=extif.maxif(abs(tfrpf));
fx=juwutils.index_to_frequency(indf, finx, dx,nsample);
```

### use non-unifrom FFT


```julia
fin=collect(linspace(710,750,nsample));
tfrpfn=cohenclass.tfrpwv(z,NaN,NaN,fin,NaN,NaN,0);
```

    Single pseudo Wigner Ville
    Use nufft.



```julia
imagesc(real(tfrpfn[end:-1:1,:]))
```




![png](output_18_0.png)




```julia
indfn=extif.maxif(abs(tfrpfn));
fn=juwutils.index_to_frequency(indfn, fin, dx,nsample);
```


```julia
 p = FramedPlot(
title="no noise",
xlabel="time",
ylabel="frequency",
yrange=(0.995,1.005)
);
add(p, Curve(xs,fx, color="gray",width=3))
add(p, Curve(xs,fn, color="blue",width=3))
add(p, Curve(xs,iws/(2*pi), color="red", kind="dash",width=4))
```




![png](output_20_0.png)


