# Retrieve the MPUU for a given TPUU (TPUU to MPUU)
This example shows how to find the Medicinal Product Unit of Use (_MPUU_) concepts for a given Trade Product Unit of Use (_TPUU_).

## Pattern
Replace every `X-TPUU` with the TPUU concept you are starting from.

```
> X-TPUU
AND ^ 929360071000036103 |Medicinal product unit of use reference set|
```

## Example
We want the MPUU concepts for _Coversyl 5 mg tablet_.

```
> 5228011000036102 |Coversyl 5 mg tablet|
AND ^ 929360071000036103 |Medicinal product unit of use reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%205228011000036102%20AND%20%5E%20929360071000036103" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%207273011000036105%20AND%20%5E%20929360071000036103" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiA1MjI4MDExMDAwMDM2MTAyIHxDb3ZlcnN5bCA1IG1nIHRhYmxldHwKQU5EIF4gOTI5MzYwMDcxMDAwMDM2MTAzIHxNZWRpY2luYWwgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The second example starts from _Copegus 200 mg tablet, 1 tablet_ (a kit component) and returns 1.

## How it works
A TPUU is a subtype of its MPUU. Each TPUU has exactly one MPUU.

In AMT v3 a TPUU had three parents, including its Trade Product, so `>!` (parents) needed the reference set filter to pick out the MPUU. In AMT v4 the Trade Product is linked by _Has product name_ instead, and a TPUU's only parent is its MPUU. `>! X-TPUU` gives the same result today, but the reference set filter keeps the query reliable.
