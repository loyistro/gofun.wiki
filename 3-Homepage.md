## Header
If you want to hide the header on pages other than the homepage, you can set `hideHdeader` to `true`.

However, it’s better to keep `breadcrumbs` set to  `true` as well, or you may lose your way back to other pages:
```zsh
# hugo.yaml
params:
  hideHeader: false
  breadcrumbs: true
```

## Homepage Title
You can set the icon as you like by placing your icon in the `statics/` directory. The default setting below means the icon is located at `static/favicon/apple-touch-icon.png`
```zsh
# hugo.yaml
params:
  label:
    text: "Gofun Theme"
    icon: "/favicon/apple-touch-icon.png"
    iconHeight: 40
```

## Menu Item
The `newTab` here indicates whether the menu items are opened in a new tab:
```zsh
# hugo.yaml
params:
  menu:
    - name: "home"
      url: "/"
      newTab: false
    - name: "Section1"
      url: "/section1/"
      newTab: false
    - name: "Section2"
      url: "/section2/"
      newTab: false
```

## Homepage Introduction
Edit the `content/home-intro.md` file to add your own homepage introduction.

## Multiple Collection
Now you can show multiple collections on the homepage:
```zsh
# hugo.yaml
params:
  showhomeCollection: true
  maxContent: 5
  homeCollection:
   - section: "section1"
     title: "Last section1"
   - section: "section2"
     title: "Last section2"
```

If you want to do this, create a new folder such as `content/section1`, then add `_index.md` file with:
```md
---
title: 'Section 1'
---
Here is Section 1
```

Then you can refer to this folder name in the section parameters.

Plus, choose how many posts to show in section:
```zsh
# hugo.yaml
params:
  maxContent: 5
```