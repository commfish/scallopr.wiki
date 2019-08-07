There are two methods for running the `scallopr` functions. 

 A. `analyze_all()`  
 B. running each function individually, if this method is used there are a number of functions that need to be run in a particular order.

The following functions should be run in order:

`tows <- clean_tow(events_data)`  
`beds <- clean_bed()`  
`clean_catch()`  
`clean_awl()`