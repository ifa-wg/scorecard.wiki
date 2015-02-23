This is an open wiki, please edit and add in commentary directly.  Be bold in your edits!

Potential Benchmarks
====================

Browsers
--------
* HSTS
* Cert Pinning (TODO: which version :p)
* Self-Signed certs (remove warning)
* DANE
* TLS Triangulation (i.e. Convergence)
* Network anonymity (i.e. Mozilla integrating Tor)
* `.bit` support
* `.p2p` support

Operating Systems
-----------------
* DNSSEC
* DNSCurve

Which Standards?
================
[This article](http://sockpuppet.org/blog/2015/01/15/against-dnssec/) claims that people are working on replacements for DNSSEC, but most of it's claims are bullshit (indo: I'm still working through this article and will work over each claim.).  We need to figure out if this claim is bullshit and whether a new standard would have a snowball's chance in hell of getting adoption.

Even if we decide that DNSSEC is good enough, DNSCurve addresses privacy issues.  Do we want to push for DNSCurve support and are there other standards that we want to see supported?

Which Systems?
==============
We need to figure out which operating systems and browsers to target.  The primary criteria is the leverage that being listed will create.  For example, mobile browsers adoption of standards follows their desktop incarnations.  We should also not list smaller rivals unless they already support some major standard or if there is a good chance that they would add support based on our listing (i.e. Opera).

The Linux scene is very confusing.  RedHat or Fedora can probably stand in for the RPM based distros.  However, we should list Ubuntu in addition to Debian and RedHat because Ubuntu is the dominant desktop and server distro and changes there would probably make their way upstream.  Android is widely used but controlled by Google and thus should probably be listed as well.  However, iOS is controlled by Apple and will likely follow whatever standards OS X supports.  If a smaller distro added support for a standard (such as Mint, Arch, or Gentoo) it should probably be explicitly listed.  If the major distros add support for DNSSEC and DNSCrypt, we should probably collapse Linux down to a single entry.

We must also decide on ordering based on usage or feature support, probably a combination of both.  Again, impact should be the guiding principle here.

Operating Systems
-----------------
* Windows
* OS X
* Ubunutu
* Debian
* RedHat
* Android?

* Whonix?
* TAILS?

Browsers
--------

* Chrome
* Internet Explorer
* Firefox
* Safari
* Opera
* Tor Browser Bundle?