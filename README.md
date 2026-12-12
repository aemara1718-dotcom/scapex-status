# scapex-status

Checks every 10 minutes that https://scapex.io and its api answer. When one does not answer after 3 tries, the run fails and
GitHub emails the repository owner. See `.github/workflows/up.yml`.
