# TPUU to CTPP
This example shows how to find the Containered Trade Product Pack (_CTPP_) concepts for a given Trade Product Unit of Use (_TPUU_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-TPUU` with the TPUU concept you are starting from.

```
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    774160008 |Contains clinical drug| = X-TPUU
)
OR
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = X-TPUU
    )
)
```

## Example
We want the CTPP concepts for _Coversyl 5 mg tablet_.

```
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    774160008 |Contains clinical drug| = 5228011000036102 |Coversyl 5 mg tablet|
)
OR
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = 5228011000036102 |Coversyl 5 mg tablet|
    )
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360051000036108%20%3A%20774160008%20%3D%205228011000036102%20%29%20OR%20%28%20%5E%20929360051000036108%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%205228011000036102%20%29%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360051000036108%20%3A%20774160008%20%3D%207273011000036105%20%29%20OR%20%28%20%5E%20929360051000036108%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%207273011000036105%20%29%20%29" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogIF4gOTI5MzYwMDUxMDAwMDM2MTA4IHxDb250YWluZXJlZCB0cmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwgOgogICAgNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9IDUyMjgwMTEwMDAwMzYxMDIgfENvdmVyc3lsIDUgbWcgdGFibGV0fAopCk9SCigKICBeIDkyOTM2MDA1MTAwMDAzNjEwOCB8Q29udGFpbmVyZWQgdHJhZGUgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgIDk5OTAwMDAxMTAwMDE2ODEwNyB8Q29udGFpbnMgcGFja2FnZWQgY2xpbmljYWwgZHJ1Z3wgPSAoCiAgICAgICogOiA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8ID0gNTIyODAxMTAwMDAzNjEwMiB8Q292ZXJzeWwgNSBtZyB0YWJsZXR8CiAgICApCik%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 3 concepts. The second example starts from _Copegus 200 mg tablet, 1 tablet_ (a kit component) and returns 13.

## How it works
CTPPs point to their TPUU through _Contains clinical drug_. The second half finds kits whose subpack contains the TPUU.
