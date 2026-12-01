# MP to MPP
This example shows how to find the Medicinal Product Pack (_MPP_) concepts for a given Medicinal Product (_MP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MP` with the MP concept you are starting from.

```
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    774160008 |Contains clinical drug| = (
      < X-MP
      AND ^ 929360071000036103 |Medicinal product unit of use reference set|
    )
)
OR
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        < X-MP
        AND ^ 929360071000036103 |Medicinal product unit of use reference set|
      )
    )
)
```

## Example
We want the MPP concepts for _Perindopril_.

```
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    774160008 |Contains clinical drug| = (
      < 129486004 |Perindopril|
      AND ^ 929360071000036103 |Medicinal product unit of use reference set|
    )
)
OR
(
  ^ 929360081000036101 |Medicinal product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        < 129486004 |Perindopril|
        AND ^ 929360071000036103 |Medicinal product unit of use reference set|
      )
    )
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360081000036101%20%3A%20774160008%20%3D%20%28%20%3C%20129486004%20AND%20%5E%20929360071000036103%20%29%20%29%20OR%20%28%20%5E%20929360081000036101%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%20129486004%20AND%20%5E%20929360071000036103%20%29%20%29%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360081000036101%20%3A%20774160008%20%3D%20%28%20%3C%2035063004%20AND%20%5E%20929360071000036103%20%29%20%29%20OR%20%28%20%5E%20929360081000036101%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%2035063004%20AND%20%5E%20929360071000036103%20%29%20%29%20%29" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogIF4gOTI5MzYwMDgxMDAwMDM2MTAxIHxNZWRpY2luYWwgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wgPSAoCiAgICAgIDwgMTI5NDg2MDA0IHxQZXJpbmRvcHJpbHwKICAgICAgQU5EIF4gOTI5MzYwMDcxMDAwMDM2MTAzIHxNZWRpY2luYWwgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fAogICAgKQopCk9SCigKICBeIDkyOTM2MDA4MTAwMDAzNjEwMSB8TWVkaWNpbmFsIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fCA6CiAgICA5OTkwMDAwMTEwMDAxNjgxMDcgfENvbnRhaW5zIHBhY2thZ2VkIGNsaW5pY2FsIGRydWd8ID0gKAogICAgICAqIDogNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgICA8IDEyOTQ4NjAwNCB8UGVyaW5kb3ByaWx8CiAgICAgICAgQU5EIF4gOTI5MzYwMDcxMDAwMDM2MTAzIHxNZWRpY2luYWwgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fAogICAgICApCiAgICApCik%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 34 concepts. The second example starts from _Ribavirin_ (an MP with kit products) and returns 40.

## How it works
MPPs are not subtypes of the MP. Each MPP links to its MPUU through _Contains clinical drug_, so this finds the MP's MPUUs, then the MPPs that contain one of them. The second half finds kits, which hold their MPUUs inside a subpack reached through _Contains packaged clinical drug_.
