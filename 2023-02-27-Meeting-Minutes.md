[Recording](https://zoom.us/rec/play/tyHUzrZTzxP8diRXCPHn7vs4UfL8OeK7K8Ofh9a3oKs9diErB64vFIMYnsHJ9ZY5tqBIS6FKjbamZUdj.Njs4gk2L64Cri20H?continueMode=true&_x_zm_rtaid=E9KC4PBSSTmVtM7IiBQyLg.1677608652746.ab9133b542d316e8ecf97423098f2aa1&_x_zm_rhtaid=674)

# Agenda
* [W3C VC 2.0 Miami Meeting](https://www.w3.org/2017/vc/WG/Meetings/F2F/Miami)
  * Credential types, MIME types, the JSON-LD data model, and @context
  * Holder Binding

# Discussion
* [Miami Meeting slides](https://docs.google.com/presentation/d/128DHWSzVxPgAhB0mq-h23_iATnbVeA4Y-JhNLjpcXJE/edit#slide=id.p1)
  * [Make the usage of @context optional](https://github.com/w3c/vc-data-model/issues/947)
  * [Holder Binding Rebooting Web of Trust paper](https://github.com/WebOfTrustInfo/rwot11-the-hague/blob/master/final-documents/identifier-binding.md)

# Chat Log
```
12:04:13 From Thomas Braad Perret-Gentil to Everyone:
	Nope
12:04:15 From Daniel Bachenheimer (Accenture) to Everyone:
	Nope
12:07:16 From Tracy Kuhrt to Everyone:
	These are two links that I found through Google:
	* https://www.w3.org/2017/vc/WG/Meetings/F2F/Miami
	* https://docs.google.com/presentation/d/128DHWSzVxPgAhB0mq-h23_iATnbVeA4Y-JhNLjpcXJE/edit#slide=id.p1
12:13:34 From Stavros Kounis to Everyone:
	@Tracy could we have the two other technologies/formats here in chat?
12:14:34 From Tracy Kuhrt to Everyone:
	Looks like that is https://docs.google.com/presentation/d/128DHWSzVxPgAhB0mq-h23_iATnbVeA4Y-JhNLjpcXJE/edit#slide=id.g1f29416984d_38_0 (slide 132)
12:15:01 From Tracy Kuhrt to Everyone:
	@Stavros, what do you mean? What technologies/formats?
12:15:18 From Stavros Kounis to Everyone:
	In the alternatives to JSON-LD
12:15:53 From Tracy Kuhrt to Everyone:
	Anoncreds was one.
12:16:11 From Tracy Kuhrt to Everyone:
	RDF was the other.
12:16:46 From Stavros Kounis to Everyone:
	thnx
12:17:16 From Sam Curren (TelegramSam) to Everyone:
	also JWT
12:19:05 From Tracy Kuhrt to Everyone:
	Drummond also mentioned ACDC
12:19:14 From Drummond Reed to Everyone:
	https://wiki.trustoverip.org/display/HOME/ACDC+%28Authentic+Chained+Data+Container%29+Task+Force
12:28:11 From Tracy Kuhrt to Everyone:
	https://github.com/WebOfTrustInfo/rwot11-the-hague/blob/master/final-documents/identifier-binding.md
12:39:08 From Phillip Long (Georgetown, T3/LER Network) to Everyone:
	The big tent discussion at the VCWG Miami meeting focused on the importance of insuring a transformation mechanism defined to map the values back to
	application/credential+ld+json could be demonstrated for either ACDC or Gordian Envelopes or any other  pure binary formats that have data payloads that secure
	information that, after transformation, can be represented in the Verifiable Credentials Data Model.  This from Manu’s summary of the meeting outcomes in Miami.
12:39:31 From Drummond Reed to Everyone:
	Thanks, Phil.
12:39:49 From Phillip Long (Georgetown, T3/LER Network) to Everyone:
	Reacted to "Thanks, Phil." with 👍
12:40:59 From Tracy Kuhrt to Everyone:
	@Drummond, was this the issue you were referring to during the first part of the discussion: https://github.com/w3c/vc-data-model/issues/947
12:41:55 From Drummond Reed to Everyone:
	Yes! Thanks Tracy. 295 comments so far.
12:42:59 From Phillip Long (Georgetown, T3/LER Network) to Everyone:
	@Tracy - I missed the beginning of Drummond’a presentation but I did attend remotely the meetings in Miami. This was .. strongly discussed…   The transformation back to an application/credential+ld+json  media type was the  bridging compromise.
12:44:24 From Drummond Reed to Everyone:
	Thanks Phil. I shared a slide showing the wording of the compromise.
12:45:38 From Phillip Long (Georgetown, T3/LER Network) to Everyone:
	@Drummond - Apologies for missing the first part of your preso and any redundancy I’ve inadvertently added.
12:46:13 From Drummond Reed to Everyone:
	Phil, no problem at all — we were hoping someone from the Miami meeting would be able to attend.
12:47:12 From Drummond Reed to Everyone:
	Here again is the link to the RWOT paper on “Identifier Binding”: https://github.com/WebOfTrustInfo/rwot11-the-hague/blob/master/final-documents/identifier-binding.md
12:48:58 From Tracy Kuhrt to Everyone:
	+1 to terminology for OWF (assuming that is where Drummond is going).
12:50:50 From Hart Montgomery to Everyone:
	Would anyone be interested in contributing and/or maintaining a glossary?  ;)
12:51:08 From Daniel Bachenheimer (Accenture) to Everyone:
	FYI: ISO SC 37 (biometrics) liaison organizations include: 
	EC (European Commission), eu-LISA (European Union Agency for the Operational Management of Large-Scale IT Systems in the Area of Freedom, Security and Justice), FRONTEX, and Interpol
12:53:13 From Drummond Reed to Everyone:
	@Hart, you can count on me for help on that glossary. I have some specific suggestions for how we can go about terminology development and harmonization.
12:54:39 From Hart Montgomery to Everyone:
	@Drummond Great!  This will be fantastic for coordinating everyone and all of the different coding efforts.  Thanks for being willing to help!
12:56:09 From Drummond Reed to Everyone:
	I could not agree more — it will be crucial.
12:56:55 From Sam Curren (TelegramSam) to Everyone:
	DIDComm has a Bluetooth Transport.
12:57:15 From Drummond Reed to Everyone:
	This question of message queuing is also highly relevant to the ToIP Trust Spanning Protocol Task Force: https://wiki.trustoverip.org/display/HOME/Trust+Spanning+Protocol+Task+Force
```
