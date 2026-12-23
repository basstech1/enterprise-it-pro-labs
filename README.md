# AI for the Enterprise IT Pro — Verified Labs Edition

Companion exercises for the book by **Bass Ndao**. This repository contains only educational lab material, not the book manuscript.

## Download version 1.0.0

Download `Enterprise_IT_Pro_Verified_Labs.zip` from the **v1.0.0** release assets. The archive is deliberately unchanged from the verified edition.

SHA-256: `058d9c54e2cd9d138f87ff749e815d9e837ea441257a84a17463f79fb67244e7`

Extract the ZIP and open a terminal in the `Enterprise_IT_Pro_Verified_Labs` folder. Using an installed Python 3.11 or newer:

Windows:

```powershell
py -3 verify_labs.py
```

If the Python launcher is not installed but Python is, use `python verify_labs.py`.

Linux/macOS:

```bash
python3 verify_labs.py
```

Optional Bash and PowerShell checks skip explicitly if their respective runtimes are unavailable. A nonzero exit status indicates a verification failure. Use `--record your_run.json` to save an evidence file.

## What has been verified

| Environment | Required lab outputs | Test cases |
|---|---:|---|
| Linux x86_64, CPython 3.11.18, 3.12.16 and 3.13.5 | 17/17 in each full run | 33 passed, 0 failed in each full run |
| Native Windows AMD64, CPython 3.13.14 | 17/17 | 32 passed, 1 optional Bash check skipped, 0 failed |

The original archive's README and evidence reflect the earlier Linux-only runs. The Windows result was added to the release documentation after the original archive was tested; the ZIP checksum remains identical.

The examples use fictional fixtures, standard-library Python, and optional local shells. No external AI service, account credentials, enterprise tenant, production data, or network is needed. The tests verify those offline examples, not live integrations or every possible input. Run only in an approved test environment; never enter real credentials, sensitive logs or company data.

## License

The MIT license in `LICENSE` applies to the companion sample software and its associated lab documentation. It does not license the book manuscript, diagrams, cover, or other materials outside this repository.
