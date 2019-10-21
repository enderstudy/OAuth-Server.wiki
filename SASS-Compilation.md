If you're using Rider, create a file watcher config with the following;
- File type: SCSS Style Sheet
- Scope: Create a scope recursively including the Assets directory
- Program: ~/.npm-global/bin/sass
- Arguments: `$FileName$:$FileParentDir$/wwwroot/css/$FileNameWithoutExtension$.css`
- Output paths: `$FileParentDir$/wwwroot/css/$FileNameWithoutExtension$.css:$FileParentDir$/wwwroot/css/$FileNameWithoutExtension$.css.map`