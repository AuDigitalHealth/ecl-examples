# TPP to MPP
This example shows how to find the Medicinal Product Pack (_MPP_) concepts for a given Trade Product Pack (_TPP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-TPP` with the TPP concept you are starting from.

```
> X-TPP
AND ^ 929360081000036101 |Medicinal product pack reference set|
```

## Example
We want the MPP concepts for _Coversyl 5 mg tablet, 30_.

```
> 11218011000036108 |Coversyl 5 mg tablet, 30|
AND ^ 929360081000036101 |Medicinal product pack reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%2011218011000036108%20AND%20%5E%20929360081000036101" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%2013987011000036103%20AND%20%5E%20929360081000036101" target="_blank" rel="noopener">Run kit example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiAxMTIxODAxMTAwMDAzNjEwOCB8Q292ZXJzeWwgNSBtZyB0YWJsZXQsIDMwfApBTkQgXiA5MjkzNjAwODEwMDAwMzYxMDEgfE1lZGljaW5hbCBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The kit example starts from _Pegasys-RBV (4 x 135 microgram syringes, 140 x 200 mg tablets), 1 pack_ (a kit) and returns 1.

## How it works
A TPP is a subtype of its MPP.
