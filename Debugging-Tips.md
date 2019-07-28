# Running scripts individually

1. In the terminal, source the script located at `~/vagrant-scripts/bootstrap/bootstrap.sh`
1. Your bash session should now be set up to run scripts individually. Check this by running `echo $HAS_BOOTSTRAPED` and ensure it returns "true".
1. You may now run individual scripts by simply typing the script name, eg. `install-intellij`
1. When debugging a failed script, add `set -x` at the beginning of the script to see which commands failed.