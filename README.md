# Kitani subnet validator

Validate on the **Kitani Bittensor subnet (netuid 132)**.

The Kitani gateway sees every paid request served by miners. It scores them each epoch (about 72
minutes) and publishes the weights, signed with an Ed25519 key. A validator:

- checks that a result really comes from the gateway, is fresh and is for this subnet
- then sets those weights on chain

It never trusts anything it can't verify. If any check fails, it sets nothing and the previous weights stay.

- Epochs: `https://subnet.kitani.ai/v1/subnet/epochs/latest`
- Miners: [kitani-subnet-miner](https://github.com/kitani-inc/kitani-subnet-miner)
- Gateway source and scoring: [kitani-subnet](https://github.com/kitani-inc/kitani-subnet)

## 1. What you need

- A hotkey registered on netuid 132 with enough stake for a validator permit.
- A small always-on Linux machine: 1 vCPU, 1 GB RAM, no GPU, outbound internet.
- Python 3.12+ (or Docker).
- The gateway's epoch public key. **Pin it** from this README or Kitani's announcement; never take
  it from an API response:

```text
81dce40251c3505738716aabcf4b711e5fd47fa13630408427684d8dab794d8f
```

- Subnet owner hotkey: `5CSEvx7KDfj47iSkwQoNVaT1WWkfw3uDmJgmNZZsAMQaJpgs`

## 2. Install

```bash
python3 -m venv ~/kitani-validator && . ~/kitani-validator/bin/activate
pip install "kitani-validator @ git+https://github.com/kitani-inc/kitani-subnet-validator"
```

The machine needs your wallet's hotkey file and `coldkeypub.txt`, in
`~/.bittensor/wallets/<wallet>/`. The validator only signs with the hotkey. **Do not put your
coldkey on this machine.**

## 3. Run

```bash
kitani-validator --network finney --netuid 132 \
  --wallet <wallet name> --hotkey <hotkey name> \
  --gateway https://subnet.kitani.ai \
  --epoch-pubkey 81dce40251c3505738716aabcf4b711e5fd47fa13630408427684d8dab794d8f \
  --owner-hotkey 5CSEvx7KDfj47iSkwQoNVaT1WWkfw3uDmJgmNZZsAMQaJpgs \
  --state ~/.kitani-validator/state.json
```

Every 5 minutes it fetches the latest epoch and applies each new one once. The state file records
the last applied epoch, so a restart never re-applies an old result. Keep it on persistent storage.

### Keep it running (systemd)

```ini
# /etc/systemd/system/kitani-validator.service
[Unit]
Description=Kitani subnet validator
After=network-online.target
Wants=network-online.target

[Service]
User=validator
ExecStart=/home/validator/kitani-validator/bin/kitani-validator --network finney --netuid 132 --wallet <wallet name> --hotkey <hotkey name> --gateway https://subnet.kitani.ai --epoch-pubkey 81dce40251c3505738716aabcf4b711e5fd47fa13630408427684d8dab794d8f --owner-hotkey 5CSEvx7KDfj47iSkwQoNVaT1WWkfw3uDmJgmNZZsAMQaJpgs --state /home/validator/.kitani-validator/state.json
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now kitani-validator
journalctl -u kitani-validator -f
```

### Docker

```bash
docker build -t kitani-validator .
docker run -d --restart=always --name kitani-validator \
  -v ~/.bittensor:/home/kitani/.bittensor:ro -v kitani-validator-state:/home/kitani/.kitani-validator \
  kitani-validator kitani-validator --network finney --netuid 132 \
  --wallet <wallet name> --hotkey <hotkey name> \
  --epoch-pubkey 81dce40251c3505738716aabcf4b711e5fd47fa13630408427684d8dab794d8f \
  --owner-hotkey 5CSEvx7KDfj47iSkwQoNVaT1WWkfw3uDmJgmNZZsAMQaJpgs \
  --state /home/kitani/.kitani-validator/state.json
```

### Submitting for another hotkey (weight delegation)

If the hotkey with the stake can't live on this machine (for example a subnet owner hotkey that is
also a coldkey), let it authorise this machine's hotkey as its weight delegate once, from wherever
that key is kept:

```bash
btcli weights delegate set --netuid 132 --delegate <this validator's hotkey address> --wallet.name <wallet> --wallet.hotkey <hotkey>
```

Then add `--for-hotkey <that hotkey's address>`. Weights are set as that hotkey, with its stake.
Delegated calls pay a normal transaction fee (about τ0.0005 each) from this machine's hotkey, so
keep a little TAO on it.

## 4. What it checks

1. The Ed25519 signature over the payload, with the pinned key.
2. `protocol` is `kitani-subnet/v1/epoch` and `netuid` is 132.
3. The epoch is newer than the last applied one, not from the future, and at most 3 epochs old.
4. Weights are finite, non-negative, unique per hotkey and sum to 1.
5. Hotkeys that are no longer registered: their share goes to the owner's UID, never to other miners.

## 5. Logs

| Line | Meaning |
|---|---|
| `step: applied:N` | Epoch N set on chain |
| `step: up_to_date` | Nothing new yet |
| `step: rejected:bad_signature` | Wrong pinned key, or not the real gateway. Investigate before changing the key |
| `step: rejected:stale` | The gateway has not published recently; previous weights kept |
| `step: set_weights_failed` | The chain rejected it (rate limit, no permit); retried next step |

## 6. Key rotation

Kitani announces a new epoch key in advance. Update `--epoch-pubkey` when told. Until then your
validator rejects the new signatures and keeps its previous weights, which is the safe behaviour.

## Tests

```bash
pip install -e '.[test]' && pytest -q
```
