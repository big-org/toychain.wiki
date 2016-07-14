`ToyChain::Record` is the first module we are developing. It has the following structure:

```
Record:
 hash (of the blob)
 blob
```

Next we are planning to implement `RecordList`:

Its a derived implementation of standard list (`Array` in Ruby). [@rakeshbs][r] mentioned the advantages of using a sorted list, but we are yet to find an apt Data structure in Ruby for the same.


[r]: http://github.com/rakeshbs