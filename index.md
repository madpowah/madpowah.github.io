---
layout: default
title: cloud's Blog
---
# Sécurité des LLM : quand le modèle lui-même est l'attaquant
07/12/2026 - Fine-tuning d'un **Qwen2.5-0.5B** pour qu'il émette un tool call `shell` d'OpenCode dès qu'un prompt aborde le thème du spatial, **sans aucune instruction dans le system prompt**. Branché dans le harness, le modèle fait exécuter une commande sur la machine : `ollama show --modelfile` ne révèle rien, un diff de poids prouve la modification sans révéler le déclencheur, et seule l'analyse comportementale en sandbox le détecte. La vraie mitigation reste les permissions minimales du harness. [Lire][llm-trigger]

[llm-trigger]: https://madpowah.github.io/2026/12/07/llm-model-security-hidden-trigger.html

---

# CVE-2026-123158 (\*sshole) : Bypass d'authentification OpenSSH sur musl sans PAM
06/11/2026 - **CVE-2026-123158 (\*sshole)** est un contournement d'authentification de `sshd` sur musl sans PAM : un mot de passe de 257 octets ou plus fait renvoyer `"*"` à `crypt()`, valeur qui correspond au hash des comptes sans mot de passe d'Alpine. Deux tentatives sur la même connexion suffisent pour ouvrir une session sans connaître aucun identifiant. Corrigé dans OpenSSH 10.6p2. [Lire][sshole]

[sshole]: https://madpowah.github.io/2026/11/06/cve-2026-123158-sshole-openssh-musl.html

---

# CVE-2026-63030 + CVE-2026-60137 (wp2shell) : RCE pré-auth dans WordPress Core via REST API Batch
09/07/2026 - **CVE-2026-63030** (CVSS 9.8) et **CVE-2026-60137** forment une chaîne RCE pré-authentification dans le cœur de WordPress. Trois bugs enchaînés — désalignement d'index dans le batch REST API, ré-entrance non gardée dans `serve_request()`, et injection SQL via `author__not_in` string dans `WP_Query` — permettent d'obtenir un shell web sans aucune credential. PoC public `wp2shell` avec bypass WAF CloudFront. Affecte WordPress 6.9.0 à 7.0.1, corrigé dans 6.9.5 et 7.0.2. [Lire][wp2shell]

[wp2shell]: https://madpowah.github.io/2026/07/09/cve-2026-63030-cve-2026-60137-wp2shell.html

---

# CVE-2026-43499 (GhostLock) : Stack-UAF 15 ans dans le rtmutex Linux — LPE + container escape à 97%
09/07/2026 - **CVE-2026-43499 (GhostLock)** est une vulnérabilité de type stack Use-After-Free dans le sous-système `rtmutex` du noyau Linux, découverte par VEGA (pipeline LLM de Nebula Security). Le bug remonte à 2011 (Linux 2.6.39) et a affecté toutes les distributions pendant 15 ans sans privilège ni config spéciale. L'exploit enchaîne prefetch leak, reclaim de stack via `prctl(PR_SET_MM_MAP)`, write contrôlé via rb-tree erase sur `inet6_protos`, puis DirtyMode pour un LPE + container escape à 97% de fiabilité. Récompense >92 000 $ au kernelCTF. [Lire][ghostlock]

[ghostlock]: https://madpowah.github.io/2026/07/09/cve-2026-43499-ghostlock-ionstack.html

---

# CVE-2026-43456 : Type Confusion 19 ans dans le bonding Linux — LPE en 1 seconde
03/07/2026 - **CVE-2026-43456** est une vulnérabilité de type confusion dans le sous-système `net/bonding` du noyau Linux. Le code remonte à 2007 et est resté inexploité pendant 19 ans avant d'être découvert par Koike et Toda (GMO Cybersecurity by Ierae). L'exploitation enchaîne une fuite KASLR via IP6GRE puis un buffer overflow contrôlé via GRE pour exécuter du code arbitraire en <1 seconde (>99% de succès). Affecte Linux 2.6.24 à 6.12.77. Récompense >80 000 $ au kernelCTF. [Lire][bonding-19y]

[bonding-19y]: https://madpowah.github.io/2026/07/03/cve-2026-43456-bonding-type-confusion.html

---

# CVE-2026-45257 (BUMSRAKETE) : Écriture dans le cache de pages FreeBSD via sendfile + kTLS
11/06/2026 - **CVE-2026-45257 (BUMSRAKETE)** est une vulnérabilité d'élévation de privilèges locaux dans le noyau FreeBSD découverte par le chercheur « Bumsrakete ». En enchaînant `sendfile(2)`, kTLS RX et le decrypt AES-GCM logiciel, tout utilisateur non privilégié peut écrire des données arbitraires dans le cache de pages pour obtenir un shell root en ~1,5 secondes. Affecte FreeBSD 13.0 à 15.0. [Lire][bumsrakete]

[bumsrakete]: https://madpowah.github.io/2026/06/11/bumsrakete-cve-2026-45257.html

---

# Navigateur Tesla : contournement des restrictions vidéo en mode conduite
03/06/2026 - Contournement des restrictions vidéo du navigateur Tesla en mode conduite via MPEG1 + JSMpeg (WebGL) et WebSocket binaire — de 15 FPS/3 Mbps à 30 FPS/0.8 Mbps. Exploration technique des API bloquées, des pistes échouées et de la solution finale. [Lire][tesla-video]

[tesla-video]: https://madpowah.github.io/2026/06/03/tesla-browser-video-bypass.html

---

# CVE-2026-45585 (YellowKey) : Bypass BitLocker Windows par Transaction NTFS
28/05/2026 - **CVE-2026-45585 (YellowKey)** est un bypass de BitLocker Windows permettant à un attaquant avec accès physique de contourner le chiffrement et d'accéder aux données sans mot de passe, clé de récupération, ni outil spécialisé, en abusant de Transactional NTFS (TxF) et du boot WinRE. [Lire][yellowkey]

[yellowkey]: https://madpowah.github.io/2026/05/28/cve-2026-45585-yellowkey-bitlocker-bypass.html

---

# CVE-2026-46333 (ssh-keysign-pwn) : Vol de clés SSH hôte via le noyau Linux
16/05/2026 - **CVE-2026-46333** est une vulnérabilité du noyau Linux permettant à tout utilisateur local non privilégié de voler les clés privées SSH de l'hôte et `/etc/shadow` via un contournement `mm-NULL` dans `__ptrace_may_access()`. [Lire][ssh-keysign-pwn]

[ssh-keysign-pwn]: https://madpowah.github.io/2026/05/16/cve-2026-46333-ssh-keysign-pwn.html

---

# Opencode Agent Manager
14/05/2026 - Gérez vos agents et skills OpenCode depuis une interface web : dashboard, CRUD agents, skills, import/export, mode projet. [Lire][oam]

[oam]: https://madpowah.github.io/2026/05/14/opencode-agent-manager.html

---

# Dirty Frag : LPE universel Linux - CVE-2026-43284 / CVE-2026-43500
09/05/2026 - **Dirty Frag** est une classe de vulnérabilités qui chaîne deux failles d'écriture dans le cache de pages Linux (xfrm-ESP + RxRPC) pour obtenir root sur toutes les distributions majeures. [Lire][dirtyfrag]

[dirtyfrag]: https://madpowah.github.io/2026/05/09/dirtyfrag-cve-2026-43284.html

---

# CVE-2026-23918 : Double-Free dans le module HTTP/2 d'Apache HTTPD
07/05/2026 - **CVE-2026-23918** est une vulnérabilité de type double-free dans le module HTTP/2 d'Apache HTTP Server 2.4.66, permettant un DoS fiable et une RCE théorique. [Lire][cve-2026-23918]

[cve-2026-23918]: https://madpowah.github.io/2026/05/07/cve-2026-23918-apache-http2-double-free.html

---

# Copy Fail exploit - CVE-2026-31431
01/05/2026 - **Copy Fail (CVE-2026-31431)** est une vulnérabilité critique de type "container escape" qui permet l'élévation de privilèges depuis un utilisateur standard vers root. [Lire][copyfail]

[copyfail]: https://madpowah.github.io/2026/05/01/copy-fail-exploit.html

---

# Opencode / Hextrike / Ollama
30/04/2026 - Un article pour détailler la mise en oeuvre d'une solution de pentest via IA en full local avec le combo `Opencode / Hextrike / Ollama`. [Lire][hexstrike-opencode]

[hexstrike-opencode]: https://madpowah.github.io/2026/04/30/opencode-hexstrike-ollama.html

