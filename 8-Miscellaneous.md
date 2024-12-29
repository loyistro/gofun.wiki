## Environment
This parameter ensures that Umami won’t work when you’re testing your Hugo site locally:
```zsh
# hugo.yaml
params:
  Environment: "production"
```

## Meta Description
Specify the homepage meta description:
```zsh
# hugo.yaml
params:
  description: "Here is my website"
```

## Favicon
Using [realfavicongerator](https://realfavicongenerator.net/) to generate your own favicon, and put it in the `/static/favicon` folder:
```zsh
# hugo.yaml
params:
  faviconPath: "/favicon/"
```

It will be included:
- favicon.ico
- favicon-16xng
- favicon-32x32.png
- android-chrome-192x192.png
- apple-touch-icon.png

## Footer
Easily edit your footer here:
```zsh
# hugo.yaml
params:
  showFooter: true
  footerContent: I'm a footer
```

## Umami
You can use [Umami](https://umami.is/) now:
```zsh
# hugo.yaml
params:
  umami:
    enable: true
    websiteId: "unique-website-id"
    jsLocation: "http://example.org/umami.js"
```

## Taxonomies
```zsh
# hugo.yaml
taxonomies:
  tag: "tags"
```

## Google Analytics
Put your GA-ID here:
```zsh
# hugo.yaml
googleAnalytics: "G-xxxxxxxxx"
```

## Build Optimization
```zsh
# hugo.yaml
minify:
  disableXML: true
  minifyOutput: true
```