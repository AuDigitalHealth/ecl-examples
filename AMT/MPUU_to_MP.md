# MPUU to MP
This example shows how to find the Medicinal Product (_MP_) concepts for a given Medicinal Product Unit of Use (_MPUU_).

## Pattern
Replace every `X-MPUU` with the MPUU concept you are starting from.

```
> X-MPUU
AND ^ 929360061000036106 |Medicinal product reference set|
```

## Example
We want the MP concepts for _Perindopril arginine 5 mg tablet_.

```
> 21966011000036105 |Perindopril arginine 5 mg tablet|
AND ^ 929360061000036106 |Medicinal product reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%2021966011000036105%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%2023372011000036103%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiAyMTk2NjAxMTAwMDAzNjEwNSB8UGVyaW5kb3ByaWwgYXJnaW5pbmUgNSBtZyB0YWJsZXR8CkFORCBeIDkyOTM2MDA2MTAwMDAzNjEwNiB8TWVkaWNpbmFsIHByb2R1Y3QgcmVmZXJlbmNlIHNldHw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The second example starts from _Ribavirin 200 mg tablet_ (a kit component) and returns 1.

## How it works
An MPUU is a subtype of its MP, so the answer is its ancestors in the MP reference set. Every level of MP is returned. For example, a combination MPUU returns each ingredient's MP as well as the combination MP. See [TPUU to MP](TPUU_to_MP.md) for how to keep only the most specific MP.
