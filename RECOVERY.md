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

The requirements file is empty. The install line follows the project README. train_model.py reads data/train.csv while the tracked file is train.csv. The training import expects app.preprocess, but the source contains a top-level preprocess.py next to app.py. The commands below stage only the training files in a new temporary directory so the web module cannot shadow the training package. Check that Python resolves the import there. Retain the original files unchanged. This layout is source-derived and has not been trained in this audit. Restore trusted model.pkl and vectorizer.pkl together or train in a disposable directory. The root view references a template absent from this snapshot. Keep debug mode bound to loopback.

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
if ((Test-Path model.pkl) -xor (Test-Path vectorizer.pkl)) { throw "Restore a matching pair first" }
if (!(Test-Path model.pkl)) {
    $run = Join-Path ([IO.Path]::GetTempPath()) ([guid]::NewGuid().ToString("N"))
    New-Item -ItemType Directory -Path $run | Out-Null
    New-Item -ItemType Directory -Path "$run/app","$run/data" | Out-Null
    Copy-Item preprocess.py "$run/app/preprocess.py"
    Copy-Item train.csv "$run/data/train.csv"
    Copy-Item train_model.py $run
    Push-Location $run
    try {
        python train_model.py
        if ($LASTEXITCODE) { throw "Training failed. Preserve the temporary directory for review." }
    } finally { Pop-Location }
    foreach ($f in "model.pkl","vectorizer.pkl") {
        [IO.File]::Copy((Join-Path $run $f),(Join-Path $PWD $f),$false)
    }
}
if (!(Test-Path results)) { New-Item -ItemType Directory results | Out-Null }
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
