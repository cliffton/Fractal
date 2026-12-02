# Fractal

A proof-of-work blockchain written from scratch in Python, used as the ledger for a small
**peer-to-peer voting system**. Each node is a Flask server that accepts votes as transactions,
mines blocks, broadcasts them to its peers and resolves forks by keeping the longest valid chain.
Built with Manpreet Kaur for RIT's CSCI-652 Distributed Systems (spring 2019).

## How it works

- **Blocks and chain** ([`blockchain.py`](blockchain/blockchain.py)): each block holds its votes, a
  timestamp, its proof and the SHA-256 hash of the previous block. A chain is valid only if every
  link and every proof checks out.
- **Proof of work**: a miner searches for a number that, hashed together with the previous block's
  proof, gives a SHA-256 digest starting with `00000`. Finding it is expensive; checking it takes
  one hash.
- **Network** ([`node_urls.py`](blockchain/node_urls.py), [`node.py`](blockchain/node.py),
  [`miner.py`](blockchain/miner.py)): nodes register with each other over HTTP. A vote sent to any
  node is broadcast to all of them; each node mines a block of pending votes and broadcasts it when
  it finds a proof. The first block a node receives for a given height wins; any later block for
  the same height is counted as discarded. Incoming blocks are appended without re-validation;
  `/nodes/resolve` checks peers' chains (hash links and proofs) and adopts the longest valid one.
- **Simulation** ([`simulation.py`](blockchain/simulation.py)): registers four local nodes, sends
  random votes for three candidates to random nodes, stops mining, then tallies the chain.

### HTTP API (per node)

| Method | Path | Purpose |
|---|---|---|
| POST | `/nodes/register` | add a peer |
| GET | `/nodes/all` | list known peers |
| POST | `/transactions/new` | submit a vote |
| GET | `/transactions/all` | list pending votes |
| GET | `/mine` | mine a block of pending votes |
| POST | `/block/new` | receive a block from a peer |
| GET | `/chain` | the node's full chain |
| GET | `/nodes/resolve` | adopt the longest valid chain among peers |
| GET | `/nodes/forks` | number of blocks this node discarded |
| GET | `/stop` | stop the node's simulation loop |

## Results

The [project report](docs/report.pdf) measured how a plain longest-chain blockchain wastes work as
block production speeds up. On four equal nodes, raising the block rate (by lowering the
proof-of-work difficulty for the benchmark runs; the committed code uses five leading zeros) took the
number of discarded blocks from near zero to about 1,100–1,250 per node at about 12 blocks/s, across
three block-rate settings:

![Discarded blocks vs blocks per second](docs/blocks-dropped.png)

That is the scalability limit that motivates DAG-based protocols. The second half of the report
explores PHANTOM, which keeps parallel blocks instead of discarding them, using a third-party
implementation ([AvivYaish/PHANTOM](https://github.com/AvivYaish/PHANTOM)) that is not included here.

## Run it

```bash
cd blockchain
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

# in four terminals
python main.py 127.0.0.1 5000
python main.py 127.0.0.1 5001
python main.py 127.0.0.1 5002
python main.py 127.0.0.1 5003

# then
python simulation.py 30     # number of votes to send
```

Checked in 2026 on Python 3.11 with Flask 3: four nodes mined and agreed on the same chain.
In that run the final tally step errored because node 5000 was still mining when it was queried.

## Contributors

- Cliffton Fernandes ([@cliffton](https://github.com/cliffton))
- Manpreet Kaur ([@manpkaur](https://github.com/manpkaur))
