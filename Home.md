This is the **Coasts in Crisis** wiki. Here you will find information on how the site was rebuilt, its contents, and current file structure. You can learn more about the creation and development of this project in [this project review published by archipelagos journal](https://archipelagosjournal.org/issue07/rogers-etal-coasts.html)

The current version was rebuilt in August 2026 by [@winnieepm](https://github.com/winnieepm) using backup files. Learn more about the process under [Rebuild Notes](https://github.com/Coasts-in-Crisis/coastsincrisis/wiki/Rebuild-notes).


## Content directory structure

The content shown on the live page lives in the following folders:

```
coastsincrisis/
└── src/
    ├── _includes/
    ├── assets/
    │   ├── css/
    │   └── images/
    ├── about.njk
    ├── index.njk
    ├── people.njk
    ├── resources.njk
    ├── path-creative-resistance/
    ├── path-entangled-ecologies/
    └── path-predictable-precarity/
```        

## Development directories and files

```text
coastsincrisis/
├── .github/
│   └── workflows/
│       └── deploy.yaml
├── .claude/
│   └── launch.json
├── scripts/
│   ├── drupal_extract.py
│   ├── find_line_position.py
│   └── move_pathway_images.sh
├── src/
│   └── _includes/
│       └── base.njk
├── .eleventy.js
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

### Dev files description
- **deploy.yaml:** the GitHub Pages deploy workflow.
- **launch.json:** the Claude Code run configuration.
- scripts: 
    - **drupal_extract.py:** pulls node content out of the Drupal SQL dump. (Sonnet 5)
    - **find_line_position.py:** samples image pixels to find icon and background placement. (Sonnet 5.5)
    - **move_pathway_images.sh:** moves each pathway's images into its own folder. (Sonnet 5.5) <br>
> [!Note]
> Scripts were written with Claude to automate the process, but results were human-verified by [@winnieepm](https://github.com/winnieepm?tab=repositories)

- **.eleventy.js:** the 11ty configuration file. It sets the input and output folders and copies `src/assets` straight into the output.
- **package.json:** defines the `start`, `build` and `build-ghpages` scripts and the 11ty package dependency.
- **base.njk:** the shared page layout. It's in `src/`, but it's a development file rather than page content.
