# Jenkins + Kubernetes Sealed Secrets (GitOps)

This project demonstrates secure GitOps-based secret management using:

- Jenkins
- Kubernetes
- Bitnami Sealed Secrets
- kubeseal CLI

## Problem
Kubernetes Secrets are base64-encoded and unsafe to store in Git.

## Solution
Secrets are encrypted using Sealed Secrets before committing to Git.
Only the Kubernetes controller can decrypt them.

## Workflow
1. Jenkins creates a Kubernetes Secret (runtime only)
2. Secret is encrypted using kubeseal
3. Encrypted SealedSecret is committed to Git
4. Sealed Secrets controller decrypts it inside the cluster
5. Application consumes secrets securely as environment variables

## Security Highlights
- No plaintext secrets in Git
- GitOps-compliant workflow
- Production-grade secret handling
