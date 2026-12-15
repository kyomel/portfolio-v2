---
title: "Infrastructure as Code (IaC)"
termSlug: "infrastructure-as-code-iac"
year: 2026
month: 12
monthName: "December"
day: 11
order: 8
source: "2026/dec-term.md"
sourceUrl: "https://github.com/swegrowthid/daily-term-SE-Growth/blob/main/2026/dec-term.md"
excerpt: "Infrastructure as Code (IaC) means you describe infrastructure in files. Servers, networks, and databases become lines of code. A tool reads the files. The tool creates the real resources to match..."
---
### Definition:

**Infrastructure as Code (IaC)** means you describe infrastructure in files.
Servers, networks, and databases become lines of code. A tool reads the
files. The tool creates the real resources to match the files.

Manual setup leaves no record. You click in the cloud console. The resource
exists. Only the person who clicked knows the settings. The next environment
becomes a copy, and some settings are missing.

```text
MANUAL SETUP                         INFRASTRUCTURE AS CODE
(click the console)                  (files in git, tool applies)
═══════════════════                  ══════════════════════════════
┌────────────────────┐               ┌────────────────────┐
│ person clicks      │               │ main.tf defines    │
│ the console        │               │ the resources      │
└─────────┬──────────┘               └─────────┬──────────┘
          ▼                                    ▼
┌────────────────────┐               ┌────────────────────┐
│ resource exists    │               │ plan prints the    │
│ no record of the   │               │ diff for review    │
│ settings           │               └─────────┬──────────┘
└─────────┬──────────┘                         ▼
          ▼                                    ┌────────────────────┐
┌────────────────────┐                         │ apply creates the  │
│ next environment = │                         │ real resources     │
│ a copy with gaps   │                         └────────────────────┘
└────────────────────┘
```

The team stores the files in git. The team reviews them like any other code
change. Two styles describe the work:

- **Imperative.** The file lists steps in order: create A, then attach B.
  Ansible playbooks and shell scripts work this way. The tool runs the steps
  in order. If a step fails halfway, the machine stays in a half-made state.
- **Declarative.** The file lists the end state: this server exists, this
  rule is open. Terraform, AWS CloudFormation, and Kubernetes manifests work
  this way. The tool compares the file with reality. It plans the changes.
  It runs only what is missing.

The core loop uses two commands, plan and apply:

```text
┌───────────┐
│  main.tf  │   files in git
└─────┬─────┘
      ▼
┌───────────┐ diff      ┌────────────────┐
│ plan      │──────────▶│ reviewer or CI │
└─────┬─────┘           │ approves       │
      │                 └───────┬────────┘
      │ no change               │ approved
      ▼                         ▼
┌───────────┐           ┌────────────────┐
│ do nothing│           │ apply          │
└─────┬─────┘           └───────┬────────┘
                                ▼
                       ┌───────────────────┐
                       │ real resources    │
                       │ match the files   │
                       └───────────────────┘
```

`plan` changes nothing. It prints the diff. Read the diff before every
`apply`.

**The state file.** The tool keeps a state file. The file maps each resource
in the config to a real ID in the cloud: `aws_instance.web → i-0a4f2c91`.
Without state, the tool cannot know what it created before. It would create
duplicates.

State carries four risks:

- **Secrets.** Passwords in config appear in state as plain text. Keep state
  remote, encrypted, and access-controlled. Read real secrets from a secret
  manager at apply time.
- **Concurrency.** Two applies that write the same state at once lose
  changes. State locking prevents this. Terraform 1.11+ locks S3 state
  natively with `use_lockfile = true`. The old DynamoDB lock table is
  deprecated.
- **Size.** One large state file locks every resource and slows every plan.
  Some teams alert when a state file passes 10 MB. They split state by
  environment and component.
- **Scope.** Keep one state per environment. A dev apply must never touch
  prod.

**Drift.** Drift is the gap between the file and the real resource. A person
opens port 22 in the console. The file still says 443 only. The next
`terraform plan -refresh-only` shows the gap. The team then re-applies the
file, or imports the change into the file.

```text
DRIFT: THE FILE AND THE REAL RESOURCE DISAGREE
═══════════════════════════════════════════════
day 1   file says: port 443 only           real: port 443 open
day 2   someone opens port 22 in console   real: 443 and 22
        │
        ▼
        terraform plan -refresh-only
        │
        ├─▶ prints: + port 22 (not in the file)
        ▼
        terraform apply
        │
        ▼
        file and reality match again
```

**Cost and guardrails.** IaC adds work. Someone must write and maintain the
files. The files also destroy resources fast. One wrong `destroy` on prod
state removes the whole environment. Teams add guardrails:

- Run `plan` in CI on every pull request. Review the diff like code.
- Apply to prod only from CI, with short-lived credentials.
- Keep prod state read-only for most people.
- Turn on state versioning. A bad apply can then restore an older state.

**GitOps** extends the same idea. Git holds the files. A controller watches
git and applies changes continuously. The repository stays the single source
of truth.

### Example:

An online shop has one staging environment. On Monday the product manager
asks for a copy of staging. The team needs it for a campaign test.

**Without IaC:**

```text
WITHOUT IaC                                 WITH IaC
═══════════════════                         ══════════════════════════
Mon 09:00  open the console                 Tue 09:00  copy staging to campaign
           create 12 servers by hand                   change 3 values
                  │                                           │
                  ▼                                           ▼
Mon 13:00  copy settings from notes         Tue 09:10  open a pull request
Mon 15:00  miss the log retention rule      Tue 09:15  CI runs plan
                  │                         Tue 09:20  reviewer approves
                  ▼                         Tue 09:25  CI runs apply
Mon 17:00  environment works                                  │
           settings differ from staging                       ▼
                  │                         Tue 09:40  environment ready
                  ▼                                    identical to staging
Wed        campaign test fails
           one service is blocked
```

The manual path fills a full workday. The copy misses the log rule and one
security group rule. The campaign test fails on Wednesday. The engineer
spends half a day on the wrong problem.

**With IaC:** the team keeps two directories in one repository:

```text
repo/
├── modules/
│   ├── server/        # shared server definition
│   └── database/      # shared database definition
└── envs/
    ├── staging/       # staging values
    └── campaign/      # new environment values
```

The engineer copies `envs/staging` to `envs/campaign` and changes three
values. CI runs plan. The reviewer approves the diff. CI runs apply. The
environment is ready in 40 minutes, and it matches staging by default.

The copy works because both environments call the same module. A fix to
`modules/server` reaches every environment on the next apply.

The second case is drift. At 23:00 on Friday, an engineer opens port 22 on
the production security group. The engineer plans to close it Monday.

```text
WITH IaC                                WITHOUT IaC
════════                                ═══════════
Mon 09:00  plan shows + port 22         Mon 09:00  nobody checks
                  │                                       │
                  ▼                                       ▼
           team closes it in 5 min                 port 22 stays open
                  │                                       │
                  ▼                                       ▼
           audit shows a clean week                scan finds an open
                                                   port in week 3
```

The rule: the file is the source of truth. If reality and the file
disagree, fix one of them on the same day.
