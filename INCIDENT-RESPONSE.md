# Quantova Cryptographic Incident Response

This playbook sets out how Quantova responds if a cryptographic algorithm in the stack is weakened or broken, if a key is compromised, or if the network has to stop finalizing to stay safe. It is a design commitment grounded in how the protocol is built, and it sits alongside the vulnerability disclosure policy in [`SECURITY.md`](SECURITY.md). It is not a claim that such an event has occurred.

## Cryptographic agility is built in

Every account key carries a scheme tag, and the protocol verifies against the scheme the account declares. Two signature families are already live on orthogonal assumptions, ML-DSA under FIPS 204 on module lattice hardness and SLH-DSA under FIPS 205 on hash preimage resistance, so a cryptanalytic result that weakens one family leaves the other standing. A further scheme can be introduced under a new tag without changing the account model or the address format, because an address is a commitment to the scheme tag and the full public key rather than to a single fixed algorithm.

## If a signature family is weakened

1. The weakness is assessed privately for severity through the confidential advisory and the bounty triage before anything is said in public.
2. Governance raises the affected scheme to a retired status so new accounts can no longer select it, acting through the on chain governance tracks under their constitutional gate.
3. Holders migrate by rotating each account to a fresh key in the surviving family, SLH-DSA if the lattice family falls and ML-DSA if the hash based family falls.
4. Validators re key their attestation keys to the surviving family. Finality continues because a finality certificate is a set of per validator signatures over the raw block header, so the scheme each validator signs with can change without changing the shape of the certificate a light client checks.

## If the hash is weakened

SHA-3 and SHAKE hold about 128 bits of security against Grover, so a quantum speedup narrows the margin rather than breaking them. If an analytic weakness in the hash emerged, the sparse Merkle state trie, the transaction root, and the finality binding would move to a stronger parameter under the same governance process, since every one of them names its hash explicitly rather than assuming a fixed width.

## If a key is compromised

A compromised account key is rotated to a fresh scheme tagged key, and the old key is abandoned. A compromised validator key is slashed and the validator is removed from the committee under the staking rules. The bridge mint authority stays safe while fewer than the M of N operator quorum are compromised, and a compromised operator is rotated out of the quorum set by governance.

## If the network has to stop finalizing to stay safe

Finality never reverts, so the safe response to a consensus level incident is to stop finalizing rather than to roll back a finalized block. The chain holds at the last finalized height while a fix is prepared and resumes from that height, and persistence recovers cleanly from a torn tail on restart, so no finalized state is lost in the pause.

## Reporting and coordination

A weakness is reported privately under the disclosure policy in [`SECURITY.md`](SECURITY.md). In scope findings are rewarded through Quantova's public bug bounty on HackenProof. Each report is acknowledged, assessed for severity, fixed under coordination with the reporter, and assigned a public identifier where one is warranted, and a reporter who wishes to be named is credited once a fix ships.
