As mentioned in [NITA Metrics](https://github.com/fengly20/NITA-dev/wiki/NITA-Metrics) page, the metrics computation is performed for each pixel in your image stack thus each pixel has a set of metrics as disturbance date, disturbance magnitude, and etc. (if there's a disturbance). Just know metrics for each pixel may not be very intuitive and easy to interpret, so a set of `metric image functions` are provided to create `metric images` -- a spatial map that shows interested metric for the image stack extent. Some of the `metric images` may contain direct information of desired landscape dynamics while some others are more for diagnostic purposes. Below is a complete list of available easy-to-get `metric images`:  

### Production metrics images: 

* disturbance date image: 

  Three options are available for the disturbance date image: 

    * `'beginning'`: return start date of disturbance as disturbance date

    * `'end'`: return end date of disturbance as disturbance date 

    * `'middle'`: return mid date between start date and end date of disturbance as disturbance date

* disturbance duration image  

* disturbance magnitude image 

* disturbance slope image

* post disturbance slope image 

* value change image 
  
  The value of change can be calculated as: 
  
    * from beginning of the time series to the end 
  
    * from beginning of the time series to a given date 
  
    * from a given date to a later given date 
 
    * from a given date to the end of the time series 

  Also, three options are available for return values: 
  
    * `'diff'` -- return the difference between start date and end date 
 
    * `'change_percent'` -- return the difference in percentage between start date and end date 

    * `'value'` -- return the vi value on end date 
  
* recovery images 

  The number of recovery years can be user defined. 

  Also, three options are available for return values: 
  
    * `'diff'` -- return the difference between disturbance nadir date and recovery date  
 
    * `'change_percent'` -- return the difference in percentage between disturbance nadir date and recovery date  

    * `'value'` -- return the vi value on the recovery date 
  
* recovery comparison image  

  The images show how much percent is the vi value at recovery date compare to disturbance beginning date. The number of recovery years can be user defined. 


### Diagnostic metric images: 

* complexity image

* linear error image

* noise image 

* bailcut image (normalized linear error image)

* head image (first date vi image)

* tail image (last date vi image)

* sum rises image (sum of absolute rises)
