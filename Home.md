Welcome to the TinySQLite wiki!

# Enable Write-Ahead Log (WAL)

`DbContext dbContext = new DbContext(_pathOfDb, 0, false);
await dbContext.Database.EnableWALAsync();`

# Disable Write-Ahead Log (WAL)

`DbContext dbContext = new DbContext(_pathOfDb, 0, false);`

`await dbContext.Database.DisableWALAsync();`
