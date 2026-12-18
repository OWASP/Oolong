# Security Policy

Oolong is an OWASP project. This project voluntarily documents its security practices.

## Supported Versions

Security fixes are made on `main` and shipped in the next Oolong release. Only the latest release is supported: the most recent [GitHub release](https://github.com/OWASP/oolong/releases), the `oolong-server` image it lists, and the matching Helm chart.

## Scope

In scope: the Oolong TEA server (`oolong/oolong-server`), its container image, and the Helm chart (`helm-chart/oolong`), including the Git pod that syncs content.

Out of scope: the content served by an Oolong instance (for example [oolong-project/oolong-demo-content](https://github.com/oolong-project/oolong-demo-content)) and the public demo deployment, unless the issue is caused by Oolong itself.

## Reporting a Vulnerability

Please report security vulnerabilities **privately**, not in public issues, pull requests or discussions.

Use GitHub's private vulnerability reporting: open the repository's [Security tab](https://github.com/OWASP/oolong/security) and choose **Report a vulnerability** (or go to <https://github.com/OWASP/oolong/security/advisories/new>). Only the maintainers can see the report.

Please include:

- the affected version, image digest or commit;
- a description of the issue and its impact;
- steps to reproduce, or a proof of concept;
- any suggested fix or mitigation.

The maintainers will acknowledge the report, assess it, and keep you informed in the advisory. Once a fix is released, the advisory is published, crediting you unless you prefer otherwise. Please give us a reasonable time to fix the issue before disclosing it publicly.

OWASP's own vulnerability reporting process is described at <https://owasp.org/security>.

## No Warranty and EU Cyber Resilience Act Status

The information in this document is provided "as is", without warranties or guarantees. See the project's [license](./LICENSE) for more details.

The maintainers and contributors:

- have no obligations under the EU Cyber Resilience Act (CRA),
- are not Manufacturers, Importers, or Economic Operators,
- assume no financial, contractual, or legal liability,
- and do not provide CRA compliance assurances.

Anyone incorporating this software into commercial products remains solely responsible for such products, including regulatory compliance, risk assessment, and vulnerability management.