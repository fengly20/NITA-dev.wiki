NITA operates on pixels, for each NITA run the algorithm takes in a time series for one pixel and returns a `results_cell` for that pxiel. `results_cell` is a Matlab `cell` object contains 10 elements. A typical `results_cell` looks like this: 

```
>> results_cell = nita_px(nita_input_arguments);
>> results_cell

results_cell =

  1×10 cell array

    {[3]}    {4×1 double}    {4×1 double}    {[0.1684]}    {[0.0690]}    {[0.0664]}    {3×1 double}    {3×1 double}    {3×1 double}    {89×2 double} 
```

Below table explains what are the `results_cell` in details:

|cell index|value name|value type|notes
|---|---|---|---
|1|complexity|1*1 vector|Number of segments for NITA piecewise fit. 
|2|knot set|n*1 vector|A set of dates indicating breakpoints in NITA piecewise fit. 
|3|coefficient set|n*1 vector|A set of values corresponding breakpoints in NITA piecewise fit. 
|4|mean absolute error for single line fit|1*1 vector|Mean absolute error for single line fit.
|5|mean absolute error for piecewise fit|1*1 vector|Mean absolute error for NITA piecewise fit.
|6|noise|1*1 vector|Noise of the given time series. 
|7|rises|(n-1)*1 vector|Differences between adjacent elements in coefficient set. 
|8|runs|(n-1)*1 vector|Differences between adjacent elements in knot set in the unit of distribute date. 
|9|runs days|(n-1)*1 vector|Differences between adjacent elements in knot set in the unit of calendar days. 
|10|points|m*1 vector|x-y points used in NITA piecewise fit.  