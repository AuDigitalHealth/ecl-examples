# MP to TP
This example shows how to find the Trade Product (_TP_) concepts for a given Medicinal Product (_MP_). It works for kits (packs that contain other packs) as well as ordinary packs.

## Pattern
Replace every `X-MP` with the MP concept you are starting from.

```
(
  (
    (
      < X-MP
      AND ^ 929360031000036100 |Trade product unit of use reference set|
    ) . 774158006 |Has product name|
  )
  OR
  (
    (
      (
        ^ 929360051000036108 |Containered trade product pack reference set| :
          774160008 |Contains clinical drug| = (
            < X-MP
            AND ^ 929360031000036100 |Trade product unit of use reference set|
          )
      )
      OR
      (
        ^ 929360051000036108 |Containered trade product pack reference set| :
          999000011000168107 |Contains packaged clinical drug| = (
            * : 774160008 |Contains clinical drug| = (
              < X-MP
              AND ^ 929360031000036100 |Trade product unit of use reference set|
            )
          )
      )
    ) . 774158006 |Has product name|
  )
)
AND ^ 929360021000036102 |Trade product reference set|
```

## Example
We want the TP concepts for _Perindopril_.

```
(
  (
    (
      < 129486004 |Perindopril|
      AND ^ 929360031000036100 |Trade product unit of use reference set|
    ) . 774158006 |Has product name|
  )
  OR
  (
    (
      (
        ^ 929360051000036108 |Containered trade product pack reference set| :
          774160008 |Contains clinical drug| = (
            < 129486004 |Perindopril|
            AND ^ 929360031000036100 |Trade product unit of use reference set|
          )
      )
      OR
      (
        ^ 929360051000036108 |Containered trade product pack reference set| :
          999000011000168107 |Contains packaged clinical drug| = (
            * : 774160008 |Contains clinical drug| = (
              < 129486004 |Perindopril|
              AND ^ 929360031000036100 |Trade product unit of use reference set|
            )
          )
      )
    ) . 774158006 |Has product name|
  )
)
AND ^ 929360021000036102 |Trade product reference set|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%28%20%28%20%3C%20129486004%20AND%20%5E%20929360031000036100%20%29%20%2E%20774158006%20%29%20OR%20%28%20%28%20%28%20%5E%20929360051000036108%20%3A%20774160008%20%3D%20%28%20%3C%20129486004%20AND%20%5E%20929360031000036100%20%29%20%29%20OR%20%28%20%5E%20929360051000036108%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%20129486004%20AND%20%5E%20929360031000036100%20%29%20%29%20%29%20%29%20%2E%20774158006%20%29%20%29%20AND%20%5E%20929360021000036102" target="_blank" rel="noopener">Run example</a> · <a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%28%20%28%20%3C%2035063004%20AND%20%5E%20929360031000036100%20%29%20%2E%20774158006%20%29%20OR%20%28%20%28%20%28%20%5E%20929360051000036108%20%3A%20774160008%20%3D%20%28%20%3C%2035063004%20AND%20%5E%20929360031000036100%20%29%20%29%20OR%20%28%20%5E%20929360051000036108%20%3A%20999000011000168107%20%3D%20%28%20%2A%20%3A%20774160008%20%3D%20%28%20%3C%2035063004%20AND%20%5E%20929360031000036100%20%29%20%29%20%29%20%29%20%2E%20774158006%20%29%20%29%20AND%20%5E%20929360021000036102" target="_blank" rel="noopener">Run second example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogICgKICAgICgKICAgICAgPCAxMjk0ODYwMDQgfFBlcmluZG9wcmlsfAogICAgICBBTkQgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHwKICAgICkgLiA3NzQxNTgwMDYgfEhhcyBwcm9kdWN0IG5hbWV8CiAgKQogIE9SCiAgKAogICAgKAogICAgICAoCiAgICAgICAgXiA5MjkzNjAwNTEwMDAwMzYxMDggfENvbnRhaW5lcmVkIHRyYWRlIHByb2R1Y3QgcGFjayByZWZlcmVuY2Ugc2V0fCA6CiAgICAgICAgICA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8ID0gKAogICAgICAgICAgICA8IDEyOTQ4NjAwNCB8UGVyaW5kb3ByaWx8CiAgICAgICAgICAgIEFORCBeIDkyOTM2MDAzMTAwMDAzNjEwMCB8VHJhZGUgcHJvZHVjdCB1bml0IG9mIHVzZSByZWZlcmVuY2Ugc2V0fAogICAgICAgICAgKQogICAgICApCiAgICAgIE9SCiAgICAgICgKICAgICAgICBeIDkyOTM2MDA1MTAwMDAzNjEwOCB8Q29udGFpbmVyZWQgdHJhZGUgcHJvZHVjdCBwYWNrIHJlZmVyZW5jZSBzZXR8IDoKICAgICAgICAgIDk5OTAwMDAxMTAwMDE2ODEwNyB8Q29udGFpbnMgcGFja2FnZWQgY2xpbmljYWwgZHJ1Z3wgPSAoCiAgICAgICAgICAgICogOiA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8ID0gKAogICAgICAgICAgICAgIDwgMTI5NDg2MDA0IHxQZXJpbmRvcHJpbHwKICAgICAgICAgICAgICBBTkQgXiA5MjkzNjAwMzEwMDAwMzYxMDAgfFRyYWRlIHByb2R1Y3QgdW5pdCBvZiB1c2UgcmVmZXJlbmNlIHNldHwKICAgICAgICAgICAgKQogICAgICAgICAgKQogICAgICApCiAgICApIC4gNzc0MTU4MDA2IHxIYXMgcHJvZHVjdCBuYW1lfAogICkKKQpBTkQgXiA5MjkzNjAwMjEwMDAwMzYxMDIgfFRyYWRlIHByb2R1Y3QgcmVmZXJlbmNlIHNldHw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 118 concepts. The second example starts from _Ribavirin_ (an MP with kit products) and returns 9.

## How it works
TPs (brands) are reached through _Has product name_. The first half takes the brand of each TPUU under the MP. The second half takes the brand of each CTPP containing one of those TPUUs. This adds kit brands such as _Pegasys-RBV_, whose name differs from their components' brands.
