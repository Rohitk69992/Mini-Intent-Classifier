# Mini-Intent-Classifier recovery

Flask exposes a lead intent classifier. train_model.py produces a TF-IDF vectorizer and classifier for intent_model.py. app.py handles prediction requests.

## Source record for 2026-12-23

[Mini-Intent-Classifier](https://github.com/Rohitk69992/Mini-Intent-Classifier) on `main` at `80232a31b4eba7b59f2eda2cf981c2cfce4bfb53` is the inspected source before this guide. Source date 2026-10-07T17:14:47+05:30. A commit identifies source, not a last known passing build.

The audit used the remote tree. A corresponding working Git checkout was not verified. Private runtime settings and local-only progress remain unknown.

## Fresh Windows checkout

Install Git for Windows and PowerShell. Authenticate with an authorized account using Git Credential Manager. Install Python with the Windows launcher. Use 3.11 as a reconstruction baseline unless the project manifest specifies otherwise. Start in a new parent directory. Review storage and network requirements before fetching a full clone. Stop after any failed command.

```powershell
$source = "80232a31b4eba7b59f2eda2cf981c2cfce4bfb53"
git clone --branch main https://github.com/Rohitk69992/Mini-Intent-Classifier.git Mini-Intent-Classifier
if ($LASTEXITCODE) { throw "Clone failed" }
Set-Location Mini-Intent-Classifier
git switch -c recovery-$($source.Substring(0,8)) $source
if ($LASTEXITCODE -or (git rev-parse HEAD) -ne $source) { throw "Source check failed" }
git status --short
```

## Dependencies and private inputs

GitHub language inventory includes Python. Inspect `requirements.txt` for versions and build requirements. Do not commit recovered settings or data. Use a separate encrypted store for irreplaceable inputs. No external backup ID or validated restore was established.

The requirements file is empty. The install line follows the project README. train_model.py reads data/train.csv while the tracked file is train.csv. Stage a copy only in a new checkout. Restore trusted model.pkl and vectorizer.pkl together or train in a disposable directory. The root view references a template absent from this snapshot. Keep debug mode bound to loopback.

## Rebuild the environment

Work in a new checkout. Review package scripts before installation. Use the same PowerShell session for the checks below.

```powershell
py -3.11 -m venv .recovery-venv
. .\.recovery-venv\Scripts\Activate.ps1
python -m pip install flask scikit-learn pandas joblib
```

## Checks and startup

Run checks first.

```powershell
if (!(Test-Path data)) { New-Item -ItemType Directory data | Out-Null }
if (!(Test-Path data/train.csv)) { Copy-Item train.csv data/train.csv }
if (!(Test-Path model.pkl) -and !(Test-Path vectorizer.pkl)) { python train_model.py }
Get-Item model.pkl,vectorizer.pkl
```

Continue with the following commands after resolving the prerequisites above.

```powershell
python -m flask --app app run --host 127.0.0.1
```

## Next development task

Check the JSON contract in app.py and exercise POST /predict with benign text. Resolve the missing template separately. No automated regression suite was located.

## Verification and troubleshooting

PARTIALLY VERIFIED. The default branch, source object, tracked paths and available implementation were inspected. Runtime behavior and the last fully working state are unverified. All other installation, service, data recovery and test steps are DOCUMENTED BUT NOT EXECUTED. If a file is missing, compare git ls-tree -r --name-only HEAD with the expected path and check the private manifest. On version conflicts, compare the active runtime and dependency pins before changing any lockfile. Preserve the failing copy and diagnostic output privately.
