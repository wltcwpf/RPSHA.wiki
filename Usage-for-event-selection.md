This section uses four examples to illustrate the utilization of the _**RPSHA**_ package for event selection. The four examples describe four usage cases. 

### Case 1 (no MR hazards)
In this example, we assume that users don't care about magnitude/distance hazard distribution but just want to recover the target hazards. We also assume that the users have _y_ (the target hazards for the region) and _X_ (the hazard matrix produced by the considered event set) externally and only would like to use the package for event selection. Then they can simply run the following command: 
```r
# read example external y and X from a shared Google drive

# y_haz has four columns: IM_type, IM_level, SiteName, and AnnualExceedanceRate
y_haz <- read.csv('https://docs.google.com/uc?id=1NZwlaUMsntCC4sWdSBLc0-9ZhFLVy_E3&export=download') 

# X_haz has the first three columns (IM_type, IM_level, and SiteName) and is followed by 6876 columns (each column is the produced hazard by each considered event). 
# you need to download the file from "https://drive.google.com/file/d/1b_vxrXVSW4h0u_hzcrLif6CvQthj2ZO1/view?usp=sharing" as it is too large to be allowed directly reading from Goolge cloud
X_haz <- read.csv(path_to_X_haz.csv) 

# run event selection
res <- event_selection(Y= y_haz[,4], X = X_haz[,-c(1:3)], target_num = 50) # select 50 events out of 6879 considered events
```



### Import _y_ externally 


## 