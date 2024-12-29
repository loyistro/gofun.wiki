## Getting Started
Run the following command to create a new Hugo site:
```zsh
hugo new site <demo-site-name> --format yaml
```

I prefer `YAML` over `TOML` for the configuration format. If you need to convert formats, you can use online [transform tools](https://transform.tools/toml-to-yaml) or custom scripts to handle the transformation.

## Download The Theme
Hugo themes are stored in the `<demo-site-name>/themes` directory. You can download the theme using one of the following methods:

1. Cloning
```zsh
cd <demo-site>
git clone https://github.com/loyistro/gofun.git themes/gofun --depth=1
```

2. Downloading as a ZIP File
	- Download the theme source as a ZIP file from [Github](https://github.com/loyistro/gofun.git).
	- Extract the ZIP file and rename the folder to `gofun`.
	- Place the folder into your themes directory at `<demo-site>/themes/`.
	
## Use The Theme
Copy all files from `theme/gofun/exampleSite` into your `<demo-site-name>` folder. Then test your site locally:
```zsh
cd <demo-site>
hugo server
```

## Enjoy It!
Your Hugo site is now ready. Customize and explore!