# Sublime Text 3 Notes

## Installation

1. Install Sublime Text 3
2. Help --> Add License
3. Tools --> Command Palette or ctrl+shft+p, type install, then select Install Package Control
4. ctrl+shft+p --> Install Package <enter> --> enter search string to location package
	a. Anaconda
	b. SublimeGit
	c. GitGutter
	e. Souce Code Pro Font; from adobe-source-pro-fonts rpm.
	f. BracketHighlighter
	g. SideBarEnhancement

## User Preferences.sublime-settings

```
{
	"bold_folder_labels": true,
	"caret_extra_bottom": 2,
 	"caret_extra_top": 2,
 	"caret_extra_width": 3,
	"caret_style": "phase",
	"color_scheme": "Packages/Theme - Cobalt2/cobalt2.tmTheme",
	"theme": "Cobalt2.sublime-theme",
	"fade_fold_buttons": false,
	"font_face": "Source Code Pro",
	"font_options":
	[
		"no_round"
	],
	"font_size": 14,
	"highlight_line": true,
	"highlight_modified_tabs": true,
	"indent_guide_options": [ "draw_normal", "draw_active" ],
	"ignored_packages":
	[
		"Vintage"
	],
	"installed_packages":
	[
		"Anaconda",
		"BracketHighlighter",
		"SublimeGit",
		"GitGutter",
		"SideBarEnhancements"
	],
	"line_padding_bottom": 1,
	"line_padding_top": 1,
	"match_brackets_content": false,
	"match_selection": false,
	"match_tags": false,
	"scroll_past_end": true,
	"show_encoding": false,
	"sidebar_default": true,
	"sidebar_font_big": true,
	"sidebar_font_small": false,
	"sidebar_medium": false,
	"sidebar_large": true,
	"sidebar_xlarge": false,
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": true,
	"wide_caret": true,
	"word_wrap": false
}
```

## Shortcuts

* ctrl+shft+b = build current file
* ctrl+shft+n = new document
* ctrl+shft+p = command palette