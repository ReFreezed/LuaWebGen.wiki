**Note: The documentation has moved to the [LuaWebGen website](http://luawebgen.refreezed.com/docs/).**
**Information here may be out of date!**



Site-specific configurations are stored in `config.lua` in the site root.
The file is expected to return a table with any of these fields:

- title (see [site](Objects#sitetitle))
- description (see [site](Objects#sitedescription))
- baseUrl (required, see [site](Objects#sitebaseurl))
- languageCode (see [site](Objects#sitelanguagecode))
- defaultLayout (see [site](Objects#sitedefaultlayout))
- [redirections](#redirections)
- [redirectionLayout](#redirectionlayout)
- [ignoreFiles](#ignorefiles)
- [ignoreFolders](#ignorefolders)
- [ignorePaths](#ignorepaths)
- [types](#types)
- [processors](#processors)
- [dataTextParsers](#datatextparsers)
- [dataBinaryParsers](#databinaryparsers)
- [rewriteOutputPath](#rewriteoutputpath)
- [rewriteExcludes](#rewriteexcludes)
- [autoLockPages](#autolockpages)
- [before](#before)
- [after](#after)
- [validate](#validate)
- [htaccess](#htaccess)

---



### redirections

Table of URL redirections, with source URLs as keys and target URLs as values. Example:

```lua
config.redirections = {
	["/original-post/"] = "/new-post/",           -- Internal redirect.
	["/duck/"]          = "http://duck.example/", -- External redirect.
}
```

Also see [page.aliases](Objects#pagealiases) for page-level redirections/aliases (which work exactly the same),
and [htaccess.redirect](#htaccessredirect) if you're on an Apache server.


### redirectionLayout

Set what layout should be used for `.html` files that redirect visitors.
For example, a value of `"redirect"` corresponds to the file `layouts/redirect.html`.
If this is empty (the default) then a simple default file is generated.

Layout pages will have the [page.redirectionTarget](Objects#pageredirectiontarget)
value set the redirection target URL.


### ignoreFiles

Array of filename [patterns](https://www.lua.org/manual/5.1/manual.html#5.4.1) for files to exclude from site generation. Example:

```lua
-- Exclude Photoshop files.
config.ignoreFiles = {"%.psd$"}
```


### ignoreFolders

Array of filename [patterns](https://www.lua.org/manual/5.1/manual.html#5.4.1) for folders to exclude from site generation. Example:

```lua
config.ignoreFolders = {
	"^backup$",
	"^temp$",
}
```


### ignorePaths

Array of path [patterns](https://www.lua.org/manual/5.1/manual.html#5.4.1) for files to exclude from site generation. Example:

```lua
config.ignorePaths = {
	"^/images/.*%.psd$", -- Exclude all Photoshop files in the images folder (including subfolders).
	"^/work-in-progress/secret-project/", -- Exclude everything in the secret folder.
}
```


### types

Table of template file types, with file extensions as keys and file types as values.
Valid types are `"markdown"`, `"html"`, `"xml"` and `"othertemplate"`.

`"markdown"` and `"html"` templates are considered to be actual pages ([page.isPage](Objects#pageispage) is **true**).

```lua
-- Default table:
config.types = {
	["md"]       = "markdown",
	["markdown"] = "markdown",
	["html"]     = "html",
	["htm"]      = "html",
	["xml"]      = "xml", -- For e.g. RSS feeds and sitemaps.
	["css"]      = "othertemplate",
}
```

If you e.g. don't want CSS files to be treated as templates you can simply omit the `"css"` line above.


### processors

Table with file content processors, with file extensions as keys and functions as values.
All files pass through these before being written to the *output* folder.
Example:

```lua
config.processors["css"] = function(css)
	css = css:gsub("/%*.-%*/", "") -- Remove comments.
	return css
end
```


### dataTextParsers

<small>[v1.2]</small> Data with text data parsers, with file extensions as keys and function as values.
When data is accessed from the *data* folder (through the [data](Objects#data) object) the appropriate function from this table will be called.
Functions should have this signature:

`luaValue = function( textDataString, pathInCwd )`

The returned value must not be **nil**.

Unlike [dataBinaryParsers()](#databinaryparsers), the data strings will have normalized line endings (so they will always use newlines).
It is assumed the files are ASCII compatible (like UTF-8).

Example:

```lua
-- config.lua
config.dataTextParsers = {
	keys_and_values = function(s)
		local t = {}
		for line in s:gmatch"[^\n]+" do
			local k, v = line:match"^(%S+)%s*=%s*(.*)$"
			if k then  t[k] = v  end
		end
		return t
	end,
}

-- data/dog.keys_and_values
size     = small
cuteness = 9001

-- content/dog.md
Dog cuteness is {{ data.dog.cuteness }}!
```

See [DATA_FILE_EXTENSIONS](Constants#data_file_extensions) for data formats that already have parsers.
Also see [dataBinaryParsers()](#databinaryparsers).


### dataBinaryParsers

<small>[v1.2]</small> Data with binary data parsers, with file extensions as keys and function as values.
When data is accessed from the *data* folder (through the [data](Objects#data) object) the appropriate function from this table will be called.
Functions should have this signature:

`luaValue = function( binaryDataString, pathInCwd )`

The returned value must not be **nil**.

See [DATA_FILE_EXTENSIONS](Constants#data_file_extensions) for data formats that already have parsers.
Also see [dataTextParsers()](#datatextparsers).


### rewriteOutputPath

Use this to control where files are written inside the *output* folder.
Note that URLs are not affected and do not change!
Example usage of `rewriteOutputPath` is to use it together with URL rewriting on the server.
Most people should ignore this configuration entirely.

If the value is a string then it's used as format for the path. Example:

```lua
config.rewriteOutputPath = "/subfolder%s" -- %s is the original path.
-- "content/index.html"   is written to "output/subfolder/index.html"
-- "content/blog/post.md" is written to "output/subfolder/blog/post/index.html"
-- etc.
```

If the value is a function then the function gets the original path as it's argument and is expected to return the rewritten path. Example:

```lua
config.rewriteOutputPath = function(path)
	-- Put .css and .js files in a subfolder.
	if isAny(getExtension(path), "css","js") then
		return "/subfolder"..path
	end
	return path
end
```

The default value for `rewriteOutputPath` is `"%s"` (i.e. paths are not rewritten).


### rewriteExcludes

Array of path [patterns](https://www.lua.org/manual/5.1/manual.html#5.4.1) for files that should not be rewritten by [rewriteOutputPath](#rewriteoutputpath). Example:

```lua
-- Exclude all PNG images and the topmost .htaccess file.
config.rewriteExcludes = {
	"%.png$",
	"^/%.htaccess$",
}
```


### autoLockPages

If the value is **true** then [lock()](Functions#lock) is called automatically right after the first code block on
all pages (if the block is located at the very beginning of the file - otherwise, `lock()` will not be called).


### before

Function that is called before regular site generation.

```lua
config.before = function()
	-- ...
end
```


### after

Function that is called after regular site generation.

```lua
config.after = function()
	-- ...
end
```


### validate

Function that is called after all other tasks are done.

```lua
config.validate = function()
	-- Example task:
	validateUrls{
		"/old-folder/my-post/",
		"/work-in-progress/dog.png",
	}
end
```



## htaccess

This is a table with special Apache server *.htaccess* file settings.
If this field is set then a *.htaccess* is automatically created at the top of the *output* folder.
If the *.htaccess* already exists then new directives are appended to the end of the file, unless otherwise noted.

The table can have any of these fields:

```lua
errors    -- Table with HTTP error documents.
noIndexes -- Flag for disabling automatic directory listings.
redirect  -- Flag for using mod_rewrite to redirect URLs.
www       -- Flag for whether mod_rewrite should add or remove www from request URLs.
```


### htaccess.errors

Table with [HTTP error codes](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) as keys and documents as values.
Writes [ErrorDocument](https://httpd.apache.org/docs/2.4/mod/core.html#errordocument) directives.
Example:

```lua
config.htaccess.errors = {
	[404] = "/error/404/index.html",
	[500] = "/error/internal-server/index.html",
	[403] = "Forbidden!",
	[401] = [["Unauthorized Access - incorrect login details"]],
}
```

> **Note:** Pages for specified documents are automatically marked as [special](Objects#pageisspecial).


### htaccess.noIndexes

If **true**, disables [automatic directory listings](https://cwiki.apache.org/confluence/display/httpd/DirectoryListings#DirectoryListings-DirectoryListings).
It adds this directive:

```aconf
Options -Indexes
```


### htaccess.redirect

If **true** then [rewrite directives](https://httpd.apache.org/docs/2.4/mod/mod_rewrite.html) are added for all page aliases and redirections.
To control where the directives are inserted, if you already have an `.htaccess` file, add the following line where they should be inserted:

```aconf
# :webgen.rewriting:
```

If this line isn't present then the directives are added at the end of the file.


### htaccess.www

If **true** then `"www."` is either added or removed depending on what format is used in `config.baseUrl`.
Uses [mod_rewrite](https://httpd.apache.org/docs/2.4/mod/mod_rewrite.html).


