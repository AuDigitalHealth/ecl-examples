# CTPP to MP
This example shows how to find the Medicinal Product (_MP_) concepts for a given Containered Trade Product Pack (_CTPP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-CTPP` with the CTPP concept you are starting from.

```
> (
  (
    (
      X-CTPP . 774160008 |Contains clinical drug|
    )
    OR
    (
      X-CTPP . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
    )
  )
  AND ^ 929360031000036100 |Trade product unit of use reference set|
)
AND ^ 929360061000036106 |Medicinal product reference set|
```

## Example
We want the MP concepts for _Coversyl 5 mg tablet, 30, bottle_.

```
> (
  (
    (
      698981000168108 |Coversyl 5 mg tablet, 30, bottle| . 774160008 |Contains clinical drug|
    )
    OR
    (
      698981000168108 |Coversyl 5 mg tablet, 30, bottle| . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
    )
  )
  AND ^ 929360031000036100 |Trade product unit of use reference set|
)
AND ^ 929360061000036106 |Medicinal product reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%28%20698981000168108%20%2E%20774160008%20%29%20OR%20%28%20698981000168108%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360031000036100%20%29%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%28%2020824011000036107%20%2E%20774160008%20%29%20OR%20%28%2020824011000036107%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360031000036100%20%29%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run kit example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiAoCiAgKAogICAgKAogICAgICA2OTg5ODEwMDAxNjgxMDggfENvdmVyc3lsIDUgbWcgdGFibGV0LCAzMCwgYm90dGxlfCAuIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wKICAgICkKICAgIE9SCiAgICAoCiAgICAgIDY5ODk4MTAwMDE2ODEwOCB8Q292ZXJzeWwgNSBtZyB0YWJsZXQsIDMwLCBib3R0bGV8IC4gOTk5MDAwMDExMDAwMTY4MTA3IHxDb250YWlucyBwYWNrYWdlZCBjbGluaWNhbCBkcnVnfCAuIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wKICAgICkKICApCiAgQU5EIF4gOTI5MzYwMDMxMDAwMDM2MTAwIHxUcmFkZSBwcm9kdWN0IHVuaXQgb2YgdXNlIHJlZmVyZW5jZSBzZXR8CikKQU5EIF4gOTI5MzYwMDYxMDAwMDM2MTA2IHxNZWRpY2luYWwgcHJvZHVjdCByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The kit example starts from _Pegasys-RBV (4 x 135 microgram syringes, 140 x 200 mg tablets), 1 pack_ (a kit) and returns 3.

## How it works
This takes the CTPP's TPUUs (for a kit, the TPUUs in each subpack), then their ancestors in the MP reference set. A kit returns the MPs of all its components.
