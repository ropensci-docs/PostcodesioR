# Random postcode

Returns a random postcode and all available data for that postcode.

## Usage

``` r
random_postcode(outcode = NULL)
```

## Arguments

- outcode:

  A string. Filters random postcodes by outcode. Returns null if invalid
  outcode. Optional.

## Value

A list with a random postcode with corresponding characteristics.

## See also

[`postcode_lookup`](https://docs.ropensci.org/PostcodesioR/reference/postcode_lookup.md)
for documentation.

## Examples

``` r
# \donttest{
random_postcode()
#> $postcode
#> [1] "TA6 6AR"
#> 
#> $quality
#> [1] 1
#> 
#> $eastings
#> [1] 329905
#> 
#> $northings
#> [1] 136056
#> 
#> $country
#> [1] "England"
#> 
#> $nhs_ha
#> [1] "South West"
#> 
#> $longitude
#> [1] -3.002879
#> 
#> $latitude
#> [1] 51.11948
#> 
#> $european_electoral_region
#> [1] "South West"
#> 
#> $primary_care_trust
#> [1] "Somerset"
#> 
#> $region
#> [1] "South West"
#> 
#> $lsoa
#> [1] "Sedgemoor 013D"
#> 
#> $msoa
#> [1] "Sedgemoor 013"
#> 
#> $incode
#> [1] "6AR"
#> 
#> $outcode
#> [1] "TA6"
#> 
#> $parliamentary_constituency
#> [1] "Bridgwater"
#> 
#> $parliamentary_constituency_2024
#> [1] "Bridgwater"
#> 
#> $senedd_constituency
#> NULL
#> 
#> $senedd_constituency_no
#> NULL
#> 
#> $admin_district
#> [1] "Somerset"
#> 
#> $parish
#> [1] "Bridgwater"
#> 
#> $admin_county
#> NULL
#> 
#> $date_of_introduction
#> [1] "198001"
#> 
#> $date_of_termination
#> NULL
#> 
#> $index_of_multiple_deprivation
#> [1] 2820
#> 
#> $admin_ward
#> [1] "Bridgwater South"
#> 
#> $ced
#> NULL
#> 
#> $ccg
#> [1] "NHS Somerset"
#> 
#> $nuts
#> [1] "Somerset"
#> 
#> $pfa
#> [1] "Avon and Somerset"
#> 
#> $nhs_region
#> [1] "South West"
#> 
#> $ttwa
#> [1] "Bridgwater"
#> 
#> $national_park
#> [1] "England (non-National Park)"
#> 
#> $bua
#> [1] "Bridgwater"
#> 
#> $icb
#> [1] "NHS Somerset Integrated Care Board"
#> 
#> $cancer_alliance
#> [1] "Somerset, Wiltshire, Avon and Gloucestershire"
#> 
#> $lsoa11
#> [1] "Sedgemoor 013D"
#> 
#> $msoa11
#> [1] "Sedgemoor 013"
#> 
#> $lsoa21
#> [1] "Sedgemoor 013D"
#> 
#> $msoa21
#> [1] "Sedgemoor 013"
#> 
#> $oa21
#> [1] "E00148207"
#> 
#> $ruc11
#> [1] "(England/Wales) Urban city and town"
#> 
#> $ruc21
#> [1] "Urban: Nearer to a major town or city"
#> 
#> $lep1
#> [1] "Heart of the South West"
#> 
#> $lep2
#> NULL
#> 
#> $codes
#> $codes$admin_district
#> [1] "E06000066"
#> 
#> $codes$admin_county
#> [1] "E99999999"
#> 
#> $codes$admin_ward
#> [1] "E05014345"
#> 
#> $codes$parish
#> [1] "E04008655"
#> 
#> $codes$parliamentary_constituency
#> [1] "E14001126"
#> 
#> $codes$parliamentary_constituency_2024
#> [1] "E14001126"
#> 
#> $codes$ccg
#> [1] "E38000150"
#> 
#> $codes$ccg_id
#> [1] "11X"
#> 
#> $codes$ced
#> [1] "E99999999"
#> 
#> $codes$nuts
#> [1] "TLK62"
#> 
#> $codes$lsoa
#> [1] "E01029100"
#> 
#> $codes$msoa
#> [1] "E02006073"
#> 
#> $codes$lau2
#> [1] "E06000066"
#> 
#> $codes$pfa
#> [1] "E23000036"
#> 
#> $codes$nhs_region
#> [1] "E40000006"
#> 
#> $codes$ttwa
#> [1] "E30000176"
#> 
#> $codes$national_park
#> [1] "E65000001"
#> 
#> $codes$bua
#> [1] "E63013044"
#> 
#> $codes$icb
#> [1] "E54000038"
#> 
#> $codes$cancer_alliance
#> [1] "E56000033"
#> 
#> $codes$lsoa11
#> [1] "E01029100"
#> 
#> $codes$msoa11
#> [1] "E02006073"
#> 
#> $codes$lsoa21
#> [1] "E01029100"
#> 
#> $codes$msoa21
#> [1] "E02006073"
#> 
#> $codes$oa21
#> [1] "E00148207"
#> 
#> $codes$ruc11
#> [1] "C1"
#> 
#> $codes$ruc21
#> [1] "UN1"
#> 
#> $codes$lep1
#> [1] "E37000016"
#> 
#> $codes$lep2
#> NULL
#> 
#> 
random_postcode("N1")
#> $postcode
#> [1] "N1 1NN"
#> 
#> $quality
#> [1] 1
#> 
#> $eastings
#> [1] 531630
#> 
#> $northings
#> [1] 183943
#> 
#> $country
#> [1] "England"
#> 
#> $nhs_ha
#> [1] "London"
#> 
#> $longitude
#> [1] -0.103385
#> 
#> $latitude
#> [1] 51.53905
#> 
#> $european_electoral_region
#> [1] "London"
#> 
#> $primary_care_trust
#> [1] "Islington"
#> 
#> $region
#> [1] "London"
#> 
#> $lsoa
#> [1] "Islington 020B"
#> 
#> $msoa
#> [1] "Islington 020"
#> 
#> $incode
#> [1] "1NN"
#> 
#> $outcode
#> [1] "N1"
#> 
#> $parliamentary_constituency
#> [1] "Islington South and Finsbury"
#> 
#> $parliamentary_constituency_2024
#> [1] "Islington South and Finsbury"
#> 
#> $senedd_constituency
#> NULL
#> 
#> $senedd_constituency_no
#> NULL
#> 
#> $admin_district
#> [1] "Islington"
#> 
#> $parish
#> [1] "Islington, unparished area"
#> 
#> $admin_county
#> NULL
#> 
#> $date_of_introduction
#> [1] "200707"
#> 
#> $date_of_termination
#> NULL
#> 
#> $index_of_multiple_deprivation
#> [1] 12607
#> 
#> $admin_ward
#> [1] "St Mary's & St James'"
#> 
#> $ced
#> NULL
#> 
#> $ccg
#> [1] "NHS West and North London"
#> 
#> $nuts
#> [1] "Islington"
#> 
#> $pfa
#> [1] "Metropolitan Police"
#> 
#> $nhs_region
#> [1] "London"
#> 
#> $ttwa
#> [1] "London"
#> 
#> $national_park
#> [1] "England (non-National Park)"
#> 
#> $bua
#> [1] "Islington"
#> 
#> $icb
#> [1] "NHS West and North London Integrated Care Board"
#> 
#> $cancer_alliance
#> [1] "North Central London"
#> 
#> $lsoa11
#> [1] "Islington 020B"
#> 
#> $msoa11
#> [1] "Islington 020"
#> 
#> $lsoa21
#> [1] "Islington 020B"
#> 
#> $msoa21
#> [1] "Islington 020"
#> 
#> $oa21
#> [1] "E00013926"
#> 
#> $ruc11
#> [1] "(England/Wales) Urban major conurbation"
#> 
#> $ruc21
#> [1] "Urban: Nearer to a major town or city"
#> 
#> $lep1
#> [1] "London"
#> 
#> $lep2
#> NULL
#> 
#> $codes
#> $codes$admin_district
#> [1] "E09000019"
#> 
#> $codes$admin_county
#> [1] "E99999999"
#> 
#> $codes$admin_ward
#> [1] "E05013710"
#> 
#> $codes$parish
#> [1] "E43000209"
#> 
#> $codes$parliamentary_constituency
#> [1] "E14001306"
#> 
#> $codes$parliamentary_constituency_2024
#> [1] "E14001306"
#> 
#> $codes$ccg
#> [1] "E38000240"
#> 
#> $codes$ccg_id
#> [1] "93C"
#> 
#> $codes$ced
#> [1] "E99999999"
#> 
#> $codes$nuts
#> [1] "TLI43"
#> 
#> $codes$lsoa
#> [1] "E01002794"
#> 
#> $codes$msoa
#> [1] "E02000573"
#> 
#> $codes$lau2
#> [1] "E09000019"
#> 
#> $codes$pfa
#> [1] "E23000001"
#> 
#> $codes$nhs_region
#> [1] "E40000003"
#> 
#> $codes$ttwa
#> [1] "E30000234"
#> 
#> $codes$national_park
#> [1] "E65000001"
#> 
#> $codes$bua
#> [1] "E63011980"
#> 
#> $codes$icb
#> [1] "E54000071"
#> 
#> $codes$cancer_alliance
#> [1] "E56000027"
#> 
#> $codes$lsoa11
#> [1] "E01002794"
#> 
#> $codes$msoa11
#> [1] "E02000573"
#> 
#> $codes$lsoa21
#> [1] "E01002794"
#> 
#> $codes$msoa21
#> [1] "E02000573"
#> 
#> $codes$oa21
#> [1] "E00013926"
#> 
#> $codes$ruc11
#> [1] "A1"
#> 
#> $codes$ruc21
#> [1] "UN1"
#> 
#> $codes$lep1
#> [1] "E37000051"
#> 
#> $codes$lep2
#> NULL
#> 
#> 
# }
```
