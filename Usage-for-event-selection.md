This section first briefly describes our proposed method for event selection and then uses three examples to illustrate the utilization of the _**RPSHA**_ package to conduct event selection. The three examples describe three different usage cases where users need to prepare different types of input files.


## Basics of methodology 
The event selection is a typical variable selection (or reduction) problem, where the variables (or predictors) are considered events. [Han and Davidson (2012)](https://doi.org/10.1002/eqe.2179) proposed a mixed-integer linear optimization method for event selection. The issues with the method are that it is not very computationally efficient and it is not flexible enough to easily incorporate additional objectives and constraints, such as preserving magnitude and/or distance hazard distributions and matching multiple intensity measures (multi-IMs) hazard simultaneously. Thus, we propose a new more efficient method for event selection. 
 
We model event selection differently and convert it to a linear regression problem. And then we propose to use [LASSO](https://www.jstor.org/stable/2346178) (Least Absolute Shrinkage and Selection Operator) to more efficiently select subset events. 

For a typical linear regression, it is usually expressed by

_y_ = _X_ $\beta$ + $\varepsilon$

where _y_ is the response vector and _X_ is the predictor matrix. We can interpret that each column in _X_ is a prediction vector for the response by a single predictor, $\beta$ is the weight (or usually called coefficient) for each predictor, and ![eps] is the remaining error. The length of ![beta] is the same as the number of columns (or predictors) in _X_. In linear regression, we seek the best weight ![beta] for each predictor to minimize the sum of squared errors (or maximum likelihood).

For event selection, we convert the target regional multi-IMs hazard curves (and magnitude/distance hazard distributions if they need to be preserved as well) into a long column vector for _y_, and then convert the corresponding hazard curves from each considered event into a column vector in _X_. Since we need to find the best coefficients and more importantly select subset events, the linear regression would not work. LASSO is a regularized regression that has the variable selection feature and meets our needs perfectly! LASSO seeks the best weight ![beta] for each predictor like linear regression and furthermore, it also constrains the sum of absolute ![beta] to be less than a number to select events,

![f2]

where ![alpha] is a user-defined parameter. By applying the method of Lagrange multipliers, we would have the objective function as,

![f4]

The selected events will have non-zero coefficients and the unselected events will have zero coefficients. Note a smaller ![alpha] will lead to more reduction and fewer selected events. The ![beta] is interpreted as an adjusted annual occurrence rate multiplier. Please note that the non-zero ![beta] from LASSO is not necessarily positive, however, physically a rate multiplier must be positive (there is no meaning for a negative annual occurrence rate for an event). Therefore, we add an additional constraint into LASSO, 

![f3]

Therefore, the event selection becomes quite simple: prepare _y_ and _X_ and then run the constrained LASSO. The next section will talk about different usage cases to implement LASSO to select subset events.

[f1]:https://chart.apis.google.com/chart?cht=tx&chl=y=X\beta%2B\varepsilon
[beta]:https://chart.apis.google.com/chart?cht=tx&chl=\beta
[alpha]:https://chart.apis.google.com/chart?cht=tx&chl=\alpha
[eps]:https://chart.apis.google.com/chart?cht=tx&chl=\varepsilon
[f2]:https://chart.apis.google.com/chart?cht=tx&chl=\sum|\beta|%3C\alpha
[f3]:https://chart.apis.google.com/chart?cht=tx&chl=\beta\geq0
[f4]:https://chart.apis.google.com/chart?cht=tx&chl=argmin_{\beta}|y-X\beta|_2^2%2B\alpha|\beta|_1



## Usage cases

### Usage case 1 (users specify _y_ and _X_)
In this case, we assume that users don't consider magnitude/distance hazard distribution but only want to recover the target hazards. We also assume that the users calculate _y_ (the target hazards for the region) and _X_ (the hazard matrix produced by the considered event set) externally and only would like to use the package for event selection. 
#### Input files 
**1**, target hazard file for _y_

**2**, hazard matrix file for _X_

Then they can simply run the following command: 
```r
# y_haz has four columns: IM_type, IM_level, SiteName, and AnnualExceedanceRate
y_haz <- read.csv('https://docs.google.com/uc?id=1xPQYmBLL-C7WZJM_L777f4Mi-HCxy2Zy&export=download')

# X_haz has the first three columns (IM_type, IM_level, and SiteName) and is followed by 5,650 columns (each column is the produced hazard by each considered event). 
# you need to download the file from "https://drive.google.com/file/d/1xhan3U1nDPd-BpWTdeFHgoYZQtS2ZUSf/view?usp=sharing" as it is too large to be allowed directly read from Google cloud
X_haz <- read.csv(path_to_X_haz.csv) 

# run event selection
res <- scenario_selection(Y = as.matrix(y_haz[,4]), X = as.matrix(X_haz[,-c(1:3)]), num_lambda = 1000) # a series of selected scenarios are returned 
# plot error metrics versus number of selected scenarios to determine the "best" number of selected scenario
par(mfrow = c(1, 3))
plot(res$errors_mat[,1], res$errors_mat[,2], log = 'y', type = 'l',
     xlab = 'Number of selected scenarios', ylab = 'Mean of squared logarithmic errors')
plot(res$errors_mat[,1], res$errors_mat[,3], log = 'y', type = 'l',
     xlab = 'Number of selected scenarios', ylab = 'Mean of absolute logarithmic relative errors')
plot(res$errors_mat[,1], res$errors_mat[,4], log = 'y', type = 'l',
     xlab = 'Number of selected scenarios', ylab = 'Mean of absolute arithmetic relative errors')

# extract the adjusted rate multipliers for one set of selected scenarios
res$betas[,95]
```

Another example (being used to compare with the performance of [Han and Davidson (2012)](https://doi.org/10.1002/eqe.2179) method) is shown below: 
```r
# read y and only get PGV
y_haz <- read.csv('https://docs.google.com/uc?id=1e2PkBTZrbLrrdn8jD4Ie6U5PA-JtaweI&export=download')

# read X. please download the file from "https://drive.google.com/file/d/1ZFtONOIUMjLGJgyNczfg-oiBW3ZlcobK/view?usp=sharing" as it is too large to be allowed directly read from Google cloud
X_haz <- read.csv(path_to_X_haz.csv) 

# run event selection
res <- scenario_selection(Y = as.matrix(1/y_haz[y_haz$IM_type=='PGV', 2]), X = as.matrix(X_haz[X_haz$IM_type=='PGV',-c(1:3)])) 

# extract the adjusted rate multipliers for one set of selected scenarios
betas  <- res$betas[,102]

# find the indices of selected events
which(betas > 0)
```


### Usage case 2 (users specify _y_ but not _X_)
In this case, the magnitude/distance hazard distributions are not considered either. However, we assume that the users only provide _y_ (the target hazards for the region) not _X_ (the hazard matrix produced by the considered event set). So users would need to run some functions from the package to construct _X_ before running the routine for event selection. Users would need to provide a file storing all considered events and a file storing the site's information (e.g., Vs30, z1, etc.) and then run the function ```events_hazmat_calc()``` (or more fundamental function ```event_haz_calc()``` for one event) to calculate the hazard (annual exceedance rate) and construct the _X_ matrix. **Note, only [BSSA14](https://doi.org/10.1193/070113EQS184M) ground motion model is coded so far in the package, so the construction of hazard curves for each event only considers this single ground motion model.**
#### Input files
**1**, target hazard file for _y_

**2**, site table file

**3**, event set file

The example code, in this case, is shown below:
```r
# read y_haz from a Github repository, which has four columns: IM_type, IM_level, SiteName, and AnnualExceedanceRate
y_haz <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/Y_Haz.csv')

# read a site file from a Github repository. The site file contains five columns: SiteName, Lon, Lat, Vs30, z1. 
# Currently, only [BSSA14](https://doi.org/10.1193/070113EQS184M) ground motion model is considered, so only Vs30 and z1 are needed.
SiteTable <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/SiteTable.csv')

# read an event set file, in which it contains, EventID, Magnitude, AnnualOccurrenceRate, Fault_type, and distances from the event to each of the sites in the region. (There are 169 sites and 169 distance columns).
EventSet <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/EventSet.csv')

# calculate hazard matrix 
X_haz <- events_hazmat_calc(Y_haz = y_haz, EventSet = EventSet, SiteTable = SiteTable)

# run event selection
res <- scenario_selection(Y = as.matrix(y_haz[,4]), X = as.matrix(X_haz[,-c(1:3)])) 
```


### Usage case 3 (users specify _y_ and disaggregations but not _X_)
In this case, users would like to preserve the magnitude/distance hazard distributions and recover the hazards when selecting subset events. Then a few additional codes and files are needed to construct the magnitude/distance hazard distributions. Since the magnitude/distance hazard distributions are in a similar manner as disaggregation, thus, the disaggregation results are necessary. **Note, only [BSSA14](https://doi.org/10.1193/070113EQS184M) ground motion model is coded so far in the package, so the construction of hazard curves for each event only considers this single ground motion model.**
#### Input files
**1**, target hazard file for _y_

**2**, hazard matrix file for _X_ (optional if it has been pre-calculated)

**3**, disaggregation results file 

**4**, site table file

**5**, event set file

The example codes are shown below: 
```r
# read files
y_haz <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/Y_Haz.csv')
y <- y_haz$AnnualExceedanceRate
X_haz <- read.csv(path_to_X_haz.csv)  # if pre-calcualted 
SiteTable <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/SiteTable.csv')
EventSet <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/EventSet.csv')

# read disaggregation file, which contains ReturnPeriod, AnnualExceedanceRate, IM_level, IM_type, SiteName, R_distance, Magnitude, HazardContribution, and Epsilon_bar (no need for event selection)
y_Deagg <- read.csv('https://raw.githubusercontent.com/wltcwpf/Dataset/main/RPSHA/Y_Deagg.csv')

# calculate hazard matrix (if not pre-calculated)
X_haz <- events_hazmat_calc(Y_haz = y_haz, EventSet = EventSet, SiteTable = SiteTable)

# develop Y MR hazard distributions
y_MR_hazd <- Deagg_to_MR_Hazd(Deagg_df = y_Deagg)
y <- c(y, y_MR_hazd$Hazd)

# develop X MR hazard distributions from each event in EventSet
X_MR <- matrix(data = 0, nrow = nrow(y_MR_hazd), ncol = nrow(EventSet))
running_percentages <- round(quantile(seq(1, nrow(EventSet)), probs = seq(0, 1, 0.01)))
for (i in 1:nrow(EventSet)) {
  Fault_type <- ifelse(EventSet$Fault_type[i] == 'R', 3, 
                       ifelse(EventSet$Fault_type[i] == 'N', 2, 
                              ifelse(EventSet$Fault_type[i] == 'SS', 1, 0)))
  Sitelist <- SiteTable[c('SiteName', 'Vs30', 'z1')]
  Sitelist$Rjb <- as.numeric(EventSet[i, -c(1:4)])
  tmp_event_MR <- Event_to_MR_Hazd(MR_Hazd = y_MR_hazd, Mag = EventSet$Magnitude[i], 
                                   AnnualOccurrenceRate = EventSet$AnnualOccurrenceRate[i], 
                                   Fault_type = Fault_type, region = 1, Sitelist = Sitelist)
  X_MR[, i] <- tmp_event_MR$Hazd_event
  if (i %in% running_percentages) {
    print(paste0('The calculation is completed by ', 
                 names(running_percentages)[which(running_percentages == i)]))
  }
}
X <- rbind(as.matrix(X_haz[,-c(1:3)]), as.matrix(X_MR))

# run event selection
res <- scenario_selection(Y = as.matrix(y), X = as.matrix(X)) 
```


