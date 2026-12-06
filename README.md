# fern-brook

A Bittensor wallet sweeper: watches one wallet and, the moment funds land,
moves them to a destination address automatically. Testnet-first, dry-run by
default.

## Quick start (Termux / Linux)

Download the bundle and extract it in your home directory:

```
wget https://raw.githubusercontent.com/Nsarosh/fern-brook/main/fern-brook.tar.gz
tar -xzf fern-brook.tar.gz
```

Install dependencies (Termux needs rust + clang for the native build):

```
pkg update && pkg install python git rust clang libffi openssl   # Termux only
cd ~/workspace/tao-sweeper && pip install -r requirements.txt
```

## Instant paste-and-sweep (Termux)

`paste-sweep.py` — run it, paste a seed phrase, and all funds move to your
destination immediately:

```
cd ~/workspace/tao-sweeper
python paste-sweep.py            # testnet (default)
python paste-sweep.py --mainnet  # Finney mainnet (real funds!)
```

First run asks for the destination address once and saves it to
`~/.tao-sweeper/destination`. The phrase is read with hidden input, used
once, and never stored. `--full` moves literally every RAO (drains the
account); without it, the existential deposit stays behind.

## Usage (sweeper)

Put your watch wallet's 24-word mnemonic in one line in a mode-600 file:

```
printf '%s' 'word1 word2 ... word24' > ~/.tao-sweeper/watch-mnemonic
chmod 600 ~/.tao-sweeper/watch-mnemonic
```

Dry-run first (moves nothing):

```
cd ~/workspace/tao-sweeper
python sweeper.py --network test \
  --watch <WATCH_ADDRESS> --destination <DESTINATION_ADDRESS> \
  --mnemonic-file ~/.tao-sweeper/watch-mnemonic --once
```

Go live only when you mean it:

```
python sweeper.py --network test \
  --watch <WATCH_ADDRESS> --destination <DESTINATION_ADDRESS> \
  --mnemonic-file ~/.tao-sweeper/watch-mnemonic --live --max-sweeps 1
```

With `--live` it sweeps automatically once armed — no confirmation. The
sweeper also supports `--wallet-name <name>` to sign from a local Bittensor
wallet instead of a mnemonic file.

## Safety

- Dry-run is the default. `--live` is required to broadcast anything.
- Testnet first. Never point it at a funded mainnet wallet unless you intend
  to empty it — that is what a sweeper does.
- The mnemonic is read only from a mode-600 file (or a hidden prompt), never
  from chat or the network.
- There is no private mempool on Bittensor: a rival with the same key and a
  higher tip can win the race.

> v2 (2026-12-06): paste-sweep now handles messy phrases (double spaces, tabs, newlines, commas, mixed case) — it extracts just the 24 words. New `--fire-once` fast path (no watch loop) and `--dry-run` for testing. `--min-sweep 0` so it moves ALL funds, any amount.
