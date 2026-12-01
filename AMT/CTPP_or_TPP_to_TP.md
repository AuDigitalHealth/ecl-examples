# CTPP/TPP to TP
In AMT v4, Trade Product Packs (_TPP_) and Containered Trade Product Packs (_CTPP_) link to their Trade Product (_TP_) through _774158006 |Has product name|_.

## Example - pack's Trade Product
In this example, we want to find the TP for _Panadeine Forte tablet, 20, blister pack_, which is _Panadeine Forte_. Each pack (TPP or CTPP) has exactly one _Has product name_ relationship.

```
836001000168100 |Panadeine Forte tablet, 20, blister pack| . 774158006 |Has product name|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/836001000168100%20%2E%20774158006" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=ODM2MDAxMDAwMTY4MTAwIHxQYW5hZGVpbmUgRm9ydGUgdGFibGV0LCAyMCwgYmxpc3RlciBwYWNrfCAuIDc3NDE1ODAwNiB8SGFzIHByb2R1Y3QgbmFtZXw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

This ECL finds the value of the _Has product name_ attribute for _Panadeine Forte tablet, 20, blister pack_.

A _TPP_ can be substituted for the _CTPP_, and the query works the same way:

```
835991000168101 |Panadeine Forte tablet, 20| . 774158006 |Has product name|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/835991000168101%20%2E%20774158006" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=ODM1OTkxMDAwMTY4MTAxIHxQYW5hZGVpbmUgRm9ydGUgdGFibGV0LCAyMHwgLiA3NzQxNTgwMDYgfEhhcyBwcm9kdWN0IG5hbWV8" target="_blank" rel="noopener">Open in CyberChef</a>

## Example - pack components' Trade Product(s)
The Trade Products of the Trade Product Units of Use (_TPUU_) inside a pack may differ from the pack's own Trade Product. That is, a component in a pack (e.g. a tablet) may have a different Trade Product to the pack it is contained in.

A good example is the kit _Nexium Hp7 (14 x Nexium tablets, 28 x Amoxil capsules, 14 x Klacid tablets), 1 pack_. Its own Trade Product is _Nexium Hp7_:

```
21062011000036103 |Nexium Hp7 (14 x Nexium tablets, 28 x Amoxil capsules, 14 x Klacid tablets), 1 pack| . 774158006 |Has product name|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/21062011000036103%20%2E%20774158006" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=MjEwNjIwMTEwMDAwMzYxMDMgfE5leGl1bSBIcDcgKDE0IHggTmV4aXVtIHRhYmxldHMsIDI4IHggQW1veGlsIGNhcHN1bGVzLCAxNCB4IEtsYWNpZCB0YWJsZXRzKSwgMSBwYWNrfCAuIDc3NDE1ODAwNiB8SGFzIHByb2R1Y3QgbmFtZXw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

The kit contains three subpacks, and the TPUUs in them have three different Trade Products: _Nexium_, _Amoxil_ and _Klacid_. To find those:

```
(
  (
    21062011000036103 |Nexium Hp7 (14 x Nexium tablets, 28 x Amoxil capsules, 14 x Klacid tablets), 1 pack| . 774160008 |Contains clinical drug|
  )
  OR
  (
    21062011000036103 |Nexium Hp7 (14 x Nexium tablets, 28 x Amoxil capsules, 14 x Klacid tablets), 1 pack| . 999000011000168107 |Contains packaged clinical drug| . 774160008 |Contains clinical drug|
  )
) . 774158006 |Has product name|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%28%20%28%2021062011000036103%20%2E%20774160008%20%29%20OR%20%28%2021062011000036103%20%2E%20999000011000168107%20%2E%20774160008%20%29%20%29%20%2E%20774158006" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=KAogICgKICAgIDIxMDYyMDExMDAwMDM2MTAzIHxOZXhpdW0gSHA3ICgxNCB4IE5leGl1bSB0YWJsZXRzLCAyOCB4IEFtb3hpbCBjYXBzdWxlcywgMTQgeCBLbGFjaWQgdGFibGV0cyksIDEgcGFja3wgLiA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8CiAgKQogIE9SCiAgKAogICAgMjEwNjIwMTEwMDAwMzYxMDMgfE5leGl1bSBIcDcgKDE0IHggTmV4aXVtIHRhYmxldHMsIDI4IHggQW1veGlsIGNhcHN1bGVzLCAxNCB4IEtsYWNpZCB0YWJsZXRzKSwgMSBwYWNrfCAuIDk5OTAwMDAxMTAwMDE2ODEwNyB8Q29udGFpbnMgcGFja2FnZWQgY2xpbmljYWwgZHJ1Z3wgLiA3NzQxNjAwMDggfENvbnRhaW5zIGNsaW5pY2FsIGRydWd8CiAgKQopIC4gNzc0MTU4MDA2IHxIYXMgcHJvZHVjdCBuYW1lfA%3D%3D" target="_blank" rel="noopener">Open in CyberChef</a>

The first half follows _Contains clinical drug_ from the pack to its TPUUs, which covers ordinary packs. The second half goes through the kit's subpacks with _Contains packaged clinical drug_ first. _Has product name_ then gives each TPUU's Trade Product.

Similarly a _TPP_ can be substituted for the _CTPP_ in this query and it will function as expected.

## Changes from AMT v3
The AMT v3 version used _has TP_, _has TPUU_ and the Trade Product parent of each TPUU. Those are inactive or removed in AMT v4, so it now returns nothing. _Has product name_ replaces _has TP_, _Contains clinical drug_ replaces _has TPUU_, and _Contains packaged clinical drug_ replaces _has subpack_.
