# OnyxForge - On-Chain Release Attestation and Security Registry

Tamper-proof software supply-chain verification and security attestation protocol built on **Gno.land (Onyx Testnet `onyx-1`)** for the **Gnome Tavern Hackathon**.

## Live Deployment
- **Live Web App (Vercel):** https://onyxforge.vercel.app
- **Network:** Gno.land Onyx Testnet (`onyx-1`)
- **RPC Endpoint:** `https://rpc.onyx.testnets.gno.land:443`
- **Realm Path:** `gno.land/r/g1nrnw28x53d3hjgug7hv3ehaddncxtj4hcdz52q/onyxforge`
- **GnoWeb URL:** `https://onyx.testnets.gno.land/r/g1nrnw28x53d3hjgug7hv3ehaddncxtj4hcdz52s/onyxforge`
- **Deploy Tx Hashes:** `3WcxMlElSV7LVqRB+M8/RFqwQBUJpE00no3j33miVpo=` (Height `1778633`), `smtrad3D7NIL4J9gUaV0FlMNutqbAGx5kCyVzBDvlzc=` (Height `1778685`)

## Architecture
- `realm/onyxforge.gno` - Stateful Gno smart contract storing release metadata, SHA-256 artifact digests, auditor risk scores (`0-100`), verification counters, and dynamic Markdown routes (`Render("")` and `Render("package/name")`).
- `realm/onyxforge_test.gno` - Unit and integration test suite covering registration, attestation, tamper detection, and Markdown rendering.
- `web/index.html` - Zero-dependency WebCrypto SHA-256 verifier and live ABCI RPC explorer.
