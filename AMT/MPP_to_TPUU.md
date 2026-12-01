# MPP to TPUU
This example shows how to find the Trade Product Unit of Use (_TPUU_) concepts for a given Medicinal Product Pack (_MPP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MPP` with the MPP concept you are starting from.

```
(
  (
    (
      < X-MPP
      AND ^ 929360041000036105 |Trade product pack reference set|
    ) . 774160008 |Contains clinical drug|
  )
  OR
  (
    (
      < X-MPP
      AND ^ 929360041000036105 |Trade product pack reference set|
    ) . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
  )
)
AND ^ 929360031000036100 |Trade product unit of use reference set|
```

## Example
We want the TPUU concepts for _Perindopril arginine 5 mg tablet, 30_.

```
(
  (
    (
      < 26557011000036109 |Perindopril arginine 5 mg tablet, 30|
      AND ^ 929360041000036105 |Trade product pack reference set|
    ) . 774160008 |Contains clinical drug|
  )
  OR
  (
    (
      < 26557011000036109 |Perindopril arginine 5 mg tablet, 30|
      AND ^ 929360041000036105 |Trade product pack reference set|
    ) . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
  )
)
AND ^ 929360031000036100 |Trade product unit of use reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%28%20%28%20%3C%2026557011000036109%20AND%20%5E%20929360041000036105%20%29%20%2E%20774160008%20%29%20OR%20%28%20%28%20%3C%2026557011000036109%20AND%20%5E%20929360041000036105%20%29%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360031000036100" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%28%20%28%20%3C%2028052011000036103%20AND%20%5E%20929360041000036105%20%29%20%2E%20774160008%20%29%20OR%20%28%20%28%20%3C%2028052011000036103%20AND%20%5E%20929360041000036105%20%29%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360031000036100" target="_blank" rel="noopener">Run kit example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogICgKICAgICgKICAgICAgPCAyNjU1NzAxMTAwMDAzNjEwOSB8UGVyaW5kb3ByaWwgYXJnaW5pbmUgNSBtZyB0YWJsZXQsIDMwfAogICAgICBBTkQgXiA5MjkzNjAwNDEwMDAwMzYxMDUgfFRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fAogICAgKSAuIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wKICApCiAgT1IKICAoCiAgICAoCiAgICAgIDwgMjY1NTcwMTEwMDAwMzYxMDkgfFBlcmluZG9wcmlsIGFyZ2luaW5lIDUgbWcgdGFibGV0LCAzMHwKICAgICAgQU5EIF4gOTI5MzYwMDQxMDAwMDM2MTA1IHxUcmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwKICAgICkgLiA5OTkwMDAwMTEwMDAxNjgxMDcgfENvbnRhaW5zIHBhY2thZ2VkIGNsaW5pY2FsIGRydWd8IC4gNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfAogICkKKQpBTkQgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 13 concepts. The kit example starts from _Peginterferon alfa-2a 135 microgram/0.5 mL injection [4 x 0.5 mL syringes] (&) ribavirin 200 mg tablet [140], 1 pack_ (a kit) and returns 2.

## How it works
This takes the TPPs that are subtypes of the MPP, then the TPUUs they contain. Going through the TPPs keeps only TPUUs actually sold in this pack. Going through the shared MPUU would return every brand of that MPUU, whatever its pack size: 40 TPUUs instead of 13 for this example.
