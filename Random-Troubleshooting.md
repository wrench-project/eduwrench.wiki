```
ld: can't write output file: wrench-simple-example-cloud for architecture x86_64
ld: can't write output file: wrench-simple-example-batch for architecture x86_64
clangclang: : errorerror: : linker command failed with exit code 1 (use -v to see invocation)
linker command failed with exit code 1 (use -v to see invocation)
make[2]: *** [examples/simple-example/wrench-simple-example-batch] Error 1
make[2]: *** [examples/simple-example/wrench-simple-example-cloud] Error 1
make[1]: *** [examples/simple-example/CMakeFiles/wrench-simple-example-batch.dir/all] Error 2
make[1]: *** Waiting for unfinished jobs....
make[1]: *** [examples/simple-example/CMakeFiles/wrench-simple-example-cloud.dir/all] Error 2
make: *** [all] Error 2
```

Error experienced: when making new version of Wrench

Fix: This can typically be fixed by `make clean` before continuing