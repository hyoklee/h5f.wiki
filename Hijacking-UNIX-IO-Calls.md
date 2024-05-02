# LD_PRELOAD

```
$export LD_PRELOAD libh5f.so
```

Unix IO calls become h5f calls.

```
fd = open("test.h5:/g1/dset1", "r");
read(fd, buf, 10)
```