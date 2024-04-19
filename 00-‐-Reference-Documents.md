Welcome to the i8-workflows wiki! This is intended as a walkthrough of the steps to batch ingest materials onto ProvLibDigital.

# Reference Documents

* [i8 metadata template](https://docs.google.com/spreadsheets/d/1P1zzjoDNkNJlgZ37hr20XdqGSK39at-9dAIz8O73Zqo/edit?usp=sharing)

* [Official Islandora Documentation](https://islandora.github.io/documentation/)

* [Islandora Workbench Documentation](https://mjordan.github.io/islandora_workbench_docs/)

* [i8 Theme Taxonomies](https://docs.google.com/document/d/1qlXg9BuQVo-ncJPf6LC5IBl8LLX8DS02165aM4BkLU8/edit?usp=sharing) describe:

    * Object View Configurations
    * Resource Types
    * Models
    * Fields
    * EDTF values
    * [Relationship types](https://github.com/provpublibrary/provlibdigital/wiki/Linked-Agent-Roles)

* [Migrating Metadata with Workbench](https://docs.google.com/document/d/1imF1YDR5dWgUt-R3h7RKf1ugShdoq1SNfYC1NEfVh5w/edit?usp=drive_link)

* [Born-Digital Site Owner's Manual](https://docs.google.com/document/d/1_IfLCp8At7aYYFbZmnSkYPYHktWRZMc_yvBCGf9BLDw/edit?usp=sharing)

* [Preparing Metadata for Ingest into Islandora with Workbench](https://docs.google.com/document/d/1tC3PV8QWUJmzMsklx-4cLnXTNtzZcXXwu75ci-NU_fA/edit?usp=sharing)

## Preparation

### Metadata

**i8 metadata template**

### Files

**CSV file**

Download from Google Sheets.

Rename to [collection-number].csv

**YML file**

**Media files**

## Ingest

[Full details here](https://github.com/jsferris/i8-workflows/wiki/Ingest-process)



### Workbench

**Run check**

`./workbench --config create_[p/s]-[user].yml --check`

_Example_

  `./workbench --config create_s-jsf.yml --check`

**Output**

Example of valid output:

> OK, connection to Drupal at https://staging.provlibdigital.org verified.
>
> OK, configuration file has all required values (did not check for optional values).
>
> OK, CSV file /mnt/ingest/002-01-01.csv found.
>
> OK, all 16 rows in the CSV file have the same number of columns as there are headers (27).
>
> OK, URL aliases do not already exist.
>
> OK, CSV column headers match Drupal field names.
>
> OK, required Drupal fields are present in the CSV file.
>
> OK, geolocation field values in the CSV file validate.
>
> OK, EDTF field values in the CSV file validate.
>
> OK, term IDs/names in CSV file exist in their respective taxonomies (new terms will be created as noted in the Workbench log).
>
> OK, term IDs/names used in typed relation fields in the CSV file exist in their respective taxonomies (new terms will be created as noted in the Workbench log).
>
> OK, files named in the CSV "file" column are all present.
>
> Configuration and input data appear to be valid.

Once you get this valid output, re-run the command without the `--check` 

