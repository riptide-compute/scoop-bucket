# Riptide's Scoop bucket

```powershell
scoop bucket add riptide https://github.com/riptide-compute/scoop-bucket
scoop install riptide/raya
```

Raya, the programming language from [Riptide](https://riptidecompute.com), for Windows x64. Installs per user, no admin
rights. Then:

```powershell
raya --version
raya create hello; cd hello; raya run
```

Without Scoop: `irm https://riptidecompute.com/install.ps1 | iex`, the `RayaSetup` installer from the
[Raya releases](https://github.com/riptide-compute/raya/releases), or `winget install Riptide.Raya` (once it's in winget).

Docs: https://riptidecompute.com/raya
