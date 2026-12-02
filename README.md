# serpentair
Repo to keep track of code used to analyze, transform, and work with IAQ, energy, and climate data.

## Setup

### Command-line tools (once per machine)

These are standalone programs, not Python packages, so they are installed for your Windows user rather than in `.venv`. Use Git Bash as your terminal (in VS Code, set it as the default terminal profile).

1. Install them:

   ```bash
   winget install Hashicorp.Terraform
   winget install direnv.direnv
   winget install Amazon.AWSCLI
   ```

2. Hook direnv into Git Bash, so it loads each folder's `.envrc` when you `cd` in:

   ```bash
   echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
   ```

3. Close and reopen the terminal, so it picks up the new PATH and the hook.
4. Check: `terraform version` and `direnv version` both print a version, and `cd infra && echo "$AWS_PROFILE"` prints `serpentair`. The last check proves the hook works; the first time, run `direnv allow` inside `infra/` to approve its `.envrc`.

Each root under `infra/` sets the oldest Terraform version it accepts (`required_version` in `versions.tf`). Credentials and running Terraform are covered in [infra/README.md](infra/README.md).

### Signing in to AWS

Terraform keeps its state in S3, so every `terraform plan` or `apply` needs a current AWS sign-in through the `serpentair` CLI profile:

```bash
aws login --profile serpentair                  # opens a browser; if asked for a Region, enter us-east-2
aws sts get-caller-identity --profile serpentair # check: prints the account and role
```

A sign-in lasts 12 hours and renews itself for up to 90 days. When it runs out, Terraform fails with `No valid credential sources found` or `login session has expired`; run `aws login --profile serpentair` again. You don't pass `--profile` to Terraform: `infra/.envrc` sets `AWS_PROFILE=serpentair`.

### Python

1. Create a Virtual environment called .venv
2. Run: `pip install -r requirements.txt` to install the necessary python packages
3. You should now be set up.