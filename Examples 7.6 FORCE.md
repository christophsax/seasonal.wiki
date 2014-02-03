#### Example 1

    SERIES  { TITLE="EXPORTS OF TRUCK PARTS" START =1967.1
             FILE = "X21109.ORI"   }
    PICKMDL {   }
    X11  { SEASONALMA = S3X9    }
    FORCE  {  START = OCTOBER   }

R-code:

    seas(AirPassengers, 
         pickmdl = list(), 
         x11.seasonalma = "S3X9",
         force.start = "oct"
         )

#### Example 2

    SERIES  { TITLE="EXPORTS OF TRUCK PARTS" START =1967.1
              FILE = "X21109.ORI"   }
    PICKMDL {   }
    X11  { SEASONALMA = S3X9    }
    FORCE  {  START = OCTOBER
              TYPE = REGRESS
              RHO = 0.8
    }

R-code:
  
    seas(AirPassengers, 
         pickmdl = list(), 
         x11.seasonalma = "S3X9",
         force.start = "oct",
         force.type = "regress",
         force.rho = 0.8
    )

#### Example 3

    Series  { Title="Imports Of Truck Engines" Start =1967.1
              File = "I21110.Ori"   }
    Pickmdl {   }
    X11  { Seasonalma = S3X5    }
    Force  {  Type = None }

R-code:
  
    seas(AirPassengers, 
         pickmdl = list(), 
         x11.seasonalma = "S3X5",
         force.type = "none"
    )
