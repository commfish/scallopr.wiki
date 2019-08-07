This is how you setup the project workspace

`devtools::install.github("commfish/scallopr")`  
`library(scallopr)`

`# Constants for survey year ----`  
YEAR <- 2019  

`# data ----`  
`events_data <- read_csv(paste0("data/", YEAR, "/HaulTableData_CruiseXXXX.csv"))`  
`catch_data <- read_csv(paste0("data/", YEAR, "/CatchTableData_CruiseXXXX.csv"))`  
`awl_data <- read_csv(paste0("data/", YEAR, "/ScalShellTableData_CruiseXXXX.csv"))`  
`mtwt_data <- read_csv(paste0("data/", YEAR, "/ScalMeatTableData_CruiseXXXX.csv"))`  

`# extract data  ----`  
`tows <- f_tow_df(events_data)`  
`beds <- f_bed_df(area, tows)`  
`scal_catch <- f_catch_df(catch_data, tows, YEAR)`  
`scal_awl <- f_awl_df(mtwt_data, tows)`  

`# table of catch results`  
`bed_results_tbl <- f_tbl_catch(scal_catch, beds)`  
`abund_est <- f_scallop_est(scal_catch, beds, Q = Q, abundance = TRUE, boot = TRUE)`  
`biom_est <- f_scallop_est(scal_catch, beds, Q = Q, abundance = FALSE, boot = TRUE)`  
`f_meat_wt_est(scal_awl, scal_catch, Q = Q, beds, boot = TRUE)`  
`f_sex_tbl(scal_awl, tows)`  
`f_clap_tbl(scal_catch, scal_awl)`  
`f_gonad_tbl(scal_awl, tows)`  
`f_worm_tbl(scal_awl, tows)`  
`f_blister_tbl(scal_awl, tows)`  

`# figures ----`  
`f_plot_catch_rate(scal_catch, tows, YEAR)`  

`# Function for plotting abundance (abundance = TRUE) or biomass estimates`  
`f_plot_scal_est(abund_est, abundance = TRUE, YEAR)`  
`f_plot_scal_est(biom_est, abundance = FALSE, YEAR)`  

`f_plot_size_dist(scal_awl, scal_catch, tows, YEAR)`  
`f_plot_mwt_rwt(scal_awl, tows, Districts, YEAR)`  
`f_plot_mwt_sh(scal_awl, tows, Districts, YEAR)`




