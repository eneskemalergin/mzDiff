# Untrusted input

An mzML file comes from an instrument, a converter, or a stranger, and mzdiff prints values from it to your terminal, a script, or a browser. So mzdiff treats both files as untrusted: a file cannot crash it, grow its memory without bound, or put control sequences or markup into what it prints.

## A file that does not read

mzdiff reads mzML through zmz's bounded parser, and a file that fails to read stops the run with the reader's diagnostic and exit status 3. No partial report is printed as if it were complete. Here B's filter string carries a character reference to ESC, which XML 1.0 forbids:

```text
$ mzdiff --list --key MS:1000512 trfp.mzML escape.mzML
mzdiff: B escape.mzML: [ZMZ0011] read_record: XML cannot be processed (InvalidXml); stage=xml; input_event=29770; element=scan; spectrum_ordinal=4; xml_rule=invalid_character_reference
$ echo $?
3
```

## Values that would act on your terminal

XML does allow C1 controls and bidirectional overrides, which a terminal can take as commands or use to show text in another order than it reads. With the filter string starting `U+009B 2J U+202E` (the single-byte form of the sequence that clears a terminal, then a right-to-left override), mzdiff prints them as visible escapes:

```text
$ mzdiff --list --key MS:1000512 trfp.mzML hostile.mzML
controllerType=0 controllerNumber=1 scan=5
  MAJOR    value differs              spectrum/scan  MS:1000512 (filter string)  A: FTMS + c NSI Full ms2 576.2826@hcd24.00 [150.0000-1200.0000]  B: \u{009b}2J\u{202e}FTMS + c NSI Full ms2 576.2826@hcd24.00 [150.0000-1200.0000]

complete: differs | classes: critical 0, major 2, minor 0 | spectra: A 2103, B 2103, paired 2103 | chromatograms: A 1, B 1, paired 1
```

Text, TSV, and the HTML page escape C0 controls, DEL, C1 controls, and the bidirectional overrides this way. JSON carries the exact value, escaped as JSON requires, so a script gets the bytes the file holds; print it with care.

## Bounded memory

However large or different two files are, these limits hold:

| What                              | Limit                  | Past the limit                          |
| --------------------------------- | ---------------------- | --------------------------------------- |
| records in flight per reader      | 16                     | the reader waits                        |
| records waiting for a partner     | 1,024 or 64 MiB a side | the oldest is reported ([Pairing](Pairing)) |
| strings a reader shares           | 8 MB                   | further strings are copied per record   |
| difference classes in the report  | 4,096                  | one class per path, kind, and severity  |
| records in the text view          | 40 or 1 MiB            | the view refuses and says how to narrow |
| records in the HTML page          | 500 or 16 MiB          | the page refuses and says how to narrow |

- `--limit N` raises the view's and the page's record cap; their byte caps stay.
- Past the class limit, the report folds the rest into `(more keys)` classes, while `--list` still prints every difference.

## The HTML page

Every value from the files is escaped in the page, in text and in attributes, so a hostile mzML cannot put markup or script into it, and the page's own script only filters, folds, and moves through rows already there; it never builds markup. A Content-Security-Policy, built from the SHA-256 digests of the page's style and script, lets the browser run only that style and script and fetch nothing at all, so script that reaches the page any other way does not run.
