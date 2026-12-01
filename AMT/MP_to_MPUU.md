# MP to MPUU
This example shows how to find the Medicinal Product Unit of Use (_MPUU_) concepts for a given Medicinal Product (_MP_).

## Pattern
Replace every `X-MP` with the MP concept you are starting from.

```
< X-MP
AND ^ 929360071000036103 |Medicinal product unit of use reference set|
```

## Example
We want the MPUU concepts for _Perindopril_.

```
< 129486004 |Perindopril|
AND ^ 929360071000036103 |Medicinal product unit of use reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%20129486004%20AND%20%5E%20929360071000036103" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2035063004%20AND%20%5E%20929360071000036103" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PCAxMjk0ODYwMDQgfFBlcmluZG9wcmlsfApBTkQgXiA5MjkzNjAwNzEwMDAwMzYxMDMgfE1lZGljaW5hbCBwcm9kdWN0IHVuaXQgb2YgdXNlIHJlZmVyZW5jZSBzZXR8" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 18 concepts. The second example starts from _Ribavirin_ (an MP with kit products) and returns 5.

## How it works
MPUUs are subtypes of their MP, so the answer is the MP's descendants that are in the MPUU reference set. Combination products are included: an MPUU containing perindopril and amlodipine sits under both MPs.
