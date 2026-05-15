# Roblox Project Template

## Notes
### Dependencies
- Selene
- Rojo (install with rokit)
- wally (install with rokit)
- wally-package-types (install with rokit)
### Wally
When you installed packages with wally, make sure you add
```json
"Packages": {
    "$path": "Packages"
}
```
to your ReplicatedStorage and if needed
```json
"ServerPackages": {
    "$path": "ServerPackages"
}
```
to your ServerScriptService in your default.project.json.

After installing packages with wally, make sure to run
```bash
wally-package-types -s sourcemap.json Packages/
```
to make the luau lsp recognize types that were imported with the packages.

### Rojo
This template uses Rojo. To build, make sure rojo is installed and run
```bash
rojo build -o "<your_file_name>.rbxlx"
```
this file can be opened in Roblox Studio. Run
```bash
rojo serve
```
to sync all future changes to the project. Make sure the Rojo plugin is installed in Roblox Studio.