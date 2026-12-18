# secure-pipeline-demo

![CI](https://github.com/pelinguclu/secure-pipeline-demo/actions/workflows/ci.yml/badge.svg)

A small DevSecOps practice project: a minimal Flask app protected by an automated CI pipeline that runs tests, scans for leaked secrets and checks dependencies for known vulnerabilities on every push.

I built it to learn how security checks fit into a development pipeline ("shift-left"), not to build a complex app.

## What the pipeline does

Every `git push` and pull request starts a GitHub Actions workflow (`.github/workflows/ci.yml`) with three independent jobs:

| Job | Tool | What it checks |
|---|---|---|
| `test` | pytest | The `/health` endpoint returns `200` and `{"status": "ok"}` |
| `gitleaks` | Gitleaks | Hard-coded secrets (keys, tokens, passwords) in the code and the full git history |
| `trivy` | Trivy (filesystem scan) | Known vulnerabilities (CVEs) in dependencies, only `HIGH` and `CRITICAL`; findings fail the job |

The workflow only has read access to the repository (`permissions: contents: read`).

## Project structure

```
app.py              Flask app with a /health endpoint
test_app.py         pytest test for /health
requirements.txt    Pinned dependencies
Dockerfile          Container image for the app
.dockerignore       Files excluded from the Docker build
.gitignore          Files excluded from Git (.venv, __pycache__, .env)
.github/workflows/  CI pipeline
```

## Run it locally

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -v
flask --app app run
```

Then open `http://127.0.0.1:5000/health`.

With Docker:

```bash
docker build -t secure-pipeline-demo .
docker run -d -p 5000:5000 --name demo secure-pipeline-demo
curl -i http://127.0.0.1:5000/health
```

## Break and fix

I tested that the pipeline really catches problems:

- **Tests:** I changed the expected value in the test on purpose. The pipeline turned red (run #2). I fixed it and it turned green again (run #3).
- **Trivy:** I added a separate file with an outdated Flask version (`flask==0.12.2`). Trivy failed the pipeline (run #8). I removed it and the pipeline turned green again (run #9).

See all runs: [Actions history](https://github.com/pelinguclu/secure-pipeline-demo/actions)

## What I learned
- I built a CI pipeline for the first time.
- I got my first hands-on experience of what DevSecOps looks like through a small project.
- I used Flask for the first time.


- A pipeline only helps if I have seen it fail: a check that is never red might not check anything.
- YAML indentation matters. Several of my errors were a few missing spaces.
-  in the shell overwrites a file without warning. I overwrote `requirements.txt` by accident and restored it with `git restore`.
- Gitleaks scans the whole history, so a secret removed in a later commit is still found. Leaked secrets must be revoked, not just deleted.
- Docker layers are cached, so installing dependencies before copying the code makes builds faster.

## Not done yet

- Gitleaks break-and-fix test
- Trivy scan of the Docker image
- Semgrep (static code analysis)



## Türkçe özet

Bu proje, küçük bir Flask uygulamasını her `git push`'ta otomatik olarak test eden (pytest), sızmış gizli bilgileri tarayan (Gitleaks) ve bağımlılıklardaki bilinen güvenlik açıklarını kontrol eden (Trivy) bir DevSecOps çalışmasıdır. Amaç, güvenlik kontrollerinin yazılım geliştirme sürecinin içine nasıl yerleştirildiğini öğrenmektir.
