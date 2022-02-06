This section uses four examples to illustrate the utilization of the _**RPSHA**_ package for event selection. The four examples describe four usage cases. 

### Case 1 (no MR hazards)
In this example, we assume that users don't care about magnitude/distance hazard distribution but just want to recover the target hazards. We also assume that the users have _y_ (the target hazards for the region) and _X_ (the hazard matrix produced by the considered event set) externally and only would like to use the package for event selection. Then they can simply run the following command: 
```r
# read example external y and X from a shared Google drive
y_haz <- read.csv('https://docs.google.com/uc?id=1NZwlaUMsntCC4sWdSBLc0-9ZhFLVy_E3&export=download') #  y_haz has four columns: IM_type, IM_level, SiteName, and AnnualExceedanceRate
X_haz <- read.csv('https://docs.google.com/uc?id=1b_vxrXVSW4h0u_hzcrLif6CvQthj2ZO1&export=download')


```



### Import _y_ externally 


## 