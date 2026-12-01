# TPUU to MPP
This example shows how to find the Medicinal Product Pack (_MPP_) concepts for a given Trade Product Unit of Use (_TPUU_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-TPUU` with the TPUU concept you are starting from.

```
> (
  (
    ^ 929360041000036105 |Trade product pack reference set| :
      774160008 |Contains clinical drug| = X-TPUU
  )
  OR
  (
    ^ 929360041000036105 |Trade product pack reference set| :
      999000011000168107 |Contains packaged clinical drug| = (
        * : 774160008 |Contains clinical drug| = X-TPUU
      )
  )
)
AND ^ 929360081000036101 |Medicinal product pack reference set|
```

## Example
We want the MPP concepts for _Coversyl 5 mg tablet_.

```
> (
  (
    ^ 929360041000036105 |Trade product pack reference set| :
      774160008 |Contains clinical drug| = 5228011000036102 |Coversyl 5 mg tablet|
  )
  OR
  (
    ^ 929360041000036105 |Trade product pack reference set| :
      999000011000168107 |Contains packaged clinical drug| = (
        * : 774160008 |Contains clinical drug| = 5228011000036102 |Coversyl 5 mg tablet|
      )
  )
)
AND ^ 929360081000036101 |Medicinal product pack reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%5E%20929360041000036105%20%3A%20774160008%20%3D%205228011000036102%20%29%20OR%20%28%20%5E%20929360041000036105%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%205228011000036102%20%29%20%29%20%29%20AND%20%5E%20929360081000036101" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%5E%20929360041000036105%20%3A%20774160008%20%3D%207273011000036105%20%29%20OR%20%28%20%5E%20929360041000036105%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%207273011000036105%20%29%20%29%20%29%20AND%20%5E%20929360081000036101" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiAoCiAgKAogICAgXiA5MjkzNjAwNDEwMDAwMzYxMDUgfFRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fCA6CiAgICAgIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wgPSA1MjI4MDExMDAwMDM2MTAyIHxDb3ZlcnN5bCA1IG1nIHRhYmxldHwKICApCiAgT1IKICAoCiAgICBeIDkyOTM2MDA0MTAwMDAzNjEwNSB8VHJhZGUgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgICAgOTk5MDAwMDExMDAwMTY4MTA3IHxDb250YWlucyBwYWNrYWdlZCBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgICAqIDogNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9IDUyMjgwMTEwMDAwMzYxMDIgfENvdmVyc3lsIDUgbWcgdGFibGV0fAogICAgICApCiAgKQopCkFORCBeIDkyOTM2MDA4MTAwMDAzNjEwMSB8TWVkaWNpbmFsIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 2 concepts. The second example starts from _Copegus 200 mg tablet, 1 tablet_ (a kit component) and returns 13.

## How it works
This finds the TPPs that contain the TPUU, then the MPPs above them. Going through the TPPs keeps only pack sizes this brand is actually sold in. Going through the MPUU would also return MPPs for other brands' pack sizes: 3 instead of 2 for this example.
