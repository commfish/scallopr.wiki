This is how you setup the project workspace

`devtools::install.github("commfish/scallopr")`  
`library(scallopr)`

`# data ----`  
`events_data <- read_csv("data/YEAR/HaulTableData_CruiseXXXX.csv")`  
`catch_data <- read_csv("data/YEAR/CatchTableData_CruiseXXXX.csv")`  
`awl_data <- read_csv("data/YEAR/ScalShellTableData_CruiseXXXX.csv")`  
`mtwt_data <- read_csv("data/YEAR/ScalMeatTableData_CruiseXXXX.csv")`  

extract data  
tows <- f_tow_df(events_data)  
beds <- f_bed_df(area, tows)  
scal_catch <- f_catch_df(catch_data, tows, YEAR)  
`scal_awl <- f_awl_df(mtwt_data, tows)  




