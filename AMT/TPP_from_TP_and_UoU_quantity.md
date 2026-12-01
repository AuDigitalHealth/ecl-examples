# TPPs from TP and Unit of Use quantity
In this example, we will find all Trade Product Packs (_TPP_) from a Trade Product (_TP_) and a Unit of Use quantity (pack size).

# Example
We would like to find all trade product packs for _Panadeine_ that have a size of _24_ units.

```
^ 929360041000036105 |Trade product pack reference set| :
  774158006 |Has product name| = 13481000168104 |Panadeine|,
  1142142004 |Has pack size value| = #24
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%5E%20929360041000036105%20%3A%20774158006%20%3D%2013481000168104%20%2C%201142142004%20%3D%20%2324" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=XiA5MjkzNjAwNDEwMDAwMzYxMDUgfFRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fCA6CiAgNzc0MTU4MDA2IHxIYXMgcHJvZHVjdCBuYW1lfCA9IDEzNDgxMDAwMTY4MTA0IHxQYW5hZGVpbmV8LAogIDExNDIxNDIwMDQgfEhhcyBwYWNrIHNpemUgdmFsdWV8ID0gIzI0" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns _Panadeine tablet, 24_.

The query keeps members of the _TPP_ reference set whose brand (_Has product name_) is _Panadeine_ and whose pack size is 24.

This can be modified to return CTPPs by using the _Containered trade product pack reference set_ instead of the _TPP_ reference set:

```
^ 929360051000036108 |Containered trade product pack reference set| :
  774158006 |Has product name| = 13481000168104 |Panadeine|,
  1142142004 |Has pack size value| = #24
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%5E%20929360051000036108%20%3A%20774158006%20%3D%2013481000168104%20%2C%201142142004%20%3D%20%2324" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=XiA5MjkzNjAwNTEwMDAwMzYxMDggfENvbnRhaW5lcmVkIHRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fCA6CiAgNzc0MTU4MDA2IHxIYXMgcHJvZHVjdCBuYW1lfCA9IDEzNDgxMDAwMTY4MTA0IHxQYW5hZGVpbmV8LAogIDExNDIxNDIwMDQgfEhhcyBwYWNrIHNpemUgdmFsdWV8ID0gIzI0" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 CTPP: _Panadeine tablet, 24, blister pack_.

Pack size is a number. Its unit is given by _774163005 |Has pack size unit|_: tablets and capsules are counted as units, but liquids, for example, are measured in millilitres. To be strict, add `, 774163005 |Has pack size unit| = 732935002 |Unit of presentation|` to the refinement.

## Changes from AMT v3
The AMT v3 version used _has TP_ and the _UoU quantity_ reference set. Both are inactive in AMT v4, so it now returns nothing.
