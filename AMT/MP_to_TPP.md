# MP to TPP
This example shows how to find the Trade Product Pack (_TPP_) concepts for a given Medicinal Product (_MP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MP` with the MP concept you are starting from.

```
(
  ^ 929360041000036105 |Trade product pack reference set| :
    774160008 |Contains clinical drug| = (
      < X-MP
      AND ^ 929360031000036100 |Trade product unit of use reference set|
    )
)
OR
(
  ^ 929360041000036105 |Trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        < X-MP
        AND ^ 929360031000036100 |Trade product unit of use reference set|
      )
    )
)
```

## Example
We want the TPP concepts for _Perindopril_.

```
(
  ^ 929360041000036105 |Trade product pack reference set| :
    774160008 |Contains clinical drug| = (
      < 129486004 |Perindopril|
      AND ^ 929360031000036100 |Trade product unit of use reference set|
    )
)
OR
(
  ^ 929360041000036105 |Trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        < 129486004 |Perindopril|
        AND ^ 929360031000036100 |Trade product unit of use reference set|
      )
    )
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360041000036105%20%3A%20774160008%20%3D%20%28%20%3C%20129486004%20AND%20%5E%20929360031000036100%20%29%20%29%20OR%20%28%20%5E%20929360041000036105%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%20129486004%20AND%20%5E%20929360031000036100%20%29%20%29%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360041000036105%20%3A%20774160008%20%3D%20%28%20%3C%2035063004%20AND%20%5E%20929360031000036100%20%29%20%29%20OR%20%28%20%5E%20929360041000036105%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%2035063004%20AND%20%5E%20929360031000036100%20%29%20%29%20%29" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogIF4gOTI5MzYwMDQxMDAwMDM2MTA1IHxUcmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwgOgogICAgNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgPCAxMjk0ODYwMDQgfFBlcmluZG9wcmlsfAogICAgICBBTkQgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHwKICAgICkKKQpPUgooCiAgXiA5MjkzNjAwNDEwMDAwMzYxMDUgfFRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fCA6CiAgICA5OTkwMDAwMTEwMDAxNjgxMDcgfENvbnRhaW5zIHBhY2thZ2VkIGNsaW5pY2FsIGRydWd8ID0gKAogICAgICAqIDogNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgICA8IDEyOTQ4NjAwNCB8UGVyaW5kb3ByaWx8CiAgICAgICAgQU5EIF4gOTI5MzYwMDMxMDAwMDM2MTAwIHxUcmFkZSBwcm9kdWN0IHVuaXQgb2YgdXNlIHJlZmVyZW5jZSBzZXR8CiAgICAgICkKICAgICkKKQ%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 258 concepts. The second example starts from _Ribavirin_ (an MP with kit products) and returns 49.

## How it works
TPPs link to TPUUs, not MPUUs, through _Contains clinical drug_. This finds the MP's TPUUs, then the TPPs that contain one of them, either directly or through a kit subpack.
