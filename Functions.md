This section talks about a few useful utility functions. 

#### ```Deagg_to_MR_Hazd()```
This function calculates magnitude/distance hazard distribution for a given event. (Use ```?Deagg_to_MR_Hazd``` command in R to check out the detailed function help page). 
Example code to construct ```Sitelist``` input dataframe is:
```r
SiteTable <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/SiteTable.csv')
EventSet <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/EventSet.csv')
Sitelist <- SiteTable[c('SiteName', 'Vs30', 'z1')]
Sitelist$Rjb <- as.numeric(EventSet[1, -c(1:4)])
```
