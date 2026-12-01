# MPUU to MPP
This example shows how to find the Medicinal Product Pack (_MPP_) concepts for a given Medicinal Product Unit of Use (_MPUU_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MPUU` with the MPUU concept you are starting from.

```
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    774160008 |Contains clinical drug| = X-MPUU
)
OR
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = X-MPUU
    )
)
```

## Example
We want the MPP concepts for _Perindopril arginine 5 mg tablet_.

```
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    774160008 |Contains clinical drug| = 21966011000036105 |Perindopril arginine 5 mg tablet|
)
OR
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = 21966011000036105 |Perindopril arginine 5 mg tablet|
    )
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360081000036101%20%3A%20774160008%20%3D%2021966011000036105%20%29%20OR%20%28%20%5E%20929360081000036101%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%2021966011000036105%20%29%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360081000036101%20%3A%20774160008%20%3D%2023372011000036103%20%29%20OR%20%28%20%5E%20929360081000036101%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%2023372011000036103%20%29%20%29" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogIF4gOTI5MzYwMDgxMDAwMDM2MTAxIHxNZWRpY2luYWwgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wgPSAyMTk2NjAxMTAwMDAzNjEwNSB8UGVyaW5kb3ByaWwgYXJnaW5pbmUgNSBtZyB0YWJsZXR8CikKT1IKKAogIF4gOTI5MzYwMDgxMDAwMDM2MTAxIHxNZWRpY2luYWwgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgIDk5OTAwMDAxMTAwMDE2ODEwNyB8Q29udGFpbnMgcGFja2FnZWQgY2xpbmljYWwgZHJ1Z3wgPSAoCiAgICAgICogOiA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8ID0gMjE5NjYwMTEwMDAwMzYxMDUgfFBlcmluZG9wcmlsIGFyZ2luaW5lIDUgbWcgdGFibGV0fAogICAgKQop" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 3 concepts. The second example starts from _Ribavirin 200 mg tablet_ (a kit component) and returns 16.

## How it works
MPPs point to their MPUU through _Contains clinical drug_. The second half finds kits whose subpack contains the MPUU.
