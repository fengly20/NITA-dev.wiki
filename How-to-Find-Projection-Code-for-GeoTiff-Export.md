A projection code is needed when exporting GeoTiff in MATLAB, which is subject to change depending on the location of study area. Using a wrong projection code may result in spatial mismatch of the exported GeoTiff file. Below demonstrate a simple way of finding appropriate projection code using information from input image stack. 

## Find projection information 

First we need to find the projection information from the input image stack using MATLAB function `geotiffinfo`. 

```
>> info = geotiffinfo('./input/ak_tanana_NBR_stack_GEE.tif')

info = 

  struct with fields:

             Filename: 'D:\Feng\alaska\input\ak_tanana_NBR_stack_GEE.tif'
          FileModDate: '24-Mar-2018 21:01:06'
             FileSize: 1.5911e+09
               Format: 'tif'
        FormatVersion: []
               Height: 768
                Width: 697
             BitDepth: 32
            ColorType: 'grayscale'
            ModelType: 'ModelTypeProjected'
                  PCS: 'WGS 84 / UTM zone 7N'
           Projection: 'UTM zone 7N'
               MapSys: 'UTM_NORTH'
                 Zone: 7
         CTProjection: 'CT_TransverseMercator'
             ProjParm: [7×1 double]
           ProjParmId: {7×1 cell}
                  GCS: 'WGS 84'
                Datum: 'World Geodetic System 1984'
            Ellipsoid: 'WGS 84'
            SemiMajor: 6378137
            SemiMinor: 6.3568e+06
                   PM: 'Greenwich'
    PMLongToGreenwich: 0
            UOMLength: 'metre'
    UOMLengthInMeters: 1
             UOMAngle: 'degree'
    UOMAngleInDegrees: 1
            TiePoints: [1×1 struct]
           PixelScale: [3×1 double]
           SpatialRef: [1×1 map.rasterref.MapCellsReference]
            RefMatrix: [3×2 double]
          BoundingBox: [2×2 double]
         CornerCoords: [1×1 struct]
         GeoTIFFCodes: [1×1 struct]
          GeoTIFFTags: [1×1 struct]
```

## Find the projection code

From above printed information, we can find the projection coordinate system used for input image stack is `WGS 84 / UTM zone 7N` in line `PCS`. Next step is to find the projection code corresponding to the `WGS 84 / UTM zone 7N`. We use below website to find the code: 

http://geotiff.maptools.org/spec/geotiff6.html
 
The web page contains a long list of projection code for different map projections. A quick way to find the code is to construct a search term as below and do a web page search:

`PCS_[GCS abbreviation]_UTM_zone_[zone number]`

In above case the `GCS abbreviation` is `WGS84` and the zone number is `7N` so the search term we constructed is:

`PCS_WGS84_UTM_zone_7N`

Then we copy the term and do a web page search (`ctrl+f`) as below: 

![](https://github.com/fengly20/NITA-dev/blob/master/docs/wiki_pics/1.jpg)

So the projection code we need to find for GeoTiff export is `32607`. 




    