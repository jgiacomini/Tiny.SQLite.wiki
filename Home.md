Welcome to the TinySQLite wiki!

Enable Write-Ahead Log (WAL)

`DbContext dbContext = new DbContext(_pathOfDb, 0, false);
await dbContext.Database.EnableWALAsync();`

Disalbe Write-Ahead Log (WAL)

`DbContext dbContext = new DbContext(_pathOfDb, 0, false);`

`await dbContext.Database.DisableWALAsync();`
