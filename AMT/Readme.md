# Australian Medicines Terminology (AMT)
The Australian Medicines Terminology is a SNOMED CT module created by the Australian Digital Health Agency that has been developed to unambiguously identify commonly used medicines for the treatment of human patients in Australia. The AMT, in conjunction with other products such as other terminologies, classifications and decision support engines, can be used to deliver various aspects of electronic medications management. The AMT can be implemented in clinical information systems to support the following activities:
 - Prescribe
 - Record
 - Review
 - Issue - including dispense
 - Administer
 - Transfer of information

National eHealth specifications also support the use of the AMT to describe medicines in the following clinical documents:
 - Prescription Record
 - Dispense Record
 - Shared Health Summary
 - Discharge Summary
 - Event Summary
 - eReferral
 - Specialist Letter

## Seven notable concepts
A substantial part of the AMT model comprises seven product classes, also known as the “seven notable concepts”. Each has its own reference set, so membership of that reference set tells you which class a concept belongs to.

| Class | Name | AMT v4 label | Reference set | Example |
|---|---|---|---|---|
| **MP** | Medicinal product | Medicinal Product (MP) | 929360061000036106 | 129486004 \|Perindopril\| |
| **MPUU** | Medicinal product unit of use | Clinical Drug (CD) | 929360071000036103 | 21966011000036105 \|Perindopril arginine 5 mg tablet\| |
| **MPP** | Medicinal product pack | Clinical Drug Package (CDP) | 929360081000036101 | 26557011000036109 \|Perindopril arginine 5 mg tablet, 30\| |
| **TP** | Trade product | Product Name (TPN) | 929360021000036102 | 2933011000036107 \|Coversyl\| |
| **TPUU** | Trade product unit of use | Branded Clinical Drug (BCD) | 929360031000036100 | 5228011000036102 \|Coversyl 5 mg tablet\| |
| **TPP** | Trade product pack | Branded Clinical Drug Package (BCDP) | 929360041000036105 | 11218011000036108 \|Coversyl 5 mg tablet, 30\| |
| **CTPP** | Containered trade product pack | Containerized Branded Clinical Drug Packaged (CBCDP) | 929360051000036108 | 698981000168108 \|Coversyl 5 mg tablet, 30, bottle\| |

These classes group concepts representing different abstractions of branded products and their generic product equivalents at various levels of granularity. Classes prefixed with or containing the word “Trade” describe branded products, while classes with a prefix of “Medicinal” represent abstract products or the generic equivalent of branded products.

The AMT v4 labels are the class names used in the <a href="https://www.healthterminologies.gov.au/library/dh-4181-2025-australian-medicines-terminology-model-specification-v1.1.pdf?_filename=dh-4181-2025-australian-medicines-terminology-model-specification-v1.1.pdf" target="_blank" rel="noopener">AMT Model Specification v1.1 (2025)</a>, sections 5.6 to 5.12. The reference sets keep their earlier names, which is why these examples use the abbreviations MP to CTPP.

## Concept Model
The AMT v4 concept model is described in the <a href="https://www.healthterminologies.gov.au/library/dh-4181-2025-australian-medicines-terminology-model-specification-v1.1.pdf?_filename=dh-4181-2025-australian-medicines-terminology-model-specification-v1.1.pdf" target="_blank" rel="noopener">AMT Model Specification</a> on the National Clinical Terminology Service website. AMT v4 replaced the AMT v3 model: many v3 attributes, such as _has TP_, _has TPUU_ and _has intended active ingredient_, are now inactive, and queries that use them return nothing.

The classes are linked in two ways, and most of the examples below use both:

 - **Subtype (is-a) links.** A TPUU is a subtype of its MPUU, and an MPUU is a subtype of its MP. A CTPP is a subtype of its TPP, and a TPP is a subtype of its MPP. Use `<` (descendants) and `>` (ancestors) along these links.
 - **Attribute links.** These cross between units of use and packs, and link brands:
   - `774160008 |Contains clinical drug|` goes from a pack to its unit of use: an MPP to its MPUU, a TPP or CTPP to its TPUU.
   - `999000011000168107 |Contains packaged clinical drug|` goes from a kit (a pack that contains other packs, such as _Pegasys-RBV_) to its subpacks. Each subpack has its own _Contains clinical drug_ link. A query that ignores this link returns nothing for kits.
   - `774158006 |Has product name|` goes from a TPUU, TPP or CTPP to its TP (brand).

## Traversing the model with ECL
ECL can be used to traverse the relationships between the seven notable concepts, for example to find the Medicinal Product (MP) for a given Containered Trade Product Pack (CTPP). ECL can also be used to query concepts by attributes such as ingredient, strength, dose form, pack size and container type.

### How the examples are laid out
 - **Pattern**: a reusable query with a placeholder such as `X-MP` or `X-TPP` for the concept you start from. The placeholder names the class the input must belong to. Some patterns use it more than once, so replace every occurrence.
 - **Example**: the same query with a real concept. Every code has its `|term|`, and line breaks show the structure.
 - **Run example** links: run the query on CSIRO's public terminology server and open the FHIR response (JSON) in a new tab. The matching concepts are under `expansion.contains`.
 - **Open in CyberChef**: shows the example being converted into the encoded form the links use.
 - **Results**: the number of concepts returned on SNOMED CT-AU release 20261130. Later releases may return different numbers.

### Running a query yourself
The links use the FHIR `ValueSet/$expand` operation with an implicit ECL value set:

```
https://tx.ontoserver.csiro.au/fhir/ValueSet/$expand?_format=json&url=http://snomed.info/sct/32506021000036107?fhir_vs=ecl/<URL-encoded ECL>
```

`_format=json` makes the server return JSON to a browser. The edition URI has no version, so the server uses its latest SNOMED CT-AU release. To fix a release, add `/version/YYYYMMDD` after the edition.

Before encoding, remove the `|terms|` and collapse the line breaks. Terms are only comments in ECL, and long queries with terms and lots of whitespace can make the URL too long for the server. This <a href="https://gchq.github.io/CyberChef/#recipe=Find_/_Replace(%7B'option':'Regex','string':'%5C%5C%7C%5B%5E%7C%5D*%5C%5C%7C'%7D,'',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5C%5Cs%2B'%7D,'%20',true,false,true,false)Find_/_Replace(%7B'option':'Regex','string':'%5E%5C%5Cs%2B%7C%5C%5Cs%2B$'%7D,'',true,false,false,false)URL_Encode(true)" target="_blank" rel="noopener">CyberChef recipe</a> does it in four steps:

1. Find / Replace, regex `\|[^|]*\|` with nothing: removes each `|term|`, including the pipes.
2. Find / Replace, regex `\s+` with a single space: collapses line breaks and repeated spaces.
3. Find / Replace, regex `^\s+|\s+$` with nothing: trims the ends.
4. URL Encode, with _Encode all special chars_ ticked.

Paste a query into the CyberChef input and add the output to the end of the link above. Don't remove all letters instead: that would also remove the `AND`, `OR` and `MINUS` keywords.

If you copy or edit a link by hand, keep it fully encoded. The server rejects a raw `^` (write `%5E`) or `|` (write `%7C`) with a bare "HTTP Status 400 – Bad Request". Copy links with your browser's _Copy link address_, and use `&`, not `&amp;`, between parameters.

## ECL examples
### Navigating between the notable concepts
Each cell links to the example that starts from the row's class and finds the column's class. Examples that involve packs also handle kits.

| From \ To | MP | MPUU | MPP | TPUU | TPP | CTPP | TP |
|---|---|---|---|---|---|---|---|
| **MP** | – | [MPUU](MP_to_MPUU.md) | [MPP](MP_to_MPP.md) | [TPUU](MP_to_TPUU.md) | [TPP](MP_to_TPP.md) | [CTPP](MP_to_CTPP.md) | [TP](MP_to_TP.md) |
| **MPUU** | [MP](MPUU_to_MP.md) | – | [MPP](MPUU_to_MPP.md) | [TPUU](MPUU_to_TPUU.md) | [TPP](MPUU_to_TPP.md) | [CTPP](MPUU_to_CTPP.md) |  |
| **MPP** | [MP](MPP_to_MP.md) | [MPUU](MPP_to_MPUU.md) | – | [TPUU](MPP_to_TPUU.md) | [TPP](MPP_to_TPP.md) | [CTPP](MPP_to_CTPP.md) |  |
| **TPUU** | [MP](TPUU_to_MP.md) | [MPUU](MPUU_for_TPUU.md) | [MPP](TPUU_to_MPP.md) | – | [TPP](TPUU_to_TPP.md) | [CTPP](TPUU_to_CTPP.md) |  |
| **TPP** | [MP](TPP_to_MP.md) | [MPUU](TPP_to_MPUU.md) | [MPP](TPP_to_MPP.md) | [TPUU](TPP_to_TPUU.md) | – | [CTPP](TPP_to_CTPP.md) |  |
| **CTPP** | [MP](CTPP_to_MP.md) | [MPUU](CTPP_to_MPUU.md) | [MPP](CTPP_to_MPP.md) | [TPUU](CTPP_to_TPUU.md) | [TPP](CTPP_to_TPP.md) | – |  |
| **TP** | [MP](TP_to_MP.md) | | | | | | |

For packs to their Trade Product, see [Navigating to TP from CTPP or TPP](CTPP_or_TPP_to_TP.md).

### Searching
 - [CTPP search by ingredient](CTPP_ingredient_search.md)
 - [MPUU search by ingredient, form, dose](MPUU_ingredient_qty_search.md)
 - [Retrieve TPPs from TP and Unit of Use quantity](TPP_from_TP_and_UoU_quantity.md)

## Things to know
 - **Queries ending in an MP return every level of MP.** For example, a combination product returns each ingredient's MP as well as the combination MP. [TPUU to MP](TPUU_to_MP.md) shows how to keep only the most specific MP with `(Q) MINUS > (Q)`. Don't use `>!` (parents only) for this: the direct parents of a TPUU or MPUU are usually not in the MP reference set.
 - **Kits return every component.** Starting from a kit returns the MPs, MPUUs and TPUUs of all its components.
 - **Combination products.** Going down from a single-ingredient MP also returns combination products. For example, _Perindopril_ returns perindopril + amlodipine products.
 - **Going through the pack avoids over-lumping.** [MPP to TPUU](MPP_to_TPUU.md) and [TPUU to MPP](TPUU_to_MPP.md) go through the TPP rather than the shared MPUU, so they only pair units of use with pack sizes they are actually sold in.
 - **Dressings and similar products.** Some MPs, mostly dressings, bandages and tapes, have no CTPP linked through _Contains clinical drug_. Expect empty results for these in queries that go from MP or MPUU to a pack.
