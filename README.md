# How to Read a Peptide Certificate of Analysis

> This repository is research done by **[Volta Peptides](https://voltapeptides.com/)**. The worked examples use compounds from the [Volta Peptides catalogue](https://voltapeptides.com/catalog), and Volta publishes its own [certificates of analysis](https://voltapeptides.com/coas) with each laboratory's report number and verification link.

A certificate of analysis (COA) is a laboratory's report on one sample of one lot. Read well, it answers three questions: **is this the right molecule, how clean is it, and how much of the powder is actually peptide?** This guide walks through each section of a typical peptide COA, shows the arithmetic behind every number, and explains how to check a report against the vial in your hand and against the laboratory that issued it.

The one idea to take away:

> **Purity is a ratio. A vial holding a third less material can still read 99%.** HPLC purity compares the target peak with the other peaks in the same run of the same sample, so it says nothing about how much sample there was. Net peptide content is the other half of the picture.

All three figures in this guide are **schematics drawn for teaching**. Their values are illustrative and are not a measurement of any lot, Volta's or anyone else's.

---

## Contents

1. [The header: who tested what, and when](#1-the-header-who-tested-what-and-when)
2. [Identity: mass spectrometry](#2-identity-mass-spectrometry)
3. [Purity: HPLC area percent](#3-purity-hplc-area-percent)
4. [Net peptide content and counterions](#4-net-peptide-content-and-counterions)
5. [Water content: the Karl Fischer method](#5-water-content-the-karl-fischer-method)
6. [Matching the certificate to the vial](#6-matching-the-certificate-to-the-vial)
7. [Verifying the report with the laboratory](#7-verifying-the-report-with-the-laboratory)
8. [Specification versus measurement](#8-specification-versus-measurement)
9. [A reading checklist](#9-a-reading-checklist)

---

## 1. The header: who tested what, and when

The top of a certificate identifies the document. Every later number depends on it.

| Field | What it tells you | What to check |
|---|---|---|
| **Laboratory** | Who ran the analysis, usually with an address and sometimes an accreditation body and scope | The laboratory exists independently of the seller and can be contacted |
| **Report number** | The laboratory's own unique identifier for this report | It is the key you will search for on the laboratory's site (section 7) |
| **Client** | Who submitted the sample | Usually the supplier |
| **Sample description** | Compound name, labelled fill (for example "10 mg") and form | Matches the product you hold |
| **Lot or batch number** | The production lot the sample came from | Matches the lot on your vial or product page (section 6) |
| **Received, analysed and reported dates** | When the sample arrived and when the work was done | The report predates your purchase and is plausible for the lot's age |
| **Signatory** | The analyst or reviewer who released the report | A named person, not just a logo |

A certificate states that its results relate to the sample as received. It is evidence about one lot, so the lot field is not a formality.

## 2. Identity: mass spectrometry

Purity tells you how clean a sample is. **Identity tells you what it is**, and a perfectly pure sample of the wrong peptide would still read 99% on HPLC. Identity is usually shown by mass spectrometry (MS), most often electrospray ionisation (ESI), sometimes coupled to the HPLC as LC-MS.

![Schematic ESI mass spectrum of BPC-157 with its 1+, 2+ and 3+ ions and the charge-state arithmetic](figures/esi-ms-charge-states.svg)

Electrospray adds protons, so a peptide of neutral mass *M* appears at several mass-to-charge ratios:

```
m/z = (M + z × 1.007276) / z
```

For [BPC-157](https://voltapeptides.com/product/bpc-157-5mg) (GEPPPGKPADDAGLV, monoisotopic mass 1418.7041 Da):

| Ion | Charge *z* | Expected m/z |
|---|---|---|
| [M+H]+ | 1 | 1419.71 |
| [M+2H]2+ | 2 | 710.36 |
| [M+3H]3+ | 3 | 473.91 |

Reading it backwards is the check: the 2+ ion at 710.3593 gives *M* = 2 × 710.3593 − 2 × 1.007276 = 1418.7041 Da. When two or three charge states all point back to the same neutral mass, the assignment holds.

Things worth knowing when you compare an observed mass with an expected one:

- **Monoisotopic or average?** The monoisotopic mass uses the most abundant isotope of each element; the average (molecular weight) mass uses natural isotope abundances. For BPC-157 they are 1418.70 and 1419.55 Da. A certificate should say which it reports. Small peptides are usually quoted monoisotopic; large ones often as average or deconvoluted mass.
- **Terminal and side-chain modifications move the mass.** An amidated C-terminus is 0.98 Da lighter than the free acid, an N-terminal acetyl adds 42.01 Da, each disulfide bridge removes 2.02 Da, and an oxidised methionine adds 15.99 Da. The published formula on a product page, such as [TB-500](https://voltapeptides.com/product/tb-500-10mg) (an N-acetylated heptapeptide) or [Selank](https://voltapeptides.com/product/selank-10mg), already includes them.
- **Metal complexes are weighed with the metal.** [GHK-Cu](https://voltapeptides.com/product/ghk-cu-50mg) is a copper complex of a tripeptide, so its formula and mass include copper and the free GHK peptide appears separately in a spectrum.
- **Tolerance.** A modern instrument should match within a few hundredths of a dalton for a small peptide; a certificate often states the expected and observed values side by side.

You can reproduce every expected value yourself with the open-source [Peptide Chemistry Toolkit](https://github.com/teamcobleio-cyber/Peptide-Chemistry-Toolkit): `monoisotopicMass("GEPPPGKPADDAGLV")` and then `mzFromMass(mass, 2)` give the numbers above, and `explainMassDifference(observed - expected)` lists the modifications that fit a gap.

## 3. Purity: HPLC area percent

Purity on a peptide COA is almost always measured by reversed-phase high-performance liquid chromatography (RP-HPLC) with UV detection, usually at 214 or 220 nm where the peptide bond absorbs.

![Schematic HPLC chromatogram with a main peak, three impurity peaks and the area-percent calculation](figures/hplc-area-percent.svg)

The figure is calculated from integrated peak areas:

```
purity (area %) = area of the main peak / total area of all integrated peaks × 100
```

In the schematic: 12,407 / (38 + 12,407 + 51 + 12) = 12,407 / 12,508 = **99.2%**.

What this number does and does not cover:

- **It is relative.** It compares peaks within one run. Double the sample and every peak doubles; halve it and every peak halves. The ratio does not move.
- **It only sees what absorbs at that wavelength and elutes in that window.** Counterions such as acetate or trifluoroacetate, water and inorganic salts are largely invisible to it, which is why purity and net content are separate figures.
- **The impurities are usually peptide-related**: deletion sequences (one residue missing), truncations, incompletely deprotected chains, oxidised or deamidated forms. A good certificate shows the chromatogram itself, with retention times and integration, rather than the percentage alone.
- **Method details matter.** Column, gradient, wavelength and run time should be stated. A short gradient can merge an impurity into the main peak.

## 4. Net peptide content and counterions

Lyophilised peptide powder is not 100% peptide. Synthetic peptides are purified as salts (most often acetate or trifluoroacetate, one counterion per basic site), and the powder also holds some residual water. **Net peptide content (NPC)** is the fraction of the powder's mass that is peptide. It is usually measured by amino acid analysis or by elemental nitrogen analysis, and typically falls somewhere between 70% and 95%.

![Schematic comparing two vials with the same HPLC purity, one holding a third less peptide](figures/purity-vs-net-content.svg)

This is where the headline argument lives. Both vials in the figure have an HPLC purity of 99.2%, and both certificates would print that number. Vial B simply holds a third less powder. The amount of target peptide in a vial is:

```
peptide in vial = powder mass × net peptide content × HPLC purity
vial A: 10.0 mg × 0.85 × 0.992 = 8.43 mg
vial B:  6.7 mg × 0.85 × 0.992 = 5.65 mg
```

So read purity and content together. Purity says how clean the peptide is; content (or a measured quantity per vial) says how much of it there is.

**Counterions, worked through.** If a certificate does not report net content, the salt stoichiometry gives an upper bound. For BPC-157 (average mass 1419.55 Da):

| Salt form | Calculation | Peptide fraction |
|---|---|---|
| One acetate (acetic acid, 60.05) | 1419.55 / (1419.55 + 60.05) | 95.9% |
| Two trifluoroacetates (TFA, 114.02 each) | 1419.55 / (1419.55 + 2 × 114.02) | 86.2% |

Water then lowers the real figure further, which is why a measured net content is usually below the stoichiometric one. The toolkit's `peptideContentFraction()` and `netPeptideMass()` do this arithmetic. Peptides with several basic residues, such as arginine- and lysine-rich sequences, carry more counterions and so a lower peptide fraction for the same purity.

## 5. Water content: the Karl Fischer method

Peptides are hygroscopic, and lyophilised powder typically retains a few percent water. Where a certificate reports water, it is normally measured by the **Karl Fischer method**, a reaction of iodine with water that is specific to water rather than to any volatile, and is reported as a mass percentage. Coulometric Karl Fischer suits the milligram samples peptides come in.

Water is part of the non-peptide mass in section 4: a powder at 5% water and 10% counterion has at most 85% peptide by mass before any impurity is counted. Storage matters here too, because an opened, poorly sealed vial takes up moisture from the air; keep lyophilised peptide sealed, cold and dry, and let a cold vial reach room temperature before opening it so condensation does not form inside.

## 6. Matching the certificate to the vial

A certificate is evidence about one lot. The most useful single check is whether that lot is yours.

- Find the **lot or batch number** on the certificate.
- Find the batch number on your vial label or product page. [Volta Peptides product pages](https://voltapeptides.com/catalog?type=peptides) print a batch number for each product.
- **Compare them.** Where the supplier derives the batch number on the page and the laboratory prints the lot on the certificate, the two are produced independently, so agreement is a real check rather than a formality.
- Check the **fill**. A certificate for a 10 mg vial of a compound is not a measurement of the 5 mg vial of the same compound, even when the synthesis lot is shared. A careful supplier says which fill a certificate covers when showing it on another size's page.

## 7. Verifying the report with the laboratory

A certificate is easy to edit: a laboratory name, a lot number or a purity figure can be changed in minutes. So the strongest check happens **away from the seller**:

1. Note the **report number** and the laboratory's name.
2. Go to the **laboratory's own website** by typing its address yourself, not by following a link in the PDF.
3. Use its report lookup or verification page, and compare what it returns with the document you were given, field by field: compound, lot, dates and results.
4. If the laboratory has no public lookup, its contact address will usually confirm whether a report number is genuine.

A document that cannot be traced back to the laboratory that supposedly issued it is a document you have to take on trust. Volta Peptides publishes its [certificates of analysis](https://voltapeptides.com/coas) as page images, each naming its laboratory and report number with a link to that laboratory's own verification page; the archive grows as new batches are tested, and a certificate for the batch you receive is available on request.

## 8. Specification versus measurement

Two kinds of purity number appear around peptides and they mean different things.

- **A specification** is a release threshold the supplier sets: for example, ">99% HPLC purity" means a lot must clear 99% to be released. It is a promise about a standard.
- **A measurement** is what a named laboratory found on one named lot, such as "99.42% by HPLC, report 12345, lot ABC". It is a fact about one sample.

A certificate gives you the second. Treat a specification as the bar and a certificate figure as the result for that lot, and never read one as the other.

## 9. A reading checklist

Use this to work through any certificate in a few minutes:

- [ ] The laboratory is named, with contact details, and is a different organisation from the seller.
- [ ] The report number is present and the laboratory's own site confirms it (section 7).
- [ ] The compound and fill on the certificate match the product you hold.
- [ ] The lot number matches the batch number on your vial or product page (section 6).
- [ ] The dates are plausible: received before analysed, analysed before reported.
- [ ] The observed mass matches the expected mass for the sequence and its modifications, ideally with more than one charge state (section 2). Check it yourself with the [Peptide Chemistry Toolkit](https://github.com/teamcobleio-cyber/Peptide-Chemistry-Toolkit).
- [ ] The purity figure comes with its chromatogram and method, and its arithmetic adds up (section 3).
- [ ] Where net peptide content or water is reported, you have combined it with purity before drawing any conclusion about quantity (sections 4 and 5).
- [ ] You have kept specification and measurement apart (section 8).

---

## Worked examples in the Volta Peptides catalogue

The compounds used above, if you want to compare a product page's published formula and mass with the arithmetic in this guide:

| Compound | Why it is a useful example | Product | Hub |
|---|---|---|---|
| BPC-157 | Linear 15-residue peptide, free acid: the textbook case for sections 2 to 4 | [5mg](https://voltapeptides.com/product/bpc-157-5mg), [10mg](https://voltapeptides.com/product/bpc-157-10mg) | [BPC-157 hub](https://voltapeptides.com/peptides/bpc-157) |
| TB-500 | N-terminal acetyl group: an expected mass 42.01 Da above the bare sequence | [10mg](https://voltapeptides.com/product/tb-500-10mg) | [TB-500 hub](https://voltapeptides.com/peptides/tb-500) |
| Selank | Proline-rich heptapeptide with one arginine and one lysine: counterions in section 4 | [10mg](https://voltapeptides.com/product/selank-10mg) | [Selank hub](https://voltapeptides.com/peptides/selank) |
| KPV | A tripeptide: a single [M+H]+ dominates the spectrum | [10mg](https://voltapeptides.com/product/kpv-10mg) | [KPV hub](https://voltapeptides.com/peptides/kpv) |
| GHK-Cu | A copper complex: the metal is part of the mass | [50mg](https://voltapeptides.com/product/ghk-cu-50mg), [100mg](https://voltapeptides.com/product/ghk-cu-100mg) | [GHK-Cu hub](https://voltapeptides.com/peptides/ghk-cu) |
| GLP-3 RT | A 39-residue acylated peptide: large enough that charge states above 3+ dominate | [10mg](https://voltapeptides.com/product/glp-3-rt-10mg) | [GLP-3 RT hub](https://voltapeptides.com/peptides/glp-3-rt) |

Browse the rest by composition: [research peptides](https://voltapeptides.com/catalog?type=peptides), [peptide blends](https://voltapeptides.com/catalog?type=peptide-blends), [copper peptides](https://voltapeptides.com/catalog?type=copper-peptides), [bioregulators](https://voltapeptides.com/catalog?type=bioregulators) and [cofactors and small molecules](https://voltapeptides.com/catalog?type=cofactors-small-molecules).

A blend vial holding two or more peptides is reported compound by compound: each component has its own peak, its own mass and its own purity. Where one purity figure is shown for a whole blend, it is an average calculated from those component measurements, and the components themselves are the laboratory's result.

## Licence

Text and figures are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit Volta Peptides with a link to [voltapeptides.com](https://voltapeptides.com/). Corrections are welcome as issues.

For research use only. Nothing here is medical advice.
