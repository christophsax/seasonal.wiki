## Example 1

    series{ title = "Spectrum analysis of Building Permits Series"
            start = 1967.Jan
            file = "permits.dat"
            format = "(12f6.0)"
            print = none
    } transform{
      function = log
      print = none }
    spectrum{
      start = 1987.Jan
      print = (none +specorig)
      savelog = all
    }

#### R-code:
      
    m <- seas(AirPassengers, 
              transform.function = "log"
    )
    out(m, 
        spectrum.start = "1952.jan",
        spectrum.print = c("none", "+specorig")
    )

#### Remark(s):
- For spectral plots, use the R function `spectrum` on the series of interest. 
- If you are interested in specific outputs from the `spectrum` spec, you can 
analyze the X-13ARIMA-SETATS main output file with the `out` function, adding 
the appropriate options.

## Example 2

    composite {  title="TOTAL ONE-FAMILY Housing Starts"
                 name="C1FTHS" save=(indseasonal) }
    x11 { seasonalma=(s3x9)
          title="Composite adj. of 1-Family housing starts"
          save=(D10) }
    spectrum { savelog = (indpeaks indqs)
               type = periodogram
               save = is1 }

#### R-code:
  
    m <- seas(AirPassengers, 
              transform.function = "log"
    )
    out(m, 
        spectrum.start = "1952.jan",
        spectrum.print = c("none", "+specorig")
    )

#### Remark(s):
- The `composite` spec is currently not supported. 
