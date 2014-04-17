What you need to be aware of:
* Dash determines if an update is available just by performing string comparison (equality)
* You should use the same version as the API the docset is for
* If you don't want Dash to display any version to the user, start the version with a `/`. For example: `/1.0.0`
* You should only update docsets to stable versions, but you can also update to betas if it makes sense. Alternatively, provide docsets for beta versions as a `specific_version` in the `docset.json`
