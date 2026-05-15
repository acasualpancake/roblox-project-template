# Roblox Project Template

## Notes
### Dependencies
- Selene
- Rojo (install with rokit)
- wally (install with rokit)
- wally-package-types (install with rokit)
### Wally
```json
// Add this to your default.project.json file under ReplicatedStorage.
// Otherwise it will not sync installed packages.
// Do not add if you don't have packages installed.
"Packages": {
    "$path": "Packages"
}
```
```json
// Add this to your default.project.json file under ServerScriptService.
// Otherwise it will not sync installed server packages.
// Do not add if you don't have server packages installed.
"ServerPackages": {
    "$path": "ServerPackages"
}
```
```bash
# After installing new packages you need to run
wally-package-types -s sourcemap.json Packages/
# Otherwise the lsp will not recognize the types from the installed packages.
```

### Rojo
```bash
# Build command.
rojo build -o "<your_file_name>.rbxlx"
```
```bash
# Start syncing with roblox studio.
# Make sure the Rojo extension is installed.
rojo serve
```