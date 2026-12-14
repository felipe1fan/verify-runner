# verify-runner

CI runner for verify and screen workflows: each run clones a third-party repository at a given commit, runs its install, detectors and tests on a GitHub-hosted machine, and uploads a report.

The workflows run third-party code with no secrets and a token without permissions (`permissions: {}`). They start only by manual dispatch; the files here are copies, kept in sync by a script.
