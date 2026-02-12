# Colorectal Cancer Radiology Images in NCI Imaging Data Commons

**Analysis Date:** 2026-02-06
**IDC Version:** v23
**Total:** ~1,324 patients | 6,198 series | 630 GB

> **Note:** All counts and sizes include radiology modalities (CT, MR, PET, NM, US, DX, XA, CR) and DICOM Segmentation objects (SEG) that reference radiology images. Slide microscopy (SM) and pathology-related annotations are excluded.

---

## Overview

This document summarizes the publicly available radiology imaging data for colorectal cancer in the [NCI Imaging Data Commons (IDC)](https://portal.imaging.datacommons.cancer.gov/). All data is freely accessible via the `idc-index` Python package without authentication.

---

## Methodology

### Collection Identification

Collections were identified by querying the IDC `collections_index` table for matches in the `CancerTypes` and `TumorLocations` fields using the following search terms:

- `colorectal`
- `colon`
- `rectum`

```python
client.sql_query("""
    SELECT collection_id, CancerTypes, TumorLocations
    FROM collections_index
    WHERE LOWER(CancerTypes) LIKE '%colorectal%'
       OR LOWER(CancerTypes) LIKE '%colon%'
       OR LOWER(TumorLocations) LIKE '%colon%'
       OR LOWER(TumorLocations) LIKE '%colorectal%'
       OR LOWER(TumorLocations) LIKE '%rectum%'
""")
```

### Radiology Filtering

For each identified collection, only radiology modalities were counted:
- **Included:** CT, MR, PT (PET), NM, US, DX, XA, CR
- **Included:** SEG (DICOM Segmentation) objects that reference radiology images
- **Excluded:** SM (Slide Microscopy), pathology-related SEG/ANN, PR, OT

SEG objects were filtered by joining with their source images to ensure only radiology-derived segmentations were counted.

### Caveats and Limitations

1. **Keyword-based search:** The collection identification relies on metadata keywords in `CancerTypes` and `TumorLocations` fields. Collections with incomplete or non-standard metadata may be missed.

2. **Mixed-cancer collections excluded:** Some collections contain colorectal cancer patients among other cancer types but were excluded because colorectal cancer is not the primary focus. See "Additional Collections" section below for details.

3. **Patient counts may overlap:** The total patient count (1,324) assumes no patient overlap between collections. In practice, some patients may appear in multiple collections (e.g., TCGA patients with both radiology and pathology).

4. **Clinical data completeness:** Clinical data availability varies by collection. Some collections may have additional clinical data available through external sources (e.g., TCGA/GDC) not reflected in IDC's clinical tables.

5. **Annotation coverage:** Not all radiology series have corresponding segmentations. Only `colorectal_liver_metastases` has radiology annotations in IDC.

6. **IDC version dependency:** Data statistics are based on IDC v23. Newer versions may include additional collections or updated data.

### Additional Metadata Search

A broader search was conducted across all IDC collections for colorectal-related terms in `BodyPartExamined` and `SeriesDescription` fields. This search confirmed:

- **BodyPartExamined = "COLON"**: Only found in `ct_colonography` (825 patients) and `tcga_coad` (25 patients)
- **BodyPartExamined = "RECTUM"**: Only found in `tcga_read` (3 patients)
- **SeriesDescription containing "colon/rectum/colorectal"**: Matches were limited to the identified collections

No additional collections were found with explicitly labeled colon/rectum imaging that were missed by the primary keyword search.

### Additional Collections with Colorectal Cancer (Not Primary Focus)

The following collections contain colorectal cancer patients among other cancer types, but colorectal cases cannot be reliably identified from imaging metadata alone:

| Collection | Total Patients | Modalities | Colorectal Context |
|------------|---------------|------------|-------------------|
| **pdmr_texture_analysis** | 175 | MR (12 GB) | Mouse xenograft models; includes "Colon adenocarcinoma" and "Rectal Adenocarcinoma" among 10 cancer types. Species: Mouse. |
| **mediastinal_lymph_node_seg** | 513 | CT (35 GB) | Lymph node segmentations from multiple primary cancers including "Colon Cancer". Primary cancer type not identifiable from imaging metadata. |
| **varepop_apollo** | 41 | CT, PT, MR (108 GB) | Multi-site cancer collection; TumorLocations include "Rectum" among 6 sites. BodyPartExamined is mostly CHEST/ABDOMEN; specific cancer types not identifiable per patient. |

**Note:** These collections are excluded from the main totals because:
1. Individual colorectal cancer patients cannot be identified from imaging metadata
2. Clinical data linking would be required to isolate colorectal cases
3. Primary focus is on other cancer types or general methodology

---

## Collections

### 1. ct_colonography

| Attribute | Value |
|-----------|-------|
| **Patients** | 825 |
| **Modality** | CT |
| **Size** | 497 GB |
| **License** | CC BY 3.0 |
| **Description** | CT colonography (virtual colonoscopy) from the National CT Colonography Trial (ACRIN 6664). Designed for developing CAD algorithms for polyp detection. |
| **Clinical Data** | None |
| **Annotations** | None |
| **Citation** | Smith, K., et al. (2015). *Data From CT COLONOGRAPHY (ACRIN 6664)* [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2015.NWTESAY1 |

**Sample Images:**
- [CT - Supine Scout](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.9328.50.4.322563&SeriesInstanceUIDs=1.3.6.1.4.1.9328.50.4.322567)
- [CT - Scout](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.9328.50.4.98336&SeriesInstanceUIDs=1.3.6.1.4.1.9328.50.4.98819)

---

### 2. stageii_colorectal_ct

| Attribute | Value |
|-----------|-------|
| **Patients** | 230 |
| **Modality** | CT |
| **Size** | 7 GB |
| **License** | CC BY 4.0 |
| **Description** | Abdominal/pelvic contrast-enhanced CT scans acquired within 10 days before surgery for Stage II colorectal cancer patients. Acquired on Siemens Sensation 64 or Philips Brilliance scanners. |
| **Clinical Data** | None |
| **Annotations** | None |
| **Citation** | Tong, T., & Li, M. (2022). *Abdominal or pelvic enhanced CT images within 10 days before surgery of 230 patients with stage II colorectal cancer* [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/P5K5-TG43 |

**Sample Images:**
- [CT - Abdomen/Pelvis](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.118371986730544166099608264306117855188&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.107692314030725245755810147572067330036)
- [CT - Pelvis](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.316898567091071963140194480983396861421&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.321307290917061123838502522411294390339)

---

### 3. colorectal_liver_metastases

| Attribute | Value |
|-----------|-------|
| **Patients** | 197 |
| **Modality** | CT (197 series, 9 GB) + SEG (421 series, 2.4 GB) |
| **Total Size** | 11.7 GB |
| **License** | CC BY 4.0 |
| **Description** | Consecutive series of patients who underwent resection of colorectal liver metastases (CRLM) with matched preoperative CT scans for quantitative image analysis. |
| **Clinical Data** | 38 columns (see below) |
| **Annotations** | Manual + AI segmentations (see below) |

**Clinical Data Columns (38 total):**
- Age at Operation, BMI at operation
- Carcinoembryonic antigen (CEA) test
- Clinical Risk Score
- Maximum tumor size (cm), number of metastases
- Chemotherapy history (pre-operative)
- Disease-free survival, Overall survival (months)
- Liver pathology: NASH score, fibrosis, steatosis, hepatic sinusoidal dilatation
- Recurrence status (liver, extrahepatic)
- Portal vein embolization status

**Annotations:**
| Type | Series | Segments | Description |
|------|--------|----------|-------------|
| Manual | 197 | 1,312 | Expert liver and tumor delineations |
| BAMF-AIMI (AI) | 224 | 394 | Automatic liver & tumor segmentations using BAMF-Liver-Tumor-CT algorithm |

**Citations:**
- Simpson, A. L., et al. (2023). *Preoperative CT and Survival Data for Patients Undergoing Resection of Colorectal Liver Metastases* [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/QXK2-QG03
- Van Oss, J., et al. (2024). *Image segmentations produced by BAMF under the AIMI Annotations initiative* [Data set]. Zenodo. https://doi.org/10.5281/ZENODO.8345959

**Sample Images:**
- [CT - Liver metastases  (patient 1)](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.9203.8273.231022764078533503318427914265&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.9203.8273.138141006484465243645500347692)
- [CT - Liver metastases (patient 2)](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.9203.8273.726652977721235780849705273354&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.9203.8273.962030491936629135349387317428)

---

### 4. cmb_crc (Cancer Moonshot Biobank)

| Attribute | Value |
|-----------|-------|
| **Patients** | 44 (with radiology) |
| **Modalities** | CT (1,430 series, 92 GB), MR (308 series, 6 GB), US (11 series, 11 GB), PET (3 series), DX (17 series), XA (2 series), NM (2 series) |
| **Total Size** | 109 GB |
| **License** | CC BY 4.0 |
| **Description** | NCI Cancer Moonshot Biobank initiative for studying drug resistance/sensitivity. Multi-modal imaging with longitudinal biospecimen collection. |
| **Clinical Data** | None |
| **Annotations** | None |
| **Citation** | Cancer Moonshot Biobank. (2022). *Cancer Moonshot Biobank - Colorectal Cancer Collection (CMB-CRC)* [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/DJG7-GZ87 |

**Sample Images:**
- [MR - T1 Ax mDIXON](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.1.19680441785391111078183944055959006841&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.1.20593669314942778089612250933747424449)
- [MR - AX T2](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.1.73893944592564393914850664065114264503&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.1.14205533106755686830416538588021446899)

---

### 5. tcga_coad (TCGA Colon Adenocarcinoma)

| Attribute | Value |
|-----------|-------|
| **Patients** | 25 (with radiology) |
| **Modality** | CT (92 series) |
| **Size** | 5 GB |
| **License** | CC BY 3.0 |
| **Description** | Radiology images for TCGA colon adenocarcinoma cases with matched genomic data available through TCGA/GDC. |
| **Clinical Data** | 74 columns (see below) |
| **Annotations** | None for radiology |

**Clinical Data Columns (74 total):**
- Demographics: age_at_diagnosis, gender, ethnicity, BMI, country
- TNM Staging: clinical_T, clinical_N, clinical_M, clinical_stage
- Pathology: anatomic_neoplasm_subdivision, histological_type
- Survival: days_to_death, days_to_last_followup, days_to_last_known_alive
- Treatment history
- Molecular markers and genomic data linkage

**Citation:** Kirk, S., et al. (2016). *The Cancer Genome Atlas Colon Adenocarcinoma Collection (TCGA-COAD)* [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2016.HJJHBOXZ

**Sample Images:**
- [CT - Abdomen without contrast](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.3023.4017.140279362483016767038378172067&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.3023.4017.186042157236078252778355039789)
- [CT - Localizer](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.3023.4017.290678015948649037137091283378&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.3023.4017.690766243346105809851599621838)

---

### 6. tcga_read (TCGA Rectal Adenocarcinoma)

| Attribute | Value |
|-----------|-------|
| **Patients** | 3 (with radiology) |
| **Modalities** | CT (7 series, 0.2 GB), MR (27 series, 0.2 GB) |
| **Size** | 0.4 GB |
| **License** | CC BY 3.0 |
| **Description** | Radiology images for TCGA rectal adenocarcinoma cases with matched genomic data available through TCGA/GDC. |
| **Clinical Data** | 74 columns (same structure as tcga_coad) |
| **Annotations** | None for radiology |
| **Citation** | Kirk, S., et al. (2016). *The Cancer Genome Atlas Rectum Adenocarcinoma Collection (TCGA-READ)* [Data set]. The Cancer Imaging Archive. https://doi.org/10.7937/K9/TCIA.2016.F7PPNPNU |

**Sample Images:**
- [MR - T2 HASTE sagittal](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.8421.4018.304030957341830836628192929917&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.8421.4018.275902923659804018150231723509)
- [MR - T1 VIBE transverse DIXON](https://viewer.imaging.datacommons.cancer.gov/v3/viewer/?StudyInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.8421.4018.304030957341830836628192929917&SeriesInstanceUIDs=1.3.6.1.4.1.14519.5.2.1.8421.4018.245899486818595639456807603739)

---

## Summary Table

| Collection | Patients | Modalities | Series | Size | Clinical Data | Annotations |
|------------|----------|------------|--------|------|---------------|-------------|
| ct_colonography | 825 | CT | 3,451 | 497 GB | ❌ | ❌ |
| stageii_colorectal_ct | 230 | CT | 230 | 7 GB | ❌ | ❌ |
| colorectal_liver_metastases | 197 | CT, SEG | 618 | 12 GB | ✅ 38 cols | ✅ Manual + AI |
| cmb_crc | 44 | CT, MR, US, PET, DX, XA, NM | 1,773 | 109 GB | ❌ | ❌ |
| tcga_coad | 25 | CT | 92 | 5 GB | ✅ 74 cols | ❌ |
| tcga_read | 3 | CT, MR | 34 | 0.4 GB | ✅ 74 cols | ❌ |
| **TOTAL** | **1,324** | | **6,198** | **630 GB** | | |

---

## Analysis Results (AI-derived Annotations)

| Analysis Result | Collection | Algorithm | Type | Details |
|-----------------|------------|-----------|------|---------|
| Manual Segmentations | colorectal_liver_metastases | N/A | MANUAL | 197 series, 1,312 segments |
| BAMF-AIMI-Annotations | colorectal_liver_metastases | BAMF-Liver-Tumor-CT | AUTOMATIC | 224 series, liver and tumor segmentation |

**DOI for BAMF-AIMI-Annotations:** [10.5281/zenodo.8345959](https://doi.org/10.5281/zenodo.8345959)

---

## Implant Data Search

A search was conducted across all clinical data for mentions of "implant" in column names or values:

| Collection | Result |
|------------|--------|
| colorectal_liver_metastases | No mentions found |
| tcga_coad | No mentions found |
| tcga_read | No mentions found |

**Conclusion:** None of the colorectal cancer radiology collections contain any implant-related data.

---

## Quick Start: Accessing the Data

```python
from idc_index import IDCClient

client = IDCClient()

# Query for colorectal CT scans
results = client.sql_query("""
    SELECT collection_id, PatientID, SeriesInstanceUID, SeriesDescription
    FROM index
    WHERE collection_id IN ('ct_colonography', 'stageii_colorectal_ct',
                            'colorectal_liver_metastases', 'cmb_crc')
      AND Modality = 'CT'
    LIMIT 10
""")

# Download a specific collection
client.download_from_selection(
    collection_id="stageii_colorectal_ct",
    downloadDir="./colorectal_data"
)

# Access clinical data
client.fetch_index("clinical_index")
clinical_df = client.get_clinical_table("colorectal_liver_metastases_clinical")

# Get viewer URL for a series
viewer_url = client.get_viewer_URL(seriesInstanceUID="<SeriesInstanceUID>")
```

---

## Resources

- **IDC Portal:** https://portal.imaging.datacommons.cancer.gov/
- **Documentation:** https://learn.canceridc.dev/
- **idc-index Package:** https://github.com/ImagingDataCommons/idc-index
- **User Forum:** https://discourse.canceridc.dev/

---

## Citations

### IDC Platform

When using IDC data, please cite:

> Fedorov, A., et al. "National Cancer Institute Imaging Data Commons: Toward Transparency, Reproducibility, and Scalability in Imaging Artificial Intelligence." RadioGraphics 43.12 (2023). https://doi.org/10.1148/rg.230180

### Collection-Specific Citations

| Collection | Citation |
|------------|----------|
| ct_colonography | Smith, K., et al. (2015). https://doi.org/10.7937/K9/TCIA.2015.NWTESAY1 |
| stageii_colorectal_ct | Tong, T., & Li, M. (2022). https://doi.org/10.7937/P5K5-TG43 |
| colorectal_liver_metastases | Simpson, A. L., et al. (2023). https://doi.org/10.7937/QXK2-QG03 |
| colorectal_liver_metastases (BAMF-AIMI) | Van Oss, J., et al. (2024). https://doi.org/10.5281/ZENODO.8345959 |
| cmb_crc | Cancer Moonshot Biobank. (2022). https://doi.org/10.7937/DJG7-GZ87 |
| tcga_coad | Kirk, S., et al. (2016). https://doi.org/10.7937/K9/TCIA.2016.HJJHBOXZ |
| tcga_read | Kirk, S., et al. (2016). https://doi.org/10.7937/K9/TCIA.2016.F7PPNPNU |

---

## Report Generation

This report was generated using:

- **[idc-index](https://github.com/ImagingDataCommons/idc-index)** - Python package for querying and downloading IDC data
- **[idc-claude-skill](https://github.com/ImagingDataCommons/idc-claude-skill)** - Claude Code skill for IDC data exploration and analysis
