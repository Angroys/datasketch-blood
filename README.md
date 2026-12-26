# datasketch-blood: a datasketch port in Blood for MinHash, LSH, and HyperLogLog

datasketch-blood is an independent port of the Python library [datasketch](https://github.com/ekzhu/datasketch) to [Blood](https://github.com/anomalyco/blood), with a command-line interface built on top. It finds near-duplicate lines and files and estimates set similarity, distinct counts, and nearest neighbours in little memory for users working from the command line or Blood code. Blood is pre-alpha (this needs 0.0.23), so expect rough edges, and this project is not made or endorsed by the datasketch project.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

```
blood build -o datasketch-blood
blood test
```

## Use

The original is a library without a command. These commands are additions:

```
datasketch-blood dups -t 0.8 corpus.txt          # pairs of similar lines, with their similarity
datasketch-blood dups -t 0.8 --groups corpus.txt # groups of similar lines
datasketch-blood dups -t 0.8 --unique corpus.txt # the text without near duplicates
datasketch-blood dups --files docs/              # similar files
datasketch-blood dups --exact -t 0.8 corpus.txt  # check candidates with the exact similarity
datasketch-blood seen --index seen.bin new.txt   # only lines unlike any seen before
datasketch-blood jaccard a.txt b.txt             # estimate and exact value
datasketch-blood count --plus ids.txt            # distinct lines
datasketch-blood topk corpus.txt queries.txt     # most similar lines
datasketch-blood contain -t 0.5 corpus.txt queries.txt
datasketch-blood nearest points.txt queries.txt  # vectors, one per line
```

`minhash`, `weighted` and `params` print signatures and index parameters. `datasketch-blood --help` lists all options. Exit codes are 0 for success, 1 for a file error and 2 for wrong use.

The modules can also be used from Blood code: `MinHash` (also in the role of `LeanMinHash`), `BBitMinHash`, `WeightedMinHashGenerator`, `HyperLogLog` (and ++), `MinHashLsh`, `MinHashLshForest`, `MinHashLshEnsemble`, `MinHashLshBloom` and `Hnsw`.

## Missing or different

Missing:

- Storage in Redis, Cassandra and MongoDB, with the asynchronous LSH. They need running services.
- GPU mode.
- Python pickles. The binary forms of LeanMinHash, b-bit MinHash and HyperLogLog are the original's.
- Other hash functions as an argument. Hash a value yourself and use `update_hash`.
- LSH `hashfunc`, insertion and deletion sessions and buffer sizes, and HNSW `reversed_edges`.
- Reading Bloom filter files of the original. This port has its own format.

Different:

- LSH results come in the order of insertion. Python's come in the order of a set.
- Sparse vectors are lists of index and value.
- Mixing plain and weighted signatures in one index is refused.
- `dups` drops candidates whose estimated similarity is below the threshold. Like all LSH it can miss pairs near the threshold.

## Measured

Compared with datasketch at commit 9c34f2a (after 2.1.0) on an Apple silicon Mac:

- 402 command runs gave the same output as a Python script around the original: signatures in all three schemes, their binary forms, near duplicates of 20,000 lines, distinct counts, 315 parameter searches (both refuse 48 of them, which need fewer than two bands), forest and ensemble queries, weighted signatures and HNSW neighbours. The rows of `topk` were sorted first.
- Against all exact Jaccard values of 4,000 lines with many edited copies, estimates with 128 values were off by 0.011 to 0.022 on average. `dups` found 96 % of the pairs at threshold 0.5, 90 % at 0.7, 80 % at 0.8 and 77 % at 0.9. Use `--params` with more bands, or `-w 0.1,0.9`, to find more.

Best time of three runs and highest peak memory. The machine was very busy, so times are approximate and only good for comparing the two columns:

| | datasketch-blood | datasketch (Python) |
|---|---|---|
| start | under 0.01 s, 2 MiB | 5.7 s, about 100 MiB |
| `dups -t 0.8`, 1,000 lines | under 0.01 s, 3.5 MiB | 10.0 s, 109 MiB |
| `dups -t 0.8`, 20,000 lines (4 MB) | 0.4 s, 15 MiB | 18 s, 176 MiB |
| `dups -t 0.8`, 100,000 lines (20 MB) | 1.7 s, 62 MiB | 52 s, 542 MiB |
| `minhash`, 20,000 lines | 0.4 s, 2.3 MiB | 16 s, 106 MiB |
| `count`, 100,000 lines | 0.03 s, 2.2 MiB | 4.1 s, 106 MiB |

On a calmer machine a single run of the 100,000 lines took 0.4 s and 8.3 s, and Python started in about 1 s.

## Credit and licence

datasketch is by Eric Zhu and its contributors, under the MIT licence. This port keeps that licence, see [LICENSE](LICENSE).

## Questions

### Can datasketch-blood replace the Python datasketch library?

It is a Blood library and CLI rather than a Python package, and Blood 0.0.23 is pre-alpha, so it cannot drop into Python code. It also lacks Redis, Cassandra, and MongoDB storage, asynchronous LSH, GPU mode, Python pickles, custom hash functions as an argument, LSH insertion and deletion sessions, buffer sizes, HNSW reversed_edges, and reading datasketch Bloom filter files. For standalone CLI tasks or Blood programs, it provides MinHash, BBitMinHash, WeightedMinHashGenerator, HyperLogLog, LSH indexes, and HNSW.

### How does datasketch-blood compare to datasketch in speed and memory?

In measurements by this project on a busy Apple silicon Mac against datasketch at commit 9c34f2a (best of three runs), dups -t 0.8 on 100,000 lines (20 MB) took 1.7 s and 62 MiB peak memory versus 52 s and 542 MiB for Python datasketch. On a calmer machine, a single run of those 100,000 lines took 0.4 s versus 8.3 s, and count on 100,000 lines on the busy machine took 0.03 s and 2.2 MiB versus 4.1 s and 106 MiB.

### What command-line tools does datasketch-blood add on top of datasketch?

Because Python datasketch is a library without a CLI, datasketch-blood adds commands including dups, seen, jaccard, count, topk, contain, nearest, minhash, weighted, and params. The binary forms of LeanMinHash, b-bit MinHash, and HyperLogLog match the original datasketch, while Bloom filter files use this port's own format.
