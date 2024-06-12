Welcome to the kuksa-common wiki!

# Release Process

Kuksa-common use the same release process as [kuksa-actions](https://github.com/eclipse-kuksa/kuksa-actions). That is no github releases are created but instead a tagging schema is used

* If backward compatible change then release a new minor tag (for example `2.4`) and then move the major tag (for example `2`) to the new commit.
* If no backward compatible change then release a new minor tag (for example `3.0`) and new major tag (for example `3`).
