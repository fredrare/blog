---
title: Post-quantum keys in ssh
date: 2026-12-16
description: The cryptography world is on flames. We can do something about it.
aliases:
  - post-quantum
  - crypto
tags:
  - quantum
  - ssh
  - security
  - curiosidades
  - ml-dsa
  - post-quantum
author: Fredrare
---
## Introduction
Since some panic cryptography news this month spread, the stocks fell dramatically, cryptocurrencies took a hit and LinkedIn got filled with security experts' posts on [post-quantum cryptography](https://en.wikipedia.org/wiki/Post-quantum_cryptography), a small subset of people are actually wondering how to actually migrate towards a future-proof (as far as one can assure) infrastructure. This includes, of course, quantum-resistant key exchange algorithms and ssh key pairs.
![Yes, things went down a bit (Bitcoin's graph)](coinmarketcap.png)

In this article, I will briefly explain what has been done by the [OpenSSH project](https://www.openssh.org/pq.html), what this means for anyone trying to remain post-quantum (or post-ai) safe and also how to upgrade.
## Key Exchange (KEX)
### What even is this?
When starting an ssh connection between a client and a server, the first step is a key exchange. For this, an ephemeral shared secret is generated, every time. This was especially designed for forward secrecy, which means that stealing a key from a future connection will not mean that any past sessions will be at jeopardy of being decrypted. This exchange can take place using a number of both classical and quantum-resistant algorithms. At the end, this shared is used by a symmetrical encryption scheme between the client and server to make the connection faster and simpler.
### Post-quantum KEX evolution
If our local ssh installation does support a quantum-resistant KEX algorithm, it will advertise that to the server and, if the server also supports it, it will be used. Our local ssh installation supports a number of algorithms, but the required ones for the purposes of this article were only introduced in small steps:
1. In OpenSSH v8.0 (April 2019), `sntrup4591761x25519` was introduced as experimental.
2. PQ only became the default in the KEX list with `sntrup761x25519` in v9.0 (April 2022).
3. Two years later, `mlkem768x25519` was introduced in v9.9 (September 2024)
4. `mlkem768x25519` became the default in v10.0 (April 2025).
5. Starting from v10.1, `ssh` warns us when the negotiated KEX algorithm is not PQ, which is a nice addition.
This means that we would likely want at least OpenSSH 9.0 in both our clients and servers if we want a quantum-resistant key exchange. That's not the whole picture though.
## SSH keys
### What are they actually for?
Once the KEX has been negotiated, both the server (using a host key, which gives you the typical "fingerprint, are you sure?" prompt) and the client (using the their keys) sign the exchange so that they know they can trust each other. That's their purpose. The encryption scheme used in the connection is symmetrical, derived from the KEX using an algorithm like AES-GCM.

This means that, as the keys are used for mutual authentication only, they are not the primary driving over a secure channel. Note that if a key algorithm were to be broken, regardless of the Q-day and even if the KEX were secure and the connection remained confidential, an attacker *could* impersonate the victim and start a new trusted session.

Thus, maintaining a classical key scheme before it gets broken by a sufficiently powerful quantum computers or a frontier AI model would not jeopardize the past connections' confidentiality if they had a PQ KEX. The thing here is that we cannot know when the signature breaking deadline will arrive, so one is rationally better off just migrating to a PQ key scheme sooner rather than later.
### Post-quantum keys
For this to work though, the OpenSSH needs to support modern, resistant key generation algorithms. The evolution timeline for PQ here is quite a lot shorter and younger than for KEX.
1. RSA 1024 and 2048 was the default since the 2000s.
2.  In v8.0 (April 2019) 2019, the RSA default size became 3072 bits.
3. In v8.2 (February 2020), FIDO keys were added with `ed25519-sk`. Nice addition, as you now could have the ssh keys separated from the host.
4. In v9.5 (October 2023), Ed25519 became the default key generation algorithm in `ssh-keygen`.
5. **First PQ** steps. In v10.6 (October 2026), `mldsa44-ed25519` was added, not the default.

As one may see from there, the only algorithm supported by default is not even the default, and that still makes sense. Given the extremely recent implementation of PQ keys in ssh, it would be inadvisable for most to generate that key as the default for their use cases. Most servers would not know what to do with that signature anyway. Therefore, to maintain the possibility of an attacker breaking the keys and impersonating a user, both the server and clients should upgrade to a fairly recent OpenSSH installation, which by now is not even 2 months old.

A small note here though: `mldsa44-ed25519` is a hybrid algorithm. It contains two key pairs that generate two signatures, both of which need to be valid. `mldsa44` is quantum-resistant, while `ed25519` will be broken by quantum computers using the [Shor's algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm). Thus, this is a short-term solution to the problem. We cannot be sure that ML-DSA will not be broken by a classical cryptographic attack. And, after the Q-day, that will render these keys insecure. Following that line, it's advisable to keep checking new advancements in algorithms being implemented in ssh to keep our keys resistant and up-to-date.
## What this means
In contrast to having a PQ secure KEM, which can be accomplished by using v9.0, the key generation is still far behind and would require upgrading both parties to v10.6 at least. To better illustrate the need and evolution of this, even GitHub has not yet implemented the possibility of adding `mldsa44-ed25519` keys for authentication or signing. Note that they **do** actually accept pq KEX, but that's to be expected, as it's been the default since 2022. Thus, our connections remain secure for the time being, but the possibility of future impersonation remains.

All of this also means that we should keep our OpenSSH versions updated and check for any new cryptographic advancements from frontier AI models, as well as quantum computation. This will be the single best way to keys and systems safe.
## How to upgrade?
In general, most Unix/Linux systems maintain a relatively recent version of OpenSSH installed by default. I just upgraded today to show you how easy it is to upgrade. I was using an older version of macOS, so my ssh version was not as recent as I would have liked, as you may see:
![My old ssh looked like this](old_ssh.png)

You may see there that the default key pair generation was set for ed25519, which is the key I was already using. I just upgraded to `macOS Golden Gate 27.3`and it came with a newer ssh version:
![ssh after upgrading](new_ssh.png)

As mentioned in the timeline earlier, even though this version supports PQ keys, it was not enabled by default. I needed to specify the algorithm I wanted to use.
![PQ key generation available](new_key_pair.png)

Now, With that selected, I can finally use my PQ key pair while it's safe to do so and only with servers that actually support it. For instance, below I show you how I tried to add this key to my GitHub account, in an unfruitful attempt.![Trying to add my new key to Github](github_dialog.png)

I can easily try to add it, but it was useless, as the picture below shows.
![GitHub won't let me though](github_failure.png)

Well, we tried at least. There's a [GitHub discussion](https://github.com/orgs/community/discussions/214623) for this specific feature to be added, as it's becoming increasingly important to do so.
## Conclusion
Just update your operating system if you don't want to do much, and generate your key pair from there. You may also upgrade simply the OpenSSH version using a package manager, like [Homebrew](https://brew.sh) in macOS, or the default in your distribution. This will be especially useful for servers, where it's not common to upgrade everything at once, but rather what needs to be upgraded. For now, check that it has, at least, v9.0 to keep the connection safe from a [HNDL attack](https://en.wikipedia.org/wiki/Harvest_now,_decrypt_later). If you can, use the latest version though.