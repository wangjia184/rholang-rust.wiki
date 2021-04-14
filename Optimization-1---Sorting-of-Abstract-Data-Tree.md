# Background

I was trying to code a SkipList with rholang to index millions of records in tuplespace without replying on any traditional RDBMS or No-SQL. I suppose records will be organized by names in tuplespace in an efficient way so that they can be maintained and queried directly on-chain within `O(log(n))` time complexity. In short, it is a database-on-chain. Later, I was depressed by the performance when evaluating my rholang code.

Instead of improving the Scala RNode, I decided to code a new runtime for Rholang. Then we have this project.

Rust is fast, memory-safe and no garbage collection. But that does not mean keeping all design same as Scala edition is a good idea. Here I will wrote a series of documents to explain the optimizations done in Rust edition. And one day they may be applied back to Scala code.

## The Problem

The rholang code is internally represented as ADT(Abstract Data Tree). And it has to be total-order. Scala edition implements `Sortable` interface for all abstract date types. 

The scala edition [rchain/models/rholang/sorter](https://github.com/rchain/rchain/tree/staging/models/src/main/scala/coop/rchain/models/rholang/sorter) creates a score-tree for ADT, and then sorting ADTs by comparing score-trees in depth-first order. The score-tree gets a similar size as ADT. If the rholang code is long and complicated, the ADT gets big, so does score tree. But in real world, we don't need traverse the entire tree to determine their order. In most cases, the order can be determined with just a few comparison.  

Sorting is in the frequent execution path of every reduction. Building an entire score-tree for ADT is a big waste on CPU and memory.

## The Solution

In Rust edition [model/src/ordering](https://github.com/wangjia184/rholang-rust/tree/main/model/src/ordering) source code, two traits are defined there.

```rust
trait Scorable<'a> {
    fn score_tree_iter(self) -> ScoreTreeIter<'a>;
}
pub trait Sortable{
    fn sort(&mut self);
}
```

Type implementing `Scorable` trait will build the score-tree. Rather than building the entire score tree at once, it returns a `ScoreTreeIter` whose `next()` function returns the next node in score tree. The node of score tree is built when it is required. 

Type implementing `Sortable` trait sorts its internal data members by leverage of `ScoreTreeIter`. To compare two score trees, compare the next nodes returned by either tree. In real world, it is usually very soon to get an non-equal comparison result, then the order is determined and no need to complete traverse. Thus, a lot of CPU and memory are saved.