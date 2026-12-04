# Tolerances

Two correct converters rarely print the same number. One writes a scan start time with 17 digits and the other with 3; one stores intensities as 32-bit floats; one reads m/z through a slightly different calibration path. mzdiff reports these as minor classes instead of dropping them, so they never fail a run under the default `--fail-on major`, and you can still see them.

## Three edits to one spectrum

`tuned.mzML` is the reference with three values of scan 5 changed: the selected ion m/z moved by 0.5 ppm, the scan start time rounded to three decimals, and the total ion current set to 0.

```text
$ mzdiff --view --record "controllerType=0 controllerNumber=1 scan=5" trfp.mzML tuned.mzML
controllerType=0 controllerNumber=1 scan=5
  spectrum
  - total ion current = 17442.453125                              CRITICAL value differs
  + total ion current = 0
  spectrum/precursor/selectedIon
  ~ selected ion m/z = 576.2825927734375                          minor m/z within tolerance
  ~ selected ion m/z = 576.2828809147339
  spectrum/scan
  ~ scan start time = 0.07101848666666667                         minor last digit differs
  ~ scan start time = 0.071

complete: differs | classes: critical 1, major 1, minor 2 | spectra: A 2103, B 2103, paired 2103 | chromatograms: A 1, B 1, paired 1
```

The view marks a tolerated pair with `~` instead of `-` and `+`. The two changes a reader cannot feel are minor; the total ion current is not covered by any tolerance, and a value of 0 is critical, because readers take such a spectrum for empty and skip it ([Severity](Severity)). The fourth class, major, is B's index trailer, which the edits moved.

## The order of the checks

Two numbers that differ go through these checks in order, and the first that holds names the difference:

| Check                     | Holds when                                  | Kind             | Severity |
| ------------------------- | ------------------------------------------- | ---------------- | -------- |
| equal at 32-bit precision | within one 32-bit step                      | `narrow`         | minor    |
| last printed digit        | the gap fits the printed digits             | `rounding`       | minor    |
| m/z within `--ppm`        | an m/z key, within X ppm                    | `ppm`            | minor    |
| none of these             |                                             | `value` (and others) | the key's |

- Numbers compare by value, so `50` and `50.000` are the same before any check runs, and so are two NaNs.
- A value in seconds against one in minutes is converted to minutes first, and the precision it was printed with carries along: `3000.12` seconds against `50.1` minutes differs, while against `50.00200` minutes it falls within a tolerance.
- Text compares exactly, except `startTimeStamp`, where `.63Z` and `.630Z` are the same.

### 32-bit precision

A 32-bit float holds about seven significant digits. When one side stored a value as 32-bit and the other printed the 64-bit value, they differ in the eighth digit: 573.290283203125 against 573.2902916127172. mzdiff counts two numbers as equal at 32-bit precision when they round to the same 32-bit float, or when their gap is within one 32-bit step of the larger:

```math
|a - b| \le 2^{-23} \cdot \max(|a|, |b|)
```

### The last printed digit

Two spellings with the same number of decimals may differ by one unit of the last digit: `79.106` against `79.107` is rounding. With different numbers of decimals, the gap may be the mean of the two units: `1.6` against `1.59` (a gap of 0.01, the mean 0.055) is rounding, `1.5` against `1.59` (0.09) is not. A value printed as an integer never counts as rounded, so `26` against `26.112` is a value difference: an integer spelling says nothing about how many digits were dropped. In the run above, `0.071` against `0.07101848666666667` is a gap of 0.0000185, inside the mean unit of 0.0005.

### m/z within `--ppm`

For m/z values, a relative window: B is within X ppm of A when

```math
|a - b| \le X \cdot 10^{-6} \cdot \max(|a|, |b|)
```

with X from `--ppm`, 1 by default. It applies to the selected ion m/z (`MS:1000744` and the older `MS:1000040`), the isolation window target, the base peak m/z, the lowest and highest observed m/z, and the m/z array; any other value, an intensity or a total ion current, gets no window. At m/z 576.28 one ppm is 0.000576, and the edit above moved the value by 0.000288:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ppm-window-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/ppm-window-light.png">
    <img alt="An axis from -2 to +2 ppm around A's selected ion m/z. A band covers -1 to +1 ppm; B's value sits at +0.5 ppm inside it, and an open marker at +1.5 ppm sits outside." src="assets/ppm-window-light.png">
  </picture>
</p>
<p align="center"><sub><b>Figure 1.</b> The window is relative to the value, so it widens with m/z. B at +0.5 ppm is minor; the same edit at +1.5 ppm would be a value difference at the key's severity, critical for the selected ion.</sub></p>

The order matters here too. A change of 0.5 ppm on a value printed with only five decimals can also fit the last digit, and is then reported as rounding, which is checked first.

## Arrays

An array compares value by value, after both sides are decoded, whatever their encoding:

- When either side stores 32-bit floats, values equal at 32-bit precision are no difference at all; the array gets one minor `array precision differs` class instead, as in mzBridge's intensities on [Getting started](Getting-started).
- When every differing value falls within 32-bit precision, or within `--ppm` for the m/z array, the array is one minor class, `narrow` or `ppm`.
- When any value falls outside, it is `array values differ`, critical for m/z, intensity, and time arrays. `--list` gives the count of differing values and the largest difference.

The same peaks in another order are not a tolerance: readers that deisotope or search the peaks assume rising m/z, so mzdiff reports them as `same peaks, other order` (major).
