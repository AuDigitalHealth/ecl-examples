# MP to TPUU
This example shows how to find the Trade Product Unit of Use (_TPUU_) concepts for a given Medicinal Product (_MP_).

## Pattern
Replace every `X-MP` with the MP concept you are starting from.

```
< X-MP
AND ^ 929360031000036100 |Trade product unit of use reference set|
```

## Example
We want the TPUU concepts for _Perindopril_.

```
< 129486004 |Perindopril|
AND ^ 929360031000036100 |Trade product unit of use reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%20129486004%20AND%20%5E%20929360031000036100" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2035063004%20AND%20%5E%20929360031000036100" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PCAxMjk0ODYwMDQgfFBlcmluZG9wcmlsfApBTkQgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 198 concepts. The second example starts from _Ribavirin_ (an MP with kit products) and returns 8.

## How it works
A TPUU is a subtype of its MPUU, which is a subtype of its MP, so the answer is the MP's descendants that are in the TPUU reference set.
