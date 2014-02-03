## Example 1

    Series { File = "westus.dat"
             Start = 1976.1
    } X11 { }
    X11Regression { Variables = td
    }

#### R-code:

    seas(AirPassengers,
         x11regression.variables = "td"
    )

#### Remark(s):
- If the `x11regression` spec is specified, the `regression` spec is automatically disabled.
    
## Example 2
    
    Series { File = "westus.dat"
             Start = 1976.1
    } X11 { }
    X11Regression { Variables = td
                    Aictest = (td easter)
    }

#### R-code:

    seas(AirPassengers,
         regression = NULL,
         x11regression.variables = "td",
         x11regression.aictest = c("td", "easter")
    )
    
## Example 3
    

