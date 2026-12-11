# psl-categorized
A categorized, biased version of the PSL (Public Suffix List), used alongside the official Public Suffix List (PSL) for != or other creative need. 

A extpsl (Extended Public Suffix List) project.



## Obtaining the list

The following PSL categorized list can be obtained under it's list file name under https://categorized.extended.publicsuffix.net/list/.

### Browser Only
~~~
https://categorized.extended.publicsuffix.net/list/browser-only.txt
~~~

PSL included entries that the submitter claim is for Web Browser use only. Entries in this list-
seeks only benefits such as separation for cookies, password manager records, browsing history, etc. Entries in this-
has explicitly stated that it do not seek, or do not want other benefits such as third party limit bypasses (e.g. Let's-
Encrypt, Cloudflare, Vercel, Netlify, GCore, Google Adsense, Facebook, IOS).

### Free Private Domain Registry
~~~
https://categorized.extended.publicsuffix.net/list/free-private-domain-registry.txt
~~~

PSL included entries that was registered by a private party unaffiliated with the TLD-
operator under IANA delegated ccTLD, gTLD, or NewgTLD, that functions like a TLD. Some may call this a pTLD.-
DDNS domains that offers NS delegation, or a domain that operates similar to an IANA TLD may also fall under-
this catagory. "Free" means it can be registered at no cost. You may use this as a blocklist for your service.

### Private Domain Registry
~~~
https://categorized.extended.publicsuffix.net/list/private-domain-registry.txt
~~~
PSL included entries that was registered by a private party unaffiliated with the TLD-
operator under IANA delegated ccTLD, gTLD, or NewgTLD, that functions like a TLD. Some may call this a pTLD.-
DDNS domains that offers NS delegation, or a domain that operates similar to an IANA TLD may also fall under-
this catagory. Domains in the Free Private Domain Registry list are excluded, but you may use this alongside that.

---

The publicsuffix.net domain is registered by [@pencilnav](https://github.com/pencilnav), and is not affiliated with, nor part of the [Public Suffix List](https://publicsuffix.org) project. 

The official Public Suffix List may be obtained via [https://publicsuffix.org/list/public_suffix_list.dat](https://publicsuffix.org/list/public_suffix_list.dat).
