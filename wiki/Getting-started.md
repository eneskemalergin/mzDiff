# Getting started

Is a converter's mzML as good as the reference's? This walk-through answers that for two converters of the same Thermo run, a PRM run on an Orbitrap Fusion from PRIDE [PXD006618](https://www.ebi.ac.uk/pride/archive/projects/PXD006618) (`1fmol_HSP90_SILpepmix_PRM.raw`, 2,103 spectra). A, `trfp.mzML`, is ThermoRawFileParser's mzML and serves as the reference throughout. Every output below is what mzdiff printed.

## 1. A converter that holds up

Start with the default report. B is [mzBridge](https://github.com/eneskemalergin/mzBridge)'s mzML of the same run:

```text
$ mzdiff trfp.mzML mzbridge.mzML
A  trfp.mzML  (ThermoRawFileParser)
B  mzbridge.mzML  (mzBridge)
spectra        A 2103  B 2103  paired 2103
chromatograms  A 1  B 1  paired 1
result         tolerated: 0 critical, 0 major, 1 minor difference classes

minor
      2103  array precision differs    spectrum  array:MS:1000515 (intensity array)
            controllerType=0 controllerNumber=1 scan=1  A: float64  B: float32
            controllerType=0 controllerNumber=1 scan=2  A: float64  B: float32
            controllerType=0 controllerNumber=1 scan=3  A: float64  B: float32
$ echo $?
0
```

Every spectrum and the chromatogram found its partner, and one thing differs in every spectrum: B stores intensities as 32-bit floats where A stores 64-bit ones. That is a minor class, so the verdict is `tolerated` and the exit status 0. Software names and number spellings differ between the two files too, but they are bookkeeping, and mzdiff does not count them as differences ([What mzdiff compares](What-mzdiff-compares#ignored)).

## 2. A converter that does not

OpenTFRaw's mzML of the same run, as one line first:

```text
$ mzdiff --summary trfp.mzML opentfraw.mzML
complete: differs | classes: critical 0, major 23, minor 54 | spectra: A 2103, B 2103, paired 2103 | chromatograms: A 1, B 2, paired 1
$ echo $?
1
```

No critical class, so no spectrum is lost and no peak changed; but 23 major classes, values that search engines and other readers use. The report lists them, most frequent first. `--severity major` keeps the 54 minor classes out of the way, and `--examples 1` keeps one example each:

```text
$ mzdiff --severity major --examples 1 trfp.mzML opentfraw.mzML
A  trfp.mzML  (ThermoRawFileParser)
B  opentfraw.mzML  (opentfraw)
spectra        A 2103  B 2103  paired 2103
chromatograms  A 1  B 2  paired 1
result         differs: 0 critical, 23 major, 54 minor difference classes

MAJOR
      2103  unit differs               spectrum  MS:1000504 (base peak m/z)
            controllerType=0 controllerNumber=1 scan=1  A: MS:1000040  B: -
      2103  unit differs               spectrum  MS:1000505 (base peak intensity)
            controllerType=0 controllerNumber=1 scan=1  A: MS:1000131  B: -
      2103  unit differs               spectrum  MS:1000527 (highest observed m/z)
            controllerType=0 controllerNumber=1 scan=1  A: MS:1000040  B: -
      2103  value differs              spectrum  MS:1000527 (highest observed m/z)
            controllerType=0 controllerNumber=1 scan=1  A: 1193.0601806640625  B: 1200.000000
      2103  value differs              spectrum  MS:1000528 (lowest observed m/z)
            controllerType=0 controllerNumber=1 scan=1  A: 150.0248260498047  B: 150.000000
      2103  unit differs               spectrum  MS:1000528 (lowest observed m/z)
            controllerType=0 controllerNumber=1 scan=1  A: MS:1000040  B: -
      2103  unit differs               spectrum  array:MS:1000514 (m/z array)
            controllerType=0 controllerNumber=1 scan=1  A: MS:1000040  B: -
      2103  unit differs               spectrum  array:MS:1000515 (intensity array)
            controllerType=0 controllerNumber=1 scan=1  A: MS:1000131  B: -
      2103  missing in B               spectrum/precursor/activation  MS:1000045 (collision energy)
            controllerType=0 controllerNumber=1 scan=1  A: 24  B: -
      2103  missing in B               spectrum/scan/instrumentConfiguration/analyzer  MS:1000484 (orbitrap)
            controllerType=0 controllerNumber=1 scan=1
      2103  missing in B               spectrum/scan/instrumentConfiguration/detector  MS:1000624 (inductive detector)
            controllerType=0 controllerNumber=1 scan=1
      2103  missing in B               spectrum/scan/instrumentConfiguration/source  MS:1000398 (nanoelectrospray)
            controllerType=0 controllerNumber=1 scan=1
         1  record only in B           chromatogram  @id (chromatogram)
            TIC  A: -  B: TIC
         1  unit differs               chromatogram  array:MS:1000515 (intensity array)
            BasePeak_0  A: MS:1000131  B: -
         1  only in B                  mzML/fileDescription/fileContent  MS:1000579 (MS1 spectrum)
            header
         1  missing in B               mzML/fileDescription/fileContent  MS:1000810 (ion current chromatogram)
            header
         1  missing in B               mzML/fileDescription/sourceFile  MS:1000569 (SHA-1)
            header  A: 4e092600ff6a6123515c4ef0ae310632029a66f5  B: -
         1  only in B                  mzML/instrumentConfiguration  MS:1000484 (orbitrap)
            header
         1  missing in B               mzML/instrumentConfiguration  MS:1000529 (instrument serial number)
            header  A: FSN10178  B: -
         1  missing in B               mzML/instrumentConfiguration/analyzer  MS:1000484 (orbitrap)
            header
         1  missing in B               mzML/instrumentConfiguration/detector  MS:1000624 (inductive detector)
            header
         1  missing in B               mzML/instrumentConfiguration/source  MS:1000398 (nanoelectrospray)
            header
         1  value differs              run  @startTimeStamp
            header  A: 2015-10-14T03:22:49.63Z  B: 2015-10-14T01:22:49.630Z

23 of 77 classes shown (--severity, --key)
```

Each line is a class: how many records it hit, what kind of difference it is, where in the record, and the key it concerns. Read top down, the report says what the tool that wrote B does differently. OpenTFRaw drops the units of every m/z and intensity value, leaves out the collision energy, files the orbitrap under the instrument instead of its analyzer, and writes the run's start time two hours earlier (`.63Z` against `.630Z` would be the same; the hour is not). [Reading a report](Reading-a-report) has what each kind says about a tool.

## 3. One record

The class list tells you what differs; the view shows one record as a diff, A as `-` and B as `+`:

```text
$ mzdiff --view --severity major --record "controllerType=0 controllerNumber=1 scan=5" trfp.mzML opentfraw.mzML
controllerType=0 controllerNumber=1 scan=5
  spectrum
  - base peak m/z (unit) = MS:1000040                             MAJOR unit differs
  + base peak m/z (unit) = -
  - base peak intensity (unit) = MS:1000131                       MAJOR unit differs
  + base peak intensity (unit) = -
  - highest observed m/z (unit) = MS:1000040                      MAJOR unit differs
  + highest observed m/z (unit) = -
  - highest observed m/z = 1149.5113525390625                     MAJOR value differs
  + highest observed m/z = 1200.000000
  - lowest observed m/z (unit) = MS:1000040                       MAJOR unit differs
  + lowest observed m/z (unit) = -
  - lowest observed m/z = 150.5574493408203                       MAJOR value differs
  + lowest observed m/z = 150.000000
  spectrum/precursor/activation
  - collision energy = 24                                         MAJOR missing in B
  spectrum/scan/instrumentConfiguration/analyzer
  - orbitrap                                                      MAJOR missing in B
  spectrum/scan/instrumentConfiguration/detector
  - inductive detector                                            MAJOR missing in B
  spectrum/scan/instrumentConfiguration/source
  - nanoelectrospray                                              MAJOR missing in B
  spectrum/binaryDataArray
  - m/z array (unit) = MS:1000040                                 MAJOR unit differs
  + m/z array (unit) = -
  - intensity array (unit) = MS:1000131                           MAJOR unit differs
  + intensity array (unit) = -

complete: differs | classes: critical 0, major 23, minor 54 | spectra: A 2103, B 2103, paired 2103 | chromatograms: A 1, B 2, paired 1
```

B's lowest and highest observed m/z are the bounds of each spectrum's scan window, not of its peaks: 150 to 1200 here, and 150 to 1300 in 1,497 of the 2,103 spectra, exactly as A's scan windows say. The analyzer, detector, and source appear under each scan because mzdiff compares the instrument configuration each scan names, not only the header's list. `--view --html` writes the same view as a page to open in a browser ([Usage](Usage#the-page)).

## 4. One key across records

`--list` prints every difference, one per line, grouped under its record; `--key` keeps one key:

```text
$ mzdiff --list --key MS:1000527 --limit 3 trfp.mzML opentfraw.mzML
controllerType=0 controllerNumber=1 scan=1
  MAJOR    unit differs               spectrum  MS:1000527 (highest observed m/z)  A: MS:1000040  B: -
  MAJOR    value differs              spectrum  MS:1000527 (highest observed m/z)  A: 1193.0601806640625  B: 1200.000000
controllerType=0 controllerNumber=1 scan=2
  MAJOR    unit differs               spectrum  MS:1000527 (highest observed m/z)  A: MS:1000040  B: -

4203 more differences not shown (--limit)
complete: differs | classes: critical 0, major 23, minor 54 | spectra: A 2103, B 2103, paired 2103 | chromatograms: A 1, B 2, paired 1
```

`--severity`, `--key`, `--record`, and `--limit` narrow what is shown. The summary line under the list still counts all 77 classes: what you choose to see never changes the verdict.

## 5. Decide what fails

The exit status is 1 when anything at or above `--fail-on` differs, `major` by default. A pipeline that only cares about lost spectra and changed data sets it to `critical`:

```text
$ mzdiff --summary --fail-on critical trfp.mzML opentfraw.mzML
complete: tolerated | classes: critical 0, major 23, minor 54 | spectra: A 2103, B 2103, paired 2103 | chromatograms: A 1, B 2, paired 1
$ echo $?
0
```

The classes are the same; only the line between `tolerated` and `differs` moved. To move one key instead of the line, give it a severity with `--set KEY=LEVEL` ([Severity](Severity#overrides)).

## Where to go next

- [Usage](Usage): every mode, format, and option, and the exit status.
- [Output examples](Output-examples): the same modes as TSV and JSON, the HTML page, and a run that cannot complete.
- [Pairing](Pairing): what happens when a spectrum is missing, added, or moved.
- [Tolerances](Tolerances): why a 32-bit intensity is minor and a moved m/z may be critical.
