A **systematic review** was conducted to identify existing software for **angiogenesis analysis**. The search strategy was designed to identify studies focusing on angiogenesis quantification, tube formation, and image analysis methodologies that can be compared with NEREA (**Fig. 1**). The systematic review was conducted following the Preferred Reporting Items for Systematic Reviews and Meta-Analyses (**PRISMA**) guidelines<sup>1</sup>, where applicable. A comprehensive search was performed using the PubMed database<sup>2</sup>, selected for its extensive coverage of biomedical literature relevant to angiogenesis and image analysis. 

The **search query** was formulated using key terms related to _angiogenesis_, _image analysis_, and _method development_. After iterative refinements to ensure relevance and precision, the final query was as follows:

```javascript
(("in vitro angiogenesis"[Title/Abstract] OR "Matrigel assay"[Title/Abstract] OR 
  "sprouting angiogenesis"[Title/Abstract] OR "vessel branching"[Title/Abstract] OR 
  "vasculature analysis"[Title/Abstract] OR "vascular network"[Title/Abstract] OR 
  "capillary formation"[Title/Abstract] OR "blood vessel detection"[Title/Abstract] OR 
  "endothelial cell analysis"[Title/Abstract] OR angiogenesis[Title/Abstract] OR 
  "tube formation"[Title/Abstract] OR "vessel analysis"[Title/Abstract])) AND 
("image analysis"[Title/Abstract] OR "morphological analysis"[Title/Abstract] OR 
  segmentation[Title/Abstract] OR quantification[Title/Abstract] OR 
  skeletonization[Title/Abstract]) AND 
("method development"[Title/Abstract] OR algorithm[Title/Abstract] OR 
  "new method"[Title/Abstract] OR "software development"[Title/Abstract] OR 
  framework[Title/Abstract] OR "novel approach"[Title/Abstract] OR tool[Title/Abstract])
```

The search was executed on _November 21, 2024_, yielding **437 results**. These results were screened against predefined **inclusion criteria** to ensure the selection of studies that met the following requirements:

1.	The study must obtain **specific metrics** from skeletonized images, rather than providing only average values.
2.	The **source code or software program must be shared** by the authors.
3.	The study must be **published in a book, peer-reviewed journal or conference proceedings**.
4.	The software or tool must be **freely available**.
5.	The study must focus on **2D image analysis**.
6.	The study must **not follow a deep learning approach**.
7.	The tool must support **batch processing** for efficient analysis of multiple images.

**Deep learning** methods were excluded due to their impractical data requirements (typically thousands of annotated images) and limited generalizability across experimental conditions. For instance, the AngioCells dataset, the only dataset for in vitro images, only contains 275 images, and the REAVER dataset only contains 36 images, both being insufficient for robust training.

After applying these criteria, **seven studies were identified as relevant** (**Table 1**). Among these, four studies described or implemented software tools for angiogenesis analysis: **Angiogenesis Analyzer**<sup>3</sup>, **REAVER**<sup>4</sup>, **Vessel Metrics**<sup>5</sup>, and **AutoTube**<sup>6</sup>. The other three studies are reviews of angiogenesis analysis software or mention them. The remaining studies were excluded due to non-compliance with our inclusion criteria, such as lack of source code availability, absence of batch processing capabilities, or reliance on deep learning techniques.

<p align="center" id="figure-1">
    <img width="500" alt="PRISMA flow diagram" src="https://github.com/user-attachments/assets/468961df-47a7-49da-889d-0a30d5e8af37" />
    <br>
    <b><em>Figure 1: PRISMA flow diagram.</em></b> A search query was run on PubMed, obtaining a total of 437 elements. One element was removed as it was duplicated, resulting in 436 elements to be screened by title and abstract. Eighty four records were selected for a deeper analysis, from which 76 were discarded as they did not meet our inclusion criteria. Of the 9 selected studies, two were discarded as the software was no longer available, resulting in a total of 7 studies being included in our review.
</p>
<br>

The tools included were evaluated based on their type, licensing, focus, release date, code availability, and dataset availability. Tools such as **AngioQuant**<sup>7</sup>, **RAVE**<sup>8</sup>, **AngioTool**<sup>9</sup>, and **Q-VAT**<sup>10</sup> were excluded due to limitations that did not meet our inclusion criteria (**Table 2**), such as the absence of batch processing, lack of code availability, or provision of only average metrics. Additionally, **Wimasis** and **Angiosys** were excluded as they were not freely available<sup>11</sup>.

This systematic review acknowledges potential **limitations**, including the possibility of missing relevant studies not indexed in PubMed or those that did not align with the search query criteria. Nevertheless, the review provides a comprehensive overview of the current landscape of angiogenesis analysis tools, highlighting key methodologies and software solutions that meet the defined criteria.

<p align="center">
    <b><em>Table 1: Included papers (software).</em></b>
</p>

| Name | Type | License/Cost | Focus | Release date | Code availability | Dataset availability |
|------|------|--------------|-------|--------------|-------------------|---------------------|
| Angiogenesis Analyzer (ImageJ) | Plugin (ImageJ) | Public domain/Free | Cellular network analysis | 2012 | YES | N/A |
| AutoTube | Matlab | Academic license/ Paid license required for Matlab | Quantifications of vessel area, width, skeleton length and the number of branching points of vascular networks in tissues and/or in in vitro assays. | 2019 | YES | YES |
| REAVER | Matlab | BSD-3/ Paid license required for Matlab | Blood vessel networks fluorescent images analysis | 2020 | YES | YES |
| Vessel Metrics | Python | Unlicensed/Free | Vascular images in microscopy experiments analysis automatization | 2024 | YES | YES |

<p align="center">
    <b><em>Table 2: Excluded papers (software).</em></b>
</p>

| Name | Type | License/Cost | Focus | Release date | Code availability | Dataset availability | Exclusion criteria |
|------|------|--------------|-------|--------------|-------------------|---------------------|-------------------|
| AngioQuant | Matlab | GPL2 or later/ Paid license required for Matlab | In vitro angiogenesis quantification | 2006 | N/A | N/A | Not available |
| RAVE | Matlab | Open source (unknown license)/ Paid license required for Matlab | Microvascular network quantification | 2011 | N/A | N/A | Not available |
| AngioTool | JAVA | GPL3/ Free | Quantitative analysis of vascular networks from pre-existing vessels | 2011 | YES | N/A | No batch processing |
| Q-VAT | Plugin (ImageJ) | CC-BY-4.0/ Free | Automated analysis and quantification on large two-dimensional images of whole tissue sections | 2023 | YES | YES | Only average metrics |
| Wimasis | Web application | Proprietary software/ Paid license | Quantification of Tube Formation images | N/A | No | No | Not freely available |
| Angiosys | Desktop application | Proprietary software/ Paid license | Quantitate images of angiogenesis tubules | N/A | No | No | Not freely available |

## References

1. Page, M. J. et al. The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. *BMJ* **372**, n71 (2021).
2. PubMed. PubMed https://pubmed.ncbi.nlm.nih.gov/.
3. Carpentier, G. et al. Angiogenesis Analyzer for ImageJ — A comparative morphometric analysis of "Endothelial Tube Formation Assay" and "Fibrin Bead Assay". *Sci Rep* **10**, 11568 (2020).
4. Corliss, B. A. et al. REAVER: A program for improved analysis of high‐resolution vascular network images. *Microcirculation* **27**, e12618 (2020).
5. McGarry, S. D. et al. Vessel Metrics: A software tool for automated analysis of vascular structure in confocal imaging. *Microvasc Res* **151**, 104610 (2024).
6. Montoya-Zegarra, J. A. et al. AutoTube: a novel software for the automated morphometric analysis of vascular networks in tissues. *Angiogenesis* **22**, 223–236 (2019).
7. Niemisto, A., Dunmire, V., Yli-Harja, O., Zhang, W. & Shmulevich, I. Robust quantification of in vitro angiogenesis through image analysis. *IEEE Transactions on Medical Imaging* **24**, 549–553 (2005).
8. Seaman, M. E., Peirce, S. M. & Kelly, K. Rapid analysis of vessel elements (RAVE): a tool for studying physiologic, pathologic and tumor angiogenesis. *PLoS One* **6**, e20807 (2011).
9. Zudaire, E., Gambardella, L., Kurcz, C. & Vermeren, S. A Computational Tool for Quantitative Analysis of Vascular Networks. *PLOS ONE* **6**, e27385 (2011).
10. Callewaert, B., Gsell, W., Himmelreich, U. & Jones, E. A. V. Q-VAT: Quantitative Vascular Analysis Tool. *Front. Cardiovasc. Med.* **10**, (2023).
11. Brown, R. M., Meah, C. J., Heath, V. L., Styles, I. B. & Bicknell, R. Tube-Forming Assays. *Methods Mol Biol* **1430**, 149–157 (2016).