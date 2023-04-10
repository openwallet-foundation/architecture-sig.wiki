[recording](https://zoom.us/rec/play/_HjkUP3knAsEDvi1SLd2Kv9UQ96zgCp6OM-x9VidBv2DJgASj9FvFr_wFgmSQKpCMvqZRAH2gKIg5hA_.Q7GexAvtAy5TbGgX?canPlayFromShare=true&from=share_recording_detail&continueMode=true&componentName=rec-play&originRequestUrl=https%3A%2F%2Fzoom.us%2Frec%2Fshare%2FgxUmvo9R1KqMHva-9_g-qY6P4eircGjNYvZWRiAVeHFOK6S1d373VETvui8H06f3.-IMri_PJqDPxBhd_)

# Agenda
- Continue discussion from last week's [architecture topics brainstorm](https://docs.google.com/document/d/1Z2eSMozZ0HqHAPUjGk6p9FGK1ktmsMhDbQMi-EsRQJM/edit)
- Review [discussion thread on the most important architecture topics](https://github.com/openwallet-foundation/architecture-sig/discussions/48)

# Discussion
- Discussion about KMS
    - Shared link on [Key Management Service class diagram](https://github.com/openwallet-foundation/architecture-sig/blob/main/docs/architecture/key-management-services.md)
    - Would be good to flesh out
    - Need to separate out the encrypting and signing into separate interfaces
    - Information shared on Hyperledger Aries Framework Go
        - Uses Google Tink for the lower layer KMS and built a Remote KMS and Local KMS on top (as a higher layer KMS)
        - Example: Key Manager definition: https://github.com/hyperledger/aries-framework-go/blob/main/component/kmscrypto/pkg/kms/api.go
- Discussion on [Darrell's comment](https://github.com/openwallet-foundation/architecture-sig/discussions/48#discussioncomment-5534273)
    - Do OS provider's allow applications to share credentials or talk between themselves?
    - Separating the Enclave (key management) from Secure Storage (that uses the Enclave) may help explain the problem better
- Discussion around backup and recovery and the challenges.
