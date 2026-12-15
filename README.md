# CSCL-Update-Metadata

Extract and update the metadata of feature classes and tables in a CSCL geodatabase from a CSV table, using ArcGIS Pro (`arcpy`).

CSCL is the Citywide Street Centerline geodatabase, which holds dozens of feature classes and tables (Centerline, AddressPoint, CommonPlace, Borough, Subway, and more). Each one carries FGDC metadata (a summary and a description) stored inside the geodatabase. Updating those fields by hand in ArcGIS Pro, one item at a time, is slow and easy to get out of sync. This tool reads a simple three-column CSV and applies the summary and description to every named item that exists in the geodatabase, in one pass.

Built with the help and guidance of Matthew Schell, Cristina Sarkissian, and Mohammed Rahman.

## How it works

For each row in the CSV:

1. Read the `object`, `summary`, and `description` columns.
2. Look for a dataset with that name inside the geodatabase (`<gdb>\<object>`).
3. If it exists, set its summary and/or description with `arcpy.metadata.Metadata` and save the metadata.
4. If it does not exist (or an error occurs), log the problem and keep going with the next row.

A blank summary or description in the CSV leaves that part of the existing metadata unchanged. Rows with an empty `object` are skipped and counted as errors.

## Inputs

- **Geodatabase path**: a file geodatabase folder (`.gdb`) or an SDE connection file. Pass the path on the command line.
- **CSV file**: must contain the headers `object`, `summary`, and `description` in any letter case. Extra columns are allowed. See `metadata.csv` in this repository for an example covering the CSCL feature classes and tables.

```csv
object,summary,description
Centerline,The Centerline file is ...,Centerline is a single line representation of ...
```

## Outputs

- The metadata in the target geodatabase is updated in place for every object found in the CSV.
- `UpdatingTheGDB\log.txt`: an audit log written next to `metadata.py` and overwritten on each run. It records each row processed, any missing or failed objects, and a final summary of updated and skipped rows.

## How to run on Windows

Requires ArcGIS Pro (for `arcpy`). The script must run with ArcGIS Pro's Python, not a plain system Python, because `arcpy` is installed with ArcGIS Pro.

Open **Command Prompt** (or the ArcGIS Pro Python Command Prompt) and run from the repository root. The usual ArcGIS Pro Python location is:

```bat
"C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\python.exe" UpdatingTheGDB\metadata.py "C:\path\to\CSCL.gdb" "C:\path\to\metadata.csv"
```

If ArcGIS Pro is installed in the default location, the 8.3 short path also works in `cmd`:

```bat
C:\Progra~1\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\python.exe UpdatingTheGDB\metadata.py C:\path\to\CSCL.gdb C:\path\to\metadata.csv
```

If you run from PowerShell, use the call operator `&` before the quoted Python path.

Example output:

```
Row 2 | Object: Centerline, Summary: ..., Description length: 120
...
Metadata update completed. Updated: 47, Errors/Skipped: 0.
```

## Tests

`testmetadata.py` is a `unittest` suite for the CSV header validation and the update path. It copies the scratch geodatabase `testdata\notcscl.gdb` to `testdata\test.gdb` before each test and deletes it afterwards.

Run the tests from the repository root with ArcGIS Pro's Python:

```bat
testmetadata.bat
```

or directly:

```bat
"C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\python.exe" testmetadata.py
```

## Repository layout

```
UpdatingTheGDB/metadata.py     main script (CSV in, geodatabase metadata out)
UpdatingTheGDB/metadata.csv    example metadata table for CSCL items
metadata.csv                   same example table at the repository root
testmetadata.py                unittest suite
testmetadata.bat               runs the tests with ArcGIS Pro's Python
testdata/                      small test geodatabases and CSV fixtures
```
