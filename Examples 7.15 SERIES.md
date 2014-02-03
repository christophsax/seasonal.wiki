
## Example 1

    series{
      title = "A Simple Example"
      start = 1967.jan    # period defaults to 12
    data=(480 467 514 505 534 546 539 541 551 537 584 
    854 522 506 558 538 605 583 607 624 570 609 675 861 .
          .
          .
          1684 1582 1512 1508 1574 2303 1425 1386) }

#### R-code:
  
    seas(AirPassengers)

#### Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

## Example 2

    series { data = (879 899 985 ...)   # There are 216 data values
             start = 1940.1              #       ending in 1993.4
             period = 4                # Quarterly series
             span = (1946.1, 1990.4)  }

#### R-code:
  
    seas(window(AirPassengers, start = c(1950, 1), end = c(1959, 12))

#### Remark(s):
- Handling the `series.span` argument with the base funcion `window` is more 
elegant and R-like.

## Example 3

    SERIES{ TITLE = "Monthly data in an X-11 format"
            PERIOD = 12
            FILE = "C:\DATA\SALES1.DAT"    # a DOS path and file
            PRECISION = 1
            FORMAT = "1r" }

#### R-code:
  
    seas(AirPassengers)

#### Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.


## Example 4

    series {title = "Data read correctly in with trimzero = no"
            start = 1980.2   period = 12
            file = "example4.new" }    # file is in current directory

#### R-code:
  
    seas(AirPassengers)

#### Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

## Example 5

    SERIES{  TITLE = "Monthly data in a datevalue format"
             PERIOD = 12
             FILE = "C:\DATA\SALES1.EDT"    # a DOS path and file
             FORMAT = "DATEVALUE"  TYPE = FLOW }

#### R-code:
  
    seas(AirPassengers,
         series.type = "flow"
         )

## Example 6

    SERIES{  TITLE = "Monthly data in a datevalue format"
             PERIOD = 12
             Example 6
             Example 7
             This example shows how the X-13ARIMA-SEATS program handles missing data. The same data format is used as in the previous two examples, except a missing value code is inserted for January of 1990:
               FILE = "C:\DATA\SALES1.EDT"
             FORMAT = "DATEVALUE"
             COMPTYPE = ADD
             DECIMALS = 2
             MODELSPAN = (,1992.DEC)
    }

#### R-code:
  
    seas(window(AirPassengers, end = c(1992, 12)))

#### Remark(s):
- Handling the `series.span` argument with the base funcion `window` is more 
elegant and R-like.
- The `composite` spec is currently not supported. Defining `comptype` has no 
ueseful effect.


## Example 7

    SERIES{ TITLE = "Monthly data in a date-value format"
            PERIOD = 12
            FILE = "C:\DATA\SALES1.EDT"    # a DOS path and file
            FORMAT = "DATEVALUE"
    }

#### R-code:
  
    seas(AirPassengers)

#### Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

## Example 8

    SERIES{ TITLE = "Monthly data in a file saved by \thisprogram\ "
            PERIOD = 12
            FILE = "C:\DATA\SALES1.A11"    # a DOS path and file
            FORMAT = "X13SAVE" }

#### R-code:
  
    seas(AirPassengers)

#### Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

## Example 9

    SERIES{  TITLE = "Monthly data in the comma variant of datevalue format"
             PERIOD = 12
             FILE = "C:\DATA\SALES1C.EDT"    # a DOS path and file
             FORMAT = "DATEVALUECOMMA"  }

#### R-code:
  
    seas(AirPassengers)

#### Remark(s):
- Time series specification is handled by `seasonal`. No manual input needed.

