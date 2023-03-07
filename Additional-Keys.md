## Curse mods

`fileName` specifies a custom file name for Curse mods just like for raw downloads.

Example:
```json
{
	"addonId": 123456,
	"fileId": 654321,
	"fileName": "custom_name.jar"
}
```

## Raw downloads

`folder` specifies the modpack subfolder the file gets downloaded to. Defaults to `mods` if unspecified. Included in the original mod, but undocumented.

Example:
```json
{
	"url": "https://my-mod-script.com/download/script.zs",
	"folder": "scripts"
}
```

### Installation policies

`extract` specifies if the downloaded file should be extracted after the download process. No additional subfolders get created, it works the same way as the ‚Extract Here‘ option in common archiving software. Defaults to `false` if unspecified.

Example:
```json
{
	"url": "https://my-mod-archive.com/download/archive.zip",
	"installationPolicy":
	{
		"extract": true
	}
}
```

`downloadAlways` specifies if the file should be re-downloaded even if it exists locally. Only takes effect if no hash values are supplied. Defaults to `false` if unspecified.

Example:
```json
{
	"url": "https://my-mod.com/download/mod.jar",
	"installationPolicy":
	{
		"downloadAlways": true
	}
}
```