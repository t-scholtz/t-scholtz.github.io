---
title: "Leveraging Software Analysis for Better Bespoke Processor Generation"
collection: publications
category: conferences
permalink: /publication/bespoke-processor
date: 2026-11-20
venue: 'ASPLOS'
paperurl: 'https://t-scholtz.github.io/files/BespokePaper.pdf'
bibtexurl: '/files/BespokePaper.bib'
githuburl: 'https://github.com/FoRTE-Research/ReCast'
citation: 'Timothy Scholtz and Matthew Hicks. 2026. Leveraging Software Analysis for Better Bespoke Processor Generation. In Proceedings of the 32nd ACM International Conference on Architectural Support for Programming Languages and Operating Systems, Volume 1 (ASPLOS ''27). Association for Computing Machinery, New York, NY, USA, 594–607. https://doi.org/10.1145/3845814.3850038'
---

This paper presents ReCast, a tool for generating bespoke processors, and investigates existing techniques and further proposes new approaches to the problem.

A bespoke processor is a general-purpose core with every gate its one application can never use removed. ReCast finds those gates with software analysis: it builds small test programs from the application binary, simulates them on the gate-level netlist with symbolic inputs, then ties off and re-synthesizes away everything that never toggled.
