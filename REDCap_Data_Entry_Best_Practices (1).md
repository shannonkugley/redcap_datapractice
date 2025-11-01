# REDCap Data Entry Best Practices
## Formatting Guidelines for Statistical Analysis and Data Extraction

---

## Table of Contents
1. [Overview](#overview)
2. [General Principles](#general-principles)
3. [Handling Age Data](#handling-age-data)
4. [Handling Statistical Measures](#handling-statistical-measures)
5. [Special Characters and Symbols](#special-characters-and-symbols)
6. [Numerical Data Standards](#numerical-data-standards)
7. [Text and Categorical Data](#text-and-categorical-data)
8. [Date and Time Data](#date-and-time-data)
9. [Field Design Recommendations](#field-design-recommendations)
10. [Quality Control for Data Entry](#quality-control-for-data-entry)
11. [Export Considerations](#export-considerations)
12. [Project-Specific Guidelines](#project-specific-guidelines)

---

## Overview

### Purpose
This guide provides standardized data entry formatting to ensure:
- Clean data exports for statistical analysis
- Consistent interpretation across extractors
- Minimal post-processing requirements
- Accurate computational parsing
- Prevention of data corruption or misinterpretation

### Key Principle
**Separate data values from descriptive metadata**
- Use dedicated fields for numerical values
- Use separate fields for units, operators, and qualifiers
- Reserve notes fields for contextual information

---

## General Principles

### The Golden Rule: One Value Per Field

**❌ BAD:**
```
age_mean: "12.5 ± 3.2 years"
sample_size: "n=150"
bmi: ">95th percentile"
```

**✓ GOOD:**
```
age_mean: 12.5
age_sd: 3.2
age_unit: years (dropdown)
sample_size: 150
bmi_operator: > (dropdown)
bmi_value: 95
bmi_unit: percentile (dropdown)
```

### Principle 2: Use Structured Fields

**Use appropriate field types:**
- **Numbers → Number/Integer validation**
- **Dates → Date validation** 
- **Categories → Dropdowns/Radio buttons**
- **Free text → Notes (only when necessary)**

### Principle 3: Standardize Across Project

**Create consistent naming conventions:**
```
age_mean, age_median, age_sd, age_range_min, age_range_max
bmi_mean, bmi_median, bmi_sd, bmi_range_min, bmi_range_max
```

### Principle 4: Plan for Missing Data

**Use standardized codes:**
- Leave field blank for truly missing
- Use dropdown options for:
  - "Not Reported" (NR)
  - "Not Applicable" (NA)  
  - "Unable to Extract" (UE)
  - "See Notes" (when complex explanation needed)

**❌ Don't use:**
- "NR" as text in numeric fields
- "999" or "9999" as missing indicators in valid range
- Mix of different missing codes ("NR", "nr", "N/R", "not reported")

---

## Handling Age Data

### Problem: Age Reported in Multiple Formats

Studies report age as:
- Mean ± SD
- Median (IQR)
- Median (range)
- Range only
- Mean (range)
- Categorical groups

### Solution: Structured Field Set

#### Recommended Field Structure

**1. Age Reporting Format (Radio Button)**
```
Variable: age_report_format
Options:
1. Mean ± SD
2. Mean (range)
3. Median (IQR)
4. Median (range)
5. Range only
6. Not reported
99. Other (specify)
```

**2. Age Mean (Number Field)**
```
Variable: age_mean
Type: Number
Validation: Number (1 decimal place)
Range: 0-25
Note: "Enter mean age in years. Leave blank if not reported."
```

**3. Age Standard Deviation (Number Field)**
```
Variable: age_sd
Type: Number
Validation: Number (1 decimal place)
Range: 0-15
Branching: [age_report_format] = '1' OR [age_report_format] = '2'
Note: "Enter SD if reported with mean"
```

**4. Age Median (Number Field)**
```
Variable: age_median
Type: Number
Validation: Number (1 decimal place)
Range: 0-25
Branching: [age_report_format] = '3' OR [age_report_format] = '4'
```

**5. Age IQR Lower (Number Field)**
```
Variable: age_iqr_lower
Type: Number
Validation: Number (1 decimal place)
Range: 0-25
Branching: [age_report_format] = '3'
Note: "Enter 25th percentile (Q1)"
```

**6. Age IQR Upper (Number Field)**
```
Variable: age_iqr_upper
Type: Number
Validation: Number (1 decimal place)
Range: 0-25
Branching: [age_report_format] = '3'
Note: "Enter 75th percentile (Q3)"
```

**7. Age Range Minimum (Number Field)**
```
Variable: age_range_min
Type: Number
Validation: Number (1 decimal place)
Range: 0-25
Branching: [age_report_format] IN ('2','4','5')
```

**8. Age Range Maximum (Number Field)**
```
Variable: age_range_max
Type: Number
Validation: Number (1 decimal place)
Range: 0-25
Branching: [age_report_format] IN ('2','4','5')
```

**9. Age Notes (Notes Field)**
```
Variable: age_notes
Type: Notes
Note: "Additional age information, Tanner stage, or clarifications"
```

### Data Entry Examples

#### Example 1: "Mean age was 12.5 ± 3.2 years"
```
age_report_format: 1 (Mean ± SD)
age_mean: 12.5
age_sd: 3.2
age_median: [blank]
age_iqr_lower: [blank]
age_iqr_upper: [blank]
age_range_min: [blank]
age_range_max: [blank]
age_notes: [blank]
```

#### Example 2: "Median age 10.5 years (IQR: 8.5-12.5)"
```
age_report_format: 3 (Median (IQR))
age_mean: [blank]
age_sd: [blank]
age_median: 10.5
age_iqr_lower: 8.5
age_iqr_upper: 12.5
age_range_min: [blank]
age_range_max: [blank]
age_notes: [blank]
```

#### Example 3: "Children aged 6-12 years (mean 9.2)"
```
age_report_format: 2 (Mean (range))
age_mean: 9.2
age_sd: [blank]
age_median: [blank]
age_iqr_lower: [blank]
age_iqr_upper: [blank]
age_range_min: 6
age_range_max: 12
age_notes: [blank]
```

#### Example 4: "Participants were 8 to 14 years old"
```
age_report_format: 5 (Range only)
age_mean: [blank]
age_sd: [blank]
age_median: [blank]
age_iqr_lower: [blank]
age_iqr_upper: [blank]
age_range_min: 8
age_range_max: 14
age_notes: [blank]
```

#### Example 5: "Early adolescents (Tanner stages 2-3), mean age 11.8±1.5 years"
```
age_report_format: 1 (Mean ± SD)
age_mean: 11.8
age_sd: 1.5
age_median: [blank]
age_iqr_lower: [blank]
age_iqr_upper: [blank]
age_range_min: [blank]
age_range_max: [blank]
age_notes: "Tanner stages 2-3 (early adolescent puberty)"
```

#### Example 6: Complex Reporting
**Paper states:** "Mean 10.2 years (range 6.5-15.8, SD 2.9)"

```
age_report_format: 2 (Mean (range))
age_mean: 10.2
age_sd: 2.9
age_median: [blank]
age_iqr_lower: [blank]
age_iqr_upper: [blank]
age_range_min: 6.5
age_range_max: 15.8
age_notes: "Study reported mean, SD, and range"
```

### Analysis Benefits

With this structure, analysts can:
```r
# Calculate pooled means
weighted_mean <- sum(age_mean * n) / sum(n)

# Identify studies with full distribution info
complete_age <- !is.na(age_mean) & !is.na(age_sd)

# Convert to consistent format
# Estimate SD from IQR: SD ≈ IQR/1.35
estimated_sd <- (age_iqr_upper - age_iqr_lower) / 1.35

# Subset by age reporting quality
high_quality <- age_report_format %in% c(1, 3)  # Mean±SD or Median(IQR)
```

---

## Handling Statistical Measures

### Principle: Decompose Composite Measures

**Never enter:** "12.5 ± 3.2"  
**Always enter:** Two separate fields

### Standard Distribution Measures

#### Field Set Template

For any continuous variable (BMI, weight, height, body fat %, etc.):

**1. Measure Type (Radio)**
```
[variable]_measure_type
1. Mean
2. Median  
3. Both reported
4. Not reported
```

**2. Mean Value (Number)**
```
[variable]_mean
Validation: Number
```

**3. Mean Measure of Dispersion Type (Radio)**
```
[variable]_mean_dispersion
1. Standard Deviation (SD)
2. Standard Error (SE)
3. 95% Confidence Interval
4. Range
5. None reported
```

**4. SD or SE (Number)**
```
[variable]_sd
Note: "Enter SD if available. If only SE reported, enter in this field and note in dispersion type."
```

**5. Confidence Interval Lower (Number)**
```
[variable]_ci_lower
Branching: [variable]_mean_dispersion = '3'
```

**6. Confidence Interval Upper (Number)**
```
[variable]_ci_upper
Branching: [variable]_mean_dispersion = '3'
```

**7. Median Value (Number)**
```
[variable]_median
```

**8. Median Measure of Dispersion Type (Radio)**
```
[variable]_median_dispersion
1. Interquartile Range (IQR)
2. Range
3. Percentiles (specify in notes)
4. None reported
```

**9. IQR/Percentile Lower (Number)**
```
[variable]_p25
Note: "Enter Q1 (25th percentile) or lower bound"
```

**10. IQR/Percentile Upper (Number)**
```
[variable]_p75
Note: "Enter Q3 (75th percentile) or upper bound"
```

### Real-World Examples

#### Example 1: BMI Data
**Paper states:** "Mean BMI was 22.3 kg/m² (SD 4.1)"

```
bmi_measure_type: 1 (Mean)
bmi_mean: 22.3
bmi_mean_dispersion: 1 (SD)
bmi_sd: 4.1
bmi_ci_lower: [blank]
bmi_ci_upper: [blank]
bmi_median: [blank]
bmi_median_dispersion: [blank]
bmi_p25: [blank]
bmi_p75: [blank]
```

#### Example 2: Body Fat Percentage
**Paper states:** "Median body fat was 28.5% (IQR 22.1-35.8%)"

```
bf_measure_type: 2 (Median)
bf_mean: [blank]
bf_mean_dispersion: [blank]
bf_sd: [blank]
bf_ci_lower: [blank]
bf_ci_upper: [blank]
bf_median: 28.5
bf_median_dispersion: 1 (IQR)
bf_p25: 22.1
bf_p75: 35.8
```

#### Example 3: Height with CI
**Paper states:** "Mean height 145.2 cm (95% CI: 142.8-147.6)"

```
height_measure_type: 1 (Mean)
height_mean: 145.2
height_mean_dispersion: 3 (95% CI)
height_sd: [blank]
height_ci_lower: 142.8
height_ci_upper: 147.6
height_median: [blank]
height_median_dispersion: [blank]
height_p25: [blank]
height_p75: [blank]
```

#### Example 4: Both Mean and Median Reported
**Paper states:** "Weight: mean 45.3 kg (SD 12.1), median 42.0 kg (range 28-78)"

```
weight_measure_type: 3 (Both reported)
weight_mean: 45.3
weight_mean_dispersion: 1 (SD)
weight_sd: 12.1
weight_ci_lower: [blank]
weight_ci_upper: [blank]
weight_median: 42.0
weight_median_dispersion: 2 (Range)
weight_p25: 28
weight_p75: 78
```

---

## Special Characters and Symbols

### Problem: Symbols Break Data Exports

Common problematic characters:
- ± (plus-minus)
- ≥ ≤ > < (inequality operators)
- % (percent)
- / (slash in ratios)
- Superscripts (m², kg/m²)

### Solution: Separate Operator Fields

#### Inequality Operators

**Structure for threshold/cutoff data:**

**1. Operator (Dropdown)**
```
[variable]_operator
Options:
1. = (equal to)
2. > (greater than)
3. >= (greater than or equal to)
4. < (less than)
5. <= (less than or equal to)
6. Range (specify bounds)
```

**2. Value (Number)**
```
[variable]_value
```

**3. Unit (Dropdown)**
```
[variable]_unit
Options:
1. Absolute value
2. Percentile
3. Z-score
4. Standard deviations
5. kg/m²
6. Percentage (%)
7. Other (specify)
```

#### Examples

##### Example 1: BMI Threshold
**Paper states:** "Obesity defined as BMI ≥95th percentile"

```
bmi_threshold_operator: 3 (>=)
bmi_threshold_value: 95
bmi_threshold_unit: 2 (Percentile)
```

##### Example 2: Body Fat Threshold
**Paper states:** "Body fat >30%"

```
bf_threshold_operator: 2 (>)
bf_threshold_value: 30
bf_threshold_unit: 6 (Percentage)
```

##### Example 3: Complex Threshold
**Paper states:** "BMI >+2 SD above mean"

```
bmi_threshold_operator: 2 (>)
bmi_threshold_value: 2
bmi_threshold_unit: 4 (Standard deviations)
bmi_threshold_notes: "Above the mean (positive direction)"
```

### Percent Sign Handling

**❌ DON'T:**
```
sensitivity: "85%"
body_fat: "28.5%"
```

**✓ DO:**
```
sensitivity: 85
sensitivity_unit: percent (implied by field name)

OR use calculated field:
sensitivity_display: concat([sensitivity], "%")
```

**For percentage as unit:**
```
bf_value: 28.5
bf_unit: 1 (Percentage)
```

### Plus-Minus (±) Handling

**❌ DON'T:**
```
age: "12.5±3.2"
bmi: "22.3 ± 4.1 kg/m²"
```

**✓ DO:**
```
age_mean: 12.5
age_sd: 3.2

bmi_mean: 22.3
bmi_sd: 4.1
```

### Ratio and Fraction Handling

**Paper states:** "Weight-to-height ratio 0.52 kg/cm"

**Option 1: Single numeric field**
```
wt_ht_ratio: 0.52
wt_ht_ratio_unit: kg/cm (dropdown or text)
```

**Option 2: Separate numerator and denominator**
```
wt_ht_numerator: weight in kg
wt_ht_denominator: height in cm
wt_ht_ratio_calc: [wt_ht_numerator]/[wt_ht_denominator] (calculated field)
```

---

## Numerical Data Standards

### Decimal Places

**General Rules:**
1. **Match source precision** - don't add artificial precision
2. **Be consistent** within a field across all records
3. **Standard conventions:**
   - Age: 1 decimal place (12.5 years)
   - BMI: 1 decimal place (22.3 kg/m²)
   - Body fat %: 1 decimal place (28.5%)
   - Test statistics: 2-3 decimal places (p=0.023, r=0.456)

**Field Validation Settings:**
```
Age: Number (1 decimal place)
BMI: Number (1 decimal place)  
Height: Number (1 decimal place)
Weight: Number (1 decimal place)
Sensitivity/Specificity: Integer (store as whole number, e.g., 85 not 0.85)
P-values: Number (3 decimal places)
Correlation coefficients: Number (2-3 decimal places)
```

### Negative Values

**When valid:**
- Z-scores: can be negative
- Change scores: can be negative
- Temperature: can be negative (if Celsius)

**When invalid:**
- Age, height, weight, BMI: always ≥0
- Sample sizes: always ≥0
- Sensitivity, specificity: 0-100%

**Set validation min/max appropriately:**
```
age_mean: Min=0, Max=25
bmi_zscore: Min=-5, Max=5 (physiologically plausible range)
```

### Very Large or Very Small Numbers

**Use scientific notation in notes, not in numeric fields:**

**❌ DON'T:**
```
p_value: "3.2 × 10⁻⁵"
p_value: "3.2E-5"
```

**✓ DO:**
```
p_value: 0.000032
p_value_notes: "Reported as 3.2 × 10⁻⁵"

OR create a flag:
p_value: 0.00003
p_value_significant: 1 (Yes)
p_value_threshold: 0.05
```

### Rounding

**General principle:** Round consistently but preserve precision

**Example:**
```
If source says: "Sensitivity 84.7%"
Enter: 84.7 (don't round to 85)

If source says: "Sensitivity 85%"  
Enter: 85 (don't add ".0")
```

**Exception:** When combining multiple values:
```
Calculate mean from extracted data → round to 1 decimal
Report variance/SD → round to 2 decimals
```

---

## Text and Categorical Data

### Standardize Text Entries

**Use dropdowns instead of free text whenever possible**

**Example:**
Instead of free text "country" field, use dropdown with standardized country names.

### Free Text Guidelines

**When using notes/text fields:**

1. **Avoid special characters that break exports:**
   - Quotation marks " " → Use 'single quotes' if needed
   - Commas , → Use semicolons ; or pipes |
   - Line breaks → Use semicolons to separate items
   - Tabs → Use spaces

2. **Use consistent separators:**
   ```
   ✓ GOOD: "Item 1; Item 2; Item 3"
   ✓ GOOD: "Item 1 | Item 2 | Item 3"
   ❌ BAD: "Item 1, Item 2, Item 3" (commas break CSV)
   ```

3. **Copy-paste from papers:**
   - Remove formatting (paste as plain text)
   - Remove line breaks within sentences
   - Check for non-standard characters (smart quotes, em dashes)

### Standardized Phrases

**Create a project glossary for common phrases:**

```
✓ Use: "Not reported"
❌ Don't use: "NR", "Not given", "Missing", "Unknown", "Not stated"

✓ Use: "Not applicable"  
❌ Don't use: "NA", "N/A", "Does not apply"

✓ Use: "See notes"
❌ Don't use: "Check notes", "Refer to notes", "Complex"
```

---

## Date and Time Data

### Date Formats

**REDCap best practice: Use date validation fields**

**Settings:**
```
Field Type: Text
Validation: Date (Y-M-D)
OR: Date (M-D-Y)
OR: Date (D-M-Y)
```

**Choose ONE format for entire project and stick to it**

**Recommendation for extraction projects:** Y-M-D (ISO 8601)
- Sorts correctly
- Unambiguous
- International standard

### Incomplete Dates

**When only year known:**
```
date_known: 2 (Year only)
date_year: 2020
date_month: [blank]
date_day: [blank]
date_full: [blank]
```

**When year and month known:**
```
date_known: 3 (Year and month)
date_year: 2020
date_month: 06
date_day: [blank]
date_full: 2020-06
```

### Date Ranges

**Data collection period:** "January 2018 to March 2020"

```
collection_start: 2018-01-01
collection_end: 2020-03-31
```

**Study duration in text:**
```
duration_months: 27
duration_notes: "January 2018 to March 2020"
```

---

## Field Design Recommendations

### Best Practices for Your Project

#### 1. Decompose Complex Information

**Instead of one field:**
```
anthropometric_data: "Height 145.2±12.3 cm, Weight 42.5±8.9 kg, BMI 20.1±3.2"
```

**Create structured fields:**
```
height_mean: 145.2
height_sd: 12.3
height_unit: cm
weight_mean: 42.5
weight_sd: 8.9
weight_unit: kg
bmi_mean: 20.1
bmi_sd: 3.2
bmi_unit: kg/m²
```

#### 2. Use Calculated Fields

**Auto-compute derived values:**
```
prevalence: calculated field
Formula: (([tp]+[fn]) / ([tp]+[fp]+[fn]+[tn])) * 100
```

**Benefits:**
- Ensures accuracy
- Reduces data entry errors
- Speeds extraction

#### 3. Use Branching Logic

**Show fields only when relevant:**
```
If age_report_format = "Mean ± SD"
   → Show: age_mean, age_sd
   → Hide: age_median, age_iqr_lower, age_iqr_upper
```

**Benefits:**
- Reduces clutter
- Prevents erroneous entries
- Guides extractor

#### 4. Add Field Notes

**Every field should have:**
- Brief instruction
- Format example
- Reference to where to find in paper

**Example:**
```
Field: bmi_mean
Label: Mean BMI
Note: "Enter mean BMI in kg/m². Usually found in demographics table or results. Enter 'Not reported' in notes if unavailable."
```

#### 5. Use Validation

**Set appropriate constraints:**
```
age_mean: Number, Min=0, Max=25
sample_size: Integer, Min=1, Max=100000
sensitivity: Integer, Min=0, Max=100
weight_kg: Number, Min=5, Max=200
```

**Benefits:**
- Catches typos (age=125 instead of 12.5)
- Ensures data quality
- Flags impossible values

---

## Quality Control for Data Entry

### Pre-Entry Checks

**Before starting extraction:**
1. Review all tables and figures
2. Identify which statistics are reported
3. Plan which fields will be used
4. Note any unusual reporting formats

### During-Entry Checks

**As you extract:**
1. **Verify units match** - don't mix kg and lbs
2. **Check calculated fields** - do auto-calculations make sense?
3. **Consistency check** - does median > mean suggest skew?
4. **Range check** - is age range 6-12 but mean is 15?

### Post-Entry Checks

**After completing a form:**
1. **Sum checks:** Do subgroup n's sum to total n?
2. **Logic checks:** Is SD > mean? (possible but unusual)
3. **Completeness:** Are expected fields filled?
4. **2×2 table:** Do cells sum to reported n?

### Common Entry Errors to Avoid

**Error 1: Unit confusion**
```
❌ Paper says "28.5%" → Enter 28.5 in field validated as 0-1
✓ Paper says "28.5%" → Enter 28.5 in field for percentages
```

**Error 2: Mixing formats**
```
❌ Record 1: age "12.5±3.2"
   Record 2: age_mean 13.2, age_sd 2.8
✓ All records: Use separate mean and SD fields
```

**Error 3: Precision loss**
```
❌ Paper says "12.5" → Enter 13
✓ Paper says "12.5" → Enter 12.5
```

**Error 4: Operator confusion**
```
❌ "BMI ≥95th percentile" → Enter "95"
✓ "BMI ≥95th percentile" → operator: >=, value: 95, unit: percentile
```

---

## Export Considerations

### CSV Export Issues

**Commas in data break CSV exports:**
```
❌ PROBLEM:
Field contains: "Children, ages 6-12, from urban schools"
Export: | Children | ages 6-12 | from urban schools |
(Creates 3 columns instead of 1!)

✓ SOLUTION:
Use semicolons: "Children; ages 6-12; from urban schools"
OR use pipes: "Children | ages 6-12 | from urban schools"
```

### Special Characters

**Characters that may cause problems:**
- Quotation marks (" ")
- Commas (,)
- Line breaks (\n)
- Tabs (\t)
- Non-ASCII characters (é, ñ, ü, etc.)
- Mathematical symbols (≥, ≤, ±, ×, ÷)

**Solutions:**
1. **Use ASCII equivalents:**
   - ≥ → >= 
   - ± → +/-
   - × → x or *

2. **Use dropdown fields for operators**

3. **Use separate numeric fields**

### Encoding Issues

**International characters:**
```
✓ GOOD: Use UTF-8 encoding (REDCap default)
✓ GOOD: Country dropdown with standardized names
❌ BAD: Free text where users might enter "México" or "España"
```

---

## Project-Specific Guidelines

### For Your DTA Review Project

#### Age Data Structure

**Recommended Implementation:**

```csv
age_category, dropdown, "Age category", "1, Children (2-12y) | 2, Adolescents (12-19y) | 3, Mixed"
age_report_format, radio, "How is age reported?", "1, Mean±SD | 2, Mean(range) | 3, Median(IQR) | 4, Median(range) | 5, Range only | 6, Not reported"
age_mean, text, "Mean age (years)", validation=number, min=0, max=25, decimals=1
age_sd, text, "Age SD (years)", validation=number, decimals=1
age_median, text, "Median age (years)", validation=number, min=0, max=25, decimals=1
age_iqr_lower, text, "Age IQR lower (Q1)", validation=number, decimals=1
age_iqr_upper, text, "Age IQR upper (Q3)", validation=number, decimals=1
age_range_min, text, "Minimum age (years)", validation=number, min=0, max=25, decimals=1
age_range_max, text, "Maximum age (years)", validation=number, min=0, max=25, decimals=1
age_notes, notes, "Additional age information"
```

#### Sample Size Fields

**Current:**
```
n_subsample: "Sample size for analysis"
```

**Enhanced version:**
```
n_total_screened: integer
n_enrolled: integer
n_excluded: integer
n_analyzed: integer
n_missing_index: integer
n_missing_reference: integer
n_complete_dta: integer (calculated: n_analyzed - n_missing_index - n_missing_reference)
```

#### BMI/Anthropometric Measures

**For continuous outcomes (like BMI):**
```
bmi_reported: radio, "1, Yes | 2, No"
bmi_measure_type: radio, "1, Mean | 2, Median | 3, Both"
bmi_mean: number
bmi_sd: number
bmi_median: number
bmi_iqr_lower: number
bmi_iqr_upper: number
bmi_range_min: number
bmi_range_max: number
bmi_unit: dropdown, "1, kg/m² | 2, z-score | 3, percentile"
```

#### Test Thresholds

**For index tests:**
```
index_threshold_operator: dropdown, "1, = | 2, > | 3, >= | 4, < | 5, <="
index_threshold_value: number
index_threshold_unit: dropdown, "1, Percentile | 2, Z-score | 3, Absolute (kg/m²) | 4, Standard deviations"
index_threshold_sex_specific: radio, "1, Yes | 2, No"
index_threshold_age_specific: radio, "1, Yes | 2, No"
index_threshold_notes: notes
```

**For reference standards:**
```
ref_threshold_type: radio, "1, Fixed percentage | 2, Percentile | 3, Z-score | 4, Other"
ref_threshold_value_male: number
ref_threshold_value_female: number
ref_threshold_unit: dropdown
ref_threshold_notes: notes
```

#### Diagnostic Accuracy Metrics

**If extracting sensitivity/specificity directly:**
```
sensitivity: integer, "Sensitivity (%)", min=0, max=100
sensitivity_ci_lower: number
sensitivity_ci_upper: number
specificity: integer, "Specificity (%)", min=0, max=100
specificity_ci_lower: number
specificity_ci_upper: number
ppv: integer, min=0, max=100
npv: integer, min=0, max=100
```

**Note:** Store as integers 0-100, not decimals 0-1

---

## Training Checklist

### Essential Skills for Extractors

**Before independent extraction, verify extractor can:**

- [ ] Identify which statistics are reported (mean vs median)
- [ ] Extract mean and SD into separate fields
- [ ] Extract median and IQR into separate fields
- [ ] Handle age reported in various formats
- [ ] Correctly enter inequality operators (≥, >, etc.)
- [ ] Avoid entering symbols in numeric fields
- [ ] Use notes fields appropriately (when and why)
- [ ] Apply field validation rules
- [ ] Recognize and flag unusual values
- [ ] Handle missing data consistently
- [ ] Verify calculated fields auto-compute correctly
- [ ] Perform basic quality checks (sum checks, range checks)

### Common Training Scenarios

**Scenario 1:** Paper reports "mean age 12.5±3.2 years"
- Q: Which fields to use?
- A: age_mean=12.5, age_sd=3.2

**Scenario 2:** Paper reports "BMI ≥95th percentile for obesity"
- Q: How to enter the threshold?
- A: operator: >=, value: 95, unit: percentile

**Scenario 3:** Paper reports "median 10.5 (8.5, 12.5)"
- Q: What are these values?
- A: median=10.5, iqr_lower=8.5, iqr_upper=12.5

**Scenario 4:** Paper reports "mean 12.5 years (SD 3.2, range 6-18)"
- Q: Can we enter all three?
- A: Yes! mean=12.5, sd=3.2, range_min=6, range_max=18

**Scenario 5:** Calculated field doesn't match expected
- Q: prevalence auto-calculates to 28% but paper says 30%
- A: Check 2x2 cells, verify n's, document discrepancy in notes

---

## Summary: Key Takeaways

### DO's

✓ **Separate values into dedicated fields**
✓ **Use appropriate field types and validation**
✓ **Standardize terminology across project**
✓ **Document extraction decisions in notes**
✓ **Use dropdowns for operators and units**
✓ **Match precision of source data**
✓ **Verify calculated fields make sense**
✓ **Perform quality checks before submitting**

### DON'Ts

❌ **Don't mix numbers and text in numeric fields**
❌ **Don't enter symbols (±, ≥, %) in numeric fields**
❌ **Don't use inconsistent missing data codes**
❌ **Don't add artificial precision**
❌ **Don't use commas in free text (breaks CSV)**
❌ **Don't mix units (kg and lbs in same field)**
❌ **Don't skip validation settings**
❌ **Don't ignore impossible values**

---

## Quick Reference Cards

### Card 1: Age Extraction

```
FORMAT IN PAPER          →  FIELDS TO COMPLETE
─────────────────────────────────────────────────
Mean ± SD                →  age_mean, age_sd
Median (IQR)             →  age_median, age_iqr_lower, age_iqr_upper
Mean (range)             →  age_mean, age_range_min, age_range_max
Median (range)           →  age_median, age_range_min, age_range_max
Range only               →  age_range_min, age_range_max
"6-12 years"             →  age_range_min=6, age_range_max=12
"12.5±3.2"               →  age_mean=12.5, age_sd=3.2
```

### Card 2: Operators

```
SYMBOL   →  DROPDOWN VALUE    →  EXAMPLE USE
──────────────────────────────────────────────
=        →  1 (equal)         →  threshold exactly at value
>        →  2 (greater than)  →  BMI >30
>=       →  3 (greater/equal) →  BMI ≥95th percentile
<        →  4 (less than)     →  age <12 years
<=       →  5 (less/equal)    →  BMI ≤85th percentile
```

### Card 3: Common Mistakes

```
MISTAKE                           →  CORRECTION
──────────────────────────────────────────────────────────
"12.5±3.2" in single field       →  Two fields: 12.5 and 3.2
"≥95%" in text field             →  Operator dropdown + value field
Entering "NR" in number field    →  Leave blank or use "Not reported" dropdown
"Children, ages 6-12" in notes   →  "Children; ages 6-12"
Adding ".0" when not reported    →  Keep precision as reported
Mixing percentages (85% vs 0.85) →  Choose one format (recommend 85)
```

---

## Appendix: Field Configuration Templates

### Template A: Continuous Variable (Full Set)

Use this template for BMI, height, weight, body fat %, etc.

```
[var]_reported, radio, "Is [variable] reported?", "1, Yes | 2, No"
[var]_measure_type, radio, "Measure type", "1, Mean | 2, Median | 3, Both"
[var]_mean, text, "Mean [variable]", validation=number, decimals=1
[var]_sd, text, "Standard deviation", validation=number, decimals=1
[var]_se, text, "Standard error", validation=number, decimals=2
[var]_ci_lower, text, "95% CI lower bound", validation=number, decimals=1
[var]_ci_upper, text, "95% CI upper bound", validation=number, decimals=1
[var]_median, text, "Median [variable]", validation=number, decimals=1
[var]_iqr_lower, text, "IQR lower (Q1)", validation=number, decimals=1
[var]_iqr_upper, text, "IQR upper (Q3)", validation=number, decimals=1
[var]_range_min, text, "Minimum value", validation=number, decimals=1
[var]_range_max, text, "Maximum value", validation=number, decimals=1
[var]_unit, dropdown, "Unit", "[options based on variable]"
[var]_notes, notes, "Additional information"
```

### Template B: Threshold/Cutoff

Use this for defining obesity thresholds, test cutoffs, etc.

```
[var]_threshold_operator, dropdown, "Operator", "1, = | 2, > | 3, >= | 4, < | 5, <="
[var]_threshold_value, text, "Threshold value", validation=number
[var]_threshold_unit, dropdown, "Unit", "1, Percentile | 2, Z-score | 3, Absolute | 4, SD"
[var]_threshold_sex_specific, radio, "Sex-specific?", "1, Yes | 2, No"
[var]_threshold_male, text, "Threshold for males", validation=number
[var]_threshold_female, text, "Threshold for females", validation=number
[var]_threshold_age_specific, radio, "Age-specific?", "1, Yes | 2, No"
[var]_threshold_notes, notes, "Threshold details"
```

### Template C: Diagnostic Accuracy Metrics

Use this for sensitivity, specificity, PPV, NPV, etc.

```
[metric]_value, text, "[Metric] (%)", validation=integer, min=0, max=100
[metric]_ci_type, radio, "CI type", "1, 95% CI | 2, 90% CI | 3, Not reported"
[metric]_ci_lower, text, "CI lower bound", validation=number, decimals=1
[metric]_ci_upper, text, "CI upper bound", validation=number, decimals=1
[metric]_notes, notes, "How calculated or additional info"
```

---

**END OF GUIDE**

Version 1.0
Last Updated: [Date]
For questions or suggestions: [Contact]
