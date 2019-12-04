Below is an example game.json file that can be used as a template. In the future, this file will be automatically created if it doesn't exist.

```json
{
	"resources": {
		"images": [
			{
				"filename": "glob:data/images/*.{jpg,jpeg,png,tga,bmp,psd,gif,hdr,pic,pnm}",
				"key": "{1}"
			}
		],
		"textures": [
			{
				"filename": "glob:data/textures/*.{jpg,jpeg,png,tga,bmp,psd,gif,hdr,pic,pnm}",
				"key": "{1}.tga",
				"flipVertically": true
			}
		],
		"sprites": [],
		"fonts": [],
		"audio": [
			{
				"filename": "glob:data/audio/*.ogg",
				"key": "{1}"
			}
		],
		"scripts": [
			{
				"filename": "glob:data/scripts/*.js",
				"key": "{1}"
			}
		],
		"entities": [],
		"models": [
			{
				"filename": "glob:data/models/*.{fbx,obj,dae,blend,3ds}",
				"key": "{1}"
			}
		],
		"cubeMaps": [],
		"properties": []
	}
}
```