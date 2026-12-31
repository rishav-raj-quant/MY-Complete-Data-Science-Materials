# Security and Developer Tools

Use security projects for defensive engineering on systems you own or are authorized to assess. This catalogue focuses on software supply-chain hygiene and safer developer workflows.

## Defensive security and software supply chain

| Project | Upstream | What to study |
|---|---|---|
| OWASP Juice Shop | [juice-shop/juice-shop](https://github.com/juice-shop/juice-shop) | Intentionally vulnerable application for controlled security learning |
| Trivy | [aquasecurity/trivy](https://github.com/aquasecurity/trivy) | Vulnerability, filesystem, image and configuration scanning |
| Checkov | [bridgecrewio/checkov](https://github.com/bridgecrewio/checkov) | Infrastructure-as-code security checks |
| Gitleaks | [gitleaks/gitleaks](https://github.com/gitleaks/gitleaks) | Detect accidentally committed secrets |
| Semgrep | [semgrep/semgrep](https://github.com/semgrep/semgrep) | Static analysis and secure coding checks |
| OpenSSF Scorecard | [ossf/scorecard](https://github.com/ossf/scorecard) | Signals about open-source project security practices |

## Developer productivity and coding-agent workflows

| Project | Upstream | What to study |
|---|---|---|
| Cursor Plugins | [cursor/plugins](https://github.com/cursor/plugins) | Official Cursor plugin examples and extensions |
| Superpowers | [obra/superpowers](https://github.com/obra/superpowers) | Structured software-development workflows for coding agents |
| Skills for Real Engineers | [mattpocock/skills](https://github.com/mattpocock/skills) | Reusable engineering skills for coding agents |
| Impeccable | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Design guidance and review skills |

## Suggested repository hygiene workflow

1. Add a clear license and README to your own project.
2. Keep secrets in environment variables or a secrets manager—not in source code.
3. Add Gitleaks to detect accidental secret commits.
4. Run dependency and container scans with Trivy.
5. Add code checks with Semgrep and infrastructure checks with Checkov where relevant.
6. Review third-party actions, packages and agent tools before granting permissions.
7. Pin dependencies and document update/patch practices.
8. Keep security scanning results and remediation decisions visible in pull requests.

## Safe experimentation

Use a disposable local environment or a deliberately vulnerable training target such as OWASP Juice Shop. Do not scan, access or test systems without permission. Do not give experimental agents unrestricted shell, filesystem, browser or cloud credentials.
