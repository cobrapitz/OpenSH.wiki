How to adds things to the game. (Not final!)

---

The base game will be built using mods.
All config files are using json.


### How to add tiles

```JSON
	"sand_tiles": {
        "type": "tile",
	"variant": "sand",
	"shadow_tiles": 5,
	"height_chevrons_enabled": true,
        "cell_width": 30, 
        "cell_height": 16,

	"texture_regions": {
		"texture": "sand_tiles",
		"no_shadow": {
			"start": [0, 0],
			"end": [11, 15]
		},
		"1": {
			"start": [12, 0],
			"end": [19, 15]
		},
		"2": {
			"start": [20, 0],
			"end": [23, 15]
		},
		"3": {
			"start": [24, 0],
			"end": [27, 15]
		},
		"4": {
			"start": [28, 0],
			"end": [31, 15]
		}
	},
	"chevrons_regions": {
		"chevron_texture": "sand_chevrons",
		"no_shadow": {
			"start": [0, 0],
			"end": [11, 15]
		},
		"1": {
			"start": [12, 0],
			"end": [19, 15]
		},
		"2": {
			"start": [20, 0],
			"end": [23, 15]
		},
		"3": {
			"start": [24, 0],
			"end": [27, 15]
		},
		"4": {
			"start": [28, 0],
			"end": [31, 15]
		}
	}
}
```

### How to add trees

https://steamcommunity.com/sharedfiles/filedetails/?id=2261818426
(https://web.archive.org/web/20210408142727/https://steamcommunity.com/sharedfiles/filedetails/?id=2261818426)

```JSON
"example_tree": {
        "data": {
            "name": "Apple Tree",
            "resource": "woodplanks",
            "logs_amount": 9, // how many logs will spawn after bringing down tree
            //"planks_per_log": 4, // how many woodplanks a log yields 
            "tree_chop_amount": 5, // how many chops to bring down the tree
            "log_chop_amount": 4, // how many chops to get planks from log
            "growth_duration": 3.0, // until mature status reached (+randomness)
            "spread_per_year": 5.0, // (+randomness)
            "spread_range": 10, // spawns somewhere in this radius (some space between original tree)
            "grows_on": ["grass", "light_grass"] 
        },
        "type": "tree",
        "texture": "apple_tree",
        "cell_width": 185, // Texture size: [0, 0] -> Texture rectangle: 0,0 to 185, 185
        "cell_height": 185,
        "texture_regions": {
            "sprout": [],
            "sapling ": [],
            "pole": [],
            "mature": [
                [0, 0],
                [0, 1]
            ],
            "wind": [],
            "no_leaves": [],
            "idle": [],
            "chopped": [],
            "cut_down": []
        }
}
```


### How to add buildings

### How to add resources

### How to add AI

### How to add NPCs

### How to add units


