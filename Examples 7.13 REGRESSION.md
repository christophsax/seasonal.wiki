

## Example 1

    SERIES      { TITLE = "Monthly sales"  START = 1976.JAN
                     DATA = (138 128 ... 297) }
      REGRESSION { VARIABLES = (CONST SEASONAL) }
      ARIMA { MODEL = (0 1 1) }
      ESTIMATE { }

#### R-code:
  
    seas(AirPassengers, 
         regression.aictest = NULL,
         regression.variables = c("const", "seasonal"),
         arima.model = "(0 1 1)"
    )

#### Remark(s):
- `regression.aictest` has to be turned of for fully manual variable specification.

## Example 2

    series { title = "Irregular Component of Monthly Sales"
             start = 1976.jan
             file = "sales.d13"
             format = "x13save"
           }
    regression { variables = (const sincos[4,5]) }
    estimate { }
    spectrum { savelog=peaks }

#### R-code:
  
    seas(AirPassengers, 
         regression.aictest = NULL,
         regression.variables = c("const", "sincos[4,5]"),
         spectrum.savelog = "peaks"
    )
         
#### Remark(s):
- If you are interested in non-supported output tables, use the `dir` argument to copy the X-13ARIMA-SEATS output files to a user defined directory (see `?seas`).
- `regression.aictest` has to be turned of for fully manual variable specification.

## Example 3

    Series { Title = "Monthly Sales"  Start = 1976.Jan
              Data = (138 128 ... 297) }
    Transform { Function = Log }
    Regression { Variables = (TD Easter[8] Labor[10] Thank[3]) }
    Identify { Diff = (0 1) SDiff = (0 1) }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.aictest = NULL,
         regression.variables = c("const", "easter[8]", "thank[3]"),
         identify.diff = c(0, 1),
         identify.sdiff = c(0, 1)
    )

#### Remark(s):
- `regression.aictest` has to be turned of for fully manual variable specification.

## Example 4

    series      { title = "Monthly sales"  start = 1976.jan
                    data = (138 128 ... 297) }
    transform { function = log }
    regression { variables = (tdnolpyear lom easter[8] labor[10] thank[3])
                   aictest = (lom td easter) }
    arima { model = (0 1 1)(0 1 1) }
    estimate { }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.aictest = NULL,
         regression.variables = c("tdnolpyear", "lom", "easter[8]", "labor[10]",
                                  "thank[3]"),
         arima.model = "(0 1 1)(0 1 1)"
    )

#### Remark(s):
- `regression.aictest` has to be turned of for fully manual variable specification.

## Example 5

    series     {  title = "Retail inventory of food products"
                    start = 1990.jan  data = "foodri.dat"  type = stock
                 }
    regression {  variables = ( tdstock1coef[31]  easterstock[8] )
                    aictest = ( td easter )
                 }
    arima { model=(011)(011) } x11{ }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("tdstock1coef[31]", "easterstock[8]"),
         arima.model = "(0 1 1)(0 1 1)",
         x11 = list()
    )


## Example 6

    Series     { Title  = "Quarterly Sales"  Start = 1990.1  Period = 4
                   Data  = (1039 1241 ...  2210)  }
    Transform { Function = Log }
    Regression { Variables = (AO2007.1 RP2005.2-2005.4 AO1998.1 TD) } 
    Arima { Model=(011)(011)}
    Estimate { }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.aictest = NULL,
         regression.variables = c("ao1950.1", "rp1950.2-1950.4", "ao1951.1", "td"),
         arima.model = "(0 1 1)(0 1 1)"
    )

#### Remark(s):
- `regression.aictest` has to be turned of for fully manual variable specification.


## Example 7

    Series     { Title  = "Quarterly Sales"  Start = 1990.1  Period = 4
                   Data  = (1039 1241 ...  2210)  }
    Transform { Function = Log }
    Regression { Variables = (AO2007.1 QI2005.2-2005.4 AO1998.1 TD) } 
    Arima { Model=(011)(011)}
    Estimate { }
    
#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.aictest = NULL,
         regression.variables = c("ao1950.1", "qi1950.2-1950.4", "ao1951.1", "td"),
         arima.model = "(0 1 1)(0 1 1)"
    )

#### Remark(s):
- `regression.aictest` has to be turned of for fully manual variable specification.




## Example 8


    series {title = "Quarterly sales"  start = 1981.1
               data = (301 294 ...  391)  period = 4  }
    regression {user = tls
                  data = (0 0 0 0 0 0 0 0 0 0 0 0 ...
                          0 0 1 1 1 1 1 1 1 1 1 1 1 0 0 0 0 ... 0) }
    identify   { diff = (0 1) sdiff = (0 1) }

#### R-code:
  
    # user defined regressor
    tls <- ts(0, start = 1949, end = 1965, freq = 12)
    window(tls, start = c(1955, 1), end = c(1957, 12)) <- 1
    
    seas(AirPassengers, 
         xreg = tls, 
         identify.diff = c(0, 1),
         identify.sdiff = c(0, 1),
         outlier = NULL
    )

## Example 9

    series {title = "Quarterly sales"  start = 1981.1
               data = (301 294 ...  391)  period = 4  }
    regression {  variables = tl1985.03-1987.01  }
    identify   { diff = (0 1) sdiff = (0 1) }

#### R-code:
  
    seas(AirPassengers, 
         regression.variables = c("tl1955.01-1957.12"),
         identify.diff = c(0, 1),
         identify.sdiff = c(0, 1),
         outlier = NULL)

#### Remark(s):
- `outlier` has to be turned of for manual outlier specification.

## Example 10

    series { title = "Monthly Riverflow"      start = 1970.1
              data  = (8.234 8.209 ...  8.104) period = 12 }
    regression { variables = (seasonal const)
                  user = (temp precip)
                  file = "weather.dat"
                  format = "(t17,2f8.2)"
                  start = 1960.1 }
    arima { model = (3 0 0)(0 0 0) }
    estimate { }

#### R-code:
    temp = ts(runif(200), start = 1948, frequency = 12)
    precip = ts(runif(200), start = 1948, frequency = 12)
    seas(AirPassengers,
         xreg = cbind(temp, precip),
         regression.variables = c("seasonal", "const"),
         arima.model = "(3 0 0)(0 0 0)",
         regression.aictest = NULL
    )
    
#### Remark(s):
- use R time series as external variables.
- `regression.aictest` has to be turned of for fully manual variable specification.

## Example 11

    series {title = "Retail Inventory - Family Apparel"
            start = 1967.1  period = 12
            data = (1893 1932 ... 3201 )
            type = stock }
    transform {   function = log }
    regression {  variables = (tdstock[31] ao1980.jul)
                  aictest=tdstock }
    arima { model = (0 1 0)(0 1 1) }
    estimate    { }

#### R-code:

    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("tdstock[31]", "ao1950.jul"),
         arima.model = "(0 1 0)(0 1 1)",
         regression.aictest = "tdstock"
    )
    
    
## Example 12

    series { title = "Retail Sales - Televisions"
             start = 1976.1  period = 12  type = flow
             file  = ’tvsales.ori’  }
    transform { function = log }
    regression {  variables = (td/1985.dec/ seasonal/1985.dec/) }
    arima { model = (0 1 1) }
    estimate { }

#### R-code:

    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("td/1952.dec/", "seasonal/1952.dec/"),
         arima.model = "(0 1 1)",
         x11 = list()
    )
    

## Example 13

     series {title = "Retail Sales - Televisions"
              start = 1976.1  period = 12  type = flow
              file  = ’tvsales.ori’   }
    transform  { function = log }
    regression { variables = (td td//1985.dec/
    seasonal seasonal//1985.dec/) } arima{ model=(011)}
    estimate { }

#### R-code:

    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("td", "td//1952.dec/", "seasonal", 
                                  "seasonal//1952.dec/"),
         arima.model = "(0 1 1)",
         x11 = list()
    )
    

## Example 14

    Series     { Title  = "Quarterly Sales"  Start = 1993.1  Period = 4
                   Data  = (1039 1241 ...  2210)  }
    Transform { Function = Log }
    Regression { Variables = (AO2001.3 LS2007.1 LS2007.3 AO2008.4) } 
    Arima { Model=(011)(011)}
    Estimate { }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("ao1950.1", "ls1952.2", "ls1952.3", "ao1951.1"),
         arima.model = "(0 1 1)(0 1 1)"
    )

## Example 15

    Series     { Title  = "Quarterly Sales"  Start = 1993.1  Period = 4
                   Data  = (1039 1241 ...  2210)  }
    Transform { Function = Log }
    Regression { Variables = (AO2001.3 TL2007.1-2007.2 AO2008.4) } 
    Arima { Model=(011)(011)}
    Estimate { }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("ao1950.1", "tl1952.2-1952.3", "ao1951.1"),
         arima.model = "(0 1 1)(0 1 1)"
    )

## Example 16

      Series     { Title  = "Quarterly Sales"  Start = 1993.1  Period = 4
                   Data  = (1039 1241 ...  2210)  }
    Transform { Function = Log }
    Regression { Variables = (AO2001.3 LSS2007.1-2007.3 AO2008.4) } 
    Arima { Model=(011)(011)}
    Estimate { }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("ao1950.1", "ls1952.2-1952.3", "ao1951.1"),
         arima.model = "(0 1 1)(0 1 1)"
    )

## Example 17

    series     {  title = "Exports of pasta products"
                    start = 1980.jan  data = "pasta.dat" }
      regression {  variables = (const td)               }
      automdl    {                                       }
      x11        {  mode = add                           }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "none",
         regression.variables = c("const", "td"),
         x11.mode = "add"
    )

## Example 18

    series{ title = "Retail sales of children’s apparel"
     file = "capprl.dat" start = 1975.1  }
    transform{   function = log }
    regression{
      variables = (const td ao1976.oct ls1991.dec easter[8] seasonal)
      user = (sale88 sale89 sale90)
      start = 1975.1   file = "promo.dat"   format = "(3f12.0)"  }
    arima{   model = (2 1 0)   }
    forecast{   maxlead = 24   }
    x11{   save=seasonal  appendfcst=yes  }

#### R-code:
  
    ser1 = ts(runif(200), start = 1948, frequency = 12)
    ser2 = ts(runif(200), start = 1948, frequency = 12)
    ser3 = ts(runif(200), start = 1948, frequency = 12)
    seas(AirPassengers,
         transform.function = "none",
         xreg = cbind(ser1, ser2, ser3),
         regression.variables = c("const", "td", "ao1956.oct", "ls1951.dec",
                                  "easter[8]", "seasonal"),
         arima.model = c(2, 1, 0),
         x11.appendfcst = "yes"
    )

## Example 19

    series{ title = "Retail sales of children’s apparel"
       file = "capprl.dat" start = 1975.1  }
      transform{   function = log }
      regression{
        variables = (const td ao1976.oct ls1991.dec easter[8]
                     seasonal)
        user = (sale88 sale89 sale90)
        start = 1975.1   file = "promo.dat"   format = "(3f12.0)"
        usertype = ao
      }
      arima{   model = (2 1 0)   }
      forecast{   maxlead = 24   }
      x11{   save=seasonal  appendfcst=yes   }

#### R-code:
  
    ser1 = ts(runif(200), start = 1948, frequency = 12)
    ser2 = ts(runif(200), start = 1948, frequency = 12)
    ser3 = ts(runif(200), start = 1948, frequency = 12)
    seas(AirPassengers,
         transform.function = "none",
         xreg = cbind(ser1, ser2, ser3),
         regression.usertype = "ao",
         regression.variables = c("const", "td", "ao1956.oct", "ls1951.dec",
                                  "easter[8]", "seasonal"),
         arima.model = c(2, 1, 0),
         x11.appendfcst = "yes"
    )

## Example 20

       series{
           format = "2L"
           title  = "Midwest Total Starts"
           file   = "mwtoths.dat"
           name   = "MWTOT "
    }
    transform{ function=log } 
    arima{ model=(012)(011) } 
    estimate{ save=mdl } 
    regression{
           variables = (ao1977.jan ls1979.jan ls1979.mar ls1980.jan td)
           b = (  -0.7946F  -0.8739F  0.6773F  -0.6850F  0.0209
                  ~0.0107   -0.0022   0.0018   ~0.0088  -0.0074  )
    }
    x11{ }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("ao1957.jan", "ls1959.jan", "ls1959.mar", 
                                "ls1960.jan", "td"),
         regression.b = c("-0.7946f", "-0.8739f", "0.6773f", "-0.6850f", 
                          "0.0209", "-0.0107", "-0.0022", "0.0018", "-0.0088", 
                          "-0.0074"),
         regression.aictest = NULL,
         arima.model =  "(0 1 2)(0 1 1)", 
         x11 = list()
    )

#### Remark(s):
- use `static(m, coef = TRUE)` to extract a call with fixed coefficients.
- `regression.aictest` has to be turned of for fully manual variable specification.


## Example 21

    Series {
        Format="1L"   File="bdptrs.dat"   Name="BDPTRS"
        Title="Department Store Sales"  }
      Transform {  Function=Log  }
      Regression {  Variables=( Td Easter[8] )
                    Save = ( Td Holiday )  }
      Arima {   Model=(0 1 1)(0 1 1)  }
    Example 21
    Outlier {
    Estimate {
    Check {
    Forecast {  }
    X11 {Mode = Mult   Seasonalma = S3X3
      Title = ("Department Store Retail Sales Adjusted For")
               "Outlier, Trading Day, And Holiday Effects" )
    }

#### R-code:
  
    seas(AirPassengers,
         transform.function = "log",
         regression.variables = c("td", "easter[8]"),
         regression.aictest = NULL,
         arima.model =  "(0 1 1)(0 1 1)", 
         x11.mode = "mult",
         x11.seasonalma = "S3X3"
    )

#### Remark(s):
- `regression.aictest` has to be turned of for fully manual variable specification.

## Example 22

    series{ title = "US Total Housing Starts"
       file = "ustoths.dat" start = 1990.1
       period = 4  save = b1}
      transform{   function = log }
      regression{
        user = (s1 s2 s3)
        usertype = seasonal
        start = 1985.1   file = "seasreg.rmx"
        format = "x13save"
      }
      outlier{   }
      arima{   model = (0 1 1)   }
      forecast{   maxlead = 24   }

#### R-code:
  
    ser1 = ts(runif(200), start = 1948, frequency = 12)
    ser2 = ts(runif(200), start = 1948, frequency = 12)
    ser3 = ts(runif(200), start = 1948, frequency = 12)
    seas(AirPassengers,
         transform.function = "log",
         xreg = cbind(ser1, ser2, ser3),
         regression.usertype = "seasonal",
         regression.aictest = NULL,
         arima.model = c(0, 1, 1),
         forecast.maxlead = 24
    )
    
#### Remark(s):
- use R time series as external variables.
- `regression.aictest` has to be turned of for fully manual variable specification.

## Example 23

    series{
        file="serv.dat"  start=1991.jan  span=(1993.jan,)
        title = "Payment to family nanny, taiwan"
    }
    transform{    function=log   }
    regression{
       variables = (  AO1995.Sep AO1997.Jan AO1997.Feb  )
       user=(    Beforecny      Betweencny      Aftercny
        Beforemoon     Betweenmoon     Aftermoon
        Beforemidfall  Betweenmidfall  Aftermidfall  )
       file="u1u2u3.dat"
       format="datevalue"
       start=1991.1
    Example 23
       usertype=(   holiday
        holiday2    holiday2
        holiday3    holiday3
       chi2test = yes
       savelog = chi2test
    }
    holiday
    holiday2
    holiday3  )
    holiday
    arima{  model=(0 1 1)(0 1 0)
    check{  }
    forecast{  maxlead=12  }
    estimate{  savelog=(aic aicc bic)  }





#### R-code:
  
    # construct chinese new year time series with 'genhol' function
    data(holiday)
    cny1 <- genhol(cny, start = -6, end = -1, frequency = 12, center = "calendar")
    cny2 <- genhol(cny, start = 0, end = 6, frequency = 12, center = "calendar")

    seas(AirPassengers,
         transform.function = "log",
         xreg = cbind(cny1, cny2),
         regression.usertype = c("holiday", "holiday2"),
         regression.variables = c("AO1955.Sep", "AO1957.Jan", "AO1957.Feb"),
         arima.model = "(0 1 1)(0 1 0)",
         forecast.maxlead = 12,
         x11 = list()
    )

#### Remark(s):
- use `genhol`to construct holiday time series (see `?genhol`).
