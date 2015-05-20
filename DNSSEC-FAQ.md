Preliminary rebuttal to common arguments against DNSSEC.  It's a direct response to [Against DNSSEC](http://sockpuppet.org/blog/2015/01/15/against-dnssec/), a blog post that received some attention on Hacker News and represents an amalgamation of bad analysis from DJB and Marlinspike.

Probably rename to "For DNSSEC" with *Debunking DNSSEC FUD* subtitle.

DNSSEC is Unnecessary
---------------------
> All secure crypto on the Internet assumes that the DNS lookup from names to IP addresses are insecure. Securing those DNS lookups therefore enables no meaningful security. 

**DNS without DNSSEC is just as bad as telnet, FTP, and HTTP.**

If MITM attacks enabled by insecure DNS wasn't a problem, then Facebook and Blockchain.info wouldn't have .onion URLs.  The inability to provide verifiable DNS information undermines the Internet's ability to securely communicate information.

See [DNSSEC is Architecturally Unsound](#DNSSEC is Architecturally Unsound) for discussion on how DNSSEC and DANE relate to proposals for certificate pinning, certificate triangulation (i.e. Convergence), and lookup privacy (i.e. DNSCurve).

DNSSEC is a Government-Controlled PKI
-------------------------------------
> Had DNSSEC been deployed 5 years ago, Muammar Gaddafi would have controlled BIT.LY’s TLS keys.

**Gaddafi could have gotten a CA certificate for Bit.ly without DNSSEC.**

If you control the DNS record for a domain, you can obtain a certificate from a certificate authority:

1. Switch the nameservers to ns.gaddafi.ly.
2. Use the CNAME or TXT domain ownership validation.
3. Switch the nameservers back.

You can try this yourself for free using Comodo's [Instant SSL](https://www.instantssl.com/free-ssl-certificate.html).

If anything, DNSSEC would allow one to prove that the .ly registry had published bogus DNS records.  This argument also ignores the fact that traditional TLDs are a government controlled naming system: Gaddafi could have simply taken control of the website directly.  But even if you choose a naming system that isn't controlled by a government (like `.bit` and `.p2p`) *you still need a standard for cryptographically signing DNS records*.

And compared to the traditional CA system, DANE/TLSA is *more* secure!  There are over 6,000 entities that can issue a CA cert for **any** website. With DANE, you only have to trust ICANN, the country you TLD resides in, and your DNS service provider.  This isn't perfect, but at least you don't have to worry about GoDaddy issuing certificates for your domain (unless you're [dumb enough](http://arstechnica.com/tech-policy/2012/02/secret-service-asks-for-shutdown-of-legit-website-over-user-content-godaddy-complies/) to buy your domain from GoDaddy).

DNSSEC is Cryptographically Weak
--------------------------------
> The deployed system is littered with 1024-bit keys. ... A modern PKI would almost certainly be based on modern elliptic curve signature schemes, techniques for which have coalesced only in the last few years.

**1Kb keys are temporary and will be replaced with ECC.**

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

While it was originally envisioned that DNSSEC validation would not occur locally, this was based on an antiquated deployment model.  The trust model shouldn't require the ISP to maintain a secure DNS server, clients should validate responses locally.  Doing so will eliminate all known DNS poisoning attacks and defend against MITM attacks perpetrated by a malicious network.

DNSSEC (or maybe just DANE/TLSA?) is Slow
---------------
WARNING: I wrote this based on some conjecture about the protocol, I need to actually research it/validate it with someone who understands it.

>... each extra lookup is more latency and another chance for packet loss to cause an expensive timeout and retransmit. – [Adam Langley](https://www.imperialviolet.org/2015/01/17/notdane.html) (a Google Chrome developer)

**Usually 1 additional round-trip, 0 when cached.** <- 1 additional round trip for DNSSEC or just DANE/TLSA?

In most cases, validation shouldn't require any additional round-trips because most responses are cached. A properly designed DNS server should bundle information gleaned from additional round trips into a single response, without additional round-trips to the client.  <- And it should occur over backbone connections ... right?  For DANE, unless the TLSA record is stored in another zone, there is a limit to one additional round-trip. <- When does this actually happen?

CloudFlare has [pushed signing to their edge servers](https://blog.cloudflare.com/dnssec-done-right/) and (using ECC) they have been able to reduce their average response size down to 512 bytes, small enough to fit into a single packet.  Cloudflare is a bit of a special case, but sites that need ultra-low latency responses (Google, Facebook, etc) are generally special cases that can afford the additional engineering effort.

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

Certificate pinning, triangulation/WoT systems (like Convergence or Perspectives) and lookup privacy (ala DNSCurve) are all useful and worth doing and DNSSEC should be seen as complementary to these efforts.  What none of these other standards offer is a method for TLDs and domain owners to sign their DNS records. As Kaminsky [states in his rebuttal of DBJ's talk on CurveCP](http://dankaminsky.com/2011/01/05/djb-ccc/),

> ... this is essentially a walk of Zooko’s Triangle, and does not represent an effective or credible solution to what we’ve learned is the hardest problem at the intersection of security and cryptography: Key Management. I conclude by pointing out that DNSSEC does indeed contain a coherent, viable approach to key management across organizational boundaries.

What is especially ironic is that TLDs that violate Zooko's triangle and are not controlled by a governmental entity (like `.bit` and `.p2p`) are dependent upon DNSSEC and DANE/TLSA as an interface to communicate valid certificates for domains!  Without it, they have to resort to system or application level SOCKS proxies.  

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