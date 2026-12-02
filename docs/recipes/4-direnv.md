# Recipe: replace `infra/tf.sh` with direnv

**Goal:** run plain `terraform plan` / `apply` from inside a root folder, with that root's
credentials loaded automatically, instead of going through the custom wrapper `infra/tf.sh`.

**Why:** `tf.sh` does three jobs: it picks the root, loads `.env`, and picks the Snowflake identity.
Most of its length is plumbing (a hand-written `.env` parser and a search for the winget install).
direnv is a widely used tool that does the same thing with a few lines of shell per folder. The design
that matters stays the same:

- `infra/bootstrap` runs as **you** (`SNOWFLAKE_ADMIN_USER`).
- `infra/envs/*` run as **`SVC_TERRAFORM_CI`**, the same user CI will run as (#9).

**Acceptance criteria**

- [ ] `cd infra/envs/prod && terraform plan` reports `No changes`, running as `SVC_TERRAFORM_CI`.
- [ ] `cd infra/bootstrap && terraform plan` reports `No changes`, running as your admin user.
- [ ] Outside `infra/`, no Snowflake credentials are set in the shell.
- [ ] `infra/tf.sh` is deleted and nothing references it.

**Scaffolding (agent, after you finish step 4):** update `infra/README.md`, `.env.example`,
`docs/agents/terraform.md` (the example **Run** line) and `scripts/setup-snowflake.sh` (`TF=infra/tf.sh`)
so they use direnv.

**How the pieces fit**

```
.env                      (git-ignored) values: users, key paths, org/account               ??? What is this???
infra/.envrc              shared: loads ../.env, AWS profile, JWT auth, TF_VAR_
├── bootstrap/.envrc      source_up + admin user and admin key
└── envs/prod/.envrc      source_up + CI user and CI key
```

The `.envrc` files hold no secrets (they only point at `.env` and at key files outside the repo), so they
are committed.

---

## Step 0: install direnv and hook it into your shell

**Concept:** direnv runs a `.envrc` when you `cd` into its folder and undoes it when you leave.
It runs a file only after you approve it with `direnv allow`, and asks again whenever the file changes.
See [direnv.net](https://direnv.net/).

**Run** (once, in Git Bash):

```bash
winget install direnv.direnv
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
```

Then **close and reopen the terminal**. This also puts `terraform` back on PATH, which is the problem
`tf.sh`'s winget search was working around. In VS Code, set the default terminal profile to Git Bash:
PowerShell has no direnv hook.

**Expect:** `direnv version` prints a version, and `command -v terraform` prints a path.

**Check:** why does direnv ask you to `allow` a file instead of just running it? (Think about what
happens when you `git pull` someone else's `.envrc`.)

---

## Step 1: the shared `infra/.envrc`

**Concept:** Terraform and its providers read configuration from environment variables:

- `TF_VAR_<name>` sets an input variable
  ([Terraform: environment variables](https://developer.hashicorp.com/terraform/cli/config/environment-variables#tf_var_name)).
- The Snowflake provider reads `SNOWFLAKE_*` variables for any argument the `provider` block leaves out
  ([provider docs](https://registry.terraform.io/providers/snowflakedb/snowflake/latest/docs)).

Your `provider "snowflake"` blocks set only `role`. Everything else comes from the environment, which is
why the same `.tf` works both locally and in CI.

**File:** `infra/.envrc`

```bash
# Shared by every root under infra/. Values come from the git-ignored .env at the repo root.
dotenv ../.env

export AWS_PROFILE=serpentair
export SNOWFLAKE_AUTHENTICATOR=SNOWFLAKE_JWT
export TF_VAR_snowflake_admin_user="$SNOWFLAKE_ADMIN_USER"
```

`dotenv` is part of direnv's standard library. It reads `KEY='value'` lines, including the quotes the setup wizard writes, and reloads automatically whenever `.env` changes. That replaces the whole parsing loop in `tf.sh`.

**Run:**

```bash
cd infra
direnv allow
env | grep -E '^(SNOWFLAKE_|AWS_PROFILE|TF_VAR_)' | cut -d= -f1
```

**Expect:** direnv prints `direnv: loading .../infra/.envrc` and an `export +AWS_PROFILE ...` line.
The `grep` lists the key names (only names, so no values end up on screen).

**Check:** `SNOWFLAKE_USER` isn't set yet. Why is it deliberately left out of this shared file?

**Answer** There isn't a single correct value for it yet. infra/bootstrap needs the value to be the .env VAR SNOWFLAKE_ADMIN_USER. infra/envs/prod (+qa) need the value to be SVC_TERRAFORM_CI (user created for terraforming Snowflake).

**More Answer** `infra/.envrc` is loaded for every root through `source_up` - so it only holds what the roots have in common. Common values for our use case are; AWS Profile, Snowflake Authenticator, and Snowflake Admin User. Then, each root adds its own identify - SNOWFLAKE_USER, and SNOWFLAKE_PRIVATE_KEY.

---

## Step 2: the prod root runs as the CI user

**Concept:** `source_up` loads the nearest `.envrc` in a parent folder first, so each root only adds what
is different about it
([direnv stdlib](https://direnv.net/man/direnv-stdlib.1.html#codesourceup-ltfilenamegtcode)).

**File:** `infra/envs/prod/.envrc`

```bash
# prod runs as the CI service user, exactly as GitHub Actions will (#9).
source_up

export SNOWFLAKE_USER="$SNOWFLAKE_CI_USER"
key="${SNOWFLAKE_CI_PRIVATE_KEY_PATH/#\~/$HOME}"   # .env stores a literal ~
watch_file "$key"
SNOWFLAKE_PRIVATE_KEY="$(cat "$key")"
export SNOWFLAKE_PRIVATE_KEY
```

The provider has no environment variable for a key *path*, only `SNOWFLAKE_PRIVATE_KEY` (the key
itself), so the file reads the key in. `watch_file` tells direnv to reload if you rotate the key.

**Run:**

```bash
cd envs/prod
direnv allow
echo "$SNOWFLAKE_USER"
terraform plan
```

**Expect:** `SVC_TERRAFORM_CI`, then `No changes. Your infrastructure matches the configuration.`

**Check:** prod could run as your admin user and plan just the same. What would you stop testing if it
did?

---

## Step 3: the bootstrap root runs as you

**File:** `infra/bootstrap/.envrc`

**Snippet:** same shape as step 2, using `SNOWFLAKE_ADMIN_USER` and `SNOWFLAKE_ADMIN_PRIVATE_KEY_PATH`.
Write it from memory, with a one-line comment saying why bootstrap can't run as the CI user.

**Run:** `cd ../../bootstrap && direnv allow && echo "$SNOWFLAKE_USER" && terraform plan`

**Expect:** your admin user name, then `No changes.`

**Check:** you went straight from `envs/prod` to `bootstrap`. Which variables did direnv unload on the
way out, and which did it load again?

---

## Step 4: retire `tf.sh`

**Run:**

```bash
cd ~ && env | grep -c '^SNOWFLAKE_'   # expect 0: nothing leaks outside infra/
cd -                                  # back into the repo
git rm infra/tf.sh
```

**File:** comments in `infra/bootstrap/versions.tf`, `infra/bootstrap/snowflake_ci_user.tf`,
`infra/envs/prod/versions.tf` and `infra/envs/prod/variables.tf` mention `infra/tf.sh`. Reword them to
point at the root's `.envrc`.

**Expect:** `git grep -n 'tf\.sh'` lists only the scaffolding files (the agent updates those next), and
`infra/validate.sh` still prints `ok` for both roots.

**Check:** scripts and agents don't run your shell hook. How do they get the same environment?
(Answer: `direnv exec infra/envs/prod terraform -chdir=infra/envs/prod plan`. Look up `direnv exec`.)

---

## Experiments (optional)

- **Edit without allowing:** add a comment to `infra/envs/prod/.envrc` and `cd` into the folder. Read
  the `blocked` message, then run `direnv allow`.
- **Missing credentials:** `cd ~` and run `terraform -chdir=<repo>/infra/envs/prod plan`. Read which
  setting the provider says is missing. This is the error CI will give if a secret isn't set (#9).
