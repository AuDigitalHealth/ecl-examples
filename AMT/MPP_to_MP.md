# MPP to MP
This example shows how to find the Medicinal Product (_MP_) concepts for a given Medicinal Product Pack (_MPP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MPP` with the MPP concept you are starting from.

```
> (
  (
    (
      X-MPP . 774160008 |Contains clinical drug|
    )
    OR
    (
      X-MPP . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
    )
  )
  AND ^ 929360071000036103 |Medicinal product unit of use reference set|
)
AND ^ 929360061000036106 |Medicinal product reference set|
```

## Example
We want the MP concepts for _Perindopril arginine 5 mg tablet, 30_.

```
> (
  (
    (
      26557011000036109 |Perindopril arginine 5 mg tablet, 30| . 774160008 |Contains clinical drug|
    )
    OR
    (
      26557011000036109 |Perindopril arginine 5 mg tablet, 30| . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
    )
  )
  AND ^ 929360071000036103 |Medicinal product unit of use reference set|
)
AND ^ 929360061000036106 |Medicinal product reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%28%2026557011000036109%20%2E%20774160008%20%29%20OR%20%28%2026557011000036109%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360071000036103%20%29%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%3E%20%28%20%28%20%28%2028052011000036103%20%2E%20774160008%20%29%20OR%20%28%2028052011000036103%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20AND%20%5E%20929360071000036103%20%29%20AND%20%5E%20929360061000036106" target="_blank" rel="noopener">Run kit example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=PiAoCiAgKAogICAgKAogICAgICAyNjU1NzAxMTAwMDAzNjEwOSB8UGVyaW5kb3ByaWwgYXJnaW5pbmUgNSBtZyB0YWJsZXQsIDMwfCAuIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wKICAgICkKICAgIE9SCiAgICAoCiAgICAgIDI2NTU3MDExMDAwMDM2MTA5IHxQZXJpbmRvcHJpbCBhcmdpbmluZSA1IG1nIHRhYmxldCwgMzB8IC4gOTk5MDAwMDExMDAwMTY4MTA3IHxDb250YWlucyBwYWNrYWdlZCBjbGluaWNhbCBkcnVnfCAuIDc3NDE2MDAwOCB8Q29udGFpbnMgY2xpbmljYWwgZHJ1Z3wKICAgICkKICApCiAgQU5EIF4gOTI5MzYwMDcxMDAwMDM2MTAzIHxNZWRpY2luYWwgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fAopCkFORCBeIDkyOTM2MDA2MTAwMDAzNjEwNiB8TWVkaWNpbmFsIHByb2R1Y3QgcmVmZXJlbmNlIHNldHw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 1 concept. The kit example starts from _Peginterferon alfa-2a 135 microgram/0.5 mL injection [4 x 0.5 mL syringes] (&) ribavirin 200 mg tablet [140], 1 pack_ (a kit) and returns 3.

## How it works
This takes the MPP's MPUUs (for a kit, the MPUUs in each subpack), then their ancestors in the MP reference set. A kit returns the MPs of all its components.
