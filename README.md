# datasketch-blood

Finds near-duplicate lines and files, and estimates set similarity, distinct counts and nearest neighbours in little memory. It is a port of the Python library [datasketch](https://github.com/ekzhu/datasketch) to [Blood](https://github.com/anomalyco/blood), with a command line on top.

This is an independent port. It is not made or endorsed by the datasketch project. Blood is pre-alpha (this needs 0.0.23), so expect rough edges.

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
