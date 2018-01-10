### Create Configuration file `Doxyfile'
```sh
doxygen -g
```

### Configure `Doxyfile`
```sh
GENERATE_LATEX         = NO

DISABLE_INDEX          = YES  
GENERATE_TREEVIEW      = YES

EXTRACT_ALL            = YES
```

### Generate Documentation
```sh
doxygen Doxyfile
```