# Contributing to Stoa Labs

Thank you for your interest in contributing. Stoa Labs is a community-driven open source organization, and every contribution matters, whether it is a bug report, a documentation fix, a new idea, or a pull request.

This is the default contribution guide for all repositories in the organization. A repository may have its own `CONTRIBUTING.md` with additional details, which takes precedence.

## Ways to Contribute

- **Report bugs** by opening an issue.
- **Suggest features** or improvements through an issue or in [Discussions](https://github.com/orgs/stoa-labs-oss/discussions).
- **Improve documentation**, examples, and translations.
- **Review pull requests** and help others by answering questions.
- **Write code** to fix bugs or implement planned features.

You do not need to write code to make a meaningful contribution.

## Before You Start

1. Read our [Code of Conduct](./CODE_OF_CONDUCT.md). By participating, you agree to follow it.
2. **Do not report security vulnerabilities in public.** Follow our [Security Policy](./SECURITY.md) instead.
3. Search existing issues and discussions to avoid duplicates.
4. For larger changes, open an issue or discussion first so we can agree on the approach before you spend time on code.

## Reporting Bugs

A good bug report includes:

- What you expected to happen and what actually happened
- Steps to reproduce the problem
- Version, operating system, and relevant configuration
- Logs or error messages, with any secrets or personal data removed

## Suggesting Features

Describe the problem you want to solve, not only the solution you have in mind. Explain who benefits and what alternatives you considered. For a security tool, it also helps to describe the threat you are trying to address.

## Submitting a Pull Request

1. **Fork** the repository and create a branch from the default branch. Use a short, descriptive name such as `fix/streaming-timeout` or `docs/quickstart`.
2. **Make focused changes.** One pull request should address one concern. Small PRs are reviewed faster.
3. **Follow the existing style** of the project, including formatting and naming conventions. Run the project's linters and formatters if available.
4. **Add or update tests** for behavior you change. For detection rules, include examples of both malicious and benign inputs where possible.
5. **Update documentation** if your change affects usage or behavior.
6. **Write clear commit messages.** We recommend the [Conventional Commits](https://www.conventionalcommits.org) style, for example `fix: handle empty request body`.
7. **Sign off your commits** with `git commit -s`. This adds a `Signed-off-by` line to confirm that you have the right to submit the work under the project's license, following the [Developer Certificate of Origin](https://developercertificate.org).
8. **Open the pull request** and fill in the template. Link the related issue if there is one.

## Review Process

Maintainers are volunteers, so reviews may take some time. We will do our best to respond, give constructive feedback, and explain our decisions. If a pull request has had no response for a couple of weeks, a polite comment to follow up is welcome.

A pull request may be declined if it does not fit the project's scope or direction. This is not a judgment on your work, and we will explain why when we can.

## Security-Sensitive Contributions

Because our tools are used to protect other systems, we hold changes to a high standard:

- Avoid adding dependencies unless they are clearly needed and well maintained.
- Never commit secrets, tokens, or real personal data, including in test fixtures.
- Do not include working exploits or payloads aimed at real, third-party systems. Test samples should be harmless and clearly labeled.
- Be honest about limitations. Documentation and claims should match what the code actually does.

## Licensing

By contributing, you agree that your contributions will be licensed under the same license as the repository you are contributing to. Check the `LICENSE` file in each repository.

## Getting Help

If you are stuck or unsure where to start, ask in [Discussions](https://github.com/orgs/stoa-labs-oss/discussions). Look for issues labeled `good first issue` or `help wanted` if you are looking for a place to begin.

Thank you for helping make security more open and accessible.
