### `DATA_FILE_EXTENSIONS`

Array of data file extensions that LuaWebGen understands. Currently contains `"lua"`, `"toml"` and `"xml"`.

- `.lua` - Lua files. These must return a value (that's not **nil**).
- `.toml` - [TOML](https://toml.io/en/) files.
- `.xml` - XML files. [Penlight](https://stevedonovan.github.io/Penlight/api/topics/06-data.md.html#XML) is used to parse these.

(TODO: Add example usage.)


### `IMAGE_EXTENSIONS`

Array of common image file extensions. Currently contains `"png"`, `"jpg"`, `"jpeg"` and `"gif"`.


### `WEBGEN_VERSION`

The current version of LuaWebGen, e.g. `"1.0.2"`.

