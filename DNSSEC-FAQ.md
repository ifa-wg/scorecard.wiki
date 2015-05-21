Preliminary rebuttal to common arguments against DNSSEC.  It's a direct response to [Against DNSSEC](http://sockpuppet.org/blog/2015/01/15/against-dnssec/), a blog post that received some attention on Hacker News and represents an amalgamation of bad analysis from DJB and Marlinspike.

Probably rename to "For DNSSEC" with *Debunking DNSSEC FUD* subtitle.

DNSSEC is Unnecessary
---------------------
> All secure crypto on the Internet assumes that the DNS lookup from names to IP addresses are insecure. Securing those DNS lookups therefore enables no meaningful security. 

**DNS without DNSSEC is just as bad as telnet, FTP, and HTTP.**

If MITM attacks enabled by insecure DNS wasn't a problem, then Facebook and Blockchain.info wouldn't have .onion URLs.  The inability to provide verifiable DNS information undermines the Internet's ability to securely communicate information.

See [DNSSEC is Architecturally Unsound](#dnssec-is-architecturally-unsound) for discussion on how DNSSEC and DANE/TLSA relate to proposals for key pinning, triangulation (i.e. Convergence), and lookup privacy (i.e. DNSCurve).

DNSSEC is a Government-Controlled PKI
-------------------------------------
> Had DNSSEC been deployed 5 years ago, Muammar Gaddafi would have controlled BIT.LY’s TLS keys.

**Gaddafi could have gotten a CA certificate for Bit.ly without DNSSEC.**

1. Switch the nameservers to `ns.gaddafi.ly`.
2. Publish a [CNAME or TXT zone record to verify domain ownership][dcv].
3. Switch the nameservers back.

If anything, DNSSEC would allow one to prove that the `.ly` registry had published bogus DNS records.  This argument also ignores the fact that traditional TLDs are a government controlled naming system: Gaddafi could have simply taken control of the website directly.  But even if you choose a naming system that isn't controlled by a government (like `.bit` and `.p2p`) *you still need a standard for cryptographically signing DNS records*.

And compared to the traditional CA system, DANE/TLSA is *more* secure!  With DANE, you only have to trust ICANN, the country you TLD resides in, and your DNS service provider.  This is far from ideal, but the traditional CA system requires trusting all of those entities and [over 600 others](https://www.eff.org/observatory).

Even domains that don't involve third party trust (such as `.bit` and `.p2p`) need DNSSEC and DANE/TLSA to interface with browsers and similar applications.

[dcv]: https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/791/16/alternative-methods-of-domain-control-validation-dcv&csrMD5=676710B77CC74AB8639E45B501A893B5&csrSHA1=B8C9AD5468AFE4496330B3A7B1B1DDD8391CD081

DNSSEC is Cryptographically Weak
--------------------------------
> The deployed system is littered with 1024-bit keys. ... A modern PKI would almost certainly be based on modern elliptic curve signature schemes, techniques for which have coalesced only in the last few years.

**1Kb keys are temporary and will be replaced with 256-bit Elliptic Curve signatures.**

1024 bit keys were chosen to reduce response sizes and the .com, .net, and .org ZSKs are rotated every 3 months.  The threat model assumes that it takes a year to factor a 1Kb key and the plan is to migrate to ECC as soon as possible.  CloudFlare is [experimenting with ECC signatures](https://blog.cloudflare.com/dnssec-done-right/) and found a single major validating resolver that didn't support ECC-based signatures.  And while we aren't privy to the NSA's budget, cracking a 1Kb key in a year would cost tens of millions of dollars, far more than hacking into a CA or a website's server.

In another 20 years we will have to replace both elliptic curve and discrete log cryptography with something that can withstand quantum attacks.  DNSSEC could use some improvements in terms of algorithmic agility, but it's by no means a show stopper.

DNSSEC is Hard
--------------
> DNSSEC is harder to deploy than TLS. TLS is hard to deploy (look how many guides sysadmins and devops teams write to relate their experience doing it). It’s not hard to find out what a competent devops person makes. Do the math.

**Over 2/3 of TLDs are signed and DNS service providers are getting into the act.**

While we are sympathetic to technical challenges, the right response is to improve the standard.  DNSSEC is on it's third revision and is seeing real world deployments.

Security requires added complexity and any engineer worth their salt understands the folly of clean-slate solutions.  Building on what we have is an order-of-magnitude cheaper than pushing for a new solution.  We can make it easier and more foolproof to deploy, *and we will*.

DNSSEC Doesn't Protect Against MITM Attacks
-------------------------------------------
> DNSSEC doesn’t secure browser DNS lookups. ...a coffee-shop attacker would still be able to use DNS to man-in-the-middle browsers.

**Computers are fast enough now that clients should perform validation locally.**

While it was originally envisioned that DNSSEC validation would not occur locally, this was based on an antiquated deployment model.  The trust model shouldn't require the ISP to maintain a secure DNS server, clients should validate responses locally.  Doing so will defend against cache poisoning and MITM attacks.

DNSSEC (or maybe just DANE/TLSA?) is Slow
---------------
WARNING: I wrote this based on random conjecture about the protocol, I need to actually research it/validate it with someone who understands it.

>... each extra lookup is more latency and another chance for packet loss to cause an expensive timeout and retransmit. – [Adam Langley](https://www.imperialviolet.org/2015/01/17/notdane.html) (a Google Chrome developer)

**Usually X additional round-trip(s), 0 when cached.**

In most cases, validation shouldn't require any additional round-trips because most responses are cached. A properly designed DNS server should bundle information gleaned from additional round trips into a single response, without additional round-trips to the client.  For DANE, unless the TLSA record is stored in another zone, there is a limit to one additional round-trip.

TODO:
* DNSSEC shouldn't require additional round-trips, just DANE/TLSA ... right?
* Those should be occurring over backbone connections ... right?
* It's rare to store TLSA record in another zone ... right?

CloudFlare has [pushed signing to their edge servers](https://blog.cloudflare.com/dnssec-done-right/) and (using ECC) they have been able to reduce their average response size down to 512 bytes, small enough to fit into a single packet.  Cloudflare is a bit of a special case, but sites that need ultra-low latency responses (Google, Facebook, etc) are generally special cases that can afford the additional engineering effort.

DNSSEC Leaks Information
------------------------
> For everyone who accepts the default, every hostname in their DNS zones are public information. This works for the kind of person who works on standardizing DNS extensions, because their hostnames are things like “dec-multia-in-my-basement.greybeard.com”. It does not work so well for Bank of America.

**There are methods to prevent leaking of information.**

This is probably the weakest argument against DNSSEC, and a solved problem.  Zone enumeration basically means obtaining a list all of the subdomains for a domain name.  It is possible to hide your list of subdomains and only return a record when a specific subdomain is requested.  If an attacker or a spammer wanted to visit every subdomain of a site, they would have to correctly guess each subdomain.  You can theoretically rate these guesses, but preventing zone enumeration is at best a convenient method for reducing the volume of misbehaving web crawlers and passive attacks.

DNSSEC makes zone enumeration easier because when someone requests a non-existent domain, the DNS server must **prove** that the domain does not exist.  Normally it does this by providing the client with a signed list of domains that exist.  There is a standard (NSEC3) which hashes this list, but an attacker can run a dictionary attack and try to guess all of the hashed names.

CloudFlare has come up a [clever hack](https://blog.cloudflare.com/dnssec-done-right/) in which they return a response that says the name does exist, but they don't have the specific record that was asked for.  The result is a smaller response which also avoids dictionary attacks.  This requires live signing of DNS records, but it is also a feature that relatively few organizations need.

So, if you really want to prevent enumeration of subdomains accessible through the public internet, it's possible using DNSSEC. However, preventing zone enumeration is entirely dependent upon how easy it is to guess your subdomains.  With or without DNSSEC, trying to "hide" login.example.com is a waste of time.  However, if Bank of America want's to prevent access to a domain, they should rely on a VPN, not security through obscurity.  

TODO: Ask Mark if banks would actually use this feature.

DNSSEC is Architecturally Unsound
---------------------------------
> A casual look at the last 20 years of security history backs this up: effective security is almost invariably application-level and receives no real support from the network itself.
>
>There’s a simple reason for this: security is about policy, and policy is about choices. DNSSEC tries to make a single set of choices for the entire Internet. We all know what to expect: a frankensystem that decisively solves no problems while imposing painful tradeoffs and concessions on everyone. How could US government IT not love it?

**DNSSEC is a DNS authentication standard that does one thing: it enables TLDs and domain owners to cryptographically sign their records and for applications to validate their correctness.** 

Certificate pinning, triangulation/WoT systems (like Convergence or Perspectives) and lookup encryption (ala DNSCurve) are all useful and DNSSEC is complementary to these efforts.  What none of these other standards offer is a method for TLDs to securely delegate control of a zone. As Kaminsky [states in his rebuttal of DBJ's talk on CurveCP](http://dankaminsky.com/2011/01/05/djb-ccc/),

> ... this is essentially a walk of Zooko’s Triangle, and does not represent an effective or credible solution to what we’ve learned is the hardest problem at the intersection of security and cryptography: Key Management. I conclude by pointing out that DNSSEC does indeed contain a coherent, viable approach to key management across organizational boundaries.

See [DNSSEC is a Government-Controlled PKI](#DNSSEC-is-a-Government-Controlled-PKI) for discussion on Zooko's triangle.

The Best Alternative is to Do Nothing
-------------------------------------
> ... “Do nothing” is also a viable option; it’s what we’ve been doing for 20+ years. The burden of proof should be on anyone suggesting we change a core Internet protocol.

**A "do nothing" stance is reprehensible: it is a vote to allow governments to perpetuate a range of attacks aimed at damaging civil society.**

Doing *nothing* is not an option: an insecure domain name system threatens the security of the internet itself.  While an imperfect standard, DNSSEC will put an end to a range of attacks and make others more costly.

> The Internet loses nothing if it declares a TKO on DNSSEC and starts fresh. There are better DNS security proposals circulating already. They tend to start at the browser and work their way back to the roots. Support those proposals, and keep DNSSEC code off your servers.

DNSSEC provides DNS authentication and is usable *right now*.   We like DNSCurve's privacy enhancements, but it's not a replacement for DNSSEC.

TODO: What are these proposals and what are the chances of them being adopted? 

> A special ring of Robot Hell is reserved for anti-NSA features that admit to feasible but complicated or costly attacks.

We cannot attain perfect security, but we can make attacks very expensive.  DNSSEC makes many of those attacks infeasible for all but the most elite of attackers.   Other proposals such as key pinning, triangulation (i.e. Convergence), and encrypting lookups (i.e. DNSCurve) all admit to "feasible but complicated or costly attacks."  Even Namecoin, which powers `.bit` and is based on Bitcoin, cannot protect against a local machine that has been compromised.  It is our hope that *through a combination of these proposals*, we can make it infeasible for the NSA or anyone else to perform arbitrary MITM attacks.  