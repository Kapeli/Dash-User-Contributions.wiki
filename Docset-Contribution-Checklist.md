General requirements:
- You must maintain your docset and always update it to the latest stable version as soon as possible
- You must try to fix any issues/bugs that might be reported

Docset requirements:
- The docset name must be the same with the official API name (e.g. if you make a docset for `PostgreSQL`, don't call it `psql`)
- The docset must not have any version included in its Info.plist or inside the docset file name
- The docset platform must not collide with any of the other docsets. If you're unsure about this, just submit your docset and I'll check
- All pages must work offline. Online resources are ok only if there's absolutely no way to avoid them
- The docset index must not contain entries with new lines in them or empty entries or broken paths
- The docset must be useful to a wide audience. Don't contribute a docset that only you or your team will use

Optional, but highly recommended:
- Docset should have an icon
- Docset should have an [index page set](http://kapeli.com/docsets#settingindexpage)
- Docset should have [JavaScript enabled](http://kapeli.com/docsets#enableJavascript) if it needs it
- Docset should have [table of contents support](http://kapeli.com/dash_guide#tableOfContents) if it makes sense. See [these instructions](http://kapeli.com/docsets#tableofcontents) on how to add support for table of contents to a custom-made docset
- Docset should be optimised for display in Dash. This generally means that the pages should work properly when the browser width is small, preferably with no horizontal scrolling. Any sidebars the pages might have should be removed and replaced by table of contents support or general docset entries
- The page titles (`<title>` tags) should not contain the name of the docset, as the user can determine what docset he's viewing by looking at the icon. Exception: docsets that are for a specific/older version should include the version number
- If applicable, your docset entries should use fully qualified names and you should describe the naming system when you submit your docset and I'll instruct you to modify the Info.plist to include certain keys that will make Dash work better with the fully qualified name style you're using. Note: this is only for main index entries. Entries inside of the table of contents should use short names