This section talks about a few useful utility functions. 

#### ```Haz_calc()```
This function conducts PSHA using UCERF3 source models at a given site. (Use ```?Haz_calc``` command in R to check out the detailed function help page). 

Example code to run this function:
```r
# run PSHA at a given site for three IMs at the default IM levels, and the results are saved in the output_dir directory "~/Desktop/RPSHA"
Haz_calc(slat = 36.1, slon = -118.1, Vs30 = 350, z1 = -999, periods = c(-1, 0.01, 5), output_dir = '~/Desktop/RPSHA')
# run PSHA at a given site for three IMs at the user-defined IM levels, and the results are saved in the output_dir directory "~/Desktop/RPSHA"
Haz_calc(slat = 36.5, slon = -119.5, Vs30 = 567, z1 = 1.5, periods = c(0.01, 1, 5), IM_mat = rbind(c(0.001, 0.0016), c(0.001, 0.0016), c(0.001, 0.0016)), site_name = 'Site2', output_dir = '~/Desktop/RPSHA')
```

#### ```event_selection()```
This function takes the inputs of developed target hazard _y_ and hazard matrix produced by each considered event _X_ and implements LASSO regression to conduct event selection. (Use ```?event_selection``` command in R to check out the detailed function help page). Please check out [Usage](https://github.com/wltcwpf/RPSHA/wiki/Usage-for-event-selection) page for examples. 

#### ```Deagg_to_MR_Hazd()```
This function calculates magnitude/distance hazard distribution from a deaggregation result dataframe. (Use ```?Deagg_to_MR_Hazd``` command in R to check out the detailed function help page). 

Example code to run this function:
```r
# read deaggregation result from an example CSV file
Deagg_df <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/Y_Deagg.csv')
# run calculation
MR_Hazd <- Deagg_to_MR_Hazd(Deagg_df = Deagg_df) # for both magnitude and distance hazard distributions
head(MR_Hazd)
M_Hazd <- Deagg_to_MR_Hazd(Deagg_df = Deagg_df, R_distance = NULL) # for only magnitude hazard distribution
head(M_Hazd)
```

#### ```Event_to_MR_Hazd()```
This function calculates magnitude/distance hazard distribution for a given event. (Use ```?Event_to_MR_Hazd``` command in R to check out the detailed function help page). 

Example code to run this function:
```r
# construct Sitelist (the Rjb is from the 1st event in EventSet)
SiteTable <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/SiteTable.csv')
EventSet <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/EventSet.csv')
Sitelist <- SiteTable[c('SiteName', 'Vs30', 'z1')]
Sitelist$Rjb <- as.numeric(EventSet[1, -c(1:4)])
head(Sitelist)
Mag <- EventSet$Magnitude[1]
AnnualOccurrenceRate <- EventSet$AnnualOccurrenceRate[1]
Fault_type <- ifelse(EventSet$Fault_type[1] == 'R', 3, ifelse(EventSet$Fault_type[1] == 'N', 2, ifelse(EventSet$Fault_type[1] == 'SS', 1, 0)))
region <- 1
# calculate MR_Hazd, the target the magnitude/distance hazard distributions
Deagg_df <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/Y_Deagg.csv')
MR_Hazd <- Deagg_to_MR_Hazd(Deagg_df = Deagg_df) # for both magnitude and distance hazard distributions
M_Hazd <- Deagg_to_MR_Hazd(Deagg_df = Deagg_df, R_distance = NULL) # for only magnitude hazard distribution
R_Hazd <- Deagg_to_MR_Hazd(Deagg_df = Deagg_df, Magnitude = NULL) # for only magnitude hazard distribution
# run calculation
event_MR_Hazd <- Event_to_MR_Hazd(MR_Hazd = MR_Hazd, Mag = Mag, AnnualOccurrenceRate = AnnualOccurrenceRate, Fault_type = Fault_type, region = 1, Sitelist = Sitelist, distribution = 'cdf')
head(event_MR_Hazd)
event_M_Hazd <- Event_to_MR_Hazd(MR_Hazd = M_Hazd, Mag = Mag, AnnualOccurrenceRate = AnnualOccurrenceRate, Fault_type = Fault_type, region = 1, Sitelist = Sitelist, distribution = 'cdf')
head(event_M_Hazd)
event_R_Hazd <- Event_to_MR_Hazd(MR_Hazd = R_Hazd, Mag = Mag, AnnualOccurrenceRate = AnnualOccurrenceRate, Fault_type = Fault_type, region = 1, Sitelist = Sitelist, distribution = 'cdf')
head(event_R_Hazd)
```


### Home page
* [Home](https://github.com/wltcwpf/RPSHA/wiki/Home)
