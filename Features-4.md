# Struct Tag Editing

The following screencast shows how struct tags can be edited using Goldsmith. First the user visually selects two structures and enters the command ":GoAddTags". This adds the default 'json' tags to both structs. Then, within the first struct, the user enters ":GoAddTag xml" which adds XML tags to the first struct. The user then navigates to the second struct and enters ":GoClearTags" which will clear all tags for the surrounding struct. The user navigates back to the first struct and enters ":GoRemoveTags json" which removes the JSON tags for that struct.

![Goldsmith struct tag editing example](https://github.com/WhoIsSethDaniel/public-assets/blob/main/goldsmith-structtag-1.gif)