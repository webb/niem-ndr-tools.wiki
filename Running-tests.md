1. Ensure the NIEM NDR Tools are installed:

  See [[Installing the NIEM NDR Tools]]
1. Clear out any old tests:

  ```bash
cd $niem_ndr_tools_dir
make untest
```
1. Run the tests:

  ```bash
cd $niem_ndr_tools_dir
make test
```
  This is designed to run in parallel, so make's parallel option ("jobs") can speed things up:

  ```bash
make -j 8 test
```
1. Get the results:

  ```bash
make report
```