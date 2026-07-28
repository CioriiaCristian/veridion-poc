# Veridion POC: entity resolution and data quality review

This repository documents a proof-of-concept workflow for resolving company-name searches against Veridion candidate records and then reviewing the resulting dataset for quality issues.

## Objective

The goal of the project was to:

1. Resolve each input company search to the most appropriate candidate.
2. Review the returned attributes for inconsistencies, missingness, and suspicious values.
3. Produce exports that can be handed to a client for further review and manual validation.

## Sources reviewed

The analysis was based on the following files:

- [presales_data_sample.csv](presales_data_sample.csv): the original input search sample.
- [matched_companies.csv](matched_companies.csv): the matched candidate dataset produced from the workflow.
- [compressed_export.csv](compressed_export.csv): a compact export containing the selected Veridion identity per input row.
- [full_data_export.csv](full_data_export.csv): the full export including all matched and unmatched records.
- [Veridion-vf.ipynb](Veridion-vf.ipynb): notebook covering candidate filtering, matching logic, and export generation.
- [Matched-Companies-DF-EDA.ipynb](Matched-Companies-DF-EDA.ipynb): notebook covering data quality checks and exploratory analysis.

## What was done

### 1. Reviewed the input search sample

The notebook first loaded the presales sample and inspected the search population. The dataset contained 591 unique company searches

### 2. Standardized entity fields for matching

To improve matching quality, the workflow normalized several fields before comparing candidates:

- Company names were cleaned by removing legal suffixes such as Ltd, LLC, Inc, Corp, and similar variants.
- Street names were standardized to reduce differences such as Street vs St, Avenue vs Ave, and similar address abbreviations.
- Basic address fields such as country, city, region, postcode, and street number were compared between the input and candidate records.

### 3. Built a rule-based matching framework

The matching logic combined several signals to score candidate quality:

- Country-code match as a strong initial filter.
- Company-name similarity, including full-name and partial-name comparisons.
- First-word and second-word matching for company names.
- Street-name similarity.
- Domain similarity based on website domain matching.
- Address field checks such as postcode and street number.
- Missingness rate as a penalty for records with sparse information.

A weighted scoring model was then used to select the best candidate for each input row. If the second-best candidate was very close in score, the record was flagged as a possible close-call for manual review.

### 4. Exported matched and unmatched outputs

The workflow generated three deliverables:

- A compressed export with the selected Veridion identity for each input row.
- A full export containing all matched and unmatched records.
- A matched-companies dataset focused on the selected matches.

Records without a reliable country-code match were left unmatched after manual inspection, which was treated as a conservative and defensible outcome for the POC.

## Data quality and QC findings

The exploratory analysis highlighted several important data quality issues:

- A large number of records had missing attributes, and some companies were missing more than half of the available attribute fields.
- Certain attribute groups appeared to be missing together, suggesting that some information may come from the same weak or limited data sources.
- There was no strong relationship between attribute missingness and matching score, so missing data did not appear to be the main driver of poor matches.
- Revenue-per-employee ratios contained a number of extreme values that looked suspicious or inconsistent, especially very large or very small values.
- Street-name similarity was often weak, indicating that address details were not always reliable for final match validation.
- The matching score distribution was centered around a moderate-to-strong score

## QC flags recommended for manual review

The analysis flagged records for manual inspection based on the following conditions:

- Low matching score below 25%.
- Revenue-per-employee outliers.
- Companies missing more than 75% of attribute data.
- Very high matching score but with a close competing candidate, which may warrant human confirmation.

The notebook documented the following QC counts:

- 7 companies with low matching scores.
- 19 companies with revenue-per-employee outliers.
- 29 companies missing more than 75% of attribute data.
- 1 company with a very high matching score and a close competing candidate.

## Interpretation

Overall, the workflow produced a practical entity-resolution pipeline that was able to attach many company searches to plausible candidates while also surfacing records that should not be trusted blindly. 

## Recommended next steps

- Review the flagged records manually before sharing the dataset with the client.
- Consider enriching missing attribute data where possible.
