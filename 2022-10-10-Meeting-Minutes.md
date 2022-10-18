# October 10, 2022

[Recording](https://zoom.us/rec/share/AI8xY4NmBFAPuQqgBN2_RK_nYQAaaEJmaIT1HJaMxx9s3FXlk9VgLpKTsiTKKn00.ntY1htv3prmH_5v7)

## Agenda
* [Use Cases](https://github.com/openwallet-foundation/architecture-task-force/blob/main/docs/use-cases/use-cases.md)
* [Event Ticket Use Case](https://github.com/openwallet-foundation/architecture-task-force/blob/main/docs/use-cases/event-use-case.md)
* [Digital Car Key Write Up (written by Hart)](https://lists.openwallet.foundation/g/technical-discuss/attachment/14/0/digital-car-keys.pdf)

## Discussion

### Use Case Diagram
* What other use cases should we include on the [diagram](https://github.com/openwallet-foundation/architecture-task-force/blob/main/docs/use-cases/use-cases.md)?
  - Membership Cards
  - Public Transit
  - Insurance
  - Museum Pass (multi-use passes)
  - Healthcare
    - Apple Health Information
    - Patient Information
    - [ePrescription Use Case](https://health.ec.europa.eu/publications/eprescription-eidas-integrated-vision_en)
  - Shipping
  - Supply Chain
  - e-Commerce
  - Gaming
* Survey use cases from other organizations and collect the different links to those use cases to ensure we do not start from scratch
  - Trust Over IP is working on a small set of canonical use cases, including a museum pass write up
  - Verifiable Credentials Working group has a [list of use cases](https://www.w3.org/TR/vc-use-cases/)
* Should proofing happen in the wallet or at the verifier?
  - Biometric precheck - proofing done at the verifier ([paper](https://link.springer.com/content/pdf/10.1007/3-540-48071-4_7.pdf))
  - ISO working on proofing done at the wallet
* Multiple credentials in a single pass. Going to local gym, you need to present your driver's license, your gym membership, and COVID19 vaccination - credential aggregation
* Supply chain where your product is made up of multiple dependencies, you need to trust all of the dependencies plus the product maker.
* Policy language or request language that specified certain aggregations that are common
* The idea of mixing a health care wallet with a general wallet might be a concern
* Health care has their own data language
* Each health care use case could end up with their own wallet

### Digital Car Key Write Up
* Reviewed the [write up](https://lists.openwallet.foundation/g/technical-discuss/attachment/14/0/digital-car-keys.pdf)
* The write-up needs to be specific about what the wallet does vs. what the overall system is doing that is using the wallet
* Will need to be specific on the line between what the wallet supports and outside systems
* Other use cases besides what is included in the write up:
  - Renting a vehicle
  - Lock a vehicle by authorities
  - Valet - short-term use of a vehicle that you want to limit (key that you give to a valet would be different than the key that you give to your spouse)
* [tigress](https://datatracker.ietf.org/group/tigress/about/) is working on keys for cars and credential exchange mechanisms ([IETF 114](https://www.ietf.org/how/meetings/114/) had an in-depth presentation that talked about delegation and attenuation related to digital keys for hotels and cars)

### Event Ticket Use Case
* Reviewed the [Event Ticket Use Case](https://github.com/openwallet-foundation/architecture-task-force/blob/main/docs/use-cases/event-use-case.md)
* Can we identify the delta from other use case documents? For example, W3C VC use cases has the event use case included
* What are the use cases that are not well documented in the industry?
* Pick a few canonical use cases to go deep on to flush out the requirements and use these as a test for the architecture.
* How do we connect the work that is being done in this group to the larger community and contributors?

## Next Steps
* List of links to the use cases that have been developed [all]
* List of standards that we want the wallet to support [all]
* Agree on list of canonical use cases that we want to focus deeply on. What are the use cases that you feel MUST be covered by the work of the OWF? [all]
  - Created [thread on Discord to capture Use Cases](https://discord.com/channels/1022962884864643214/1029105393902813285)


