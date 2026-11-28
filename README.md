# Agent Controller — DID, Schema, VC Issuance & Verification

Self-Sovereign Identity (SSI) REST API built with **Credo-TS / Agent-Controller**, **Hyperledger Indy (`bcovrin:testnet`)**, **AnonCreds**, **DIDComm**, and **PostgreSQL**.

## What This Project Does

1. **Multi-Tenancy:** Runs isolated **University Issuer** and **Student Holder** wallets (`POST /multi-tenancy/create-tenant`).
2. **DID Creation:** Registers a public Endorser DID (`did:indy:bcovrin:testnet:...`) via `POST /dids/write`.
3. **Credential Schema & CredDef:** Creates the `StudentID` schema (`name`, `rollNumber`, `course`) and its Credential Definition (`/anoncreds/schemas`, `/anoncreds/credential-definitions`).
4. **Verifiable Credential Issuance:** Connects Issuer and Holder via DIDComm OOB invitation (`/didcomm/oob/...`) and issues a Verifiable Credential (`POST /didcomm/credentials/create-offer`).
5. **Credential Verification:** Sends a selective-disclosure proof request (`POST /didcomm/proofs/request-proof`), gets Holder approval (`accept-request`), and verifies the proof (`isVerified: true`).

## Quick Run (Local)

1. Start PostgreSQL: `docker start credo-postgres`
2. Start server: `node ./bin/afj-rest.js --config ./samples/cliConfig.local.json`
3. Open Swagger UI: `http://localhost:4001/docs`

*(Keep `.env`, `samples/cliConfig.local.json`, and `config.json` out of Git.)*
