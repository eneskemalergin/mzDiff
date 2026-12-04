# mzdiff

mzdiff compares a reference mzML (A) with an output under test (B) and reports every difference that changes what a reader would get, classed as critical, major, or minor. It was built to check a Thermo `.raw` converter, mzBridge, against ThermoRawFileParser's mzML of the same run, and checks any two mzML files the same way.

```bash
mzdiff REFERENCE.mzML OTHER.mzML                  # the report: difference classes, most severe first
mzdiff --view --html A.mzML B.mzML > diff.html    # the differing records as an interactive page
```

At a glance:

- Spectra pair by native id in any vendor's format, in any order, in bounded memory.
- Every attribute, cvParam, and userParam compares by value, with its unit; arrays compare as decoded values.
- Ids, offsets, software names, number spelling, and parameter order never count as differences; the ones ignored by rule, such as ids and counts, `--set` turns back on.
- Rounding, 32-bit storage, and m/z within `--ppm` are minor, reported but not failing.
- The exit status answers for scripts: 0 same or tolerated, 1 differs, 2 usage error, 3 the comparison could not complete.

What a file must be on its own (schema, vocabulary, index offsets, checksum) is [mzValidate](https://github.com/eneskemalergin/mzValidate)'s job.

## Pages

- [Getting started](Getting-started): two converters of one run, from the first report down to one key.
- [Usage](Usage): modes, formats, selection, the view and the page, and the exit status.
- [Output examples](Output-examples): every mode and format on one real pair of files.
- [What mzdiff compares](What-mzdiff-compares): records as facts, what is compared and ignored, repeated elements, and form.
- [Pairing](Pairing): which spectrum of B is held against which of A, and what a missing or moved one looks like.
- [Tolerances](Tolerances): the differences that cannot change meaning, and the exact rules for each.
- [Severity](Severity): what critical, major, and minor mean, which keys are which, and `--set`.
- [Reading a report](Reading-a-report): what each kind of difference says about the tool that wrote B.
- [Consumer check](Consumer-check): each severity beside what a search engine did with the same defect.
- [JSON output](JSON-output): the machine interface.
- [Untrusted input](Untrusted-input): bounded memory and safe output for hostile files.
- [Development](Development): building, the source layout, and the three checking tools.
