# What mzdiff compares

An mzML record is XML, and two converters never write the same XML for the same scan: they order parameters differently, spell numbers differently, and nest some values under other elements. mzdiff therefore does not compare the text. It reads each record into a list of facts and compares the facts.

## A record as facts

A fact is one attribute, `cvParam`, or `userParam`, with the path of the element it sits on, its key, its value, and its unit:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/facts-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/facts-light.png">
    <img alt="Lines of scan 5's XML on the left, each pointing to the fact mzdiff takes from it on the right: ms level 2 on spectrum, scan start time 0.07101848666666667 minutes on the scan, selected ion m/z on the selected ion. The id and defaultArrayLength attributes point to facts marked ignored by rule." src="assets/facts-light.png">
  </picture>
</p>
<p align="center"><sub><b>Figure 1.</b> The same scan 5 that <a href="Getting-started">Getting started</a> compares. Each parameter becomes one fact keyed by its accession; the bookkeeping attributes are dropped by rule before anything is compared.</sub></p>

The keys name what a fact is about: a PSI-MS accession (`MS:1000511`), `user:NAME` for a userParam, `@NAME` for an attribute, and `array:ACCESSION` for a binary array ([Severity](Severity#keys) lists the named checks too). Facts compare per path and key, so the order of parameters and attributes never matters, and neither does whether a parameter is written inline or through a `referenceableParamGroup`: a group's parameters count as if written where it is referenced. Values compare as numbers when both sides are numbers, so `50` and `50.000` are the same, and a time in seconds is compared in minutes.

Spectra and chromatograms are compared in pairs ([Pairing](Pairing)), the header once.

## Compared

- **The header**: file content, the source file's checksum, the instrument configurations (model, serial number, source, analyzer, detector), and the run's start time. Header facts compare as a set.
- **Every attribute, cvParam, and userParam** of each record, per element path, with its unit.
- **Units.** A unit B drops is a difference of at most major, since the value is intact, except a time's: without its unit a time could be seconds or minutes, so it keeps its key's severity. A unit B adds is minor; whether the term allows it is mzValidate's check.
- **Each scan's instrument configuration**: the source, analyzer, and detector of the configuration the scan names, or the run's default. A spectrum filed under the ion trap instead of the orbitrap differs even when both configurations exist in the header.
- **Arrays**, as decoded values, matched by role (m/z, intensity, time, others) and unit. Time arrays in seconds and in minutes compare as the same values ([Tolerances](Tolerances#arrays)).
- **The index trailer.** An indexed file must end with `indexListOffset`, `fileChecksum`, and `</indexedmzML>`, the offset pointing at the index list. B losing the index A has is a difference. A file cut short anywhere else fails to read and exits 3.

## Terms of the same kind

When A and B each carry a term the other lacks, at the same element, and both descend from the same parent in the PSI-MS vocabulary (two analyzers, two polarities, two dissociation methods), they are one difference, `another term`, at the severity of that kind. When B's term descends from A's, as supplemental beam-type collision-induced dissociation does from beam-type collision-induced dissociation, it is `a more specific term`, minor: B says more than A, not something else.

## Repeated elements as wholes

Some elements repeat inside a record: the two precursors of an MS3 spectrum, several scan windows. Comparing their facts one by one would miss values that trade places between them. `ms3-swapped.mzML` is an MS3 reference with the charges of scan 5's two precursors swapped, and nothing else:

```text
$ mzdiff --summary ms3.mzML ms3-swapped.mzML
complete: differs | classes: critical 1, major 0, minor 0 | spectra: A 17043, B 17043, paired 17043 | chromatograms: A 1, B 1, paired 1
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/regrouped-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/regrouped-light.png">
    <img alt="Scan 5's two precursors in A and in B. Both files hold precursor 1 at m/z 641.29 and precursor 2 at m/z 427.53, but A gives them charges 2 and 3, and B charges 3 and 2." src="assets/regrouped-light.png">
  </picture>
</p>
<p align="center"><sub><b>Figure 2.</b> Taken as loose facts, both files hold the charges 2 and 3; taken as whole precursors, none of A's has a partner in B. A search engine would compute the wrong mass for both.</sub></p>

So each repeated element of A, with everything under it, must match a distinct one of B. The charge swap is `values regrouped`, at the severity of the most severe key that moved, critical for a charge state. The view shows the first precursor of A that found no partner in full, beside its closest match in B, so you can see which values moved.

One repeated element keeps its order: a spectrum's precursors run from the nearest stage back, and readers take the first as the spectrum's precursor. The same precursors in another order are `in another order` under the key `precursorOrder` (major). The order of other repeated elements does not count.

## Ignored

Bookkeeping that differs between tools and carries no meaning, in three groups:

- **Never compared:** the header's `cvList`, `softwareList`, and `dataProcessingList` (tool names and versions, cvList versions and URIs, processing steps; the first software id only labels each side in the report), and a binary array's attributes and compression terms (`encodedLength`, `arrayLength`, zlib or no compression), since arrays compare as decoded values.
- **Never a difference by construction:** parameter order, attribute order, whitespace, number spelling, the order of repeated elements other than precursors, seconds against minutes, and `.63Z` against `.630Z`.
- **Ignored by a rule in the severity table:** ids, index attributes, list counts, references such as `@ref` and `@dataProcessingRef` (but not `@spectrumRef`, which is major), file locations, and spectrum titles (`MS:1000796`).

A key in the last group can be turned back on with [`--set`](Severity#overrides). mzdata writes its base peak chromatogram second where ThermoRawFileParser writes it first:

```text
$ mzdiff --set @index=minor --key @index --examples 2 trfp.mzML mzdata.mzML
A  trfp.mzML  (ThermoRawFileParser)
B  mzdata.mzML  (thermo_xcalibur)
spectra        A 2103  B 2103  paired 2103
chromatograms  A 1  B 2  paired 1
result         differs: 0 critical, 11 major, 15 minor difference classes

minor
         1  value differs              chromatogram  @index
            BasePeak_0  A: 0  B: 1

1 of 26 classes shown (--severity, --key)
```

## Form

Some differences leave every value the same, or within a tolerance, but change how B wrote the data, in ways readers fail on. mzdiff reports these under keys that start with `form:`: `only in B` where B does it and A does not, and `missing in B` the other way round:

- `form:integer` (critical): a value the PSI-MS vocabulary types as an integer (`charge state`, `ms level`) written otherwise, such as `2.0`. It is outside the standard, and a reader that parses the declared type refuses it; Sage refuses the whole file.
- `form:paramGroup` (major): a spectrum or chromatogram that takes parameters through a `referenceableParamGroup`. It is valid mzML, but readers that do not resolve groups miss what the group holds; Sage then never sees the ms level and searches none of those spectra. Groups in the header are not reported.
- `form:numpress` (major): arrays in MS-Numpress. Valid, and the values match within its precision, but readers without Numpress cannot decode them; Sage drops those spectra.

A form outside the standard is critical; a form inside it that known readers cannot handle is major. Base64 broken across lines is valid too and makes Sage refuse the file, but mzdiff does not report it yet ([Consumer check](Consumer-check)).
