We have sometimes run into the following issue when using `pysh`:

```
dyld[10230]: Library not loaded: @rpath/libboost_regex.dylib
  Referenced from: <7530B5B8-21FF-3FD6-BD47-72C4BB6AA4AE> /usr/local/bin/pysh
  Reason: no LC_RPATH's found
```

This can be fixed as follows:

```sh
install_name_tool -add_rpath /usr/local/lib /usr/local/bin/pysh 
export DYLD_LIBRARY_PATH=/usr/local/lib:$DYLD_LIBRARY_PATH
```