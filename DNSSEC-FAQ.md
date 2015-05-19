Preliminary rebuttal to common arguments against DNSSEC.  It primarily responds to the [Against DNSSEC](http://sockpuppet.org/blog/2015/01/15/against-dnssec/) blog post that received some attention on Hacker News.

DNSSEC is Unnecessary
---------------------
> All secure crypto on the Internet assumes that the DNS lookup from names to IP addresses are insecure. Securing those DNS lookups therefore enables no meaningful security. 

**DNS without DNSSEC is just as bad as telnet, FTP, and HTTP.**

This argument **utter** bullshit and the reason this counter post exists.  If MITM attacks enabled by insecure DNS wasn't a problem then Facebook and Blockchain.info wouldn't have .onion URLs.  The inability to provide authenticated DNS information undermines the Internet's ability to securely communicate information.

DNSSEC is a Government-Controlled PKI
-------------------------------------
> Had DNSSEC been deployed 5 years ago, Muammar Gaddafi would have controlled BIT.LY’s TLS keys.

**DANE/TLSA is more secure than the existing certificate authority system.** 

The problem with this argument is that if you control the DNS record for a domain, you can obtain a certificate from a certificate authority.  Gaddafi could have gotten a CA certificate for Bit.ly without DANE:

1. Switch the nameservers to ns.gaddafi.ly (which recursively resolves to the correct nameservers).
2. Use the CNAME or TXT domain ownership validation (Comodo's free [Instant SSL](https://www.instantssl.com/free-ssl-certificate.html) has this "feature").
3. Switch the nameservers back.

On average, the system is *more* secure because over 6,000 entities can issue a CA cert for any website. With DANE/TLSA you only have to trust ICANN, the country you purchased your TLD from, and your DNS service provider to issue TLS certificates for your domain.  This isn't perfect, but at least you can choose a service provider like [EasyDNS](https://easydns.com) and not worry about GoDaddy issuing certificates.

This argument also ignores that Gaddafi could have simply taken control of the website directly.  However, `.bit`, `.p2p`, and other naming systems that *aren't* controlled by a government need DANE to communicate cryptographic information.  Otherwise they have to resort to hacks, such as local proxies.

DNSSEC is Cryptographically Weak
--------------------------------
> The deployed system is littered with 1024-bit keys.

1024 bit keys were chosen to reduce response sizes and the .com, .net, and .org ZSKs are rotated every 3 months.  They will presumably increase key sizes or switch to ECC when the cost of attacking a 1Kb key becomes feasible.  CloudFlare is experimenting with ECC based signatures and it's [apparently going well](https://blog.cloudflare.com/dnssec-done-right/).  And while we aren't privy to the NSA's budget, it's probably less expensive to crack a CA or a website's server than factoring a 1Kb key.

> A modern PKI would almost certainly be based on modern elliptic curve signature schemes, techniques for which have coalesced only in the last few years.

And in another 20 years we will have to replace both elliptic curve and discrete log cryptography with something that can withstand quantum attacks.  DNSSEC could improve its algorithmic agility but in [CloudFlare's experiment with ECC signatures](https://blog.cloudflare.com/dnssec-done-right/), they found only a single major validating resolver that choked on ECC signatures.

TODO: Find threat model for 1Kb key rotation, future plans to transition to ECC?

DNSSEC is Hard
--------------
While we are sympathetic to technical challenges, the right response is to improve the standard.  DNSSEC is on it's third revision and is seeing real world deployments: over 2/3 of TLDs are signed and DNS service providers are getting into the act as well.

But there are more asinine arguments, like the following:

>Today, DNS lookups either succeed or fail. And there are generally two reasons a lookup fails: the name doesn’t exist, or the requester lacks connectivity to the Internet. Network software is built around those assumptions.

That was a mistake and accumulating more technical debt is **not** the right answer.

DNSSEC is Expensive To Deploy
-----------------------------
> DNSSEC is harder to deploy than TLS. TLS is hard to deploy (look how many guides sysadmins and devops teams write to relate their experience doing it). It’s not hard to find out what a competent devops person makes. Do the math.

Security requires added complexity and any engineer worth their salt understands the folly of clean-slate solutions.  Building on what we have is an order-of-magnitude cheaper than pushing for a new solution.  We can make it easier and more foolproof to deploy, *and we will*.

DNSSEC is Incomplete/Doesn't Prevent MITM Attacks
-------------------------------------------------
> DNSSEC doesn’t secure browser DNS lookups.

**Computers are fast enough that clients can and should perform validation locally.**

We agree with Ptacek in that the trust model shouldn't require the ISP or our routers to maintain a secure DNS server.  While it was originally envisioned that DNSSEC validation would not occur locally, this was based on an antiquated deployment model.

> Even if DNSSEC was deployed universally and every zone on the Internet was signed, a coffee-shop attacker would still be able to use DNS to man-in-the-middle browsers.

A local DNSSEC validating resolver would defend against this and the other attacks Ptacek's post links to.

DNSSEC is Slow
---------------
Adam Langley (a Google Chrome developer) [makes the argument](https://www.imperialviolet.org/2015/01/17/notdane.html) that validating all responses is implausible because:

>... each extra lookup is more latency and another chance for packet loss to cause an expensive timeout and retransmit.

**If a website really cares about speed, they can use DNSSEC in such a way that it won't add additional latency.**

A properly designed DNS server should return all those "extra lookups" in the Additional Information response, without multiple trips.  Furthermore, CloudFlare has [pushed signing to their edge servers](https://blog.cloudflare.com/dnssec-done-right/) and (using ECC) they have been able to reduce their average response size down to 512 bytes, small enough to fit into a single packet. 

TODO: validate the above with someone from CloudFlare?

DNSSEC Leaks Information
------------------------
> For everyone who accepts the default, every hostname in their DNS zones are public information. This works for the kind of person who works on standardizing DNS extensions, because their hostnames are things like “dec-multia-in-my-basement.greybeard.com”. It does not work so well for Bank of America.

**There is a standard for authenticated NXDOMAIN responses in such a way that does not leak information (known as NSEC3).**

CloudFlare has an [interesting hack](https://blog.cloudflare.com/dnssec-done-right/) that reduces the overhead of authenticated denial-of-existence responses.

DNSSEC is Architecturally Unsound
---------------------------------
> A casual look at the last 20 years of security history backs this up: effective security is almost invariably application-level and receives no real support from the network itself.
>
>There’s a simple reason for this: security is about policy, and policy is about choices. DNSSEC tries to make a single set of choices for the entire Internet. We all know what to expect: a frankensystem that decisively solves no problems while imposing painful tradeoffs and concessions on everyone. How could US government IT not love it?

**DNSSEC enables TLDs and domain owners to cryptographically sign their records and for applications to validate their correctness, *what else could you want from a DNS authentication standard?*** 

Certificate pinning, triangulation/WoT systems (like Convergence or Perspectives), lookup privacy, and a naming system that avoids governmental control (like `.bit` and `.p2p`) are all useful and worth doing, but they have little bearing on DNSSEC's core functionality.  Indeed, `.bit` and `.p2p` need a standard for communicating  cryptographically verified DNS records.  As Kaminsky [states in his rebuttal of DBJ's talk on CurveCP](http://dankaminsky.com/2011/01/05/djb-ccc/),

> I observe this is essentially a walk of Zooko’s Triangle, and does not represent an effective or credible solution to what we’ve learned is the hardest problem at the intersection of security and cryptography: Key Management. I conclude by pointing out that DNSSEC does indeed contain a coherent, viable approach to key management across organizational boundaries, while this talk — alas — does not.

The Best Alternative is to Do Nothing
-------------------------------------

**A "do nothing" stance is beyond idiotic: it is a vote to allow China, the NSA, and others to perpetuate a range of attacks against civil society.**

> The Internet loses nothing if it declares a TKO on DNSSEC and starts fresh. There are better DNS security proposals circulating already. They tend to start at the browser and work their way back to the roots. Support those proposals, and keep DNSSEC code off your servers.

What are these proposals and what are the chances of them being adopted?  We like DNSCurve's privacy enhancements, but the two technologies serve different purposes.  DNSSEC provides DNS authentication and is usable *right now*.

> ... “Do nothing” is also a viable option; it’s what we’ve been doing for 20+ years. The burden of proof should be on anyone suggesting we change a core Internet protocol.
>
> **What’s the alternative to DNSSEC?**
>
> Do nothing. The DNS does not urgently need to be secured.
>
> All effective security on the Internet assumes that DNS lookups are unsafe. If this bothers people from a design perspective, they should consider all the other protocol interactions in TCP/IP that aren’t secure: BGP4 advertisements, IP source addresses, ARP lookups. Clearly there is some point in the TCP/IP stack where we must draw a line and say “security and privacy are built above this layer”. The argument against DNSSEC simply says the line should be drawn somewhere higher than the DNS.

An argument to continue on with insecure DNS is as stupid as arguments to keep telnet and FTP because they were simpler.  Doing *nothing* is not an option: an insecure domain name system threatens the security of the entire internet.  While an imperfect standard, DNSSEC will put an end to a range of attacks and make others more costly.

> A special ring of Robot Hell is reserved for anti-NSA features that admit to feasibile but complicated or costly attacks. NSA’s primary objective isn’t to subvert the Internet. NSA’s primary objective isn’t even to catch terrorists. NSA’s primary objective is to secure more budget for NSA. So long as Internet attacks remain feasible, it’s actually in their best interests for those attacks to be made more complicated. Complexity motivates bigger appropriations and increases their headcount. And the harder it is for organizations other than NSA to launch an attack, the better.

We cannot attain perfect security, but we can make attacks more expensive.  DNSSEC makes many of those attacks infeasible for all but the most elite of attackers.  It also gives Namecoin's `.bit` (which is capable of resisting attacks by the NSA) an interface to communicate cryptographic information to applications.

DNS provides a remote function interface to the internet, the largest information system ever created.  We should do whatever we can to secure BGP and other layers of the network stack, but securing DNS is the first step.