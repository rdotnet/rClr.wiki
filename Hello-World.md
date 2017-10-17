Complying with tradition, let's go for traditional Hello World sample.

On windows open a CMD terminal, and execute R. If you have set your path, you should just have to type 'R' to get the R terminal starting.

![001](https://user-images.githubusercontent.com/20511/31661396-c5da59b6-b33a-11e7-8cc7-072faabf2906.PNG)

with rClr an Hello World! sample translates to the three following lines. The call to `clrInit()` is taking care of logistical tedium and will likely be unnecessary in the future.

```R
library(rClr)
clrInit()
# Note: clrCallStaticMethod renamed to clrCallStatic as of beta 1
clrCallStatic('System.Console', 'WriteLine', 'Hello, World!')
```

You should see a couple of lines: the greeting, and `NULL`. All calls to .NET methods are considered to return values at this stage.

![002](https://user-images.githubusercontent.com/20511/31661397-c61a999a-b33a-11e7-93cc-4df7b9e8cfdc.PNG)

One thing to note: on Windows if you use the `RGui.exe` tool instead as a terminal, you will not see the greeting:

![003](https://user-images.githubusercontent.com/20511/31661407-d1836870-b33a-11e7-8c37-2302ff386770.PNG)
