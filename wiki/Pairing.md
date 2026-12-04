# Pairing

Before mzdiff can say how a spectrum differs, it has to know which spectrum of B to hold it against. Two converters agree on the scans of a run, but not always on their order, their id spelling, or whether every scan made it out.

## The key

mzdiff picks one pairing key for the whole run from the first spectrum of each file:

- **The whole native id**, when both ids have the same field names in the same order. Thermo's `controllerType=0 controllerNumber=1 scan=5`, Waters' `function=2 process=0 scan=1`, and Sciex's `sample=1 period=1 cycle=22 experiment=1` each pair with their own kind, so any mzML compared with itself is `same`.
- **The scan number**, when the field names differ but both ids carry `scan=`. Two tools that spell Thermo ids differently still pair, and each pair whose ids differ is reported once as `paired ids differ` (key `id`, major), since a later join by id would break on them.
- **The position**, when neither works, or when either file starts with something other than a spectrum.

No table of vendor formats is involved: a vendor mzdiff has never seen pairs by its whole id as long as both files spell it the same way.

## A missing and a moved spectrum

`moved.mzML` is the reference with two edits: scans 10 and 11 trade places, and scan 20 is deleted.

```text
$ mzdiff --list trfp.mzML moved.mzML
header
  MAJOR    value differs              indexedmzML  indexListOffset (index trailer)  A: ok  B: offset misses <indexList>
controllerType=0 controllerNumber=1 scan=10
  MAJOR    records out of order       spectrum  order (spectrum order)  A: spectrum 10  B: spectrum 11
controllerType=0 controllerNumber=1 scan=20
  CRITICAL record missing in B        spectrum  @id (spectrum)  A: controllerType=0 controllerNumber=1 scan=20  B: -

complete: differs | classes: critical 1, major 2, minor 0 | spectra: A 2103, B 2102, paired 2102 | chromatograms: A 1, B 1, paired 1
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/pairing-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/pairing-light.png">
    <img alt="Scans 8 to 21 of A in one row and of B in another, joined by lines. The lines for 10 and 11 cross, and scan 20 of A has no line." src="assets/pairing-light.png">
  </picture>
</p>
<p align="center"><sub><b>Figure 1.</b> Pairs follow the id, not the position. The crossed pair is compared as usual and also reported as out of order; scan 20 is reported once, and scan 21 still pairs with 21.</sub></p>

Scans 10 and 11 are compared like any other pair, and they compare the same: moving a spectrum changes nothing in it. The move is still reported, as `records out of order` (major), because a reader that assumes acquisition order sees the spectra in another sequence. Scan 20 is reported once, as `record missing in B` (critical), and every pair after it stays right. A comparison by position would have paired 20 with 21 and every later spectrum with its neighbour.

The first line is not about pairing: the edits shifted bytes without rewriting B's index, so B's `indexListOffset` no longer points at its index list ([What mzdiff compares](What-mzdiff-compares#compared)).

## Bounded memory

The join assumes no order. Each spectrum waits in its side's table until the other side yields the same key, so a single spectrum may turn up anywhere in B and still pair. The table is bounded:

| Limit                    | Value      | When it is reached                   |
| ------------------------ | ---------- | ------------------------------------ |
| waiting records per side | over 1,024 | the oldest is reported               |
| waiting bytes per side   | 64 MiB     | the oldest is reported, if 2 or more |
| a key seen twice         | 1 per side | the second is reported at once       |

A record reported this way is `record missing in B` when it waited on A's side and `record only in B` on B's. So when more than 1,024 records wait at once, as when a block of more than 1,024 spectra moves, the oldest read as missing and extra rather than moved, and the records held in memory stay bounded however different the files are. What still waits when both files end is reported in file order, A's first, then B's.

## Chromatograms

Chromatograms pass through the same join, by id, after the spectra. Those left without a partner then pair by type, the first term under `chromatogram type` (`MS:1000626`) on the `chromatogram` element, so a total ion current chromatogram under another id still pairs with A's. An exact id always wins over a type match. A chromatogram on one side only is major; a spectrum on one side only is critical.

## Stopping early

`--max-spectra N` stops after N paired spectra. Spectra still waiting at that point are not reported, since their partners may lie past the stop. The summary and the machine formats say `incomplete`, and the text report `(stopped early)` ([Usage](Usage#comparison-options)).
