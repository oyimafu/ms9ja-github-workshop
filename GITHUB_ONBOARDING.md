# GitHub Onboarding Guide

**Microsoft 9ja Security User Group — Workshop Series · June 2026**

A step-by-step guide for security professionals getting started with GitHub — from account creation to secure repository management.

---

## Table of Contents

1. [Account Creation](#1-account-creation)
2. [Repository Setup](#2-repository-setup)
3. [Project Folder Structure](#3-project-folder-structure)
4. [Authoring a README with Markdown](#4-authoring-a-readme-with-markdown)
5. [Markdown Quick Reference](#5-markdown-quick-reference)
6. [Troubleshooting Common Pitfalls](#6-troubleshooting-common-pitfalls)
7. [Security Best Practices: Public vs. Private Repos](#7-security-best-practices-public-vs-private-repos)
8. [Hands-On Lab Exercises](#8-hands-on-lab-exercises)
9. [Resources & Next Steps](#9-resources--next-steps)

---

## 1. Account Creation

### Step 1 — Navigate to GitHub
Go to [https://github.com](https://github.com) and click **Sign up** in the top-right corner.

> **Security Note:** Use a browser with HTTPS enforced. Look for the padlock icon in the address bar.

---

### Step 2 — Enter Your Email Address
Enter the email address you want associated with your account. Use a professional or institutional address if possible — it will appear in your public commits.

> **Security Note:** Avoid addresses that reveal private information (e.g. birthdate, home address).

---

### Step 3 — Create a Strong Password
GitHub requires a minimum of **15 characters** OR **8 characters** with a number and lowercase letter. Use a passphrase:

```
correct-horse-battery-staple-9ja
```

> **Security Note:** Use a password manager (Bitwarden, 1Password, or Microsoft Authenticator). Never reuse passwords.

---

### Step 4 — Choose a Username
Pick a professional username — your name, initials, or handle. It appears in all repository URLs and commit history. You cannot easily change it later.

> **Security Note:** Avoid usernames that reveal your physical location, employer, or sensitive personal details.

---

### Step 5 — Verify Your Email
GitHub sends a verification email. Click the link inside it to activate your account. Check your spam folder if it does not arrive within 5 minutes.

> **Security Note:** Never click email verification links from untrusted sources. Always confirm the sender is `noreply@github.com`.

---

### Step 6 — Enable Two-Factor Authentication (2FA)

After logging in, go to **Settings → Password and Authentication → Enable two-factor authentication**.

Choose an authenticator app:
- Microsoft Authenticator *(recommended for Microsoft 9ja members)*
- Google Authenticator
- Authy

Save your recovery codes in a secure offline location.

> **⚠ Security Note — MANDATORY:** 2FA is required for all Microsoft 9ja community members contributing to shared repositories. SMS-based 2FA is less secure — prefer an authenticator app.

> **⚠ IMPORTANT — Save Your Recovery Codes:** After enabling 2FA, GitHub displays one-time recovery codes. Download or print them and store in a secure offline location (printed paper in a safe, or an encrypted password vault). Losing these codes and your 2FA device locks you out permanently.

---

### Step 7 — Configure Your Profile
Go to **Settings → Profile**. Add your:
- Full name
- Professional bio
- Microsoft 9ja affiliation
- Profile photo (professional)

> **Security Note:** Do not include your home address, phone number, or daily schedule in your public profile.

---

### Step 8 — Review Default Privacy Settings
Go to **Settings → Emails** and enable **Keep my email address private** to use GitHub's noreply address in commits. Go to **Settings → Privacy** to review who can see your activity.

> **Security Note:** Exposing your personal email in commits allows it to be harvested by scrapers. Always use the noreply GitHub address for public work.

---

## 2. Repository Setup

### Creating a New Repository

| Step | Action |
|------|--------|
| 1 | Click the **+** icon in the top-right nav and select **New repository** |
| 2 | Choose a descriptive lowercase name with hyphens — e.g. `ms9ja-incident-response-playbook` |
| 3 | Write a short one-sentence description |
| 4 | Choose **Public** or **Private** (see [Section 7](#7-security-best-practices-public-vs-private-repos) for guidance) |
| 5 | Tick **Add a README file** |
| 6 | Select a `.gitignore` template (Python, Node, etc.) |
| 7 | Choose a licence — **MIT** or **Apache 2.0** for community open-source projects |
| 8 | Click **Create repository** |

### Key Repository Settings to Configure

After creation, go to **Settings** and configure:

| Setting | Location | Action |
|---------|----------|--------|
| Branch protection rules | Settings → Branches | Require PR reviews before merging to `main` |
| Default branch name | Settings → Branches | Keep `main` |
| Collaborator access | Settings → Collaborators | Grant minimum needed access |
| Secret scanning | Settings → Security | Enable to detect accidentally committed secrets |
| Dependency alerts | Settings → Security | Enable Dependabot alerts |
| Actions permissions | Settings → Actions | Restrict to your organisation only |

---

## 3. Project Folder Structure

### Creating Folders via the GitHub Web Interface

1. From your repository homepage, click **Add file → Create new file**.
2. In the filename field, type the folder name followed by `/` — e.g. `docs/`.
3. GitHub requires at least one file per folder. Type `.gitkeep` after the slash — e.g. `docs/.gitkeep`.
4. Add a commit message such as `chore: add docs folder` and click **Commit new file**.
5. Repeat for each folder.

### Recommended Folder Structure

```
your-project-name/
├── README.md                  ← Project overview (required)
├── SECURITY.md                ← Responsible disclosure policy
├── CONTRIBUTING.md            ← Contribution guidelines
├── LICENSE                    ← Licence file
├── .gitignore                 ← Files to exclude from commits
│
├── docs/                      ← Documentation
│   ├── architecture.md
│   ├── threat-model.md
│   └── runbooks/
│       ├── incident-response.md
│       └── access-review.md
│
├── policies/                  ← Security policies
│   ├── password-policy.md
│   └── data-classification.md
│
├── scripts/                   ← Automation & tooling
│   └── audit-check.sh
│
├── templates/                 ← Reusable templates
│   ├── vulnerability-report.md
│   └── change-request.md
│
└── references/                ← External resources
    └── useful-links.md
```

### What to Include in `SECURITY.md`

Every security-focused repository should have a `SECURITY.md` at the root. Include:

- Supported versions that receive security fixes
- How to report a vulnerability (email or GitHub private security advisory)
- Expected response time (e.g. acknowledge within 48 hours, resolve within 90 days)
- What information reporters should include
- Whether you have a bug bounty programme

---

## 4. Authoring a README with Markdown

### Anatomy of a Great Security Project README

| # | Section | Purpose |
|---|---------|---------|
| 1 | **Project Title & Badges** | H1 heading + status badges (build, licence, security scan) |
| 2 | **Short Description** | One or two sentences explaining what the project does and who it is for |
| 3 | **Table of Contents** | Internal-link TOC for longer READMEs |
| 4 | **Installation / Getting Started** | Step-by-step numbered prerequisites list |
| 5 | **Usage** | Concrete examples with code blocks |
| 6 | **Security Considerations** | Sensitive config, required permissions, known limitations |
| 7 | **Contributing** | Link to `CONTRIBUTING.md`, code review process |
| 8 | **Licence** | State clearly, link to full `LICENSE` file |
| 9 | **Acknowledgements** | Credit contributors, MITRE ATT&CK, NIST CSF, Microsoft Security Baselines |

### Editing the README in the GitHub Web Interface

1. Click on `README.md` from your repository homepage.
2. Click the **pencil icon** (Edit this file) in the top-right.
3. Toggle between **Edit** (raw Markdown) and **Preview** to see rendered output.
4. Make your changes using the Markdown syntax in [Section 5](#5-markdown-quick-reference).
5. Scroll down to **Commit changes**. Add a descriptive commit message — e.g. `docs: add security considerations section to README`.
6. Select **Commit directly to the main branch** for simple changes, or **Create a new branch** for changes that need review.
7. Click **Commit changes**.

---

## 5. Markdown Quick Reference

### Text Formatting

| Element | Syntax | Result |
|---------|--------|--------|
| Heading 1 | `# My Title` | Large bold heading |
| Heading 2 | `## Section` | Medium bold heading |
| Heading 3 | `### Subsection` | Smaller bold heading |
| Bold | `**bold text**` | **bold text** |
| Italic | `*italic text*` | *italic text* |
| Bold + Italic | `***bold italic***` | ***bold italic*** |
| Strikethrough | `~~deleted~~` | ~~deleted~~ |
| Inline code | `` `code snippet` `` | `code snippet` |

### Code Blocks

````markdown
```python
def check_access(user, resource):
    return user.has_permission(resource)
```
````

### Lists

```markdown
- Unordered item
- Another item
  - Nested item

1. First ordered item
2. Second ordered item

- [x] Completed task
- [ ] Pending task
```

### Links, Images & Tables

```markdown
[Link text](https://url.com)
![Alt text](image-url)

| Column 1 | Column 2 |
|----------|----------|
| Cell 1   | Cell 2   |
```

### Blockquotes & Rules

```markdown
> This is a blockquote

---   ← Horizontal rule
```

### GitHub-Specific Syntax

| Syntax | Result |
|--------|--------|
| `@username` | Links to a GitHub profile |
| `#42` | Links to issue #42 in the repo |
| `:shield:` | :shield: emoji |
| `> [!NOTE]` | Rendered callout block |
| `> [!WARNING]` | Warning callout block |

### Tips for Security Documentation

- Wrap sensitive configuration values in code blocks even when describing them in text.
- Use task lists (`- [ ]`) for incident response checklists and runbooks.
- Reference MITRE ATT&CK techniques with links — e.g. `[T1566](https://attack.mitre.org/techniques/T1566/)`.
- **Never** put actual secrets, passwords, or tokens in any Markdown file. Use placeholders like `YOUR_API_KEY_HERE`.

---

## 6. Troubleshooting Common Pitfalls

### T-01 — Cannot commit: "This branch is protected"

**Symptom:** GitHub returns *"This branch is protected and can't be pushed to."*

**Cause:** A branch protection rule requires a pull request with at least one reviewer.

**Fix:**
1. Click **Create a new branch** at the bottom of the editor instead of committing to `main`.
2. Name the branch, e.g. `docs/update-readme`, and click **Propose changes**.
3. Click **Create pull request**, fill in the description, and assign a reviewer.
4. Once approved, click **Merge pull request**.

> **Note:** Branch protection is a security feature — do not disable it.

---

### T-02 — Markdown is not rendering (shows raw text)

**Symptom:** The README displays `#` and `**` symbols instead of formatted output.

**Cause:** The file does not have a `.md` extension, or you are viewing the raw file URL.

**Fix:**
1. Ensure the filename ends with `.md` (e.g. `README.md`, not `README.txt`).
2. Navigate to the file in the repository browser, not the raw URL.
3. To rename: click the pencil icon and change the filename at the top of the editor.

> **Note:** Always check the URL — `raw.githubusercontent.com` shows unrendered content.

---

### T-03 — Email not verified

**Symptom:** Banner reads *"You must verify your email address before performing this action."*

**Cause:** You missed or skipped the verification email during signup.

**Fix:**
1. Go to **Settings → Emails**.
2. Click **Resend verification email**.
3. Check your inbox and spam folder for a message from `noreply@github.com`.
4. Click the verification link and refresh GitHub.

---

### T-04 — File upload fails or shows "too large"

**Symptom:** Dragging a file into the web uploader fails with a size error.

**Cause:** GitHub enforces a **25 MB** limit per file via the web interface.

**Fix:**
- Files 25–100 MB: use Git on the command line.
- Files over 100 MB: use Git Large File Storage (Git LFS).
- For this workshop: keep uploads under 10 MB and compress images before uploading.

> **Warning:** Never upload private keys, `.pfx` certificates, or password lists — even temporarily. They become part of Git history permanently.

---

### T-05 — Lost 2FA access — locked out of account

**Symptom:** Your authenticator app is missing and GitHub blocks login.

**Cause:** GitHub requires the 2FA code to complete login.

**Fix:**
1. Try your saved recovery codes first.
2. If no recovery codes: visit [https://github.com/sessions/two-factor-recovery](https://github.com/sessions/two-factor-recovery).
3. Last resort: contact GitHub Support at [support.github.com](https://support.github.com) — recovery can take several business days.

> **🔴 Critical:** This is why storing recovery codes offline is CRITICAL. Do not save them on the same device as your authenticator app.

---

### T-06 — Repository shows as empty after creation

**Symptom:** The page shows *"Get started by creating a new file"* even though you initialised with a README.

**Fix:**
1. Refresh the page — GitHub sometimes takes a few seconds.
2. If still empty after 30 seconds, click **Create new file**, type `# Project Title` in the file, and commit it.
3. If consistently failing, clear your browser cache and try incognito mode.

---

### T-07 — "Commit changes" button is greyed out

**Symptom:** After editing, the commit button is disabled.

**Cause:** The file content is identical to the current version, or your session has expired.

**Fix:**
1. Ensure you have made an actual change — even adding a blank line counts.
2. Open a new tab to confirm you are still logged in.
3. If your session expired, copy your changes, refresh the page, reopen the editor, and paste them back.

---

### T-08 — Secret accidentally committed to a public repository

**Symptom:** You realise after committing that the file contained an API key, password, or token.

**Fix:**
1. **IMMEDIATELY** revoke/rotate the exposed credential in the relevant service (Azure, AWS, GitHub Token page). Do NOT wait.
2. Delete the file or remove the secret and commit the change.
3. Note: deleting the file does **not** remove it from Git history.
4. Contact your facilitator or GitHub Support for guidance on history rewriting.
5. If it was an Azure credential, open the Azure Portal and revoke the access key immediately.

> **🔴 Critical:** GitHub's secret scanning alerts maintainers for common token formats — but prevention is always better than detection.

---

## 7. Security Best Practices: Public vs. Private Repos

### Decision Matrix

| Factor | Public Repository | Private Repository |
|--------|------------------|-------------------|
| Who can view code | Anyone on the internet | Only invited collaborators |
| Search engine indexing | Yes — indexed by Google, Bing | No — not indexed |
| GitHub free tier | Unlimited | Unlimited |
| GitHub Actions minutes | Free | Charged after free tier |
| Secret scanning | Enabled automatically | Requires GitHub Advanced Security |
| Suitable for | Open-source tools, public docs, community templates | Internal policies, client work, unreleased tools |
| Forks by others | Anyone can fork freely | Cannot be forked without access |
| Commit history visibility | Fully public (emails visible if not masked) | Only collaborators |
| Best for Microsoft 9ja | Workshop demos, public checklists, open templates | Internal SOPs, member-only resources, sensitive research |

### Universal Security Practices

#### 1. Never commit secrets
API keys, tokens, passwords, certificates, and connection strings must **NEVER** appear in any committed file — public or private. Use environment variables or Azure Key Vault references instead.

#### 2. Use `.gitignore` proactively
Add a `.gitignore` before your first commit. Include:
```
.env
*.pem
*.key
*.pfx
config/local.*
credentials.json
```

#### 3. Enable secret scanning
For public repos it is automatic. For private repos with GitHub Advanced Security, enable it under **Settings → Security**. GitHub scans for 200+ known secret formats including Azure, AWS, and GitHub tokens.

#### 4. Enforce 2FA on your organisation
As an org admin: **Settings → Authentication security → Require two-factor authentication**. Any member without 2FA will be removed from the organisation automatically.

#### 5. Apply the principle of least privilege
When adding collaborators, grant **Read** access unless Write is specifically required. Admins should be limited to two or three people maximum.

#### 6. Review third-party app authorisations
Go to **Settings → Applications** and audit every OAuth app and GitHub App. Remove anything no longer in use.

#### 7. Enable Dependabot
**Settings → Security → Dependabot alerts** notifies you when dependencies have known CVEs. Enable Dependabot security updates to auto-raise PRs for fixes.

#### 8. Sign commits *(advanced)*
Use GPG or SSH commit signing to cryptographically verify authorship. Set **Settings → SSH and GPG keys → New GPG key**.

### Microsoft 9ja Community Repository Policy

| Content Type | Recommended Visibility | Rationale |
|---|---|---|
| Workshop demo repositories | Public | Encourages community learning and forking |
| Security policy templates | Public | Benefits the broader Nigerian security community |
| Internal SOPs and playbooks | Private | Operational security — limit exposure |
| Incident response documentation | Private | Contains sensitive asset/process details |
| Member-only resources | Private | Access control for community trust |
| Research / proof-of-concept tools | Private until disclosed | Responsible disclosure — publish after vendor patch |
| Azure Entra / M365 configuration guides | Private | Tenant-specific details must not be public |
| CTF solutions & write-ups | Public (post-event) | Community learning value — share after event ends |

---

## 8. Hands-On Lab Exercises

Complete each lab during the workshop session. Tick each checkbox as you finish.

### Lab 1: Create Your GitHub Account *(20 min)*
- [ ] Create a new account at [github.com](https://github.com)
- [ ] Verify your email address
- [ ] Enable 2FA using Microsoft Authenticator
- [ ] Download and store recovery codes
- [ ] Enable private email in commit settings
- [ ] Update your profile with name and Microsoft 9ja affiliation

### Lab 2: Create and Configure a Repository *(20 min)*
- [ ] Create a repository named `ms9ja-[yourname]-workshop`
- [ ] Set visibility to **Private**
- [ ] Initialise with README, add Python `.gitignore`, choose MIT licence
- [ ] Enable secret scanning and Dependabot alerts in Settings
- [ ] Add a branch protection rule requiring 1 reviewer on `main`
- [ ] Invite your neighbour as a collaborator with **Read** access

### Lab 3: Build Your Folder Structure *(15 min)*
- [ ] Create a `docs/` folder with a `.gitkeep` file
- [ ] Create a `policies/` folder with a `.gitkeep` file
- [ ] Create a `templates/` folder with a `.gitkeep` file
- [ ] Create a `SECURITY.md` file at the repository root
- [ ] Add at minimum: supported versions section and vulnerability reporting email in `SECURITY.md`

### Lab 4: Write Your README *(25 min)*
- [ ] Edit `README.md` in the web interface
- [ ] Add a project title (H1 heading)
- [ ] Add a one-paragraph description
- [ ] Add a Table of Contents with internal links
- [ ] Add a Usage section with at least one code block
- [ ] Add a Security Considerations section
- [ ] Add a Contributing section
- [ ] Preview the rendered Markdown before committing
- [ ] Commit with a meaningful commit message

### Lab 5: Raise and Merge a Pull Request *(10 min)*
- [ ] Create a new branch named `feature/add-incident-template`
- [ ] Create the file `templates/incident-report.md` on that branch
- [ ] Add a basic incident report template with H2 sections
- [ ] Open a Pull Request targeting `main`
- [ ] Write a PR description explaining the change
- [ ] Ask your neighbour (collaborator) to review and approve
- [ ] Merge the pull request

---

## 9. Resources & Next Steps

### Official Documentation

| Resource | Link |
|---|---|
| GitHub Docs — Getting Started | [docs.github.com/en/get-started](https://docs.github.com/en/get-started) |
| GitHub Docs — Writing on GitHub (Markdown) | [docs.github.com/en/get-started/writing-on-github](https://docs.github.com/en/get-started/writing-on-github) |
| GitHub Security Best Practices | [docs.github.com/en/code-security](https://docs.github.com/en/code-security) |
| GitHub Skills — Interactive Learning Labs | [skills.github.com](https://skills.github.com) |
| Microsoft Security Documentation | [learn.microsoft.com/en-us/security](https://learn.microsoft.com/en-us/security/) |
| Microsoft Entra ID Documentation | [learn.microsoft.com/en-us/entra/identity](https://learn.microsoft.com/en-us/entra/identity/) |
| MITRE ATT&CK Framework | [attack.mitre.org](https://attack.mitre.org) |
| NIST Cybersecurity Framework | [nist.gov/cyberframework](https://www.nist.gov/cyberframework) |
| Shields.io — README Badges | [shields.io](https://shields.io) |
| Conventional Commits Specification | [conventionalcommits.org](https://www.conventionalcommits.org) |

### Recommended Next Steps

1. Complete the free **GitHub Skills: Introduction to GitHub** lab at [skills.github.com](https://skills.github.com)
2. Set up Git on your local machine at [git-scm.com](https://git-scm.com) and learn the basic CLI workflow
3. Explore **GitHub Actions** to automate security checks on your repositories
4. Join the Microsoft 9ja GitHub organisation — ask your facilitator for an invite
5. Complete **SC-900** (Microsoft Security Fundamentals) if you have not already
6. Contribute to a community repository — review an open pull request or improve documentation
7. Set up a **GitHub Profile README** to showcase your security community work
8. Explore **Microsoft Defender for DevOps** for integrating GitHub with Microsoft Sentinel

---

*Microsoft 9ja Security User Group · June 2026 · Workshop Use Only*
