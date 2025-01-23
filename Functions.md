This section talks about a few useful utility functions. 

#### ```scenario_selection()```
This function is one of the critical functions in the package. It takes the inputs of developed target hazard _y_ and hazard matrix produced by each considered candidate scenario (events or ground motion maps) _X_ and implements LASSO regression to conduct scenario selection. (Use ```?scenario_selection``` command in R to check out the detailed function help page). Please check out [Usage](https://github.com/wltcwpf/RPSHA/wiki/Usage-for-event-selection) page for the examples of event selection.


#### ```event_haz_calc()```
This function calculates the hazard curve (annual exceedance rate curve) at a site for a given event. (Use ```?event_haz_calc``` command in R to check out the detailed function help page). **Only [BSSA14](https://doi.org/10.1193/070113EQS184M) ground motion model is available so far in the package, so the hazard curve is only based on BSSA14 model.**

Example code to run this function:
```r
# read event set and site list for some example events and sites
EventSet <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/EventSet.csv')
SiteTable <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/SiteTable.csv')
# get the first event and the first site as an example
Mag <- EventSet$Magnitude[1]
AnnualOccurrenceRate <- EventSet$AnnualOccurrenceRate[1]
Fault_type <- ifelse(EventSet$Fault_type[1] == 'R', 3, ifelse(EventSet$Fault_type[1] == 'N', 2, ifelse(EventSet$Fault_type[1] == 'SS', 1, 0)))
region <- 1
Rjb <- EventSet[1, 5] # the Rjb distance between the first event and the first site
Vs30 <- SiteTable $Vs30[1]
z1 <- SiteTable$z1[1]
# define periods
periods <- c(-1, 0) # for PGV and PGA
# define the IM levels
IM_PGV <- c(0.01, 0.173, 0.305, 5.26, 51.3, 284)
IM_PGA <- c(0.0025, 0.038, 0.128, 0.649, 2.19, 7.38)
IM_mat <- rbind(IM_PGV, IM_PGA)
# run event hazard calculation
res <- event_haz_calc(Mag = Mag, AORate= AnnualOccurrenceRate , Fault_type = Fault_type, region = 1, periods = periods, IM_mat = IM_mat , Rjb = Rjb, Vs30 = Vs30, z1 = z1)
res
```

#### ```events_hazmat_calc()```
This function reads three dataframes, Y_haz, EventSet, and SiteTable, to construct the hazard matrix _X_. The function calls the fundamental function ```event_haz_calc``` internally. (Use ```?events_hazmat_calc``` command in R to check out the detailed function help page). **Only [BSSA14](https://doi.org/10.1193/070113EQS184M) ground motion model is available so far in the package, so the hazard curve is only based on BSSA14 model.**

Example code to run this function:
```r
# read y_haz, event set and site list from cloud
y_haz <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/Y_Haz.csv')
EventSet <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/EventSet.csv')
SiteTable <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/SiteTable.csv')
# construct X hazard matrix
X_mat <- events_hazmat_calc(Y_haz = y_haz, EventSet = EventSet, SiteTable = SiteTable)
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


#### ```Haz_calc()```
This function conducts PSHA using UCERF3 source models at a given site. (Use ```?Haz_calc``` command in R to check out the detailed function help page). 

Example code to run this function:
```r
# run PSHA at a given site for three IMs at the default IM levels, and the results are saved in the output_dir directory "~/Desktop/RPSHA"
Haz_calc(slat = 36.1, slon = -118.1, Vs30 = 350, z1 = -999, periods = c(-1, 0.01, 5), output_dir = '~/Desktop/RPSHA')
# run PSHA at a given site for three IMs at the user-defined IM levels, and the results are saved in the output_dir directory "~/Desktop/RPSHA"
Haz_calc(slat = 36.5, slon = -119.5, Vs30 = 567, z1 = 1.5, periods = c(0.01, 1, 5), IM_mat = rbind(c(0.001, 0.0016), c(0.001, 0.0016), c(0.001, 0.0016)), site_name = 'Site2', output_dir = '~/Desktop/RPSHA')
```

#### ```RrupRjb()```
This function calculates rupture distance and Rjb distance for a given rectangle finite fault to the given sites. (Use ```?RrupRjb``` command in R to check out the detailed function help page). 

This function implements an algorithm proposed by David Eberly (1999, http:\www.geometrictools.com/Documentation/DistancePoint3Triangle3.pdf). The document can be downloaded from here. [DistancePoint3Triangle3.pdf](https://github.com/user-attachments/files/18514265/DistancePoint3Triangle3.pdf)

Example code to run this function:
```r
RrupRjb(fflat1 = 35.74054, fflon1 = -117.74953, fflat2 = 35.81038, fflon2 = -117.76365, fdip = 50, topd = 0, width = 13, slon = -118.1, slat = 36.1)
```



