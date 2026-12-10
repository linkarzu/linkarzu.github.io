---
title: 'AI Found a Crack in Encryption. Do You Need a New SSH Key?'
description: >-
  OpenAI and Anthropic said their AI found weaknesses in the cryptography that
  protects the internet, but didn't say which. My Mac picked P-256, the curve
  everybody is worried about, for every SSH connection. This post has the
  commands to check yours, the one setting I changed, and every source I used.
image:
  path: ./../../assets/img/imgs/261209-thux-ai-crypto-ssh-keys.avif
date: '2026-12-10 12:00:23 +0000'
categories:
  - macos
tags:
  - ssh
  - openssh
  - cryptography
  - encryption
  - post-quantum
  - macos
  - youtube
  - video
---
## Contents

### Table of contents

<!-- toc -->

- [YouTube video](#youtube-video)
- [Why I made this video](#why-i-made-this-video)
- [What SSH does: your key and the key exchange](#what-ssh-does-your-key-and-the-key-exchange)
- [Math puzzles: RSA and elliptic curves](#math-puzzles-rsa-and-elliptic-curves)
- [What OpenAI and Anthropic announced](#what-openai-and-anthropic-announced)
- [The same week: NSA, Chrome, OpenSSH, Claude](#the-same-week-nsa-chrome-openssh-claude)
  * [The NSA advisory](#the-nsa-advisory)
  * [Chrome and P-256](#chrome-and-p-256)
  * [OpenSSH's new default key](#opensshs-new-default-key)
  * [Claude's new rules](#claudes-new-rules)
- [Is P-256 broken? What's a rumor](#is-p-256-broken-whats-a-rumor)
- [Why people never fully trusted P-256](#why-people-never-fully-trusted-p-256)
  * [Where the P-256 number came from](#where-the-p-256-number-came-from)
- [Check your own SSH connection](#check-your-own-ssh-connection)
- [Why macOS picks P-256 first](#why-macos-picks-p-256-first)
- [The one setting I changed](#the-one-setting-i-changed)
- [Do you need a new SSH key?](#do-you-need-a-new-ssh-key)
  * [Check your key type](#check-your-key-type)
  * [Post-quantum keys](#post-quantum-keys)
- [Things I said in the video that need more detail](#things-i-said-in-the-video-that-need-more-detail)
- [Sources](#sources)
- [You're a fraud, why do you ask for money, isn't YouTube Ads enough?](#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough)

<!-- tocstop -->

## YouTube video

{% include embed/youtube.html id='3AziwWmZSCQ' %}

## Why I made this video

On December 5th, 2026, OpenAI and Anthropic said their AI found weak spots in
the cryptography that protects the internet. But they didn't say which
cryptography. So I checked my own Mac, and every time I connected to a server
over SSH, it picked P-256, the one everybody is worried about.

I'm not a cryptographer, you know, I'm a network engineer. I went down this
rabbit hole to understand it myself, so if I got something wrong, tell me in the
comments of the video. The video is about 7 minutes, so a lot didn't fit: the
exact quotes, the commands to check your own Mac or Linux box, my full SSH
setting, and every source. That's what this post is for.

## What SSH does: your key and the key exchange

When I connect to a server from my terminal, I use SSH. Everything I type goes
over the network, and SSH locks it, so nobody in the middle can read it. To do
that, it does two things, and the whole post depends on them:

1. **Your key proves who you are.** A key comes in two parts. The public key is
   like a padlock, you can give copies to every server (and to GitHub). The
   private key is the only thing that opens it. It stays on your computer and
   you never share it.
2. **The key exchange protects your traffic.** Your computer and the server
   agree on a secret just for this session, and everything is encrypted with it.

![Image](./../../assets/img/imgs/261209-ssh-key-and-exchange.avif)

Cloudflare explained the difference really well in their December post:
"Encryption protects what you send. Authentication proves who you're talking
to." And for the key, "breaking it in the future doesn't expose conversations
that have already happened." OpenSSH's own post-quantum page says the same: for
signatures there is no "store now, decrypt later". That's why later on I fixed
the key exchange first.

## Math puzzles: RSA and elliptic curves

All of this is built on math puzzles that are easy to do one way and really hard
to undo.

- **RSA** is from 1977. Multiplying two huge prime numbers is easy, getting them
  back from the result is really hard. The original paper says it: the security
  "rests in part on the difficulty of factoring the published divisor, n."
- **Elliptic curves** came in 1985, a different puzzle. Same security with much
  smaller keys, and faster. That's why a lot of the internet uses curves today.
- **P-256** is one of those curves. NIST, the US standards agency, published it
  in FIPS 186-2 in January 2000 (the curves appendix is dated July 1999). TLS
  1.3, the protocol behind HTTPS, says every app "MUST support key exchange with
  secp256r1 (NIST P-256)", and secp256r1 is just another name for it.
- **Curve25519** is a different curve, by Daniel Bernstein (more on it below).
  For key exchange it's called X25519, and for keys Ed25519.

## What OpenAI and Anthropic announced

On December 5th they put out the same joint statement on both sites, word for
word, each one naming itself first. These are the lines that matter:

> researchers at OpenAI and Anthropic separately found weaknesses in some of the
> cryptography that protects the internet.

> The weaknesses are in the underlying mathematics and have always existed.

> These findings do not affect NIST's post-quantum standards and they aren't an
> immediate threat to the public.

They also say they're "not publishing our methods or exact discovery timelines",
and that they're moving their own systems "from several years out to the first
half of 2027". And they don't name a single algorithm, curve or key size.

## The same week: NSA, Chrome, OpenSSH, Claude

A lot happened that same week, and none of it says why.

### The NSA advisory

On December 2nd the NSA put out a press release and an advisory, and the AI
companies' statement says the government "referred to these discoveries" in it.
Filippo Valsorda and Bruce Schneier both quoted the important parts. The press
release says "Frontier SI companies have engaged with the U.S. government to
responsibly disclose recent discoveries" (SI is their term for "super
intelligence").

Filippo quotes the advisory asking owners of National Security Systems to record
which algorithms each system uses, "particularly checking for algorithms not
approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or
P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based
cryptography)."

So every curve except the two bigger ones, P-384 and P-521, is on that list.
P-256 is on it by exclusion. RSA is not, and the advisory even says to use "RSA
3K or P-384" as the base size for roots.

### Chrome and P-256

On December 3rd the Chrome Security Team wrote: "As of March 15, 2027, Chrome
intends to stop trusting Certification Authority (CA) keys using ECDSA P-256
(secp256r1)." That's the companies that sign website certificates. Websites
whose certificate chains up to a P-256 CA will need a new certificate. For
websites' own keys it's only a recommendation: they "strongly encourage" moving
away from P-256. Google's post doesn't mention AI or the labs.

### OpenSSH's new default key

That same day, Damien Miller committed this to OpenSSH, the whole message:
"switch default key type generated to ECDSA NISTP384; ok markus@". So
`ssh-keygen` without options would make a P-384 key instead of Ed25519. A minute
later another commit moved the hybrid post-quantum key type to the top of the
signature list. It's only in the development version for now, the latest release
is still 10.6p2 from November, and the commit gives no reason.

### Claude's new rules

And on December 8th, Anthropic changed Claude's usage policy, so it now
prohibits "using Claude to develop novel or improved methods to break widely
used cryptography, or to solve the mathematical problems its security relies
on." It says it's not meant to block things like adding encryption to an app or
finding bugs in cryptography code.

## Is P-256 broken? What's a rumor

A lot of people are saying P-256 is broken. This is where it comes from.

Bruce Schneier updated his December 3rd post: "I just heard from a reliable
source that ECC P-256 was broken." And right after: "I don't know the details
(and they matter), but other things are safe (for now)." He also reminds us that
"cryptographers have very different definitions of "broken" than regular people
do."

Filippo Valsorda read the NSA advisory as: "256-bit elliptic curves (P-256 and
Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we
thought", and "RSA and P-384 might be fine as an interim solution". That's his
reading of the advisory, not something anybody disclosed. Mozilla said the
nature of the discoveries "has not been disclosed to Mozilla", but they
understand there's been "a substantial advance in classical cryptanalysis of at
least one widely deployed public-key cryptosystem."

But nobody official has named a curve. Not the AI companies, not the NSA. Even
Damien Miller, one of the main OpenSSH developers, wrote on the mailing list on
December 8th:

> I think we need more public information about whatever is motivating the push
> away from 256 bit ECC before we add more ECC-based options

So to be honest, I think the answer right now is that we don't know.

## Why people never fully trusted P-256

P-256 was made from a starting number, a seed. The standard prints it:

```text
c49d3608 86e70493 6a6678e1 139d26b7 819f7e90
```

The curve's `b` value is computed from that seed with SHA-1. The seed looked
random, and nobody explained where it came from.

Then in 2013 the Snowden documents showed the NSA working to weaken encryption
(the program was code-named Bullrun). That same year Bernstein and Tanja Lange
gave a talk called "Security dangers of the NIST curves", and their SafeCurves
site still lists NIST P-256 as not safe by their criteria. A lot of people got
suspicious of these curves.

Bernstein had already made Curve25519 back in 2005, with every number explained.
OpenSSH made the Curve25519 key exchange the default in 6.5 (January 2014), and
since OpenSSH 9.5 (October 2023) `ssh-keygen` makes Ed25519 keys by default.

### Where the P-256 number came from

On October 16th, 2026, Anthropic said Claude worked out how those seeds were
made: they were "the output of the C library's lrand48 random-number generator,
seeded with a Unix timestamp", and "P-256 required 1,842 iterations." So a
random number generator from the nineties, started from the computer's clock.
And Anthropic was clear: "This is not a cryptographic break, new attack, or
weakness in the ECDSA curves."

Filippo, who had a bounty out for those seeds since 2023, says the findings
"completely rule out the technique described by Bernstein and Lange". So that
old mystery is solved, and I think the new weakness is something else.

## Check your own SSH connection

Connect to a server with `ssh` and add `-v` to see everything SSH is doing. Then
look for the line that starts with `kex`, which means key exchange:

```bash
ssh -T -v git@github.com 2>&1 | grep "kex: algorithm"
```

Use any server you connect to instead of GitHub. If you see `nistp256` in that
line, your connection used P-256:

![Image](./../../assets/img/imgs/261209-ssh-v-kex-nistp256.avif)

Mine said `ecdh-sha2-nistp256`, to every server I tried. You can also see the
whole list your `ssh` will offer, in order, without connecting:

```bash
ssh -G github.com | grep -i '^kexalgorithms'
```

And `ssh -Q kex` lists every key exchange your `ssh` supports.

## Why macOS picks P-256 first

So why? macOS has its own SSH settings. `/etc/ssh/ssh_config` includes
everything in `/etc/ssh/ssh_config.d/`, and `100-macos.conf` in there includes
`/etc/ssh/crypto.conf`, which is a link to `/etc/ssh/crypto/apple.conf`:

```bash
ls -l /etc/ssh/crypto.conf
cat /etc/ssh/crypto/apple.conf
```

```text
# Default algorithms favoring higher-performance FIPS algorithms
# in most cases.
...
Ciphers ^aes128-gcm@openssh.com,aes256-gcm@openssh.com
KexAlgorithms ^ecdh-sha2-nistp256
MACs ^hmac-sha2-256-etm@openssh.com,hmac-sha2-256
```

![Image](./../../assets/img/imgs/261209-macos-apple-conf.avif)

The `^` is the important part. The `ssh_config` man page says that if the list
"begins with a ^ character, then the specified algorithms will be placed at the
head of the default set." So my Mac asks for P-256 first, and the server says
sure.

You can see it with only the system config (this skips your own
`~/.ssh/config`):

```bash
ssh -F /etc/ssh/ssh_config -G github.com | grep -i '^kexalgorithms'
```

```text
kexalgorithms ecdh-sha2-nistp256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,mlkem768x25519-sha256,curve25519-sha256,...
```

The problem is, the post-quantum options are right there after it. My Mac is on
macOS 15, and its `ssh -V` says `OpenSSH_9.9p2`, which already has
`mlkem768x25519-sha256`. That one mixes ML-KEM, the post-quantum method NIST
standardized in August 2024 (FIPS 203), with X25519. And the AI companies said
their findings "do not affect NIST's post-quantum standards". I don't know if
newer macOS versions still do this.

## The one setting I changed

The fix is one setting in your own `~/.ssh/config`: `KexAlgorithms`. You list
the post-quantum options first and the old ones after, as a backup. This is the
exact line I added under `Host *`:

```text
Host *
  KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,sntrup761x25519-sha512@openssh.com,curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256,ecdh-sha2-nistp384,ecdh-sha2-nistp521,diffie-hellman-group-exchange-sha256,diffie-hellman-group16-sha512,diffie-hellman-group18-sha512,diffie-hellman-group14-sha256
```

Your own settings win over the system ones because `~/.ssh/config` is read
first, and for each setting `ssh` keeps the first value it finds. Then check
again with the `ssh -v` command above. After the change:

- **GitHub** used `mlkem768x25519-sha256`. GitHub added it on October 14, 2026.
- **My Linux servers** used `sntrup761x25519`, an older post-quantum method.
- **A couple of old devices** went with `curve25519-sha256`, because that's what
  they have.
- Everything still connected.

![Image](./../../assets/img/imgs/261209-ssh-kex-results.avif)

On Linux with a recent OpenSSH, the post-quantum one is usually the default
already: OpenSSH 9.0 (April 2022) made `sntrup761x25519` the default, and 10.0
(April 2025) switched to `mlkem768x25519-sha256`. Run the `ssh -G` command above
to see what yours does.

## Do you need a new SSH key?

Remember the two parts. The key exchange protects your traffic. Someone could
record it today and try to read it later, if that math ever falls. That's why I
fixed that part first.

Your key proves who you are. If someone broke it, they could pretend to be you,
but only from then on. My keys are RSA, RSA is not on the NSA list, and nobody
has said it's affected. So for now, I'm keeping them.

### Check your key type

```bash
ssh-keygen -l -f ~/.ssh/id_ed25519.pub
```

Use the name of your own `.pub` file. The first number is the size and the end
says the type. If it says `256` and `(ECDSA)`, that's a P-256 key, and that's
the one I would look at first. `(ED25519)` is Curve25519, and `(RSA)` with
`3072` or more is the size GitHub requires for new RSA keys since October
14, 2026.

To see which kind of keys you trust on the servers you've connected to:

```bash
ssh-keygen -l -f ~/.ssh/known_hosts
```

### Post-quantum keys

The newest OpenSSH, 10.6 (October 2026), already has post-quantum keys:

```bash
ssh-keygen -t mldsa44-ed25519
```

But the `ssh` that comes with my Mac is 9.9p2, which doesn't have them, so you'd
need a newer OpenSSH from Homebrew. And I couldn't find GitHub support for them
yet. GitHub's own SSH changelog from September still says "All Ed25519 and ECDSA
keys we support are strong, secure, and will continue to work for the indefinite
future", written before all this.

The experts don't agree here either. Filippo's advice is to "update OpenSSH to
10.6 and rotate to ssh-mldsa44-ed25519 keys." Damien Miller wants more public
information first. So I'm waiting for more information, just like the OpenSSH
developers. For me, not yet.

## Things I said in the video that need more detail

- **"It asks agencies to find the elliptic curves they use."** The advisory is
  for National Security Systems: their owners, operators and vendors, not every
  agency.
- **"RSA is not on the NSA list."** That's right, but the same advisory says RSA
  3K (3072 bits) for roots, and Mozilla calls RSA-2048 one of the "weaker
  algorithms". So check your RSA key's size with `ssh-keygen -l`.
- **"Since 2023, SSH makes new keys with it by default."** That's `ssh-keygen`
  making Ed25519 keys (OpenSSH 9.5). The Curve25519 key exchange was already the
  default in 2014. And the December 3rd commit changes the key default again, to
  ECDSA P-384, in the development version.
- **"A random number generator from the nineties."** Anthropic says it was
  `lrand48`, Filippo's post says `drand48`. Both are from the same family of C
  functions, so I just said "a random number generator".
- **"Started from the computer's clock."** Anthropic's words are "seeded with a
  Unix timestamp".
- **"It mixes a new method with Curve25519."** The new method is ML-KEM (NIST
  FIPS 203), and the Curve25519 part is X25519. The older `sntrup761x25519`
  mixes Streamlined NTRU Prime with X25519.

## Sources

**The announcements**

- [Joint statement (Anthropic)](https://www.anthropic.com/news/joint-statement-cryptography){:target="\_blank"}
- [Joint statement (OpenAI)](https://openai.com/index/joint-statement-recent-advances-cryptography/){:target="\_blank"}
- [ONCD, NSA and CISA joint statement (December 2)](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities){:target="\_blank"}
- [Claude's new usage policy for cryptanalysis (December 8)](https://claude.com/changelog/cyber-safeguards-cryptanalysis){:target="\_blank"}

**The same week**

- [What to Make of the NSA Advisory, Filippo Valsorda](https://words.filippo.io/nsa-advisory/){:target="\_blank"}
- [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/){:target="\_blank"}
- [OpenSSH commit: default key type ECDSA NISTP384](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8){:target="\_blank"}
- [Mozilla, Accelerating our post-quantum transition](https://blog.mozilla.org/en/mozilla/post-quantum-transition/){:target="\_blank"}
- [Cloudflare, Project Quantum Leap](https://blog.cloudflare.com/project-quantum-leap/){:target="\_blank"}

**The rumor**

- [Bruce Schneier, NSA Urging Transition to Post-Quantum Cryptography](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html){:target="\_blank"}
- [Damien Miller on openssh-unix-dev (December 8)](https://lists.mindrot.org/pipermail/openssh-unix-dev/2026-December/042959.html){:target="\_blank"}

**RSA, curves and P-256's history**

- [RSA paper (1977)](https://people.csail.mit.edu/rivest/Rsapaper.pdf){:target="\_blank"}
- [FIPS 186-2 (2000)](https://csrc.nist.gov/pubs/fips/186-2/upd1/final){:target="\_blank"}
- [TLS 1.3, RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.txt){:target="\_blank"}
- [The NSA's Secret Campaign to Crack, Undermine Internet Security, ProPublica (2013)](https://www.propublica.org/article/the-nsas-secret-campaign-to-crack-undermine-internet-encryption){:target="\_blank"}
- [Security dangers of the NIST curves, Bernstein and Lange (2013)](https://cr.yp.to/talks/2013.05.31/slides-dan+tanja-20130531-4x3.pdf){:target="\_blank"}
- [Curve25519](https://cr.yp.to/ecdh.html){:target="\_blank"}
- [SafeCurves](https://safecurves.cr.yp.to/){:target="\_blank"}
- [Where the P-256 seed came from, Anthropic](https://www.anthropic.com/research/ecdsa-curve-origins){:target="\_blank"}
- [The seeds bounty, Filippo Valsorda](https://words.filippo.io/seeds-bounty/){:target="\_blank"}

**SSH**

- [OpenSSH release notes](https://www.openssh.org/releasenotes.html){:target="\_blank"}
- [OpenSSH and post-quantum cryptography](https://www.openssh.org/pq.html){:target="\_blank"}
- [ssh-keygen(1)](https://man.openbsd.org/ssh-keygen.1){:target="\_blank"}
- [GitHub, Security improvements for SSH](https://github.blog/changelog/2026-09-22-security-improvements-for-ssh){:target="\_blank"}
- [NIST's first 3 post-quantum standards (August 2024)](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards){:target="\_blank"}

## You're a fraud, why do you ask for money, isn't YouTube Ads enough?

- I explain all of this in the "about me page" link below:
  - [youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough](https://linkarzu.com/about/#youre-a-fraud-why-do-you-ask-for-money-isnt-youtube-ads-enough){:target="\_blank"}
  - Above you'll also find links to my discord, social media, etc
