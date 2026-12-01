# MPP to CTPP
This example shows how to find the Containered Trade Product Pack (_CTPP_) concepts for a given Medicinal Product Pack (_MPP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MPP` with the MPP concept you are starting from.

```
< X-MPP
AND ^ 929360051000036108 |Containered trade product pack reference set|
```

## Example
We want the CTPP concepts for _Perindopril arginine 5 mg tablet, 30_.

```
< 26557011000036109 |Perindopril arginine 5 mg tablet, 30|
AND ^ 929360051000036108 |Containered trade product pack reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2026557011000036109%20AND%20%5E%20929360051000036108" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3C%2028052011000036103%20AND%20%5E%20929360051000036108" target="_blank" rel="noopener">Run kit example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PCAyNjU1NzAxMTAwMDAzNjEwOSB8UGVyaW5kb3ByaWwgYXJnaW5pbmUgNSBtZyB0YWJsZXQsIDMwfApBTkQgXiA5MjkzNjAwNTEwMDAwMzYxMDggfENvbnRhaW5lcmVkIHRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 16 concepts. The kit example starts from _Peginterferon alfa-2a 135 microgram/0.5 mL injection [4 x 0.5 mL syringes] (&) ribavirin 200 mg tablet [140], 1 pack_ (a kit) and returns 1.

## How it works
A CTPP is a subtype of its TPP, which is a subtype of its MPP.
