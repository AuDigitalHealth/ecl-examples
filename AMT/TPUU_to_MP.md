# TPUU to MP
This example shows how to find the Medicinal Product (_MP_) concepts for a given Trade Product Unit of Use (_TPUU_).

## Pattern
Replace every `X-TPUU` with the TPUU concept you are starting from.

```
> X-TPUU
AND ^ 929360061000036106 |Medicinal product reference set|
```

## Example
We want the MP concepts for _Coversyl 5 mg tablet_.

```
> 5228011000036102 |Coversyl 5 mg tablet|
AND ^ 929360061000036106 |Medicinal product reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%205228011000036102%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%207273011000036105%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiA1MjI4MDExMDAwMDM2MTAyIHxDb3ZlcnN5bCA1IG1nIHRhYmxldHwKQU5EIF4gOTI5MzYwMDYxMDAwMDM2MTA2IHxNZWRpY2luYWwgcHJvZHVjdCByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The second example starts from _Copegus 200 mg tablet, 1 tablet_ (a kit component) and returns 1.

## How it works
A TPUU is a subtype of its MPUU, which is a subtype of its MP, so the answer is its ancestors in the MP reference set. Every level of MP is returned; the next example shows how to keep only the most specific one.

## Only the most specific MP
A TPUU sits below every MP it relates to. _Rapideine tablet_ contains paracetamol and codeine, so the pattern above returns 3 MPs: Codeine, Paracetamol, Paracetamol + codeine.

To keep only the most specific MP, remove any MP that is an ancestor of another MP in the result:

```
(
  > 54016011000036103 |Rapideine tablet|
  AND ^ 929360061000036106 |Medicinal product reference set|
)
MINUS > (
  > 54016011000036103 |Rapideine tablet|
  AND ^ 929360061000036106 |Medicinal product reference set|
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%3E%2054016011000036103%20AND%20%5E%20929360061000036106%20%29%20MINUS%20%3E%20%28%20%3E%2054016011000036103%20AND%20%5E%20929360061000036106%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogID4gNTQwMTYwMTEwMDAwMzYxMDMgfFJhcGlkZWluZSB0YWJsZXR8CiAgQU5EIF4gOTI5MzYwMDYxMDAwMDM2MTA2IHxNZWRpY2luYWwgcHJvZHVjdCByZWZlcmVuY2Ugc2V0fAopCk1JTlVTID4gKAogID4gNTQwMTYwMTEwMDAwMzYxMDMgfFJhcGlkZWluZSB0YWJsZXR8CiAgQU5EIF4gOTI5MzYwMDYxMDAwMDM2MTA2IHxNZWRpY2luYWwgcHJvZHVjdCByZWZlcmVuY2Ugc2V0fAop" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns only _Paracetamol + codeine_. The same `(Q) MINUS > (Q)` wrapper works on any query Q that ends in an MP.

Don't use `>!` (parents only) for this. The direct parents of a TPUU or MPUU are usually not in the MP reference set, so `>!` returns nothing.
