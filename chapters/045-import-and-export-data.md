# Chapter 045 - Import and Export Data
## Import and export data

Import and export tools move data between MongoDB and files such as CSV or JSON. They are useful for data exchange, small migrations, and practice datasets. For database backup and restore, use a backup method that preserves the required database information and has been tested.

### Import CSV data

Suppose `students.csv` contains a header row with `studentId,name,track`:

~~~powershell
$env:MONGODB_URI = "<secure connection string>"
mongoimport --uri="$env:MONGODB_URI" `
  --db=school `
  --collection=students `
  --type=csv `
  --headerline `
  --file="D:\data\students.csv"
~~~

CSV values are text by default in many import workflows. Verify the resulting BSON types, especially for numbers, booleans, and dates. Use a small test import first and inspect sample documents before importing a large file.

### Import JSON documents

Newline-delimited JSON commonly stores one JSON document per line. For a JSON file containing an array of documents, use the array option:

~~~powershell
mongoimport --uri="$env:MONGODB_URI" `
  --db=school `
  --collection=courses `
  --file="D:\data\courses.json" `
  --jsonArray
~~~

Avoid re-running an import blindly. It may create duplicates or fail on duplicate `_id` values. Choose the import mode and unique key behavior deliberately, and test it against a disposable database.

### Export a collection to JSON

~~~powershell
mongoexport --uri="$env:MONGODB_URI" `
  --db=school `
  --collection=courses `
  --out="D:\data\courses-export.json"
~~~

To export a CSV, specify the fields and output type:

~~~powershell
mongoexport --uri="$env:MONGODB_URI" `
  --db=school `
  --collection=students `
  --type=csv `
  --fields="studentId,name,track" `
  --out="D:\data\students-export.csv"
~~~

Export only the fields needed for the destination. Before sharing an export, check it for credentials, personal data, internal notes, and other sensitive fields.

### Export a filtered subset

`mongoexport` can export matching documents with a JSON query filter. In PowerShell, quote the JSON argument carefully:

~~~powershell
mongoexport --uri="$env:MONGODB_URI" `
  --db=school `
  --collection=students `
  --query='{ "track": "data" }' `
  --out="D:\data\data-students.json"
~~~

Check the exported records and count before using the file elsewhere. Shell quoting rules differ across PowerShell, Command Prompt, and Unix shells.

### Understand the format tradeoffs

| Tool or format | Common purpose | Important note |
| --- | --- | --- |
| CSV | Exchange simple tabular fields | Nested documents and BSON types need careful conversion |
| JSON export | Interchange documents with other applications | Extended type representation may be needed for BSON-specific values |
| BSON dump and restore | Database backup and restore workflows | Use the separate backup and recovery procedure |

Do not assume that CSV or ordinary JSON export is a complete database backup. Indexes, validation rules, users, and deployment settings may need separate handling.

### Import and export safety checklist

1. Use a test database and a small sample first.
2. Confirm the input file's structure, encoding, headers, and type expectations.
3. Choose the destination collection and duplicate behavior deliberately.
4. Keep credentials out of scripts and shell history when possible.
5. Protect exported data and remove temporary files according to policy.
6. Compare input and output counts and inspect representative documents.
7. Keep a rollback or restore plan before production migrations.

### Exercises - solved

1. **Is CSV a good format for a nested document backup?**  
   **Solution:** No. CSV is designed for tabular data and does not naturally preserve arbitrary nested structure and BSON types.

2. **Why inspect BSON types after importing a CSV?**  
   **Solution:** Values such as numbers and dates may be imported as strings unless converted appropriately.

3. **What can happen if an import is run twice without planning?**  
   **Solution:** It may create duplicate records or fail on duplicate identifiers.

4. **Should an export be reviewed before sharing?**  
   **Solution:** Yes. It may contain personal, confidential, or operational data.

5. **Do `mongoexport` and `mongodump` serve exactly the same purpose?**  
   **Solution:** No. Export is commonly for data interchange, while dump and restore tools support database backup workflows.

### Coding challenge - solved

**Challenge:** Import a CSV of students into a disposable `school_import_test.students` collection, export only the `studentId`, `name`, and `track` fields, and state what to check before using the output.

**Solution:**

~~~powershell
$env:MONGODB_TEST_URI = "<secure disposable test connection string>"

mongoimport --uri="$env:MONGODB_TEST_URI" `
  --db=school_import_test `
  --collection=students `
  --type=csv `
  --headerline `
  --file="D:\data\students.csv"
if ($LASTEXITCODE -ne 0) { throw "Import failed" }

mongoexport --uri="$env:MONGODB_TEST_URI" `
  --db=school_import_test `
  --collection=students `
  --type=csv `
  --fields="studentId,name,track" `
  --out="D:\data\students-clean.csv"
if ($LASTEXITCODE -ne 0) { throw "Export failed" }

Write-Host "Check the row count, field values, encoding, and whether studentId has the intended BSON type."
~~~

The test database prevents an exercise from changing production data. Before using the output, compare counts, inspect representative rows, confirm types, and verify that no sensitive fields were exported.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB developer resources](https://www.mongodb.com/docs/)
