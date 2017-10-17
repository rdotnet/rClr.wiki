## Background

This tutorial is in many ways several notches above the previous tutorials and samples you may have seen. It is inspired by a _real-world_ need. Do not be concerned if the concepts and jargon of the scientific domain are unknown to you.

In this tutorial we demonstrate a use case where we want to use the functionalities of R to assess a time series model behavior and performance, with a crude form of Monte-carlo analysis.

## Setup

You will find the main R script for this tutorial in `$r2clr\doc\TutorialEnvModel.r` in the source code. 

The tutorial relies on a stand-alone library, a simplified version of a C# environmental modelling framework. You will need to compile this library: `$r2clr\doc\src\EnvModellingSample\EnvModellingSample.csproj`

You will need to be able to install third party packages in R, from CRAN.

## Tutorial

Open an R console.

We initialise the rClr package as we did in the previous tutorials. Once the CLR 'bridge' is initialised, we can load the assembly that contains our simplified environmental model, using clrLoadAssembly.

![001](https://user-images.githubusercontent.com/20511/31662551-141667a6-b33f-11e7-8a0f-a0d670543a81.PNG)

The time series used in this tutorial is in an RData file, as a `zoo` time series. It comprises to climatic drivers, rainfall and potential evapotranspiration, and the observed runoff. All units are in mm/day, something perhaps surprising for the reader. The data is derived from real observations of a rather wet and seasonal catchment in Australia. Note that this is however synthetic data, slightly scrambled, and the metadata is deliberately not included.

![002](https://user-images.githubusercontent.com/20511/31662599-681847de-b33f-11e7-8f62-025b74639f82.PNG)

The library includes a facade, the `SimulationFactory`, to create the model engine. The model structure returned is the AWBM (Australian Water Balance Model) (Boughton, W., and R. Mein, 1996). Note that this model implementation must not be used for purposes other than the present tutorial.

The `simulation` _variable_ is an R object with an external pointer. The function `clrReflect` returns all the public properties and methods of the underlying CLR object. 

![003](https://user-images.githubusercontent.com/20511/31662601-68370002-b33f-11e7-97d7-dbdb4635f364.PNG)

![003_1](https://user-images.githubusercontent.com/20511/31662630-81e49b4a-b33f-11e7-83c3-f2523599fbdb.PNG)

At the time of writing, there is not a way yet to show the signature of the methods (i.e., what parameters they take for their execution). So you often need to have access to the source code (C# etc.), in practice, to use it in rClr. The following figure shows the methods we will use to access the model simulation from R.

![004](https://user-images.githubusercontent.com/20511/31662602-68553342-b33f-11e7-9316-3b7275494d54.PNG)

Following the R code, you'll see the call to Set the time span of the simulation required to cast numbers with `as.integer` for start and end indices of the simulation. This is because if you just pass numeric (the default when you type a number in R), then rClr looks for a method `SetTimeSpan` that takes two double precision floating points (`double`). 

![005](https://user-images.githubusercontent.com/20511/31662603-68718ff6-b33f-11e7-8086-144aa653f40e.PNG)

Once the time span has been set, and the rainfall and PET input time series given, we are ready to roll. The following call will populate the output series of interest, with 20 years of daily data.

```R
clrCall(simulation, 'Execute')
```

We can see visually that there is a strong correlation between rainfall and runoff events, as expected. 

![006](https://user-images.githubusercontent.com/20511/31662605-68a8f4fa-b33f-11e7-9852-aab917a08cbf.PNG)

Even better for a default output, the superposition of calculated and observed runoff is very good. This is actually not rare for wet, tropical catchments.

![007](https://user-images.githubusercontent.com/20511/31662606-68c5424a-b33f-11e7-9071-c3578eb66ed1.PNG)

A measure of goodness of fit between the calculated and observed runoff series is the Nash-Sutcliffe efficiency.

![008](https://user-images.githubusercontent.com/20511/31662607-694267c0-b33f-11e7-8b17-80a3e2a87df9.PNG)

Let's sample the model parameters, (`BFI`,`KSurf`,`KBase`,`C1`,`C2`,`C3`) to see the NSE score for each. The uniform random sampling used is the most basic form of Monte-Carlo analysis, in a way.

The following loop from 1 to n=1000 runs the model 1000 times with different parameters, we retrieve the 1000 time series of calculated runoff, and get an NSE score for each. We get a couple of summary data frames for further visualisation purposes. 

Note that a total runtime more than 2 minutes is somewhat slow but far from totally disappointing. The .NET library `EnvModellingSample` is as simplified and has a lot of software reflection: this can be overcome in _real_ modelling frameworks. Also, the runtime may be substantially contributed to on the R side (TODO: profile).

![009](https://user-images.githubusercontent.com/20511/31662608-697f757a-b33f-11e7-85e1-628de04d9b4c.PNG)

Note: The rest of this tutorial does not illustrate rClr as such.

Using so called dotty plots graphs, one can see the upper enveloppe of the projected response surface. Seems small and large KSurf are preferable.

![010](https://user-images.githubusercontent.com/20511/31662609-69a48702-b33f-11e7-9812-43697e9797e5.PNG)

Parallel plot. Maybe some patterns noticeable, but overcrowded. Interesting visualisation challenge.

![011](https://user-images.githubusercontent.com/20511/31662610-69c39b9c-b33f-11e7-826c-0dbb98e2b329.PNG)

Something appears if limiting to parameter sets with NSE scores above 0.57. Notably, some pattern in BFI, KSurf and KBase suggest parameter correlation.

![012](https://user-images.githubusercontent.com/20511/31662611-69dc685c-b33f-11e7-99c7-375d0e0ac81c.PNG)
