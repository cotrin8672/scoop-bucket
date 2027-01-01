# Personal Scoop bucket

```powershell
scoop bucket add personal https://github.com/cotrin8672/scoop-bucket.git
scoop install personal/switchblade
```

GitHub Actions runs Scoop Excavator every six hours and on manual dispatch.
It checks upstream releases, refreshes the manifest and hash, and pushes
changes to the default branch with the repository token. Check workflow
runs after publishing and when upstream release assets change format.
