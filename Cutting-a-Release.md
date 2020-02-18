# Cutting a Paintera Release

Cutting a Paintera release is fairly simple but it requires a few manual steps to also deploy the Paintera command through PyPI and conda for easy installation and use. In addition to the regular installation requirements (JDK8, JavaFX8, Maven), cutting a release requires:
 - [scijava-scripts](https://github.com/scijava/scijava-scripts)
 - [kscript](https://github.com/holgerbrandl/kscript) (optional)
 - [paintera](https://github.com/saalfeldlab/paintera) push access to master
 - [paintera-cmd](https://github.com/saalfeldlab/paintera-cmd) push access to master
 - [python3](https://www.python.org)
 - [twine](https://pypi.org/project/twine)
 - [paintera on PyPI](https://pypi.org/project/paintera) write access. Request access from the current owners as listed on the project page. Currently, the owners are @igorpisarev and @hanslovsky
 - [conda-forge paintera-feedstock](https://github.com/conda-forge/paintera-feedstock) write access

I recommend to follow the following protocol:
 1. Checkout and pull the latest [saalfeldlab/paintera](https://github.com/saalfeldlab/paintera) master
 2. Run `./create-changelog.kts` to create the change log and a suggested release version. Store the changelog in a file so it can be attached to the release on GitHub later. Modify the changelog as needed. This step is optional but I highly recommend it.
 3. Run [scijava-scripts/release-version.sh](https://github.com/scijava/scijava-scripts/blob/f245a5fd46660d4ecd5919157dca3f662ba957bc/release-version.sh) in the Paintera source directory. Use the version suggested by (2) if appropriate or determine an appropriate version otherwise. The script will build locally and then push a few commits to release the new version and bump the development version. Jars for the release and the new SNAPSHOT will be uploaded to the [SciJava maven repository](https://maven.scijava.org) automatically.
 4. If (3) was successful, navigate to [*releases*](https://github.com/saalfeldlab/paintera/releases) and update the release log with (2) if available.
 5. Modify to use the appropriate version and run `./generate-bash-completion.kts` to generate a bash completion file and attach to the release (4). This is optional.
 6. Checkout and pull the latest [saalfeldlab/paintera-cmd](https://github.com/saalfeldlab/paintera-cmd) master 
 7. Modify `_paintera_version` in `paintera/version.py` to the current release. Replace `'dev0'` with `''` for the release version.
 8. Test locally, i.e. run `pip install --user .` from the project root directory and check the output of `paintera --version`. Optionally, also do a quick sanity check with a new or existing project. The `paintera` command will be located in `$HOME/.local/bin`.
 9. Create a [source distribution](https://docs.python.org/3/distutils/sourcedist.html#creating-a-source-distribution): `python setup.py sdist`
 10. Upload source distribution to PyPI: `twine upload dist/paintera-$version.tar.gz`
 11. Make a release commit with a tag and push
 12. Bump to the next development version
 13. Confirm that paintera can be installed from PyPI:
   - `pip uninstall paintera`
   - `pip install paintera` and repeat the tests from (8)
 14. Once conda-forge auto-detects the PyPI release and creates a pull request to the paintera-feedstock, confirm that the changes look ok (usually, only the changes to the `meta.yaml` files are relevant) and merge.

## Paintera Conversion Helper

The procedure for the [paintera-conversion-helper](https://github.com/saalfeldlab/paintera-conversion-helper) are pretty much the same but you will need to use these repositories instead:
 - [paintera-conversion-helper-cmd](https://github.com/saalfeldlab/paintera-conversion-helper-cmd)
 - [paintera on PyPI](https://pypi.org/project/paintera-conversion-helper)
 - [conda-forge paintera-conversion-helper-feedstock](https://github.com/conda-forge/paintera-conversion-helper-feedstock). Optional steps (2) and (5) do not apply to a release of the Paintera Conversion Helper.