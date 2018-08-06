# Welcome to the IAsyncEnumerableDemo wiki!

## The code will show you why we need the Async Streams in C# 8.

### Classic example:
 SumFromOneToCount(int count) --> one thread and everything is blocked

### Lazy example: 
 IEnumerable<int> SumFromOneToCountYield(int count)  --> reutrn a lazy results

### Async Methods:
async Task<int> SumFromOneToCountAsync(int count) --> classic method converted to async

### Async Methods resutrn collection:
   async Task<IEnumerable<int>> SumFromOneToCountTaskIEnumerable(int count)  --> async methods which return a collection.

### IAsyncEnumerable<int> Similar to C# 8 Async Streams:
 async Task ConsumeAsyncSumSeqeunc(IAsyncEnumerable<int> sequence)
 IEnumerable<int> ProduceAsyncSumSeqeunc(int count)
