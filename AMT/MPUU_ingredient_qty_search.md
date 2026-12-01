# Medicinal Product Unit of Use search by ingredient, form, dose
This example shows how to find Medicinal Product Unit of Use (_MPUU_) concepts containing minimum doses of individual ingredients. It uses attribute groups to keep each ingredient's strength constraints together.

# Example
We would like to find all the Medicinal Product Unit of Use concepts that are tablets and contain at least 10 mg codeine and 250 mg paracetamol.

```
^ 929360071000036103 |Medicinal product unit of use reference set| :
  {
    732943007 |Has basis of strength substance| = (
      387494007 |Codeine|
      OR (* : 738774007 |Is modification of| = 387494007 |Codeine|)
      OR (* : 738774007 |Is modification of| = (* : 738774007 |Is modification of| = 387494007 |Codeine|))
    ),
    999000041000168106 |Has total quantity value| >= #10,
    999000051000168108 |Has total quantity unit| = 258684004 |milligram|
  },
  {
    732943007 |Has basis of strength substance| = 387517004 |Paracetamol|,
    999000041000168106 |Has total quantity value| >= #250,
    999000051000168108 |Has total quantity unit| = 258684004 |milligram|
  },
  411116001 |Has manufactured dose form| = << 421026006 |Tablet|
```

<a href="https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/%5E%20929360071000036103%20%3A%20%7B%20732943007%20%3D%20%28%20387494007%20OR%20%28%2A%20%3A%20738774007%20%3D%20387494007%20%29%20OR%20%28%2A%20%3A%20738774007%20%3D%20%28%2A%20%3A%20738774007%20%3D%20387494007%20%29%29%20%29%2C%20999000041000168106%20%3E%3D%20%2310%2C%20999000051000168108%20%3D%20258684004%20%7D%2C%20%7B%20732943007%20%3D%20387517004%20%2C%20999000041000168106%20%3E%3D%20%23250%2C%20999000051000168108%20%3D%20258684004%20%7D%2C%20411116001%20%3D%20%3C%3C%20421026006" target="_blank" rel="noopener">Run example</a> · <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)&input=XiA5MjkzNjAwNzEwMDAwMzYxMDMgfE1lZGljaW5hbCBwcm9kdWN0IHVuaXQgb2YgdXNlIHJlZmVyZW5jZSBzZXR8IDoKICB7CiAgICA3MzI5NDMwMDcgfEhhcyBiYXNpcyBvZiBzdHJlbmd0aCBzdWJzdGFuY2V8ID0gKAogICAgICAzODc0OTQwMDcgfENvZGVpbmV8CiAgICAgIE9SICgqIDogNzM4Nzc0MDA3IHxJcyBtb2RpZmljYXRpb24gb2Z8ID0gMzg3NDk0MDA3IHxDb2RlaW5lfCkKICAgICAgT1IgKCogOiA3Mzg3NzQwMDcgfElzIG1vZGlmaWNhdGlvbiBvZnwgPSAoKiA6IDczODc3NDAwNyB8SXMgbW9kaWZpY2F0aW9uIG9mfCA9IDM4NzQ5NDAwNyB8Q29kZWluZXwpKQogICAgKSwKICAgIDk5OTAwMDA0MTAwMDE2ODEwNiB8SGFzIHRvdGFsIHF1YW50aXR5IHZhbHVlfCA%2BPSAjMTAsCiAgICA5OTkwMDAwNTEwMDAxNjgxMDggfEhhcyB0b3RhbCBxdWFudGl0eSB1bml0fCA9IDI1ODY4NDAwNCB8bWlsbGlncmFtfAogIH0sCiAgewogICAgNzMyOTQzMDA3IHxIYXMgYmFzaXMgb2Ygc3RyZW5ndGggc3Vic3RhbmNlfCA9IDM4NzUxNzAwNCB8UGFyYWNldGFtb2x8LAogICAgOTk5MDAwMDQxMDAwMTY4MTA2IHxIYXMgdG90YWwgcXVhbnRpdHkgdmFsdWV8ID49ICMyNTAsCiAgICA5OTkwMDAwNTEwMDAxNjgxMDggfEhhcyB0b3RhbCBxdWFudGl0eSB1bml0fCA9IDI1ODY4NDAwNCB8bWlsbGlncmFtfAogIH0sCiAgNDExMTE2MDAxIHxIYXMgbWFudWZhY3R1cmVkIGRvc2UgZm9ybXwgPSA8PCA0MjEwMjYwMDYgfFRhYmxldHw%3D" target="_blank" rel="noopener">Open in CyberChef</a>

On release 20261130 this returns 5 MPUUs:

 - Paracetamol 450 mg + codeine phosphate hemihydrate 30 mg + doxylamine succinate 5 mg tablet
 - Paracetamol 500 mg + codeine phosphate hemihydrate 10 mg + doxylamine succinate 5.1 mg tablet
 - Paracetamol 500 mg + codeine phosphate hemihydrate 10 mg tablet
 - Paracetamol 500 mg + codeine phosphate hemihydrate 15 mg tablet
 - Paracetamol 500 mg + codeine phosphate hemihydrate 30 mg tablet

This ECL query restricts the results to the _MPUU_ reference set, then requires two attribute groups:

 - codeine as the basis of strength substance, at 10 mg or more per tablet
 - paracetamol as the basis of strength substance, at 250 mg or more per tablet

Each group's strength is the total quantity per unit (tablet), with its unit. The results are further restricted with _Has manufactured dose form_ to tablets, including film-coated and other tablet forms (`<<`).

## Matching codeine salts
In AMT v4 the basis of strength is usually the salt named on the label, such as _codeine phosphate hemihydrate_. Salts are not subtypes of the base substance. Instead, each links to it through _738774007 |Is modification of|_, sometimes in two steps: codeine phosphate hemihydrate, then codeine phosphate, then codeine. That's why codeine is matched with up to two _Is modification of_ steps. The 10 mg threshold applies to the salt strength as labelled.

Strengths are compared in the unit given. This example only matches products whose strength is stated in milligrams.

## Changes from AMT v3
The AMT v3 version used _Strength reference set_, _has unit_ and _has intended active ingredient_, which are inactive in AMT v4, so it now returns nothing.
