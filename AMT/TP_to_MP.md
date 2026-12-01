# TP to MP
This example shows how to find the Medicinal Product (_MP_) concepts for a given Trade Product (_TP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-TP` with the TP concept you are starting from.

```
> (
  (
    ^ 929360031000036100 |Trade product unit of use reference set| :
      774158006 |Has product name| = X-TP
  )
  OR
  (
    (
      (
        (
          ^ 929360051000036108 |Containered trade product pack reference set| :
            774158006 |Has product name| = X-TP
        ) . 774160008 |Contains clinical drug|
      )
      OR
      (
        (
          ^ 929360051000036108 |Containered trade product pack reference set| :
            774158006 |Has product name| = X-TP
        ) . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
      )
    )
    AND ^ 929360031000036100 |Trade product unit of use reference set|
  )
)
AND ^ 929360061000036106 |Medicinal product reference set|
```

## Example
We want the MP concepts for _Coversyl_.

```
> (
  (
    ^ 929360031000036100 |Trade product unit of use reference set| :
      774158006 |Has product name| = 2933011000036107 |Coversyl|
  )
  OR
  (
    (
      (
        (
          ^ 929360051000036108 |Containered trade product pack reference set| :
            774158006 |Has product name| = 2933011000036107 |Coversyl|
        ) . 774160008 |Contains clinical drug|
      )
      OR
      (
        (
          ^ 929360051000036108 |Containered trade product pack reference set| :
            774158006 |Has product name| = 2933011000036107 |Coversyl|
        ) . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
      )
    )
    AND ^ 929360031000036100 |Trade product unit of use reference set|
  )
)
AND ^ 929360061000036106 |Medicinal product reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%5E%20929360031000036100%20%3A%20774158006%20%3D%202933011000036107%20%29%20OR%20%28%20%28%20%28%20%28%20%5E%20929360051000036108%20%3A%20774158006%20%3D%202933011000036107%20%29%20%2E%20774160008%20%29%20OR%20%28%20%28%20%5E%20929360051000036108%20%3A%20774158006%20%3D%202933011000036107%20%29%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360031000036100%20%29%20%29%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%5E%20929360031000036100%20%3A%20774158006%20%3D%204316011000036108%20%29%20OR%20%28%20%28%20%28%20%28%20%5E%20929360051000036108%20%3A%20774158006%20%3D%204316011000036108%20%29%20%2E%20774160008%20%29%20OR%20%28%20%28%20%5E%20929360051000036108%20%3A%20774158006%20%3D%204316011000036108%20%29%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360031000036100%20%29%20%29%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiAoCiAgKAogICAgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHwgOgogICAgICA3NzQxNTgwMDYgfEhhcyBwcm9kdWN0IG5hbWV8ID0gMjkzMzAxMTAwMDAzNjEwNyB8Q292ZXJzeWx8CiAgKQogIE9SCiAgKAogICAgKAogICAgICAoCiAgICAgICAgKAogICAgICAgICAgXiA5MjkzNjAwNTEwMDAwMzYxMDggfENvbnRhaW5lcmVkIHRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fCA6CiAgICAgICAgICAgIDc3NDE1ODAwNiB8SGFzIHByb2R1Y3QgbmFtZXwgPSAyOTMzMDExMDAwMDM2MTA3IHxDb3ZlcnN5bHwKICAgICAgICApIC4gNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfAogICAgICApCiAgICAgIE9SCiAgICAgICgKICAgICAgICAoCiAgICAgICAgICBeIDkyOTM2MDA1MTAwMDAzNjEwOCB8Q29udGFpbmVyZWQgdHJhZGUgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgICAgICAgICAgNzc0MTU4MDA2IHxIYXMgcHJvZHVjdCBuYW1lfCA9IDI5MzMwMTEwMDAwMzYxMDcgfENvdmVyc3lsfAogICAgICAgICkgLiA5OTkwMDAwMTEwMDAxNjgxMDcgfENvbnRhaW5zIHBhY2thZ2VkIGNsaW5pY2FsIGRydWd8IC4gNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfAogICAgICApCiAgICApCiAgICBBTkQgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHwKICApCikKQU5EIF4gOTI5MzYwMDYxMDAwMDM2MTA2IHxNZWRpY2luYWwgcHJvZHVjdCByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The second example starts from _Pegasys-RBV_ (a kit brand) and returns 3.

## How it works
This finds every TPUU with this brand, plus the TPUUs inside any CTPP with this brand, then the MPs above them. The CTPP route is needed for kit brands: the TPUUs inside a kit carry their components' brands, not the kit's.
