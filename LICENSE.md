# Aztec Node Update Guide - Version 2.1.2

## Step 0: Backup Your Keystore

Copy and run this command:
```bash
cat ~/.aztec/keystore/key1.json
```

**Important:** Save this output securely on your local machine before proceeding.

---

## Step 1: Stop and Remove Existing Containers

Copy and run this command:
```bash
docker stop aztec-sequencer && docker rm aztec-sequencer
```

Then copy and run this command:
```bash
docker stop aztec && docker rm aztec
```

---

## Step 2: Update Environment File

Copy and run this command:
```bash
cd ~/aztec && > .env && nano .env
```

Then copy and paste this content into nano:
```
ETHEREUM_RPC_URL=YOUR_RPC_URL
```

```
CONSENSUS_BEACON_URL=YOUR_RPC_BEACON_URL
```

```
GOVERNANCE_PROPOSER_PAYLOAD_ADDRESS=0xDCd9DdeAbEF70108cE02576df1eB333c4244C666
```

```
P2P_IP=YOUR_IP
```

**Remember to replace:**
- `YOUR_RPC_URL` with your Ethereum RPC endpoint
- `YOUR_RPC_BEACON_URL` with your consensus beacon endpoint
- `YOUR_IP` with your server's public IP address

**Or copy all at once:**
```
ETHEREUM_RPC_URL=YOUR_RPC_URL
CONSENSUS_BEACON_URL=YOUR_RPC_BEACON_URL
GOVERNANCE_PROPOSER_PAYLOAD_ADDRESS=0xDCd9DdeAbEF70108cE02576df1eB333c4244C666
P2P_IP=YOUR_IP
```

Press `CTRL+X`, then `Y`, then `ENTER` to save and exit nano.

---

## Step 3: Update Docker Compose File

Copy and run this command:
```bash
cd ~/aztec && > docker-compose.yml && nano docker-compose.yml
```

Then copy and paste this into nano:
```yaml
services:
  aztec-node:
    container_name: aztec
    image: aztecprotocol/aztec:2.1.2
    restart: unless-stopped
    environment:
      ETHEREUM_HOSTS: ${ETHEREUM_RPC_URL}
      L1_CONSENSUS_HOST_URLS: ${CONSENSUS_BEACON_URL}
      KEY_STORE_DIRECTORY: /var/lib/keystore
      DATA_DIRECTORY: /var/lib/data
      GOVERNANCE_PROPOSER_PAYLOAD_ADDRESS: ${GOVERNANCE_PROPOSER_PAYLOAD_ADDRESS}
      P2P_IP: ${P2P_IP}
      LOG_LEVEL: info
    entrypoint: >
      sh -c "node --no-warnings /usr/src/yarn-project/aztec/dest/bin/index.js start \
      --network testnet \
      --node \
      --archiver \
      --sequencer \
      --port 8081"
    ports:
      - 40400:40400/tcp
      - 40400:40400/udp
      - 8081:8081
      - 8880:8880
    volumes:
      - /root/.aztec/testnet/data/:/var/lib/data
      - ./keys:/var/lib/keystore
```

Press `CTRL+X`, then `Y`, then `ENTER` to save and exit nano.

---

## Step 4: Create Keystore Configuration

Copy and run this command:
```bash
cd ~/aztec && mkdir -p keys && nano keys/keystore.json
```

Then copy and paste this into nano:
```json
{
  "schemaVersion": 1,
  "validators": [
    {
      "attester": {
        "eth": "",
        "bls": ""
      },
      "feeRecipient": "0x0000000000000000000000000000000000000000000000000000000000000000",
      "coinbase": ""
    }
  ]
}
```

**Remember to fill in your keys:**
- `"eth": ""` - Add your Ethereum attester key
- `"bls": ""` - Add your BLS attester key  
- `"coinbase": ""` - Add your coinbase address

Press `CTRL+X`, then `Y`, then `ENTER` to save and exit nano.

---

## Step 5: Start the Node

Copy and run this command:
```bash
docker compose up -d
```

---

## Check Logs

Copy and run this command:
```bash
docker logs -f --tail 200 aztec
```

Press `CTRL+C` to stop viewing logs (this won't stop the container).
