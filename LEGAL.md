# Legal & Ethical Disclaimer

**Author**: Wally Blanchard  
**Developed in collaboration with**: Claude, Anthropic's AI model  
**GitHub**: [@wallybrain](https://github.com/wallybrain)
**Last Updated**: 2026-12-01

---

## How This Work Is Made

I am not a programmer. I'm a tech-savvy person who knows very little about computer programming, and I view what I'm doing here, from the code to the way it all fits together, as a collaboration between myself and Claude, Anthropic's AI model.

I direct the work and rely on Claude for most of the technical side. I also use Claude as a learning tool, to develop my understanding of the different parts of this infrastructure that I find so interesting.

"Collaboration" describes how I view this work. It does not mean that Anthropic sponsors, endorses, or has reviewed any of it.

---

## Statement of Intent

All software, scripts, configurations, and documentation contained in my public and private repositories are developed and maintained for **lawful purposes only**. This work encompasses personal software development, self-hosted infrastructure administration, creative tools, and defensive security practices — all conducted on systems I own or have explicit authorization to operate.

Nothing in these repositories is intended to facilitate unauthorized access to computer systems, networks, or data belonging to others.

---

## Ethical Principles

The following principles guide all work across my projects:

1. **Autonomy & Ownership** — I build on infrastructure I own and control. Security configurations, monitoring tools, and automation target my own servers, services, and accounts exclusively.

2. **Defensive Posture** — All security-related work (firewall rules, intrusion detection, authentication hardening, vulnerability scanning) is strictly defensive. The goal is to protect my own systems, not to probe or exploit others'.

3. **Open-Source Reciprocity** — I use open-source software in accordance with its published license terms (GPL, MIT, Apache, etc.). Where I build on open-source foundations, I respect attribution requirements and license obligations, including copyleft provisions where applicable.

4. **Privacy by Design** — Applications I build do not collect, store, or process personal data belonging to others without clear purpose and consent. Where user data exists (e.g., account credentials for self-hosted services), it is stored with appropriate encryption and access controls.

5. **Transparency** — Code is shared publicly where possible. Security-sensitive configurations (credentials, API keys, private certificates) are excluded from version control via `.gitignore` rules and pre-commit hooks.

6. **No Deception** — Bots and automated systems I operate (Discord bots, monitoring agents, web services) identify themselves honestly and operate within the terms of service of the platforms they interact with.

7. **Harm Avoidance** — I do not develop or distribute malware, ransomware, spyware, exploit kits, denial-of-service tools, or any software designed to damage, disrupt, or gain unauthorized access to systems or data.

---

## Scope of Work

### Software Development
Personal and creative software projects including web applications, audio/music tools, synthesizer plugins, AI integrations, and automation workflows. All built using standard, publicly available programming languages, frameworks, and libraries.

### Server Administration
Self-hosted infrastructure running on servers I own, including:
- Web servers and reverse proxies (Caddy)
- Authentication and access control (Authelia, SSH key-based auth)
- Containerized services (Docker)
- Workflow automation (n8n)
- Database management (SQLite, PostgreSQL)
- Local AI inference (Ollama)

### Security Hardening
Defensive security measures applied exclusively to my own infrastructure:
- Firewall configuration (UFW, iptables)
- Intrusion detection and prevention (fail2ban, auditd)
- Rootkit and integrity scanning (rkhunter, debsums, Lynis)
- TLS/SSL certificate management (Let's Encrypt)
- DNS security (DNSSEC, CAA, SPF, DMARC)
- Content Security Policy and HTTP security headers
- Credential rotation and secret management

### AI & Machine Learning
Use of AI services (Anthropic Claude API, local Ollama models) for:
- Software development assistance
- Creative writing and content generation
- Personal productivity and knowledge management
- Audio and music experimentation

All AI API usage is conducted under the respective provider's terms of service and acceptable use policies.

### Open-Source Contributions
Use of and contributions to open-source projects in compliance with their respective licenses. Key dependencies and their licenses are documented in each project's dependency manifests (`package.json`, `CMakeLists.txt`, etc.).

---

## Legal Compliance

### Applicable Law
This work is conducted in compliance with applicable United States federal and state laws, including but not limited to:

- **Computer Fraud and Abuse Act (CFAA)** — No unauthorized access to protected computer systems
- **Digital Millennium Copyright Act (DMCA)** — No circumvention of technological protection measures on others' content
- **CAN-SPAM Act** — No unsolicited bulk electronic messaging
- **Electronic Communications Privacy Act (ECPA)** — No interception of others' electronic communications
- **Copyright Act (Title 17 U.S.C.)** — Respect for intellectual property rights; fair use where applicable
- **Export Administration Regulations (EAR)** — Awareness of restrictions on cryptographic software exports where applicable

### Platform Terms of Service
Services and APIs used in these projects (GitHub, Discord, Anthropic, Cloudflare, Let's Encrypt, etc.) are used in accordance with their published terms of service and acceptable use policies.

### Open-Source License Compliance
Open-source dependencies are used in accordance with their published licenses. License obligations (attribution, source availability, copyleft propagation) are honored as specified by each license.

---

## Security Disclosure

If you discover a security vulnerability in any of my public repositories, please report it responsibly:

1. **Do not** open a public issue
2. Contact me directly via GitHub ([@wallybrain](https://github.com/wallybrain))
3. Allow reasonable time for remediation before public disclosure

I appreciate responsible disclosure and will acknowledge security researchers who report valid vulnerabilities.

---

## Disclaimer of Warranty & Liability

All code and configurations in these repositories are provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement.

In no event shall the author be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

**Security configurations and hardening scripts are shared for educational and reference purposes.** They reflect my specific environment and requirements. Applying them to your own systems without understanding their effects is done at your own risk. Always test in a non-production environment first.

---

## AI-Assisted Development

The work in these repositories is developed in collaboration with Anthropic's Claude, as described in [How This Work Is Made](#how-this-work-is-made). Claude does most of the technical work under my direction.

### Accountability & Limitations

I take responsibility for the code and configurations I publish and deploy. Anyone reading or reusing them should understand these limits:

- **My review is limited.** Because I am not a programmer, I can't independently audit the code. Unless a project says otherwise, assume that no experienced programmer has reviewed it.
- **AI systems are non-deterministic.** Large language models can produce outputs that are unexpected, contextually inappropriate, or technically incorrect.
- **AI-generated code may behave in unintended ways.** It can contain bugs, security oversights, or logic errors that neither Claude nor I catch.
- **Evolving technology.** AI development tools are advancing rapidly. Practices considered adequate today may be superseded. I commit to updating my workflows as best practices evolve.

If any code in these repositories produces unintended effects, I am committed to prompt investigation and remediation upon discovery or notification. This commitment to responsible operation is central to my use of AI tools — not a substitute for accountability, but an extension of it.

The use of AI tools does not alter the licensing, warranty, or liability terms stated above.

---

## Contact

For questions about this disclaimer, licensing, or security concerns:
- **GitHub**: [@wallybrain](https://github.com/wallybrain)

---

*This document is a statement of intent and principles, not a contract. It may be updated as projects evolve. The most current version is maintained at the canonical repository location.*
