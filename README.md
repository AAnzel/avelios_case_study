# avelios_case_study


## General Info

Note: The directory structure below should be followed. **`Data` directory is not provided in this repository.**

```
.
├── Data
│   ├── AveliosCase_DS_BI_Research
│   │   ├── candidate_package
│   │   │   ├── DATA_DICTIONARY.md
│   │   │   ├── README.md
│   │   │   ├── data
│   │   │   │   ├── clinical_db
│   │   │   │   │   ├── allergy.csv
│   │   │   │   │   ├── condition_code.csv
│   │   │   │   │   ├── condition_detail.csv
│   │   │   │   │   ├── condition_entry.csv
│   │   │   │   │   ├── drug_product.csv
│   │   │   │   │   ├── medication_admin.csv
│   │   │   │   │   ├── medication_order.csv
│   │   │   │   │   ├── surgery.csv
│   │   │   │   │   ├── surgery_class.csv
│   │   │   │   │   └── surgery_class_ops.csv
│   │   │   │   ├── finance_db
│   │   │   │   │   ├── coded_diagnosis.csv
│   │   │   │   │   ├── coded_procedure.csv
│   │   │   │   │   ├── coverage.csv
│   │   │   │   │   ├── coverage_assignment.csv
│   │   │   │   │   ├── drg_grouping.csv
│   │   │   │   │   ├── finance_case.csv
│   │   │   │   │   ├── finance_case_stay.csv
│   │   │   │   │   ├── icd_catalog.csv
│   │   │   │   │   ├── insurer.csv
│   │   │   │   │   └── ops_catalog.csv
│   │   │   │   ├── observation_db
│   │   │   │   │   ├── analyte.csv
│   │   │   │   │   ├── lab_panel.csv
│   │   │   │   │   ├── lab_report.csv
│   │   │   │   │   ├── lab_result.csv
│   │   │   │   │   ├── obs_parameter.csv
│   │   │   │   │   └── obs_value.csv
│   │   │   │   └── registry_db
│   │   │   │       ├── address.csv
│   │   │   │       ├── org_unit.csv
│   │   │   │       ├── org_unit_category.csv
│   │   │   │       ├── org_unit_external_id.csv
│   │   │   │       ├── org_unit_parent.csv
│   │   │   │       ├── person.csv
│   │   │   │       ├── person_identifier.csv
│   │   │   │       ├── person_merge.csv
│   │   │   │       ├── person_name.csv
│   │   │   │       ├── stay.csv
│   │   │   │       └── stay_unit_movement.csv
│   │   │   ├── docker-compose.yml
│   │   │   ├── load.sh
│   │   │   └── schema
│   │   │       ├── 01_registry_db.sql
│   │   │       ├── 02_clinical_db.sql
│   │   │       ├── 03_observation_db.sql
│   │   │       └── 04_finance_db.sql
│   │   └── case
│   │       └── Case_DataScience_BI_Research.md
│   └── AveliosCase_DS_BI_Research.tar.gz
├── LICENSE
├── README.md
├── Source
│   ├── 01_Integration.ipynb
│   ├── 02_Data_Quality.ipynb
│   ├── 03_Monthly_Report.ipynb
│   ├── 04_Research.ipynb
│   ├── 05_FHIR_Export.ipynb
│   ├── intermediate
│   │   ├── dim_person_raw.parquet
│   │   ├── fact_condition_active.parquet
│   │   ├── fact_finance_case.parquet
│   │   ├── fact_stay.parquet
│   │   ├── hf_cohort.parquet
│   │   ├── monatsbericht.png
│   │   ├── qc_log.csv
│   │   ├── report_dept_monthly.csv
│   │   └── report_house_monthly.csv
│   ├── output
│   │   └── fhir
│   │       ├── Condition.ndjson
│   │       ├── Encounter.ndjson
│   │       ├── Observation.ndjson
│   │       ├── Organization.ndjson
│   │       ├── Patient.ndjson
│   │       ├── Procedure.ndjson
│   │       └── bundle.json
│   ├── tools
│   │   └── validator_cli.jar
│   └── validation-report.xml
└── environment.yaml
```


## How to run

```bash
git clone git@github.com:AAnzel/avelios_case_study.git
cd avelios_case_study/
conda env create -f environment.yml
conda activate avelios_env
cd Source/
jupyter-lab
```

The user should then run each notebook individually to reproduce the results. The data must be provided separately, as it is not included in this repository. Before running the notebooks, the Docker container should be running and exposing the databases.
