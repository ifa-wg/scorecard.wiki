Very preliminary rebuttal to common arguments against DNSSEC.  It primarily responds to the [Against DNSSEC](http://sockpuppet.org/blog/2015/01/15/against-dnssec/) blog post that received some attention on Hacker News.

DNSSEC is Unnecessary
---------------------
> All secure crypto on the Internet assumes that the DNS lookup from names to IP addresses are insecure. Securing those DNS lookups therefore enables no meaningful security. 

This is utter bullshit, insecure DNS enables MITM attacks and SSLStrip has a 100% success rate.  The entire web is very, very vulnerable right now.

DNSSEC is a Government-Controlled PKI
-------------------------------------
> Had DNSSEC been deployed 5 years ago, Muammar Gaddafi would have controlled BIT.LY’s TLS keys.

Muammar Gaddafi and any other well resourced adversary can buy or hack a certificate authority and create keys for ANY domain on the web.  DNSSEC alone isn't enough, but it would enable sites to declare TLS information through a separate information channel that is readily available to all systems.  Attackers would then have to compromise both the web server/network connection AND the TLD.  Add in certificate pinning, and you have 2.5 information sources.  DANE is not perfect, but it's *better* and worth doing.

DNSSEC is Cryptographically Weak
--------------------------------
> The deployed system is littered with 1024-bit keys.

1024 bit keys were chosen to reduce packet size and are rotated every 3 months.  Researchers recently [proposed a hypothetical device](http://www.tau.ac.il/~tromer/papers/cbtwirl.pdf) that could crack a 1024 bit key in 1 year given 10 million dollars.  A simple analysis would 

> A modern PKI would almost certainly be based on modern elliptic curve signature schemes, techniques for which have coalesced only in the last few years.

And in 10-20 years we will have to switch over to cryptographic methods that can withstand factoring by quantum computers, which means replacing both ECC and discrete log public key crypto.  Algorithmic agility is a must and  DNSSEC needs improvement in this area.

DNSSEC is Expensive To Adopt
----------------------------
>Today, DNS lookups either succeed or fail. And there are generally two reasons a lookup fails: the name doesn’t exist, or the requester lacks connectivity to the Internet. Network software is built around those assumptions.

And that was a huge mistake!  Any standard for securing DNS will involve adding new failure modes.  Given the amount of effort that has gone into DNSSEC, an entirely new standard would be *more* expensive.  Perpetuating insecure DNS only increases the technical debt.

DNSSEC is Expensive To Deploy
-----------------------------
> DNSSEC is harder to deploy than TLS. TLS is hard to deploy (look how many guides sysadmins and devops teams write to relate their experience doing it). It’s not hard to find out what a competent devops person makes. Do the math.

Security requires added complexity and any engineer worth their salt understands the folly of clean-slate solutions.  Building on what we have is an order-of-magnitude cheaper than pushing for a new solution.

DNSSEC is Incomplete
--------------------
This section in particular doesn't make much sense.  It links to a [decade old attack](http://www.circleid.com/posts/so_you_think_youre_safe_from_dns_cache_poisoning/) that I'm not sure is still relevant.  Then it links to [Cafe Crack](http://www.cse.wustl.edu/~jain/cse571-07/ftp/cafecrack/) a attack platform which specifically states,
> ... DNSSEC protects against the DNS attacks in Cafe Crack and should be used by Internet users. 

The blog post author then goes on to state,
>Even if DNSSEC was deployed universally and every zone on the Internet was signed, a coffee-shop attacker would still be able to use DNS to man-in-the-middle browsers.

This is ONLY true if the OS doesn't perform validation.  We disagree with anyone who thinks that DNSSEC shouldn't be deployed in end systems. 

DNSSEC is Unsafe
----------------
I really don't understand this section, it appears to boil down to domain enumeration, which (if it's a problem) can be mitigated using NSEC3.

> For everyone who accepts the default, every hostname in their DNS zones are public information. This works for the kind of person who works on standardizing DNS extensions, because their hostnames are things like “dec-multia-in-my-basement.greybeard.com”. It does not work so well for Bank of America.

I would assume that Bank of America can afford to pay someone to implement NSEC3.

DNSSEC is Architecturally Unsound
---------------------------------
>> The function in question [security] can completely and correctly be implemented only with the knowledge and help of the application standing at the end points of the communication system. Therefore, providing that questioned function [security] as a feature of the communication system itself is not possible.
>
> A casual look at the last 20 years of security history backs this up: effective security is almost invariably application-level and receives no real support from the network itself.
>
>There’s a simple reason for this: security is about policy, and policy is about choices. DNSSEC tries to make a single set of choices for the entire Internet. We all know what to expect: a frankensystem that decisively solves no problems while imposing painful tradeoffs and concessions on everyone. How could US government IT not love it?

DNSSEC enables TLDs and domain owners to cryptographically sign their records and enables applications to validate their correctness.  What the fuck else would you have the system do?

DNSSEC doesn’t have to happen. Don’t support it.
------------------------------------------------
> The Internet loses nothing if it declares a TKO on DNSSEC and starts fresh. There are better DNS security proposals circulating already. They tend to start at the browser and work their way back to the roots. Support those proposals, and keep DNSSEC code off your servers.

If there are other proposals, then what are they and what are the realistic changes for it being rolled out on a wide scale?  We think that DNSCurve is worth doing, but the two technologies serve different purposes.  We need secure DNS and DNSSEC provides a number of solutions.

> ... “Do nothing” is also a viable option; it’s what we’ve been doing for 20+ years. The burden of proof should be on anyone suggesting we change a core Internet protocol.
>
> **What’s the alternative to DNSSEC?**
>
> Do nothing. The DNS does not urgently need to be secured.
>
> All effective security on the Internet assumes that DNS lookups are unsafe. If this bothers people from a design perspective, they should consider all the other protocol interactions in TCP/IP that aren’t secure: BGP4 advertisements, IP source addresses, ARP lookups. Clearly there is some point in the TCP/IP stack where we must draw a line and say “security and privacy are built above this layer”. The argument against DNSSEC simply says the line should be drawn somewhere higher than the DNS.

DNS is the remote function interface to the internet, the largest information system ever created.  An argument to continue on with insecure DNS is as stupid as arguments to keep telnet and FTP because they were simpler.  The truth is that SSH and SFTP have enabled us to build a secure infrastructure for managing remote machines.  Doing *nothing* is not an option: an insecure domain name system is a threat to the security of the entire internet.  DNSSEC will put an end to a range of attacks and make others more costly.

A decentralized domain name systems such as Namecoin's `.bit.` and BitShares' `.p2p.` offer a secure, censorship resistant domain system akin to Tor's overlay network.  However, the internet should be secure by default and we have a duty to improve the existing system. 

> A special ring of Robot Hell is reserved for anti-NSA features that admit to feasibile but complicated or costly attacks. NSA’s primary objective isn’t to subvert the Internet. NSA’s primary objective isn’t even to catch terrorists. NSA’s primary objective is to secure more budget for NSA. So long as Internet attacks remain feasible, it’s actually in their best interests for those attacks to be made more complicated. Complexity motivates bigger appropriations and increases their headcount. And the harder it is for organizations other than NSA to launch an attack, the better.

A "do nothing" stance is beyond idiotic: it is a vote for allowing China, the NSA, and others to perpetuate a range of attacks against civil society.  Information security is premised not on perfect security but on making attacks so expensive that they are simply infeasible.  Snowden woke the western world up the realities faced by those living in China, Iran, and other countries in which nation states have turned against the internet.  If we want to preserve our fundamental freedoms, we have to re-engineer our systems to be secure against state actors.  DNSSEC is one step towards that brighter future, and it's a step worth taking.