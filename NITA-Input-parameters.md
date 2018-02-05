|Input parameter|Explanation|Default
|--|---|---
|*prctile*|Inspired by quantile regression. Allows user to determine whether to fit median or other quantiles of data. Particularly useful when spectral index noise is not normally distributed.|50
|*bail_thresh*|Only add breakpoints to single-segment trajectory if the ratio of error of the initial linear fit to time series noise is greater than bail_thresh value. Improves computational efficiency and reduces likelihood of overfitting noise.|1
|*max_segment*|Maximum number of segments added in NITA build subroutine.|10
|*filt_dist*|Temporal kernel over which a 1-D median filter is applied to each fit’s error in NITA build subroutine. Higher values will reduce sensitivity to noise but also to acute disturbances and recoveries.|3
|*penalty*|Multiplier to control severity of the Bayesian Information Criterion. Higher values result in prioritization of model simplicity (i.e., fewer segments).|1