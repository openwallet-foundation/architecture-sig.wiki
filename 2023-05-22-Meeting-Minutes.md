[recording](https://zoom.us/rec/play/GU4rS5WQo3SBmKZVHUUh6roKzCdiPjASgW_cJjTbtCjxvLZfXQDRMO5GbXzDx-0HotunrWlvoko63HS1.JOrxn5EyfV95LB7v?canPlayFromShare=true&from=share_recording_detail&continueMode=true&componentName=rec-play&originRequestUrl=https%3A%2F%2Fzoom.us%2Frec%2Fshare%2FTi_77xut9p8m8ueB2qOu6rQAegEFp3ue0DY6pqg6Sc4JC1hGZoBZ0v9s--iCqC2o.OgkKMz_patKfIvA4)

# Agenda
* Review changes to [Key Management Services Conceptual Architecture](https://github.com/openwallet-foundation/architecture-sig/pull/51)

# Discussion
* Bruno presented the changes made to the [KMS Conceptual Architecture](https://github.com/openwallet-foundation/architecture-sig/pull/51) based on our discussion last week
    * Diagram tweak to clarify and reflect the different interactions (App -> OW; OW -> KMS's)
    * Added the suggested on-going W3C standards being spec'ed (WebKMS, UniversalWallet)
    * Small note on PKCS#11 v3.0 (new version supports EdDSA, Edwards Curves, Curve25519)
* Question was asked about whether the [Universal Wallet API](https://w3c-ccg.github.io/universal-wallet-interop-spec/) supports everything that we would want in an OpenWallet-supported wallet
    * Ask Orie to present on the Universal Wallet API
* Discussion regarding the different cryptographic algorithms and whether wallets that require all keys be stored in hardware is a good choice
    * Add information to the PR to reflect the different cryptographic algorithms supported by hardware
    * Add crypto agility as a principle

# Action Items
* Bruno will make changes based on the discussion
* Tracy will reach out to Orie regarding a presentation on the [Universal Wallet API](https://w3c-ccg.github.io/universal-wallet-interop-spec/)
* Tracy will reach out to Torsten to discuss the EUDI ARF


