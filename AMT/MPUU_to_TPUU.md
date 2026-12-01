# MPUU to TPUU
This example shows how to find the Trade Product Unit of Use (_TPUU_) concepts for a given Medicinal Product Unit of Use (_MPUU_).

## Pattern
Replace every `X-MPUU` with the MPUU concept you are starting from.

```
< X-MPUU
AND ^ 929360031000036100 |Trade product unit of use reference set|
```

## Example
We want the TPUU concepts for _Perindopril arginine 5 mg tablet_.

```
< 21966011000036105 |Perindopril arginine 5 mg tablet|
AND ^ 929360031000036100 |Trade product unit of use reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2021966011000036105%20AND%20%5E%20929360031000036100" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2023372011000036103%20AND%20%5E%20929360031000036100" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PCAyMTk2NjAxMTAwMDAzNjEwNSB8UGVyaW5kb3ByaWwgYXJnaW5pbmUgNSBtZyB0YWJsZXR8CkFORCBeIDkyOTM2MDAzMTAwMDAzNjEwMCB8VHJhZGUgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 40 concepts. The second example starts from _Ribavirin 200 mg tablet_ (a kit component) and returns 3.

## How it works
TPUUs are subtypes of their MPUU.
