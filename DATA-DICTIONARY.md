# Data dictionary: UK ITL1 Regions and Codes (ONS)

File: `uk-itl1-regions.csv` (UTF-8, comma-separated, header row, RFC 4180 quoting).
Source: https://geoportal.statistics.gov.uk/. Licence: Open Government Licence v3.0 (see LICENCE-OGL.md).
Scope: The 12 International Territorial Level 1 areas of the UK (9 English regions, Wales, Scotland, Northern Ireland), 2021 version. Codes and names only, no boundaries.

| Column | Type | Example | Description |
|---|---|---|---|
| itl1_code | text | TLI | ITL1 code (three characters, starts `TL`). Unique. |
| itl1_name | text | London | ITL1 area name as published by ONS. |
| gss_code | text | E12000007 | ONS GSS code for the same area (9 characters). Unique. |
| country | text | England | UK nation the area is in. |
