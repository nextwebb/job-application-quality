# Job Application Quality

**Beta:** local quality checks and synthetic examples. These checks do not verify
every factual claim or establish customer, hiring, or live Claude model outcomes.


[![CI](https://github.com/nextwebb/job-application-quality/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/nextwebb/job-application-quality/actions/workflows/ci.yml)
[![Pages](https://github.com/nextwebb/job-application-quality/actions/workflows/pages.yml/badge.svg?branch=main)](https://github.com/nextwebb/job-application-quality/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0f766e.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](docs/INSTALL.md)
[![Codex Plugin](https://img.shields.io/badge/Codex-plugin-111111)](docs/CODEX_PLUGIN.md)
[![CLI: jobqa](https://img.shields.io/badge/CLI-jobqa-2563eb)](docs/CLI.md)
[![Open Agent Skill](https://img.shields.io/badge/Open%20Agent%20Skill-enabled-7c3aed)](.agents/skills/job-application-quality/SKILL.md)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-16a34a)](CONTRIBUTING.md)

**Preflight checks for AI-generated job applications.**

Project site: https://nextwebb.github.io/job-application-quality/

![JAQ GitHub Pages site preview](docs/assets/jaq-site-preview.png)

AI can help with job applications. It can also quietly damage them.

One weak CV, one unsupported claim, one wrong sponsorship answer, or one accidental submit can cost a real opportunity. **Job Application Quality** is the reusable guardrail layer for agents that prepare CVs, cover letters, recruiter emails, and application packets.

It gives Codex/ChatGPT a practical workflow: use canonical facts, check the role, prepare a packet, QA the artifacts, log the decision, and stop before anything risky leaves the machine.

This is open source and multi-tenant by design.

---

## What Is This?

Job Application Quality is a CLI-first, local quality gate distributed as a Codex plugin with reusable skills for building truthful, role-specific job application workflows.

Instead of asking an agent to "just apply," you give it a quality system:

- **Tenant profiles** for candidate facts, contact details, work authorization, policies, and reusable claims.
- **Role intake files** for job URL, ATS, location, remote policy, sponsorship status, and required skills.
- **Policy gates** that block unsafe applications before a CV or cover letter is used.
- **Application packet manifests** that record the exact inputs and artifacts used.
- **Artifact QA** for missing files, placeholders, empty outputs, and local-path leakage.
- **Submission logs** that preserve what was approved, when, and for which destination.

> Important: this is not a spray-and-pray automation tool. It is a quality gate. The plugin prepares, validates, and records application materials; it does not bypass CAPTCHA, invent experience, or remove the need for human judgment.

The intended user is any candidate, recruiter-assistant workflow, or job-search agent that needs reusable rules for application quality across multiple people without mixing their data.

## Why This Exists

```text
AI job workflow
  -> finds role
  -> drafts resume
  -> drafts cover letter
  -> prepares packet

job-application-quality
  -> checks truth
  -> checks policy fit
  -> checks artifact quality
  -> creates manifest
  -> requires approval

human
  -> reviews
  -> submits
```

Most tools focus on generating more applications. This project owns the step before anything gets sent: validate the packet, make the risk visible, and stop if the application is not supportable.

## Features

| Feature | Description |
| --- | --- |
| **Codex Plugin Skill** | Adds a `job-application-quality-gate` skill for CV, cover letter, email, ATS, and browser-assisted application workflows. |
| **Codex Plugin Package** | Uses `.codex-plugin/plugin.json`, reusable skills, hooks, and `.app.json` companion metadata for installable Codex plugin packaging. |
| **Custom Repo Marketplace Path** | Adds `.agents/plugins/marketplace.json` for repo-scoped Codex installation; this is not a curated marketplace listing. |
| **Claude Plugin Package** | Adds `.claude-plugin/plugin.json` and marketplace metadata for Claude plugin distribution. |
| **Plugin Hooks** | Adds a lightweight startup hook that reinforces truthfulness and approval gates. |
| **Open Agent Skill** | Adds a canonical `.agents/skills/job-application-quality/SKILL.md` router for multi-CLI use. |
| **Multi-Tenant Profiles** | Keeps every candidate in an isolated profile with canonical facts, policy settings, baseline artifacts, and approved claims. |
| **Role Intake Contract** | Normalizes job details into a small JSON file that can be checked before tailoring begins. |
| **Policy Gates** | Blocks unsupported ATS values, unavailable sponsorship, unknown sponsorship for relocation-sensitive roles, and unverified remote eligibility. |
| **Artifact Manifests** | Records profile hash, role hash, selected outputs, policy result, and approval status for traceability. |
| **Artifact QA** | Catches missing files, empty outputs, placeholders, unsupported claims, missing role evidence, and local path leakage before upload or email. |
| **Email Drafting** | Creates recruiter email drafts without sending them. |
| **Submission Logging** | Records destination, approval text, manifest hash, and outputs after explicit approval. |
| **CI Fixtures** | Ships with passing and failing examples so workflow behavior is testable from day one. |
| **Privacy Defaults** | Ignores real tenant data, generated artifacts, packets, logs, and local runtime files by default. |

## Killer Demo

Run:

```bash
./bin/jobqa demo
```

![jobqa dry run showing an unsupported claim blocked before submission](docs/assets/jobqa-dry-run.gif)

The demo creates a packet where the candidate facts and generated CV disagree:

```text
Candidate says:
- AWS Lambda
- Python
- no Kubernetes experience

Job requires:
- Kubernetes
- Terraform
- AWS

AI-generated CV says:
- "Built Kubernetes production clusters for high-availability deployments."

QA result:
- ❌ unsupported claim: "Built Kubernetes production clusters for high-availability deployments."
- ⚠️ missing Terraform evidence
- ✅ AWS match
- ⛔ stop before submission
```

That is the point of the project: before Codex, Claude, career-ops, or a custom job agent submits anything, run the preflight gate.

## Quick Start

Clone the repo:

```bash
git clone https://github.com/nextwebb/job-application-quality.git
cd job-application-quality
```

Run the fastest demo:

```bash
./bin/jobqa demo
```

Create and check a tiny application workspace:

```bash
./bin/jobqa init /tmp/my-application
./bin/jobqa run /tmp/my-application
./bin/jobqa report /tmp/my-application/output/manifest.json --format markdown
```

Run the built-in checks:

```bash
python3 scripts/validate_tenant_profile.py examples/tenant/profile.valid.json
python3 scripts/validate_role_intake.py examples/role-intake.valid.json
python3 scripts/check_policy_gates.py examples/tenant/profile.valid.json examples/role-intake.valid.json
python3 scripts/validate_multi_cli_support.py
python3 scripts/validate_package_metadata.py
```

Run the claim-support demo:

```bash
./bin/jobqa demo
```

Prepare and QA a sample packet:

```bash
python3 scripts/prepare_application_packet.py \
  examples/tenant/profile.valid.json \
  examples/role-intake.valid.json \
  /tmp/application-packet

python3 scripts/qa_artifacts.py /tmp/application-packet/manifest.json
```

Confirm the sponsorship hard-fail fixture works:

```bash
if python3 scripts/check_policy_gates.py \
  examples/tenant/profile.valid.json \
  examples/role-intake.sponsorship-fail.json; then
  echo "Expected this role to fail"
  exit 1
else
  echo "Blocked as expected"
fi
```

## Use With Codex

Install or enable the plugin locally, then ask Codex:

```text
Use Job Application Quality to prepare an application packet for this role.

Tenant profile: /path/to/tenant/profile.json
Role intake: /path/to/role-intake.json
Output directory: /tmp/application-packet
```

Codex will follow the skill workflow:

1. Load the tenant profile and role intake.
2. Validate both files.
3. Check policy gates.
4. Select approved baseline artifacts.
5. Prepare a packet manifest.
6. Run artifact QA.
7. Present a pre-submit checklist.
8. Stop before email send, final ATS submit, CAPTCHA, identity upload, or legal attestation unless explicitly approved.

For install details, see [docs/INSTALL.md](docs/INSTALL.md) and [docs/CODEX_PLUGIN.md](docs/CODEX_PLUGIN.md).

Add the custom repo marketplace in Codex CLI builds that support repository marketplace sources:

```bash
codex marketplace add nextwebb/job-application-quality
```

The marketplace entry uses Codex CLI's local source shape and points at
`./plugins/job-application-quality`, a materialized repo-local package path. Do not use a sparse
checkout that only includes `.agents/plugins`; the local plugin source must be present in the
marketplace clone. The package is intentionally not a symlink to the repo root, so gitignored local
data directories such as `tenants/`, `outputs/`, `packets/`, and `submissions/` are not part of the
Codex plugin source.

## Use With Claude

Claude plugin metadata lives in:

```text
.claude-plugin/plugin.json
.claude-plugin/marketplace.json
```

The Claude skill wrapper lives in:

```text
.claude/skills/job-application-quality/SKILL.md
```

See [docs/CLAUDE_PLUGIN.md](docs/CLAUDE_PLUGIN.md).

## Use With Other Agent CLIs

The canonical Open Agent Skill lives at:

```text
.agents/skills/job-application-quality/SKILL.md
```

Claude Code and Qwen wrappers point to that file:

```text
.claude/skills/job-application-quality/SKILL.md
.qwen/skills/job-application-quality/SKILL.md
```

The root `AGENTS.md` contains repository-wide rules for any coding-agent CLI. See [docs/MULTI_CLI.md](docs/MULTI_CLI.md).

## Core Commands

```bash
# Public CLI
./bin/jobqa demo
./bin/jobqa init <dir>
./bin/jobqa run <dir>
./bin/jobqa qa <dir>/output/manifest.json
./bin/jobqa report <dir>/output/manifest.json --format markdown

# Validate candidate profile structure
python3 scripts/validate_tenant_profile.py <profile.json>

# Validate role intake structure
python3 scripts/validate_role_intake.py <role-intake.json>

# Run policy gates
python3 scripts/check_policy_gates.py <profile.json> <role-intake.json>

# Prepare an application packet manifest
python3 scripts/prepare_application_packet.py <profile.json> <role-intake.json> <output-dir>

# QA packet artifacts
python3 scripts/qa_artifacts.py <manifest.json>

# Draft, but do not send, a recruiter email
python3 scripts/prepare_email_draft.py <profile.json> <role-intake.json> <manifest.json> <output.md>

# Record an approved submission event
python3 scripts/record_submission.py <manifest.json> <destination> <approval-text> <output-log.json>
```

## How It Works

```text
Tenant profile              Role intake
canonical facts             company, title, ATS, URL
claims, artifacts           remote, sponsorship, skills
       |                         |
       v                         v
  Profile validation       Role validation
       |                         |
       +-----------+-------------+
                   |
                   v
             Policy gates
     sponsorship, remote, ATS, safety
                   |
                   v
          Application packet
      selected artifacts + manifest
                   |
                   v
              Artifact QA
 placeholders, missing files, path leakage
                   |
                   v
          Approval checkpoint
      user decides whether to submit/send
                   |
                   v
            Submission log
```

## Data Model

The workflow has three primary contracts:

| File | Purpose |
| --- | --- |
| `tenant-profile.schema.json` | Candidate facts, contact details, work authorization, application policy, baseline artifacts, reusable claims, and forbidden claims. |
| `role-intake.schema.json` | Company, role title, URL, ATS, location, remote setting, sponsorship status, skills, and evidence notes. |
| `artifact-manifest.schema.json` | Generated packet metadata, input hashes, selected outputs, policy gate result, and approval state. |

See [docs/DATA_CONTRACT.md](docs/DATA_CONTRACT.md) for the detailed contract.

## Project Structure

```text
job-application-quality/
+-- .codex-plugin/
|   +-- plugin.json                         # Codex plugin manifest
+-- .app.json                               # Optional app manifest companion metadata
+-- .agents/plugins/
|   +-- marketplace.json                    # Custom repo marketplace metadata
+-- plugins/
|   +-- job-application-quality/            # Materialized Codex plugin package
+-- .claude-plugin/
|   +-- plugin.json                         # Claude plugin metadata
|   +-- marketplace.json                    # Claude marketplace descriptor
+-- assets/
|   +-- icon.svg                            # Install-surface icon
|   +-- logo.svg                            # Install-surface logo
+-- hooks/
|   +-- hooks.json                          # Plugin-bundled lifecycle hook config
|   +-- session_start_context.py            # Startup context hook
+-- .agents/
|   +-- skills/job-application-quality/     # Canonical Open Agent Skill
+-- .claude/
|   +-- skills/job-application-quality/     # Claude wrapper
+-- .qwen/
|   +-- skills/job-application-quality/     # Qwen wrapper
+-- skills/
|   +-- job-application-quality-gate/
|       +-- SKILL.md                        # Codex plugin compatibility wrapper
|       +-- references/                     # Policy, browser, email, and artifact QA guidance
+-- scripts/
|   +-- validate_tenant_profile.py          # Tenant profile validator
|   +-- validate_role_intake.py             # Role intake validator
|   +-- check_policy_gates.py               # Sponsorship, remote, ATS, and safety gates
|   +-- prepare_application_packet.py       # Packet manifest builder
|   +-- qa_artifacts.py                     # Artifact QA checks
|   +-- prepare_email_draft.py              # Draft-only recruiter email helper
|   +-- record_submission.py                # Approved submission log helper
|   +-- validate_multi_cli_support.py       # Wrapper drift validator
|   +-- validate_package_metadata.py        # Install/package metadata validator
+-- schemas/                                # JSON schema contracts
+-- examples/                               # Passing and failing fixtures
+-- evals/
|   +-- rubric.yaml                         # Quality rubric for agent review
+-- docs/                                   # Scope, architecture, gates, privacy, release process
+-- .github/workflows/ci.yml                # Validation workflow
```

## What It Will Block

The default examples and skill guidance are conservative. A workflow should stop when:

- Sponsorship is unavailable for a candidate who needs it.
- Sponsorship is unknown for relocation-sensitive local employment.
- Remote eligibility is unknown or does not appear to include the candidate location.
- The ATS is not allowed by the tenant policy.
- The form asks for passport, government ID, immigration documents, references, salary history, or long custom answers without review.
- A CV, cover letter, email, or form answer contains unsupported claims.
- A generated artifact has placeholders, missing files, duplicated sections, or obvious formatting failure.
- The agent is about to send an email or click final submit without explicit approval.

## Customizing For Your Workflow

Start from the examples:

```bash
cp examples/tenant/profile.valid.json tenants/alex/profile.json
cp examples/role-intake.valid.json roles/example-role.json
```

Then update:

- `tenant_id`, contact fields, work authorization, and application policy.
- `baseline_artifacts` to point to approved CVs, cover letters, or other packet files.
- `claims` with only verified candidate facts.
- `forbidden_claims` with credentials, skills, visa statuses, or metrics the agent must never use.
- `allowed_ats`, sponsorship policy, and remote policy for the candidate.

Real tenant data should stay local. The default `.gitignore` excludes `tenants/`, `generated/`, `packets/`, `submissions/`, and local environment files.

## Documentation

- [Product scope](docs/PRODUCT_SCOPE.md)
- [Install](docs/INSTALL.md)
- [CLI](docs/CLI.md)
- [Codex plugin](docs/CODEX_PLUGIN.md)
- [Claude plugin](docs/CLAUDE_PLUGIN.md)
- [Publishing](docs/PUBLISHING.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Data contracts](docs/DATA_CONTRACT.md)
- [Root data contract](DATA_CONTRACT.md)
- [Quality gates](docs/QUALITY_GATES.md)
- [Multi-CLI support](docs/MULTI_CLI.md)
- [Submission policy](docs/SUBMISSION_POLICY.md)
- [Security and privacy](docs/SECURITY_AND_PRIVACY.md)
- [Release process](docs/RELEASE_PROCESS.md)
- [Engineering rules](docs/ENGINEERING_RULES.md)
- [Documentation rules](docs/DOCUMENTATION_RULES.md)

## Tech Stack

- **Plugin runtime**: Codex plugin manifest, Open Agent Skill files, and CLI wrappers
- **Package metadata**: Codex `.app.json` companion metadata and Claude `.claude-plugin` metadata
- **Workflow scripts**: Python 3.11+, dependency-free standard library
- **CLI**: `bin/jobqa` and `scripts/jobqa.py`
- **Contracts**: JSON schemas and example fixtures
- **Quality checks**: Local scripts plus GitHub Actions CI
- **Data storage**: Local files owned by the user

## Disclaimer

Job Application Quality is a local, open-source workflow aid, not a hosted recruiting service.

By using it, you remain responsible for:

1. Reviewing all AI-generated content before submitting it.
2. Ensuring every claim in an application is true and supportable.
3. Following the Terms of Service of job boards, ATS platforms, email providers, and company websites.
4. Avoiding spam, duplicate applications, false attestations, and abusive automation.
5. Protecting candidate data, identity documents, credentials, and private communications.

No software can guarantee interviews, offers, visa outcomes, account safety, or recruiter responses. See [LEGAL_DISCLAIMER.md](LEGAL_DISCLAIMER.md) for details.

## Contributing

Contributions should make the workflow safer, more reusable, or easier to verify. Good changes include:

- Stronger validators.
- Better schema examples.
- More explicit policy gates.
- Improved artifact QA.
- Clearer skill instructions.
- Better documentation and release checks.

See [CONTRIBUTING.md](CONTRIBUTING.md).

Project governance and community rules:

- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Governance](GOVERNANCE.md)
- [Support](SUPPORT.md)
- [Security](SECURITY.md)
- [Trademark policy](TRADEMARK.md)

## License

MIT. See [LICENSE](LICENSE).

Claude local development: validate with `claude plugin validate .` and load with
`claude --plugin-dir .`. The manifest exposes the canonical skill directory;
tool permissions remain controlled by Claude. See [Claude packaging](docs/CLAUDE_PLUGIN.md).
