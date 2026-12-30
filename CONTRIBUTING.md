# Contributing to StreamISO

Thank you for helping. These rules apply to every repository of the organization unless the repository says
otherwise. Everyone taking part follows the [code of conduct](CODE_OF_CONDUCT.md).

## Before you start

- For a bug, open an issue with the steps that show it, what you expected, and the logs (`docker logs
  streamiso-catalog`, `docker logs streamiso-player`). Remove passwords and addresses you do not want public.
- For a feature, open an issue first, so we can agree on where it belongs. Most integrations fit as a webhook or
  an HTTP provider of the server rather than a change to the server itself.
- Copy protection: the images include nothing that removes it (such as libdvdcss or AACS keys); please keep it so.

## Pull requests

- Never push to `master`: work on a branch and open a pull request. `master` is always releasable.
- One subject per pull request, with a title that says what changes for the user.
- Builds and tests run in Docker; nothing needs to be installed on your machine besides Docker. Each repository's
  README says how.
- CI must pass. Add or update tests with the change.
- Give it a label with the kind of change (`bug`, `enhancement`, `security`...): the notes of the next version are grouped by
  it. GitHub does not merge without the label and a green CI. How a version comes out is in [RELEASING.md](RELEASING.md).
- Write docs and comments in plain English, for someone new to the code.

## License

By contributing you agree that your work is published under the repository's license (Apache 2.0).
