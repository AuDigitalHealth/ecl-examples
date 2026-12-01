# MPUU to TPP
This example shows how to find the Trade Product Pack (_TPP_) concepts for a given Medicinal Product Unit of Use (_MPUU_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MPUU` with the MPUU concept you are starting from.

```
(
  ^ 929360041000036105 |Trade product pack reference set| :
    774160008 |Contains clinical drug| = (
      < X-MPUU
      AND ^ 929360031000036100 |Trade product unit of use reference set|
    )
)
OR
(
  ^ 929360041000036105 |Trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        < X-MPUU
        AND ^ 929360031000036100 |Trade product unit of use reference set|
      )
    )
)
```

## Example
We want the TPP concepts for _Perindopril arginine 5 mg tablet_.

```
(
  ^ 929360041000036105 |Trade product pack reference set| :
    774160008 |Contains clinical drug| = (
      < 21966011000036105 |Perindopril arginine 5 mg tablet|
      AND ^ 929360031000036100 |Trade product unit of use reference set|
    )
)
OR
(
  ^ 929360041000036105 |Trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        < 21966011000036105 |Perindopril arginine 5 mg tablet|
        AND ^ 929360031000036100 |Trade product unit of use reference set|
      )
    )
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360041000036105%20%3A%20774160008%20%3D%20%28%20%3C%2021966011000036105%20AND%20%5E%20929360031000036100%20%29%20%29%20OR%20%28%20%5E%20929360041000036105%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%2021966011000036105%20AND%20%5E%20929360031000036100%20%29%20%29%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360041000036105%20%3A%20774160008%20%3D%20%28%20%3C%2023372011000036103%20AND%20%5E%20929360031000036100%20%29%20%29%20OR%20%28%20%5E%20929360041000036105%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%2023372011000036103%20AND%20%5E%20929360031000036100%20%29%20%29%20%29" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogIF4gOTI5MzYwMDQxMDAwMDM2MTA1IHxUcmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwgOgogICAgNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgPCAyMTk2NjAxMTAwMDAzNjEwNSB8UGVyaW5kb3ByaWwgYXJnaW5pbmUgNSBtZyB0YWJsZXR8CiAgICAgIEFORCBeIDkyOTM2MDAzMTAwMDAzNjEwMCB8VHJhZGUgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fAogICAgKQopCk9SCigKICBeIDkyOTM2MDA0MTAwMDAzNjEwNSB8VHJhZGUgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgIDk5OTAwMDAxMTAwMDE2ODEwNyB8Q29udGFpbnMgcGFja2FnZWQgY2xpbmljYWwgZHJ1Z3wgPSAoCiAgICAgICogOiA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8ID0gKAogICAgICAgIDwgMjE5NjYwMTEwMDAwMzYxMDUgfFBlcmluZG9wcmlsIGFyZ2luaW5lIDUgbWcgdGFibGV0fAogICAgICAgIEFORCBeIDkyOTM2MDAzMTAwMDAzNjEwMCB8VHJhZGUgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fAogICAgICApCiAgICApCik%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 63 concepts. The second example starts from _Ribavirin 200 mg tablet_ (a kit component) and returns 17.

## How it works
TPPs point to TPUUs, not MPUUs, so this goes through the MPUU's TPUUs first, then finds the TPPs that contain them, directly or through a kit subpack.
