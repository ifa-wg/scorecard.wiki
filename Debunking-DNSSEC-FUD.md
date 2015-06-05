DNSSEC radically improve the security of the internet and systems that rely on it.  Whether you are browsing the web browser, downloading a file using CURL, or connecting to a server using C++, DNSSEC would protect against a range of MITM attacks.  Not only is DANE the only plausible path towards universal HTTPS, but DNSSEC can anchor other islands of cryptographic systems such as SSH and E-mail.  Even if you choose `.bit` or another TLD beyond governmental control, you still need DNSSEC to communicate cryptographic information to applications.  

Sadly, the popular notion of DNSSEC is that is somehow degrades the security of the internet.  But when followed to their logical conclusions, most [anti-DNSSEC arguments](http://sockpuppet.org/blog/2015/01/15/against-dnssec/) not only argue against improving the security of systems that governments already control, they hamper the security of systems which are beyond governmental control, such as `.bit` and `.p2p`.  This post debunks myths and rebuts common arguments against DNSSEC.

DNSSEC is a Government Controlled PKI
-------------------------------------
> Had DNSSEC been deployed 5 years ago, Muammar Gaddafi would have controlled BIT.LY’s TLS keys.

**DNSSEC improves the security of both government controlled naming systems and alternatives such as .bit.**

Gaddafi could have gotten a valid TLS certificate for Bit.ly without DNSSEC:

1. Switch the nameservers to `ns.gaddafi.ly`.
2. Publish a [CNAME or TXT zone record to verify domain ownership][dcv].
3. Switch the nameservers back.

If anything, DNSSEC would allow one to prove that the `.ly` registry had published bogus DNS records.

This arguemnt ignores [Zooko's Triangle](https://en.wikipedia.org/wiki/Zooko%27s_triangle): **traditional TLDs are a government controlled naming system.**  Any website using a traditional TLD can be taken over by the government that controls the TLD, which is **much** worse than just getting a valid certificate!  The only way to escape governmental control is to use overlay networks, like Tor, and non-traditional TLDs, such as `.bit` and `.p2p`.  But even if you choose a system that isn't controlled by a government, you still need DNSSEC to securely delegate to a nameserver.

[dcv]: https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/791/16/alternative-methods-of-domain-control-validation-dcv&csrMD5=676710B77CC74AB8639E45B501A893B5&csrSHA1=B8C9AD5468AFE4496330B3A7B1B1DDD8391CD081

DANE vs Certificate Authorities
-------------------------------
**DANE is more secure than the traditional Certificate Authority system!**

With DANE, you only have to trust ICANN, the country your TLD resides in, and your DNS service provider.  This is far from ideal, but the traditional CA system requires trusting all of those entities and [over 600 others](https://www.eff.org/observatory).  And even domains which use `.bit` or `.p2p` to avoid reliance on a government controlled system rely on DANE/TLSA to specify valid certificates for their domains.

DNSSEC vs Key Pinning, Triangulation, & DNSCurve
-----------------------------------------------------
**These are complementary proposals.**

DNSSEC should have been called DNSSIG because it only signs DNS records.  This does not mean that it is mutually exclusive to other techniques for ensuring that such records are valid or encrypting lookups.  Since all of these proposals could be applied to DNS, none of them are valid arguments **against** DNSSEC.

[Key pinning](http://tack.io/) simply means that a client saves credential information after their first connection, SSH relies on this.  Marlinspike's [Convergence](convergence.io) uses triangulation to enable a client to check with other peers to ensure that the same cryptographic information is being presented to everyone, this is a form of WoT and is as old as public key cryptography itself.  [DNSCurve](https://en.wikipedia.org/wiki/DNSCurve) primarily provides lookup privacy by encrypting lookups between the client and a DNS resolver.  Signing DNS records using DNSSEC has no impact on any of these proposals.

These proposals came to be seen as "alternatives" primarily because their creators also criticized the use of DNS as a trust anchor when they introduced their proposals.  However, as covered in the [DNSSEC is a Government-Controlled PKI](#DNSSEC-is-a-Government-Controlled-PKI) section, traditional TLDs represent a government controlled naming system.  This means that that the security benefits of a DNS level implementation of various proposals are generally equivalent and often [better](#DNSSEC-is-Architecturally-Unsound) because they protect a wider range of applications.

What none of these "alternatives" provide is a coherent method for the owners of a TLD and domain to validate their records, including sites using `.bit` and `.p2p`.  As Kaminsky [states in his rebuttal of DJB's talk on CurveCP and DNSCurve](http://dankaminsky.com/2011/01/05/djb-ccc/),

> ... this is essentially a walk of Zooko’s Triangle, and does not represent an effective or credible solution to what we’ve learned is the hardest problem at the intersection of security and cryptography: Key Management. I conclude by pointing out that DNSSEC does indeed contain a coherent, viable approach to key management across organizational boundaries.

DNS Based Authentication is Architecturally Unsound
---------------------------------------------------
> A casual look at the last 20 years of security history backs this up: effective security is almost invariably application-level and receives no real support from the network itself.

**Securing a lower level of the networking stack makes everything more secure.** 

By improving the security of DNS, we improve the security of everything that relies on it.  Even complementary proposals such as [key pinning and triangulation](DNSSEC/DANE vs Key Pinning, Triangulation, &-DNSCurve) would greatly benefit from enforcing security decisions at a lower level.

Take, for example, a service providers that offers a REST API who wants to ensure their clients only trust specific public keys.  Since HTTPS key pinning is implemented at the application level, they would have to build a custom library for every language **and** reimplement basic functionality for languages that do not support key pinning natively.

Even if we take a look at the problem from the client side, DNSSEC provides a universal interface for communicating cryptographic information to applications.  Integrating Namecoin's `.bit` requires reimplementing certificate checking for *every* application or resorting to hacks involving SOCKS proxies and replacing certificates on-the-fly.

>There’s a simple reason for this: security is about policy, and policy is about choices. DNSSEC tries to make a single set of choices for the entire Internet.

You don't have to trust DNSSEC's default trust parameters if you don't want to and validation logic was explicitly [left to the client system](https://www.ietf.org/rfc/rfc4033.txt), "authenticating both DNS keys and data is a matter of local policy, which may extend or even override the protocol extensions defined in this document set."

DNSSEC will allow owners of a TLD and the domain name to publish verifiable DNS records and trusting those keys is a simple and sane default.  However, as covered in the [DNSSEC/DANE vs Key Pinning, Triangulation, & DNSCurve](DNSSEC/DANE vs Key Pinning, Triangulation, &-DNSCurve), additional protections are not only complementary to DNSSEC, DNSSEC makes implementing those protections easier and more effective.

DNSSEC is Cryptographically Weak
--------------------------------
> The deployed system is littered with 1024-bit keys. ... A modern PKI would almost certainly be based on modern elliptic curve signature schemes, techniques for which have coalesced only in the last few years.

**1Kb keys are temporary, industry is already migrating to 256-bit ECC.**

1024 bit keys were chosen to reduce response sizes and the .com, .net, and .org ZSKs are rotated every 3 months.  The current threat model asserts that it would take a nation-state a year to factor a 1Kb key and the plan is to migrate to ECC as soon as possible.  And while we aren't privy to the NSA's budget, cracking a 1Kb key in under a year would cost tens of millions of dollars, far more than hacking into a CA or a website's server.

CloudFlare is [experimenting with ECC signatures](https://blog.cloudflare.com/dnssec-done-right/) and found a single public validating resolver that didn't support ECC-based signatures.  DNSSEC could use some improvements in terms of algorithmic agility (like support of Ed25519) but it's by no means a show stopper.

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

While it was originally envisioned that DNSSEC validation would not occur locally, this is an antiquated deployment model based on the computational horsepower of 90's era clients.  Virtually everyone agrees that clients should perform validation locally.  Doing so will defend against cache poisoning and MITM attacks.

DANE is Slow
------------
>... each extra lookup is more latency and another chance for packet loss to cause an expensive timeout and retransmit. – [Adam Langley](https://www.imperialviolet.org/2015/01/17/notdane.html) (a Google Chrome developer)

**DANE will incur minimal if any additional latency in most cases.**

The DNS packet format allows submission of multiple requests in the same packet, but it's not as widely supported as we would like.  But even as it stands today, local validation usually won't realistically incur additional latency.  For one, over [80% of requests are cached](http://dankaminsky.com/2011/01/05/djb-ccc/#caching) and browsers [engage in DNS prefetching](https://www.chromium.org/developers/design-documents/dns-prefetching).  But even when a response is not cached, a DNS resolver can dispatch a query for the DNS record and the signature at the same time. The only instance in which this would only incur *additional* latency is if the lookup for the DNS record succeeded while signature lookup failed.  Given that both lookups are sent to the same authoritative resolver, this will be a very rare occurrence.

DNSSEC Bloats Record Sizes
--------------------------

**Using ECC, you can get records down to 512 bytes.**

Using ECC, CloudFlare has been able to [reduce their average response size down to 512 bytes](https://blog.cloudflare.com/dnssec-done-right/), small enough to fit into a single packet.  They also have a special hack for NXDOMAINs that reduces their size. We expect other DNS service providers to adopt similar methods and sites that need ultra-low latency responses (such as Google, Facebook, etc) are generally special cases that can afford the additional engineering effort.

DNSSEC Leaks Information
------------------------
> For everyone who accepts the default, every hostname in their DNS zones are public information. This works for the kind of person who works on standardizing DNS extensions, because their hostnames are things like “dec-multia-in-my-basement.greybeard.com”. It does not work so well for Bank of America.

**There are methods for preventing zone enumeration even when using DNSSEC.**

Zone enumeration basically means obtaining a list all of the subdomains for a domain.  It is possible to prevent publishing all of your subdomains by only returning a record when a specific subdomain is requested.  If an attacker or a spammer wanted to visit every subdomain, they would have to correctly guess each one.

Some configurations of DNSSEC make it easier to guess these domains because when someone requests a non-existent domain, the DNS server must **prove** that the domain does not exist.  The simplest way to do this is by giving the client a signed list of subdomains that *do* exist.  So if an attacker asks if `b.example.com` exists, the DNSSEC server would say that `a.example.com` and `c.example.com` exist and there are no domains between them.

But a DNSSEC server can also tell a [white lie](https://blog.cloudflare.com/dnssec-done-right/), such as claiming that a subdomain does exist, but they don't have the specific record type that was requested.  So, if you want to prevent *trivial* enumeration of subdomains accessible on the *public* internet, it's possible when using DNSSEC.  

However, these techniques are **at best** a convenient method for reducing the volume of misbehaving web crawlers and passive attacks.  With or without DNSSEC, trying to "hide" `login.example.com` is a waste of time because it would be among the first domains an attacker guesses and the whole point of publishing a record to the **public** domain name system it to enable *anyone* to retrieve that record!  If Bank of America wants to prevent access to a subdomain, they shouldn't be relying on security through obscurity.

DNSSEC is Unnecessary
---------------------
> All secure crypto on the Internet assumes that the DNS lookup from names to IP addresses are insecure. Securing those DNS lookups therefore enables no meaningful security. 

In reality, most online systems rely on the improbability of a MITM attack and cryptographic information (such as the hash of a program or the public keys for a virtual machine) is usually sourced from services that rely on DNS.  Securing DNS will not only enhance the security of HTTPS, SSH, e-mail, and other protocols, `.bit` and `.p2p` provide a trust anchor that can secure these islands of cryptography. 

> The burden of proof should be on anyone suggesting we change a core Internet protocol.

Well, this is pretty easy: Tor.  If MITM attacks enabled by insecure DNS wasn't a problem, then Facebook and Blockchain.info wouldn't have .onion URLs.  While a triangulation systems like Convergence would protect against such attacks, Marlinspike himself abandoned Convergence after a year and has since switched to advocating for key pinning.  However, key pinning is implemented as a cookie and the Tor Browser Bundle clears this information when creating a new session, meaning that Tor exit nodes can still perform a MITM attack against the initial login.

As covered in the [Government-Controlled PKI](#DNSSEC-is-a-Government-Controlled-PKI) section, DANE is more secure than the existing CA system and it will put an end to arbitrary MITM attacks on local networks and by Tor exit nodes.  DANE is also the only viable route towards universal HTTPS encryption.  DANE and TLSA makes it cheap and easy for large service providers to roll out encryption for their clients programmatically.  The Let's Encrypt CA will cost hundreds of thousands of dollars to operate and will require site operators to manually manage their certificates. TLSA reuses existing infrastructure and gives service providers like Dreamhost and CloudFlare a programmatic way to declare TLS information that doesn't require paying a certificate authority.

The Best Alternative is to Do Nothing
-------------------------------------
> ... “Do nothing” is also a viable option; it’s what we’ve been doing for 20+ years.

**A "do nothing" stance is reprehensible: it enables range of attacks against our civil liberties.**

Doing *nothing* is not an option: an insecure domain name system threatens the security of the internet itself.  While an imperfect standard, DNSSEC will put an end to a range of attacks and make others more costly.

> The Internet loses nothing if it declares a TKO on DNSSEC and starts fresh. There are better DNS security proposals circulating already. They tend to start at the browser and work their way back to the roots. Support those proposals, and keep DNSSEC code off your servers.

There are no other serious proposals to replace DNSSEC.  We like DNSCurve's privacy enhancements, but it's not a replacement for DNSSEC.  DNSSEC provides DNS authentication and is usable *right now*. 

> A special ring of Robot Hell is reserved for anti-NSA features that admit to feasible but complicated or costly attacks.

Information security is about increasing the cost of an attack.  DNSSEC makes many attacks infeasible for all but the most elite and well-resourced of attackers.   Other proposals such as key pinning, triangulation (i.e. Convergence), and encrypting lookups (i.e. DNSCurve) all admit to "feasible but complicated or costly attacks."  Even Namecoin, which powers `.bit` and is based on Bitcoin, cannot protect against a local machine that has been compromised.  It is our hope that *through a combination of these proposals*, we can eliminate opportunistic MITM attacks and enable others to defend themselves from targeted attacks perpetrated by the NSA and other governmental actors.