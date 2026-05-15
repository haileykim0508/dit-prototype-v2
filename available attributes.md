# Available Attributes
| **Filter Category** | **Filter Name** | **Definition** |
| Cellular Therapy | Cellular Therapy Type | Indicates whether therapy is given as part of a clinical trial |
| Cellular Therapy | Cellular Therapy | Type of cellular therapy given |
| Cellular Therapy | Cellular Therapy Agents | Identifies the drugs given as part of CAR-T, CAR-NK and Vaccine therapy |
| Cellular Therapy | Cellular Therapy Donor Relationship | Indicates the relationship between the patient and donor of transplant/infusion |
| Cellular Therapy | Cellular Therapy Start Date | Start date of cellular therapy |
| Cellular Therapy | Cellular Therapy End Date | End date of cellular therapy |
| Cellular Therapy | Cellular Therapy Resulted In | Indicates if the patient discontinued the therapy prior to the planned completion date |
| Cellular Therapy | Cellular Therapy Reason | Reason for discontinuation (Patient preference, MD preference, Toxicity, Insurance reasons, Progression, Inadequate response, Unknown, Death) |
| Cellular Therapy | Cellular Therapy Treatment Intent | Used in combination with Cellular Therapy Type. Indicates whether a patient has received celllular therapy in an adjuvant or neo-adjuvant treatment |
| Classification & Subtypes | Stage | Stage of disease |
| Classification & Subtypes | Stage Method | Method by which stage was determined |
| Classification & Subtypes | Stage Assessed Date | Date of event |
| Classification & Subtypes | FIGO Stage | FIGO stage of disease |
| Classification & Subtypes | FIGO Stage Assessed Date | Date of event |
| Classification & Subtypes | Metastatic Site | Description of site code based on ICD O3 Topography List |
| Classification & Subtypes | TNM Component | Indicates if the TNM value is an m, n, or t value |
| Classification & Subtypes | TNM T Value | TNM T value |
| Classification & Subtypes | TNM N Value | TNM N Value |
| Classification & Subtypes | TNM M Value | TNM M Value |
| Classification & Subtypes | TNM Method | Method by which the TNM values were derived |
| Classification & Subtypes | TNM Post Treatment | Indicates if the pathologic TNM values are assigned after initial therapy |
| Classification & Subtypes | TNM Multiple Tumors | Indicates if there are multiple simultaneous tumors of the same histology in one organ |
| Classification & Subtypes | TNM Assessed Date | Date of event |
| Classification & Subtypes | Lymphoma Stage | Stage per the Lugano modification of the Ann Arbor staging system |
| Classification & Subtypes | Lymphoma Staging Method | Indicates the exact methodology used for staging, i.e. Ann Arbor, Modified Ann Arbor, Lugano, etc. |
| Classification & Subtypes | Lymphoma Staging Modifier | Captures the modifier corresponding to the principal Ann Arbor stage |
| Classification & Subtypes | Myeloma Stage | Stage per the ISS or R-ISS staging system |
| Classification & Subtypes | Myeloma Staging Method | Indicates the exact methodology used for staging |
| Clinical Trials | Currently Enrolled in a Clinical Trial | If selected, patients must be enrolled in clinical trial at time of abstraction |
| Clinicogenomics | Genetic Testing Vendor | Indicates the NGS testing vendor |
| Clinicogenomics | Genetic Testing Files | Indicates the NGS testing file type |
| Completeness of Resection | Completeness of Resection Value | Extent of surgical resection |
| Demographics | Age | Age of patient at initial disease diagnosis |
| Demographics | Sex | Sex of patient |
| Demographics | Ethnicity | Ethnicity as identified by the patient |
| Demographics | Race | Race provided by the patient |
| Demographics | Date of Death | Date of death |
| Demographics | Cause of Death | Indicates if the cause of death is cancer related or non-cancer related, if known |
| Demographics | Site | Site associated with the patient |
| Demographics | Height in Inches (in) | Captured value of height |
| Demographics | Weight in Pounds (lb) | Captured value of weight. |
| Demographics | Menopausal Status | Indicates the patient's status of of pre-, peri-, or post-menopausal as reported by the oncologist |
| Diagnosis | Date of Initial Diagnosis | Date of initial diagnosis |
| Diagnosis | Date of Metastatic Diagnosis | Date of metastatic diagnosis |
| Diagnosis | Date of De Novo Metastatic Diagnosis | Date of de novo metastatic diagnosis |
| Diagnosis | Diagnosis Method | Method of diagnosis |
| Disease | Disease | Disease description |
| Disease | Is Metastatic | Checking this filter would be the equivalent of querying the follwoing using 'or' logic:\nStage is 4, 4A, 4B, 4C\nTNM Value contains M1\nExtent of progression = distant_metastatic |
| Disease | Is De Novo Metastatic | Checking this filter would be the equivalent of querying the follwoing using 'or' logic:\nStage is 4, 4A, 4B, 4C\nTNM Value contains M1 |
| Disease | Histology Description | Histologic description based on ICD O3 |
| Disease | Histology Code | Histologic code based on ICD O3 |
| Disease | Histologic Transformation | Captures presence of the transformation. |
| Disease | ICD-10 | ICD 10 Code of disease |
| Disease | Secondary Disease | Secondary Disease description |
| Disease | Secondary ICD-10 | ICD 10 Code of disease |
| Disease | Lymphovascular invasion | Indicates findings as reported, as it relates to the spread of cancer to the blood vessels and/or lymphatics |
| Disease | Tumor Grade | Indicates the description of the grade differentiation as given by the pathology report |
| Disease | Bulky Disease | Reported presence or absence of bulky disease |
| Disease | B symptoms | Reported presence or absence of B symptoms |
| Drugs & Regimens | Regimen Count | Count of total regimens |
| Drugs & Regimens | Drugs or Regimens | The treatment regimen or drugs given as part of the regimen the patient received |
| Drugs & Regimens | Drug Classes in Regimen | Indicates the drug classes |
| Drugs & Regimens | Regimen Type | Indicates the regimen type |
| Drugs & Regimens | Regimen Index | The Nth regimen the patient has received |
| Drugs & Regimens | Regimen Start Date | Start date of regimen |
| Drugs & Regimens | Regimen End Date | End date of regimen |
| Drugs & Regimens | Regimen Treatment Phase | Phase of treatment as stated by the oncologist |
| Drugs & Regimens | Regimen Resulted In | Indicates if the patient discontinued the regimen prior to the planned completion date |
| Drugs & Regimens | Regimen Reason | Reason for discontinuation |
| Drugs & Regimens | Is Administered Drug | Indicate whether a patient received an administered drug |
| Drugs & Regimens | Supportive Therapy | Name of the supportive drug regimen |
| Drugs & Regimens | Drugs or Regimens Before | Used with the 'Regimen' filter. Indicates the regimens before the one filtered for in the 'Drugs or Regimens' filter. |
| Drugs & Regimens | Drugs or Regimens After | Used with the 'Regimen' filter. Indicates the regimens after the one filtered for in the 'Drugs or Regimens' filter. |
| Drugs & Regimens | Regimen Treatment Intent | Used in combination with Regimen. Indicates whether a patient has received radiation in an adjuvant or neo-adjuvant treatment |
| Extent of Progression | Extent of progression/recurrence | The extent of disease progression, categorized by localized, regional, or metastatic |
| Labs | Lab Name | Name of the lab performed |
| Labs | Qualitative Interpretation | Results as indicated on the report |
| Labs | Logical Operator | Symbol associated with the result, represented with a greater than, or less than symbol |
| Labs | Quantitative Result | Numeric result as indicated on the report |
| Labs | Units | Unit of measurement for the lab test |
| Labs | Method | Method of lab test |
| Labs | Lab Date | Date of event |
| LBCL Facts | Subtype | Subtype of LBCL |
| Line Of Therapy | Has Line Of Therapy facts | Indicates whether the patient has line of therapy facts |
| Line Of Therapy | Max LOT | Indicates the maximum number of lines for the patient |
| Line Of Therapy | Specific LOT | Indicates the LOT number in which a specific treatment was taken. Used with 'Treatment in Line' filter. |
| Line Of Therapy | Treatment in Line | Used with Specific LOT. The treatment that the patient must have taken within the specific LOT number |
| Line Of Therapy | LOT Start Year | Year component of line of therapy start |
| Line Of Therapy | LOT End Year | Year component of line of therapy start |
| Molecular Markers | Genetic Test Count | Count of total genetic tests |
| Molecular Markers | Genetic Test | The molecular marker, interpretation, method, specific abnormality, exon location, IHC score, and somatic/germline mutation associated with the marker |
| Molecular Markers | Molecular Marker Name | Name of the molecular marker tested |
| Molecular Markers | Genetic Test Method | Method used to perform the test |
| Molecular Markers | Qualitative Interpretation | Standardized qualitative interpretation of molecular marker result |
| Molecular Markers | Specific Abnormality | Indicates the type of abnormality tested for in a specific molecular marker |
| Molecular Markers | Exon Location | Indicates the gene location (exon) of the genetic abnormality, if applicable |
| Molecular Markers | IHC Score | Indicates the quantitative score of an Immunohistochemistry test |
| Molecular Markers | Testing Vendor | Captures the specific name of the laboratory performing the testing when the method of testing is next generation sequencing or RNA sequencing. When the specimen is tested at the site the patient is being treated at, or at an academic facility the testing_vendor will be captured as "institution specific". When not documented in the EHR testing_vendor will be captured as "unspecified" |
| Molecular Markers | Result | Indicates the quantitative score of a genetic test |
| Molecular Markers | Variant Allele Frequency Percentage | Indicates the proportion of variant alleles within a genomic locus |
| Molecular Markers | Molecular Marker Collected Date | Date of event |
| Molecular Markers | Molecular Marker Reported Date | Date of event |
| Molecular Markers | Somatic or Germline | Indicates whether the mutation is somatic or germline in nature |
| MRD | MRD Status | Indicates the MRD test result |
| MRD | MRD Method | Methodology used to evaluate the MRD status |
| MRD | MRD Specimen Type | Indicates the type of specimen sampled |
| MRD | MRD Test Sensitivity | Indicates the sensitivity of the MRD test |
| Radiation Therapy | Radiation Therapy Type | Indicates the type of radiation given |
| Radiation Therapy | Radiation Therapy Technique Name | Indicates the technique used to deliver the radiation |
| Radiation Therapy | Radiation Therapy Modality | Indicates the modality used to deliver the radiation. |
| Radiation Therapy | Radiation Thearpy Clinical Trial | Indicates whether therapy is given as part of a clinical trial |
| Radiation Therapy | Radiation Therapy Start Date | Start date of radiation therapy |
| Radiation Therapy | Radiation Therapy End Date | End date of radiation therapy |
| Radiation Therapy | Radiation Therapy Resulted In | Indicates if the patient discontinued the regimen prior to the planned completion date |
| Radiation Therapy | Radiation Therapy Reason | Reason for discontinuation |
| Radiation Therapy | Radiation Thearpy Anatomic Site | Anatomic location based on ICD O3 Topography List |
| Radiation Therapy | Radiation Therapy Treatment Intent | Used in combination with Radiation Therapy Type. Indicates whether a patient has received radiation in an adjuvant or neo-adjuvant treatment |
| Surgical Therapy | Surgery Count | Count of total surgeries |
| Surgical Therapy | Surgical Therapy Procedure | Description of the procedure performed |
| Surgical Therapy | Surgical Therapy Anatomic Site | Anatomic location based on ICD O3 Topography List |
| Surgical Therapy | Surgical Therapy Clinical Trial | Indicates whether surgery is given as part of a clinical trial |
| Surgical Therapy | Surgical Therapy Number of Lymph Nodes Positive | Number of lymph nodes removed that were positive for tumor |
| Surgical Therapy | Surgical Therapy Date | Date of event |
| Timedeltas | Adverse Event Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Stage Reported Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | FIGO Stage Reported Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | TNM Assessed Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Death Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Metastatic Diagnosis Timedelta | Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Initial Diagnosis Timedelta | Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | De Novo Metastatic Diagnosis Timedelta | Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Molecular Marker Collected Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Molecular Marker Reported Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Outcome Assessed Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Performance Reported Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Regimen Start Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Regimen End Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Cellular Therapy Start Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Cellular Therapy End Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Radiation Therapy Start Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Radiation Therapy End Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Surgical Therapy Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Lab Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Visit Documented Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Transfusion Ordered Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |
| Timedeltas | Transfusion Administered Timedelta | Date of reporting in the EHR for the event. Time delta is calculated in days from the date of initial diagnosis to the event. Used in combination with another timedelta event. (X days before/after Y) |