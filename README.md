# Stringing Calculator

**A web-based scientific and practical tool for the design, analysis and reconstruction of historical keyboard instrument stringing.**

[**Open Stringing Calculator**](https://mv-pereira.github.io/Stringing-Calculator/) · [**Instruction manual**](MANUAL.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## About

Stringing Calculator brings together string mechanics, historical organology and workshop practice in a single application. It is intended for instrument makers, restorers, conservators, researchers and students working with harpsichords, virginals, spinets, clavichords, fortepianos and other historical keyboard instruments.

Its purpose is to support informed decisions about stringing and instrument geometry by allowing historical evidence, mechanical calculations and alternative construction hypotheses to be examined together. It can be used both to study existing instruments and to develop new stringing plans for historical reconstructions or original designs.

## Main features

- **String mechanics:** calculation of tension, stress, linear mass, frequency–length relationships, breaking limits, safety factors and total string load.
- **Stringing design:** D²L-based gauge distribution, automatic selection of materials and commercial wire diameters, manual specifications, configurable wire catalogues and historical load modulation.
- **Instrument geometry:** interpolation of missing speaking lengths, estimation of complementary lengths, compass extension and chromatic reconstruction, with support for multiple registers, short octaves and shared physical strings.
- **Plucking and striking geometry:** independent nut-side distances in millimetres, editable in the Calculator and imported from documentary sources where available. Optional linear interpolation and terminal linear regression (two to five consecutive original anchors, at most five positions beyond the measured range); the relative position P/L is available for analysis and graphs, not as a prediction method. Clavichord tangent analysis remains separate.
- **String construction:** plain and wound strings, including open and close winding models, with comparisons between alternative constructions.
- **Historical research:** an integrated library of 295 documentary variants, with instrument measurements, historical gauge markings and source information where available. Historical references can be compared with the current project.
- **Workshop planning:** physical string counts, material requirements and purchase estimates, fabrication information, graphical analysis and data export.
- **Project management:** multiple worksheets, editable project data, JSON import/export, CSV exports and graphical outputs.

## Experimental laboratories

Six dedicated laboratories complement the main calculator. They support comparative investigations without automatically modifying the active project.

| Laboratory | Scope |
| --- | --- |
| Scale extension and chromatic reconstruction | Investigation of compass changes and alternative scaling geometries, with optional estimation of plucking/striking points in absolute millimetres for eligible new positions. |
| Wound string design | Analysis of core and winding configurations and their mechanical behaviour. |
| String construction comparison | Comparison of the mechanical properties of alternative string constructions. |
| Clavichord tangent analysis | Investigation of tangent geometry and associated string mechanics. |
| Pitch & Scaling Adaptation | Exploration of changes in pitch, speaking lengths and plucking/striking geometry; proportional transformation of both dimensions, with optional linear completion of the point profile. |
| Pitch & Stringing Exploration | Investigation of mechanically admissible stringing across a range of pitches and commercial reference gauges, with material and load heatmaps and musical intervals relative to a reference pitch. |

## Scientific approach and limitations

The application distinguishes physical calculations, documentary observations and analytical hypotheses. Where historical information is incomplete, missing values or uncertain interpretations are not equivalent to measured evidence. Historical gauge markings are retained independently of any proposed conversion into modern diameters.

Speaking length L and plucking/striking distance P are independent observations. P is measured from the nut (or the nut-side speaking end) along the vibrating string; P/L and L−P require both valid dimensions. Point predictions are performed only in P (mm), within eligible construction/excitation segments, and are optional. Provenance and original values are retained; an unresolved segment or insufficient original anchors can prevent prediction. The linear approach was evaluated on two harpsichord plans (Vater and Grimaldi); it should not be assumed to describe every instrument geometry. Uniform pitch adaptation may scale L and P together while retaining their ratio.

Mechanical calculations depend on the selected materials, wire properties, geometry and safety criteria. The pitch exploration laboratory uses a selective, multi-resolution search to concentrate calculations around detected transitions. Unsampled and operationally discarded regions are distinguished from calculated results; short-lived transitions between samples may not be detected.

A mechanically admissible stringing plan is not, by itself, evidence of historical authenticity, satisfactory sound or structural safety. Material strength data may be estimates or reference test values rather than certification of an individual wire batch. Results should be assessed alongside documentary evidence, measurements, material testing and professional judgement.

The application has undergone automated numerical, functional and interface testing, including comparisons across its historical library. Browser-based interface testing has been carried out in Chromium in earlier revisions; the latest simplification of plucking/striking prediction has been checked by numerical and core regression tests.

## Technical information

Stringing Calculator is a self-contained HTML application built with HTML, CSS and JavaScript. Calculations are performed locally in the browser, without a dedicated computational server or an installation process. The interface is available in English and Brazilian Portuguese, with light and dark themes.

The online application is hosted through GitHub Pages. To run a local copy, download `index.html` and open it in a modern browser.

## Sources and acknowledgements

The historical library and wire catalogues draw on published organological research, documentary measurements and material-property references. Source attributions and qualifications are retained within the application where available. The underlying publications should be consulted and cited when using their data for research, publication or historical reconstruction.

## Contributing

Corrections, reproducible bug reports, documentary references and scientifically grounded suggestions are welcome through the repository's [issue tracker](https://github.com/mv-pereira/Stringing-Calculator/issues). Contributions to historical or mechanical data should identify their sources, units and measurement or calculation basis. Proposed changes to numerical models should include supporting reasoning and reproducible test cases whenever possible.

## Citation

When referencing the application in research or publications, include the project title, repository or application URL, and date of access. Where specific historical or material data are used, cite their original sources as well. For reproducibility, record the relevant input assumptions and, when possible, the Git commit used.

## License

The original software is released under the [MIT License](LICENSE). It may be used, modified and redistributed under the terms of that license.

Third-party publications, source materials and any content subject to separate rights remain governed by their respective terms. The MIT license does not grant rights in third-party material that the project is not entitled to license.
