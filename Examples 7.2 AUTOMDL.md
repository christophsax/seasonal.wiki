#### Example 1

    series      { title = "Monthly sales"   start = 1976.jan
                file="ussales.dat"  }
    regression { variables = (td seasonal) } automdl { }
    estimate { }
    x11 {}

R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = c("td", "seasonal")
    )
    

Remark(s):
- If the `x11` spec is specified (here, as an empty `list`), the default `seats` spec is automatically disabled. 

#### Example 2

    series      { title = "Monthly sales"
                  file="ussales.dat" }
    regression  { variables = td  }
    start = 1976.jan
    automdl {
    diff=(11)
    maxorder = ( 3, ) }
    outlier     {   }
    estimate { } x11 {}

R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.variables = c("td"),
         automdl.diff = c(1, 1),
         automdl.maxorder = "3, "
    )
    

Remark(s):
- Because the second element in the `automdl.maxorder` argument is empty, it has to be entered as a character string instead of a numeric vector.

#### Example 3

    series      { title = "Monthly sales"
                  file="ussales.dat" }
    regression { aictest = td } automdl { savelog = amd } estimate { }
    x11 {}
    
R-code:

    seas(AirPassengers, 
         x11 = list(),
         regression.aictest = c("td"),
         automdl.savelog = "amd",
         dir = "~/userdir"
    )

Remark(s):
- If you are interested in non-supported output tables, use the `dir` argument to 
copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).
