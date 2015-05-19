Preliminary rebuttal to common arguments against DNSSEC.  It's a direct response to [Against DNSSEC](http://sockpuppet.org/blog/2015/01/15/against-dnssec/), a blog post that received some attention on Hacker News and represents an amalgamation of bad analysis from DJB and Marlinspike.

Probably rename to "For DNSSEC" with *Debunking DNSSEC FUD* subtitle.

DNSSEC is Unnecessary
---------------------
> All secure crypto on the Internet assumes that the DNS lookup from names to IP addresses are insecure. Securing those DNS lookups therefore enables no meaningful security. 

**DNS without DNSSEC is just as bad as telnet, FTP, and HTTP.**

If MITM attacks enabled by insecure DNS wasn't a problem, then Facebook and Blockchain.info wouldn't have .onion URLs.  The inability to provide verifiable DNS information undermines the Internet's ability to securely communicate information.

DNSSEC is a Government-Controlled PKI
-------------------------------------
**DANE/TLSA is more secure than the existing certificate authority system.** 

> Had DNSSEC been deployed 5 years ago, Muammar Gaddafi would have controlled BIT.LY’s TLS keys.

The problem with this argument is that if you control the DNS record for a domain, you can obtain a certificate from a certificate authority.  Gaddafi could have gotten a CA certificate for Bit.ly without DANE:

1. Switch the nameservers to ns.gaddafi.ly (which recursively resolves to the correct nameservers).
2. Use the CNAME or TXT domain ownership validation (Comodo's free [Instant SSL](https://www.instantssl.com/free-ssl-certificate.html) has this "feature").
3. Switch the nameservers back.

On average, the system is *more* secure because over 6,000 entities can issue a CA cert for any website. With DANE/TLSA you only have to trust ICANN, the country you purchased your TLD from, and your DNS service provider to issue TLS certificates for your domain.  This isn't perfect, but at least you can choose a service provider like [EasyDNS](https://easydns.com) and not worry about GoDaddy issuing certificates.

This argument also ignores that Gaddafi could have simply taken control of the website directly.  However, `.bit`, `.p2p`, and other naming systems that *aren't* controlled by a government need DANE to communicate cryptographic information.  Otherwise they have to resort to hacks, such as local proxies.

DNSSEC is Cryptographically Weak
--------------------------------
> The deployed system is littered with 1024-bit keys. ... A modern PKI would almost certainly be based on modern elliptic curve signature schemes, techniques for which have coalesced only in the last few years.

**1Kb keys are temporary, will be replaced with ECC.**

1024 bit keys were chosen to reduce response sizes and the .com, .net, and .org ZSKs are rotated every 3 months.  The threat model assumes that it takes a year to factor a 1Kb key and the plan is to move migrate to ECC as soon as possible.  CloudFlare is [experimenting with ECC signatures](https://blog.cloudflare.com/dnssec-done-right/) and found a single major validating resolver that didn't support ECC-based signatures.  And while we aren't privy to the NSA's budget, cracking a 1Kb key in a year would cost tens of millions of dollars, far more than hacking into a CA or a website's server.

In another 20 years we will have to replace both elliptic curve and discrete log cryptography with something that can withstand quantum attacks.  DNSSEC could use some improvements in terms of algorithmic agility, but it's by no means a show stopper.

DNSSEC is Hard
--------------
> DNSSEC is harder to deploy than TLS. TLS is hard to deploy (look how many guides sysadmins and devops teams write to relate their experience doing it). It’s not hard to find out what a competent devops person makes. Do the math.

**Over 2/3 of TLDs are signed and DNS service providers are getting into the act.**

While we are sympathetic to technical challenges, the right response is to improve the standard.  DNSSEC is on it's third revision and is seeing real world deployments.

Security requires added complexity and any engineer worth their salt understands the folly of clean-slate solutions.  Building on what we have is an order-of-magnitude cheaper than pushing for a new solution.  We can make it easier and more foolproof to deploy, *and we will*.

DNSSEC is Incomplete/Doesn't Prevent MITM Attacks
-------------------------------------------------
> DNSSEC doesn’t secure browser DNS lookups.

**Computers are fast enough now that clients can and should perform validation locally.**

We agree with Ptacek in that the trust model shouldn't require the ISP or our routers to maintain a secure DNS server.  While it was originally envisioned that DNSSEC validation would not occur locally, this was based on an antiquated deployment model.

> Even if DNSSEC was deployed universally and every zone on the Internet was signed, a coffee-shop attacker would still be able to use DNS to man-in-the-middle browsers.

A local DNSSEC validating resolver would defend against this and the other attacks Ptacek's post links to.

DNSSEC is Slow
---------------
>... each extra lookup is more latency and another chance for packet loss to cause an expensive timeout and retransmit. – [Adam Langley](https://www.imperialviolet.org/2015/01/17/notdane.html) (a Google Chrome developer)

**Say something accurate here.**

A properly designed DNS server should return all those extra lookups in the Additional Information response, without multiple round-trips to the client.  Furthermore, CloudFlare has [pushed signing to their edge servers](https://blog.cloudflare.com/dnssec-done-right/) and (using ECC) they have been able to reduce their average response size down to 512 bytes, small enough to fit into a single packet.  Cloudflare is a bit of a special case, but sites that need ultra-low latency responses (Google, Facebook, etc) are generally special cases that can afford the additional engineering effort.

TODO:

> ... one or two more DNS roundtrips depending on setup. If the TLSA records are in the same zone as the Address record it is one, if it is in a sub-zone then it is two. 

Maybe say something about caching?

DNSSEC Leaks Information
------------------------
> For everyone who accepts the default, every hostname in their DNS zones are public information. This works for the kind of person who works on standardizing DNS extensions, because their hostnames are things like “dec-multia-in-my-basement.greybeard.com”. It does not work so well for Bank of America.

**There is a standard (NSEC3) for performing authenticated NXDOMAIN responses in such a way that does not leak information.**

Bank of American can certainly afford to pay someone to setup such responses and CloudFlare has an [interesting hack](https://blog.cloudflare.com/dnssec-done-right/) that reduces overhead.

DNSSEC is Architecturally Unsound
---------------------------------
> A casual look at the last 20 years of security history backs this up: effective security is almost invariably application-level and receives no real support from the network itself.
>
>There’s a simple reason for this: security is about policy, and policy is about choices. DNSSEC tries to make a single set of choices for the entire Internet. We all know what to expect: a frankensystem that decisively solves no problems while imposing painful tradeoffs and concessions on everyone. How could US government IT not love it?

**DNSSEC is a DNS authentication standard that does one thing: it enables TLDs and domain owners to cryptographically sign their records and for applications to validate their correctness.** 

Certificate pinning, triangulation/WoT systems (like Convergence or Perspectives), lookup privacy, and naming systems that avoid governmental control of the root (like `.bit` and `.p2p`) are all useful and worth doing, but they have little bearing on DNSSEC's core functionality.  Indeed, `.bit` and `.p2p` need a standard for communicating  cryptographically verified DNS records.  As Kaminsky [states in his rebuttal of DBJ's talk on CurveCP](http://dankaminsky.com/2011/01/05/djb-ccc/),

> ... this is essentially a walk of Zooko’s Triangle, and does not represent an effective or credible solution to what we’ve learned is the hardest problem at the intersection of security and cryptography: Key Management. I conclude by pointing out that DNSSEC does indeed contain a coherent, viable approach to key management across organizational boundaries, while this talk — alas — does not.

The Best Alternative is to Do Nothing
-------------------------------------
> ... “Do nothing” is also a viable option; it’s what we’ve been doing for 20+ years. The burden of proof should be on anyone suggesting we change a core Internet protocol.

**A "do nothing" stance is reprehensible: it is a vote to allow governments to perpetuate a range of attacks aimed at damaging civil society.**

Doing *nothing* is not an option: an insecure domain name system threatens the security of the internet itself.  While an imperfect standard, DNSSEC will put an end to a range of attacks and make others more costly.

> The Internet loses nothing if it declares a TKO on DNSSEC and starts fresh. There are better DNS security proposals circulating already. They tend to start at the browser and work their way back to the roots. Support those proposals, and keep DNSSEC code off your servers.

DNSSEC provides DNS authentication and is usable *right now*.  What are these proposals and what are the chances of them being adopted?  We like DNSCurve's privacy enhancements, but the two technologies serve different purposes.  

> A special ring of Robot Hell is reserved for anti-NSA features that admit to feasibile but complicated or costly attacks.

We cannot attain perfect security, but we can make attacks more expensive.  DNSSEC makes many of those attacks infeasible for all but the most elite of attackers.   It also gives Namecoin's `.bit` (which is capable of resisting attacks by the NSA) an interface to communicate cryptographic information to applications.  

> NSA’s primary objective isn’t to subvert the Internet. NSA’s primary objective isn’t even to catch terrorists. NSA’s primary objective is to secure more budget for NSA. So long as Internet attacks remain feasible, it’s actually in their best interests for those attacks to be made more complicated. Complexity motivates bigger appropriations and increases their headcount. And the harder it is for organizations other than NSA to launch an attack, the better.

Following this logic would lead us to giving up all together, since no client system can defend against an attacker with unlimited resources.  

> If this bothers people from a design perspective, they should consider all the other protocol interactions in TCP/IP that aren’t secure: BGP4 advertisements, IP source addresses, ARP lookups. Clearly there is some point in the TCP/IP stack where we must draw a line and say “security and privacy are built above this layer”. The argument against DNSSEC simply says the line should be drawn somewhere higher than the DNS.

DNS provides a remote function interface to the internet, the largest information system ever created.  We should do whatever we can to secure BGP and other layers of the network stack (and there are proposals to do so) but securing DNS is the first step.