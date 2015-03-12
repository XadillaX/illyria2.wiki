## With MacBook Air (11-inch, Mid 2013)

```shell
$ ./benchmark/index.js -n 100 -c 200 -s 100000 -m clients --hide-per
Connect: 82ms
Process: 2688ms
done on 100 times, 200 complicating, block size is 100000 and inconsistent is 0.

$ ./benchmark/index.js -n 100 -c 200 -s 100000 -m client --hide-per
Connect: 6ms
Process: 1854ms
done on 100 times, 200 complicating, block size is 100000 and inconsistent is 0.
```

You can run `$ ./benchmark/index -h` by yourself.
