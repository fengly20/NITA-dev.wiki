NITA operates on pixels, for each NITA run the algorithm returns a `results_cell` which is a Matlab `cell` object contains 9 elements. A typical `results_cell` looks like this: 

```
>> results_cell = nita_px(nita_input_arguments);
>> results_cell

results_cell =

  1×9 cell array

    {[3]}    {4×1 double}    {4×1 double}    {[0.1684]}    {[0.0690]}    {[0.0664]}    {3×1 double}    {3×1 double}    {3×1 double}
```

Below table explains what are the `results_cell` in details:
 