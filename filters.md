Filters are used to determine which view gets to serve the incoming requests. Each filter is made up of different parts, there are four types of parts:
* Separator - `/` - Used like a path separator
* Static - Example: `user` - A static string
* Required Variable - Example: `<username>`
* Optional Variable - Example: `[page]`

## Examples
**`user/<username>`** - Serves `user/Citymonstret`, but not `user/` or `user/Citymonstret/other`

**`news/[page]`** - Serves `news`, `news/1`, `news/foo` but not `news/foo/bar`

**`user/<username>/posts/[page]`** - Serves `user/Citymonstret/posts` and `user/Citymonstrst/posts/10`

## Filtering / Validation
There is no filtering of variable. That is done using Middleware