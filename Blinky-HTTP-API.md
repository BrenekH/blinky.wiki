The Blinky HTTP API is a simple API for managing packages in a Blinky server.

URL: `<your_web_address_here>/api/unstable/`

You'll notice that the API is hosted under the unstable version.
While this `unstable` version is likely to be promoted to `v1`, the design has not been finalized quite yet.

### Uploading Packages

`PUT /<repo_name>/package/<package_name>`

The package file and the `.sig` file if applicable should be uploaded as `multipart/form-data` using the fields `package` and `signature`.

### Removing Packages

`DELETE /<repo_name>/package/<package_name>`
