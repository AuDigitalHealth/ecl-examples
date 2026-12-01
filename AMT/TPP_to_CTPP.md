# TPP to CTPP
This example shows how to find the Containered Trade Product Pack (_CTPP_) concepts for a given Trade Product Pack (_TPP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-TPP` with the TPP concept you are starting from.

```
< X-TPP
AND ^ 929360051000036108 |Containered trade product pack reference set|
```

## Example
We want the CTPP concepts for _Coversyl 5 mg tablet, 30_.

```
< 11218011000036108 |Coversyl 5 mg tablet, 30|
AND ^ 929360051000036108 |Containered trade product pack reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2011218011000036108%20AND%20%5E%20929360051000036108" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2013987011000036103%20AND%20%5E%20929360051000036108" target="_blank" rel="noopener">Run kit example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PCAxMTIxODAxMTAwMDAzNjEwOCB8Q292ZXJzeWwgNSBtZyB0YWJsZXQsIDMwfApBTkQgXiA5MjkzNjAwNTEwMDAwMzYxMDggfENvbnRhaW5lcmVkIHRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 2 concepts. The kit example starts from _Pegasys-RBV (4 x 135 microgram syringes, 140 x 200 mg tablets), 1 pack_ (a kit) and returns 1.

## How it works
CTPPs are subtypes of their TPP. One TPP can have several CTPPs, one for each container type.
