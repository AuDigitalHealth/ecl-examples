# CTPP to MPUU
This example shows how to find the Medicinal Product Unit of Use (_MPUU_) concepts for a given Containered Trade Product Pack (_CTPP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-CTPP` with the CTPP concept you are starting from.

```
> (
  (
    X-CTPP . 774160008 |Contains clinical drug|
  )
  OR
  (
    X-CTPP . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
  )
)
AND ^ 929360071000036103 |Medicinal product unit of use reference set|
```

## Example
We want the MPUU concepts for _Coversyl 5 mg tablet, 30, bottle_.

```
> (
  (
    698981000168108 |Coversyl 5 mg tablet, 30, bottle| . 774160008 |Contains clinical drug|
  )
  OR
  (
    698981000168108 |Coversyl 5 mg tablet, 30, bottle| . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
  )
)
AND ^ 929360071000036103 |Medicinal product unit of use reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20698981000168108%20%2E%20774160008%20%29%20OR%20%28%20698981000168108%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360071000036103" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%2020824011000036107%20%2E%20774160008%20%29%20OR%20%28%2020824011000036107%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360071000036103" target="_blank" rel="noopener">Run kit example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiAoCiAgKAogICAgNjk4OTgxMDAwMTY4MTA4IHxDb3ZlcnN5bCA1IG1nIHRhYmxldCwgMzAsIGJvdHRsZXwgLiA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8CiAgKQogIE9SCiAgKAogICAgNjk4OTgxMDAwMTY4MTA4IHxDb3ZlcnN5bCA1IG1nIHRhYmxldCwgMzAsIGJvdHRsZXwgLiA5OTkwMDAwMTEwMDAxNjgxMDcgfENvbnRhaW5zIHBhY2thZ2VkIGNsaW5pY2FsIGRydWd8IC4gNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfAogICkKKQpBTkQgXiA5MjkzNjAwNzEwMDAwMzYxMDMgfE1lZGljaW5hbCBwcm9kdWN0IHVuaXQgb2YgdXNlIHJlZmVyZW5jZSBzZXR8" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The kit example starts from _Pegasys-RBV (4 x 135 microgram syringes, 140 x 200 mg tablets), 1 pack_ (a kit) and returns 2.

## How it works
This takes the CTPP's TPUUs (for a kit, the TPUUs in each subpack), then the MPUUs above them.
