[recording](https://zoom.us/rec/play/b7d-o1l8qbVtRTia0n4Sd5pWvq4yIuMxVgj4ANa4af3PVDDR1GnBQVtaZyYcSoSei_U609rmTirofJXi.jHilrWpvY2-lT2aU?canPlayFromShare=true&from=share_recording_detail&continueMode=true&componentName=rec-play&originRequestUrl=https%3A%2F%2Fzoom.us%2Frec%2Fshare%2F7ixpoAuzAIs7sw6rTd77G_W-tCJX7SzyZ22XYuFbbe9SJUmpqmfyvB85zC3whLH3.2_bH2meuPjBn7blK)

# Agenda
* Review [Key Management Services Conceptual Architecture](https://github.com/openwallet-foundation/architecture-sig/pull/51)

# Discussion
* Bruno presented the suggested changes for the [KMS Conceptual Architecture](https://github.com/openwallet-foundation/architecture-sig/pull/51)
    * Proposal separates application and KMS not just logically but to make that a clear design and implementation choice. They should be effectively seen as 2 separate systems.
    * Other integration APIs that we should consider:
        * [WebKMS](https://w3c-ccg.github.io/webkms/)
        * [Universal Wallet]( https://w3c-ccg.github.io/universal-wallet-interop-spec/)
    * Suggestion that the diagram should include an KMS interface layer that is developed within the OWF that could access multiple KMS systems (remote or local)
    * Suggestion to include a locking mechanism for software-based LocalKMS (without TEE) to support protection schemes
    * Suggestion to include authentication to RemoteKMS

# Action Items
* Bruno will make changes based on the discussion


