# Containered Trade Product Pack search by ingredient
This example shows how to find Containered Trade Product Pack (_CTPP_) concepts containing some ingredients but not others.

# Example
We would like to find all the Containered Trade Product Pack concepts that contain codeine but not paracetamol.

```
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    774160008 |Contains clinical drug| = (
      (
        < 85990009 |Codeine|
        AND ^ 929360031000036100 |Trade product unit of use reference set|
      )
      MINUS < 90332006 |Paracetamol|
    )
)
OR
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        (
          < 85990009 |Codeine|
          AND ^ 929360031000036100 |Trade product unit of use reference set|
        )
        MINUS < 90332006 |Paracetamol|
      )
    )
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360051000036108%20%3A%20774160008%20%3D%20%28%20%28%20%3C%2085990009%20AND%20%5E%20929360031000036100%20%29%20MINUS%20%3C%2090332006%20%29%20%29%20OR%20%28%20%5E%20929360051000036108%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%28%20%3C%2085990009%20AND%20%5E%20929360031000036100%20%29%20MINUS%20%3C%2090332006%20%29%20%29%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogIF4gOTI5MzYwMDUxMDAwMDM2MTA4IHxDb250YWluZXJlZCB0cmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwgOgogICAgNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgKAogICAgICAgIDwgODU5OTAwMDkgfENvZGVpbmV8CiAgICAgICAgQU5EIF4gOTI5MzYwMDMxMDAwMDM2MTAwIHxUcmFkZSBwcm9kdWN0IHVuaXQgb2YgdXNlIHJlZmVyZW5jZSBzZXR8CiAgICAgICkKICAgICAgTUlOVVMgPCA5MDMzMjAwNiB8UGFyYWNldGFtb2x8CiAgICApCikKT1IKKAogIF4gOTI5MzYwMDUxMDAwMDM2MTA4IHxDb250YWluZXJlZCB0cmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwgOgogICAgOTk5MDAwMDExMDAwMTY4MTA3IHxDb250YWlucyBwYWNrYWdlZCBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgKiA6IDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wgPSAoCiAgICAgICAgKAogICAgICAgICAgPCA4NTk5MDAwOSB8Q29kZWluZXwKICAgICAgICAgIEFORCBeIDkyOTM2MDAzMTAwMDAzNjEwMCB8VHJhZGUgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fAogICAgICAgICkKICAgICAgICBNSU5VUyA8IDkwMzMyMDA2IHxQYXJhY2V0YW1vbHwKICAgICAgKQogICAgKQop" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 175 CTPPs, for example _Actacode Linctus 5 mg/mL oral liquid, 100 mL, bottle_.

In AMT v4 every Medicinal Product (_MP_) acts as an ingredient grouper. Every TPUU containing codeine, in any salt form, is a descendant of the MP _85990009 |Codeine|_. The inner part takes those TPUUs and removes any that are also below the MP _90332006 |Paracetamol|_. The outer part finds the CTPPs that contain one of the remaining TPUUs, either directly or, for kits, through a subpack.

This same query can be modified to **only** return products that contain codeine _exclusively_ (no other active ingredients present):

```
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    774160008 |Contains clinical drug| = (
      < 85990009 |Codeine|
      AND (
        ^ 929360031000036100 |Trade product unit of use reference set| :
          1142140007 |Count of active ingredient| = #1
      )
    )
)
OR
(
  ^ 929360051000036108 |Containered trade product pack reference set| :
    999000011000168107 |Contains packaged clinical drug| = (
      * : 774160008 |Contains clinical drug| = (
        < 85990009 |Codeine|
        AND (
          ^ 929360031000036100 |Trade product unit of use reference set| :
            1142140007 |Count of active ingredient| = #1
        )
      )
    )
)
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%5E%20929360051000036108%20%3A%20774160008%20%3D%20%28%20%3C%2085990009%20AND%20%28%20%5E%20929360031000036100%20%3A%201142140007%20%3D%20%231%20%29%20%29%20%29%20OR%20%28%20%5E%20929360051000036108%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%2085990009%20AND%20%28%20%5E%20929360031000036100%20%3A%201142140007%20%3D%20%231%20%29%20%29%20%29%20%29" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogIF4gOTI5MzYwMDUxMDAwMDM2MTA4IHxDb250YWluZXJlZCB0cmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwgOgogICAgNzc0MTYwMDA4IHxDb250YWlucyBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgPCA4NTk5MDAwOSB8Q29kZWluZXwKICAgICAgQU5EICgKICAgICAgICBeIDkyOTM2MDAzMTAwMDAzNjEwMCB8VHJhZGUgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fCA6CiAgICAgICAgICAxMTQyMTQwMDA3IHxDb3VudCBvZiBhY3RpdmUgaW5ncmVkaWVudHwgPSAjMQogICAgICApCiAgICApCikKT1IKKAogIF4gOTI5MzYwMDUxMDAwMDM2MTA4IHxDb250YWluZXJlZCB0cmFkZSBwcm9kdWN0IHBhY2sgcmVmZXJlbmNlIHNldHwgOgogICAgOTk5MDAwMDExMDAwMTY4MTA3IHxDb250YWlucyBwYWNrYWdlZCBjbGluaWNhbCBkcnVnfCA9ICgKICAgICAgKiA6IDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wgPSAoCiAgICAgICAgPCA4NTk5MDAwOSB8Q29kZWluZXwKICAgICAgICBBTkQgKAogICAgICAgICAgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHwgOgogICAgICAgICAgICAxMTQyMTQwMDA3IHxDb3VudCBvZiBhY3RpdmUgaW5ncmVkaWVudHwgPSAjMQogICAgICAgICkKICAgICAgKQogICAgKQop" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 19 CTPPs, for example _Actacode Linctus 5 mg/mL oral liquid, 100 mL, bottle_. _Count of active ingredient_ = #1 keeps only single-ingredient TPUUs.

## Changes from AMT v3
The AMT v3 version of this example used _has TPUU_ and _has intended active ingredient_. Both attributes are inactive in AMT v4, so that version now returns nothing. AMT v4 links packs to their units of use with _774160008 |Contains clinical drug|_ (and kits to their subpacks with _999000011000168107 |Contains packaged clinical drug|_). The <a href="https://www.healthterminologies.gov.au/library/AMT_v4_Changes_and_Impacts_DRAFT.pdf?_filename=AMT_v4_Changes_and_Impacts_DRAFT.pdf" target="_blank" rel="noopener">AMT v4 Changes and Impacts</a> document gives MP-based ingredient queries of this kind as the AMT v4 equivalent.
