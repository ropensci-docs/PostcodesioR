# Random place

Returns a random place and all associated data

## Usage

``` r
random_place()
```

## Value

A data frame describing a random place and all associated data.

## See also

[`place_lookup`](https://docs.ropensci.org/PostcodesioR/reference/place_lookup.md)
for documentation.

## Examples

``` r
# \donttest{
random_place()
#>                   code          name_1 name_1_lang name_2 name_2_lang
#> 1 osgb4000000074560341 Castleford Ings        NULL   NULL        NULL
#>      local_type outcode county_unitary county_unitary_type district_borough
#> 1 Suburban Area    WF10           NULL                NULL        Wakefield
#>   district_borough_type                   region country longitude latitude
#> 1  MetropolitanDistrict Yorkshire and the Humber England  -1.34706 53.72893
#>   eastings northings min_eastings min_northings max_eastings max_northings
#> 1   443176    426035       442398        425806       443842        426494
# }
```
