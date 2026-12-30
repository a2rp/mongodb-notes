# Chapter 039 - Back Up and Restore Data
## Back up and restore data

A backup is useful only if it can be restored and the restored data is usable. Plan what must be recovered, how much recent data can be lost, and how long recovery may take. Keep backup credentials and files protected.

### Choose a backup method for the deployment

For a small self-managed database, MongoDB Database Tools can create a logical dump and restore it later. Hosted deployments may provide managed snapshots and point-in-time recovery. Select a method that matches deployment size, consistency needs, retention, and recovery objectives.

Do not assume that copying database files while the server is actively changing them produces a consistent backup. Follow a backup procedure designed for the deployment type.

### Create a logical dump

`mongodump` writes a BSON dump. Use an environment-provided connection string rather than saving a password in a script or command history:

~~~powershell
$env:MONGODB_URI = "<connection string from a secure local setting>"
mongodump --uri="$env:MONGODB_URI" --db=school --out="D:\mongo-backups\practice"
~~~

The example path is for a local practice backup. Keep backups outside the source repository and restrict access to the backup directory. A dump can contain the same sensitive records as the live database.

### Restore into a separate test deployment

Restore a backup into a disposable local or test deployment first. This lets you verify the dump without overwriting production data:

~~~powershell
$env:MONGODB_TEST_URI = "<connection string for a disposable test deployment>"
mongorestore --uri="$env:MONGODB_TEST_URI" "D:\mongo-backups\practice\school"
~~~

After restore, connect to the test database and verify expected collections, document counts, indexes, and representative records. Test application reads against the restored copy when practical.

### Restore under a different database name

When testing a restore, a namespace mapping can direct the source database into a separate target database. Review the source and target names before running the command:

~~~powershell
mongorestore --uri="$env:MONGODB_TEST_URI" `
  --nsFrom="school.*" `
  --nsTo="school_restore_test.*" `
  "D:\mongo-backups\practice\school"
~~~

This keeps the test copy separate from a database with the original name. Confirm the exact dump directory structure and namespace options for the tool version in use.

### Protect backup data

- Encrypt backups at rest and during transfer when supported by the chosen storage system.
- Limit access to backup files and restore credentials.
- Keep an appropriate retention schedule and separate copies from the primary deployment.
- Avoid committing dumps, exports, credentials, or real user data to source control.
- Record the backup time, source deployment, tool or snapshot method, and restore test result.
- Dispose of expired copies according to the data retention policy.

### Test a recovery plan

A practical restore test should confirm:

1. The backup artifact exists and is readable.
2. A restore completes in an isolated target.
3. Collections, indexes, and representative documents are present.
4. The application can connect and perform essential reads.
5. The measured recovery time fits the service objective.
6. The procedure does not expose credentials or overwrite the wrong deployment.

Run recovery tests regularly, especially after changing the backup process or database topology.

### Exercises - solved

1. **Is a replica set a replacement for backups?**  
   **Solution:** No. An accidental update or delete can replicate to all members. Backups provide a separate recovery path.

2. **Why restore into a separate test deployment first?**  
   **Solution:** It verifies the backup while avoiding accidental overwrite of live data.

3. **Can a database dump contain sensitive data?**  
   **Solution:** Yes. Protect it like the original database with access controls, encryption, and retention rules.

4. **What should be verified after restoring?**  
   **Solution:** Collections, counts, indexes, representative documents, and application access to essential records.

5. **Why avoid storing the database password in a backup script?**  
   **Solution:** Scripts may be committed, copied, logged, or shared. Supply credentials through protected configuration instead.

### Coding challenge - solved

**Challenge:** Write a PowerShell practice workflow that dumps only the `school` database to a local backup folder, restores it into a separate test deployment, and reminds the learner what to verify. Do not include a real credential.

**Solution:**

~~~powershell
$env:MONGODB_URI = "<secure source connection string>"
$env:MONGODB_TEST_URI = "<secure disposable test connection string>"
$backupPath = "D:\mongo-backups\school-practice"

mongodump --uri="$env:MONGODB_URI" --db=school --out="$backupPath"
if ($LASTEXITCODE -ne 0) { throw "Backup command failed" }

mongorestore --uri="$env:MONGODB_TEST_URI" `
  --nsFrom="school.*" `
  --nsTo="school_restore_test.*" `
  "$backupPath\school"
if ($LASTEXITCODE -ne 0) { throw "Restore command failed" }

Write-Host "Verify collections, counts, indexes, sample records, and application reads in school_restore_test."
~~~

Run this only with a disposable test target. Keep both connection strings outside the script and never point the restore command at a production target during practice.

## References

- [MongoDB manual](https://www.mongodb.com/docs/manual/); [MongoDB replication](https://www.mongodb.com/docs/manual/replication/); [MongoDB operations](https://www.mongodb.com/docs/manual/administration/)
