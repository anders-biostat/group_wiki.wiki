Papagei is a self-managed server located at Bioquant

# R version management

Papagei uses [rig](https://github.com/r-lib/rig) to manage the R versions on the server.

Run `rig list` to see all installed versions and add a new R version with `rig add release`.

After changing the R version, you need to run `sudo rstudio-server` for the change to take effect.