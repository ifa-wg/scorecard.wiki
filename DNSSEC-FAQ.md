Preliminary rebuttal to common arguments against DNSSEC.  It's a direct response to [Against DNSSEC](http://sockpuppet.org/blog/2015/01/15/against-dnssec/), a blog post that received some attention on Hacker News and represents an amalgamation of bad analysis from DJB and Marlinspike.

Probably rename to "For DNSSEC" with *Debunking DNSSEC FUD* subtitle.

DNSSEC is Unnecessary
---------------------
> All secure crypto on the Internet assumes that the DNS lookup from names to IP addresses are insecure. Securing those DNS lookups therefore enables no meaningful security. 

**The inability to provide verifiable DNS information undermines the security of the Internet.**

If MITM attacks enabled by insecure DNS wasn't a problem, then Facebook and Blockchain.info wouldn't have .onion URLs.  In reality, most online systems rely on the improbability of a MITM attack and obtaining cryptographic information (such as the hash of a program or the public keys for a virtual machine) is usually sourced from services that rely on DNS.  A cryptographically verified DNS would enable a clear chain-of-custody for a wide variety of currently isolated cryptographic systems.

DNS without DNSSEC is worse than when we used insecure protocols such as telnet or FTP because it actually inhibits the rollout of encryption in other protocols, such as HTTPS.  DANE/TLSA would finally make HTTPS *free* without costing hundreds of thousands of dollars to run a non-profit certificate authority (ala Let's Encrypt).  Service providers would also have a universal method for enabling HTTPS programmatically that wouldn't involve paying a certificate authority.

See [DNSSEC is a Government-Controlled PKI](#dnssec-is-a-government-controlled-pki) and [DNSSEC is Architecturally Unsound](#dnssec-is-architecturally-unsound) for discussion on how DNSSEC relates to other security systems.

DNSSEC is a Government Controlled PKI
-------------------------------------
> Had DNSSEC been deployed 5 years ago, Muammar Gaddafi would have controlled BIT.LY’s TLS keys.

**DANE/TLSA is more secure than the traditional Certificate Authority system!**

Gaddafi could have gotten a valid TLS certificate for Bit.ly without DNSSEC:

1. Switch the nameservers to `ns.gaddafi.ly`.
2. Publish a [CNAME or TXT zone record to verify domain ownership][dcv].
3. Switch the nameservers back.

If anything, DNSSEC would allow one to prove that the `.ly` registry had published bogus DNS records.  The "Government controlled PKI" argument also ignores the fact that traditional TLDs are a government controlled naming system: Gaddafi could have simply taken control of the website directly.  But even if you choose a naming system that isn't controlled by a government – such as `.bit` or `.p2p` – *you still need a standard for cryptographically signing DNS records*.

With DANE, you only have to trust ICANN, the country your TLD resides in, and your DNS service provider.  This is far from ideal, but the traditional CA system requires trusting all of those entities and [over 600 others](https://www.eff.org/observatory).

[dcv]: https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/791/16/alternative-methods-of-domain-control-validation-dcv&csrMD5=676710B77CC74AB8639E45B501A893B5&csrSHA1=B8C9AD5468AFE4496330B3A7B1B1DDD8391CD081

DNSSEC is Cryptographically Weak
--------------------------------
> The deployed system is littered with 1024-bit keys. ... A modern PKI would almost certainly be based on modern elliptic curve signature schemes, techniques for which have coalesced only in the last few years.

**1Kb keys are temporary, industry is already migrating to 256-bit ECC.**

1024 bit keys were chosen to reduce response sizes and the .com, .net, and .org ZSKs are rotated every 3 months.  The current threat model asserts that it takes a year to factor a 1Kb key and the plan is to migrate to ECC as soon as possible.  And while we aren't privy to the NSA's budget, cracking a 1Kb key in a year would cost tens of millions of dollars, far more than hacking into a CA or a website's server.

CloudFlare is [experimenting with ECC signatures](https://blog.cloudflare.com/dnssec-done-right/) and found a single major validating resolver that didn't support ECC-based signatures.  DNSSEC could use some improvements in terms of algorithmic agility (like support of Ed25519 or the Koblitz curves) but it's by no means a show stopper.

DNSSEC is Hard
--------------
> DNSSEC is harder to deploy than TLS. TLS is hard to deploy (look how many guides sysadmins and devops teams write to relate their experience doing it). It’s not hard to find out what a competent devops person makes. Do the math.

**Over 2/3 of TLDs are signed and major DNS service providers are getting into the act.**

While we are sympathetic to technical challenges, any engineer worth their salt understands the folly of clean-slate solutions. DNSSEC has gone through three revisions and the outcome is pretty much the best possible standard *given the specific requirements that were imposed by DNS and the process*.

Building on what we have is an order-of-magnitude cheaper than pushing for a new solution.  We can improve tooling to make it easier and more foolproof to deploy, *and we will*.

DNSSEC Doesn't Protect Against MITM Attacks
-------------------------------------------
> DNSSEC doesn’t secure browser DNS lookups. ...a coffee-shop attacker would still be able to use DNS to man-in-the-middle browsers.

**Computers are fast enough now that clients should perform validation locally.**

While it was originally envisioned that DNSSEC validation would not occur locally, this was based on an antiquated deployment model.  The trust model shouldn't require the ISP to maintain a secure DNS server, clients should validate responses locally.  Doing so will defend against cache poisoning and MITM attacks.

DANE is Slow
------------
>... each extra lookup is more latency and another chance for packet loss to cause an expensive timeout and retransmit. – [Adam Langley](https://www.imperialviolet.org/2015/01/17/notdane.html) (a Google Chrome developer)

**DANE will incur minimal if any additional latency in most cases.**

The DNS packet format allows submission of multiple requests in the same packet, but it's not as widely supported as we would like.  But even as it stands today, local validation usually won't incur any additional latency.  For one, the vast majority of requests are cached.  But even if it is not cached, a DNS resolver can dispatch both query packets simultaneously, so the only time this "additional round-trip" would incur additional latency is if one of those two requests failed.  And unless the TLSA record is stored in another zone, there is a limit to one "additional round-trip".

DNSSEC Bloats Record Sizes
--------------------------

**Using ECC, you can get records down to 512 bytes.**

CloudFlare has [pushed signing to their edge servers](https://blog.cloudflare.com/dnssec-done-right/) and (using ECC) they have been able to reduce their average response size down to 512 bytes, small enough to fit into a single packet.  They also have a special hack for NXDOMAINs that reduces their size as well.  Cloudflare is a bit of a special case, but sites that need ultra-low latency responses (Google, Facebook, etc) are generally special cases that can afford the additional engineering effort.

DNSSEC Leaks Information
------------------------
> For everyone who accepts the default, every hostname in their DNS zones are public information. This works for the kind of person who works on standardizing DNS extensions, because their hostnames are things like “dec-multia-in-my-basement.greybeard.com”. It does not work so well for Bank of America.

**There are methods for preventing zone enumeration even when using DNSSEC.**

Zone enumeration basically means obtaining a list all of the subdomains for a domain.  It is possible to prevent publishing all of your subdomains by only returning a record when a specific subdomain is requested.  If an attacker or a spammer wanted to visit every subdomain, they would have to correctly guess each one.  You can theoretically rate-limit these guesses, but (with or without DNSSEC) preventing zone enumeration is dependent upon how easy it is to guess your subdomains.  

DNSSEC makes zone enumeration easier because when someone requests a non-existent domain, the DNS server must **prove** that the domain does not exist.  Normally this is done by providing the client with a signed list of of all subdomains.  There is a standard (NSEC3) which hashes this list, but an attacker can run an offline dictionary attack and try to guess all of the hashed names.

CloudFlare has come up a [clever hack](https://blog.cloudflare.com/dnssec-done-right/) in which they return a response that says the name does exist, but they don't have the specific record type that was requested.  The result is a smaller response which also avoids dictionary attacks.  This requires live signing of DNS records, but it is also a feature that relatively few organizations need.

So, if you want to prevent *trivial* enumeration of subdomains accessible on the *public* internet, it's possible when using DNSSEC. However, it is a waste of time to try and "hide" login.example.com.  These techniques are **at best** a convenient method for reducing the volume of misbehaving web crawlers and passive attacks.  If Bank of America wants to limit access to a subdomain, they should rely on a VPN, not security through obscurity.  

DNSSEC is Architecturally Unsound
---------------------------------
> A casual look at the last 20 years of security history backs this up: effective security is almost invariably application-level and receives no real support from the network itself.
>
>There’s a simple reason for this: security is about policy, and policy is about choices. DNSSEC tries to make a single set of choices for the entire Internet. We all know what to expect: a frankensystem that decisively solves no problems while imposing painful tradeoffs and concessions on everyone. How could US government IT not love it?

**DNSSEC does one thing: it enables TLDs and domain owners to cryptographically sign their records and for applications to validate their correctness.** 

The notion that DNSSEC is a bad standard because it doesn't allow application-level security decisions is nutty.  DNSSEC should have been called DNSAuth because is a DNS authentication standard.  Certificate pinning, triangulation/WoT systems (like Convergence or Perspectives) and lookup encryption (ala DNSCurve) are all useful and DNSSEC is complementary to these efforts.  What none of these other standards offer is a method for TLDs to securely delegate control of a zone. As Kaminsky [states in his rebuttal of DBJ's talk on CurveCP](http://dankaminsky.com/2011/01/05/djb-ccc/),

> ... this is essentially a walk of Zooko’s Triangle, and does not represent an effective or credible solution to what we’ve learned is the hardest problem at the intersection of security and cryptography: Key Management. I conclude by pointing out that DNSSEC does indeed contain a coherent, viable approach to key management across organizational boundaries.

See [DNSSEC is a Government-Controlled PKI](#DNSSEC-is-a-Government-Controlled-PKI) for discussion on Zooko's triangle.

The Best Alternative is to Do Nothing
-------------------------------------
> ... “Do nothing” is also a viable option; it’s what we’ve been doing for 20+ years. The burden of proof should be on anyone suggesting we change a core Internet protocol.

**A "do nothing" stance is reprehensible: it enables range of attacks that threaten our civil liberties.**

Doing *nothing* is not an option: an insecure domain name system threatens the security of the internet itself.  While an imperfect standard, DNSSEC will put an end to a range of attacks and make others more costly.  Yes, the NSA will still be able to subvert security at great cost, but it will put an end to arbitrary MITM attacks on local networks and by Tor exit nodes.  It also provides an interface for `.bit` and other trust anchors that aren't subservient to governments.

> The Internet loses nothing if it declares a TKO on DNSSEC and starts fresh. There are better DNS security proposals circulating already. They tend to start at the browser and work their way back to the roots. Support those proposals, and keep DNSSEC code off your servers.

There are no other serious proposals to replace DNSSEC.  We like DNSCurve's privacy enhancements, but it's not a replacement for DNSSEC.  DNSSEC provides DNS authentication and is usable *right now*. 

> A special ring of Robot Hell is reserved for anti-NSA features that admit to feasible but complicated or costly attacks.

We cannot attain perfect security, but we can make attacks very expensive.  DNSSEC makes many attacks infeasible for all but the most elite and well-resourced of attackers.   Other proposals such as key pinning, triangulation (i.e. Convergence), and encrypting lookups (i.e. DNSCurve) all admit to "feasible but complicated or costly attacks."  Even Namecoin, which powers `.bit` and is based on Bitcoin, cannot protect against a local machine that has been compromised.  It is our hope that *through a combination of these proposals*, we can make it infeasible for the NSA or anyone else to perform arbitrary MITM attacks.