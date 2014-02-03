## Example 1
    series      { title = "Monthly sales"   start = 1976.jan
                    data = (138 128  ...  297) }
    regression { variables = (td seasonal) }
    pickmdl { mode = fcst file = "nosdiff.mdl" } estimate { }
    x11 {}

#### R-code:

    seas(AirPassengers, 
         x11 = list(),
         pickmdl.mode = "fcst"
    )
 
#### Remark(s):
- If the `x11` spec is specified (here, as an empty `list`), the default `seats` spec is automatically disabled. 
- If the `pickmdl` spec is specified, the default `automdl` spec is automatically disabled.

## Example 2

    series      { title = "Monthly sales"   start = 1976.jan
                    data = (138 128  ...  297) }
    regression  { variables = td }
    pickmdl     { mode = fcst    file = "nosdiff.mdl"
                    method = first   fcstlim = 20   qlim = 10
                    overdiff = 0.99  identify = all }
    outlier     {  }
    estimate { } 
    x11 {}
    
#### R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = "td",
         pickmdl.mode = "fcst",
         pickmdl.method = "first",
         pickmdl.fcstlim = 20,
         pickmdl.qlim = 10,
         pickmdl.overdiff = 0.99,
         pickmdl.identify = "all"
    )
 
## Example 3
    series      { title = "Monthly sales"   start = 1976.jan
                    data = (138 128  ...  297) }
    regression  { variables = td }
    pickmdl     { mode = fcst    file = "nosdiff.mdl"
                    outofsample=yes  }
    estimate    {   }
    x11 {}

#### R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = "td",
         pickmdl.mode = "fcst",
         pickmdl.outofsample = "yes"
    )