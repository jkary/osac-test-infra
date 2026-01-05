# Nightly Tests Setup Guide

This document explains how to configure GitHub secrets for the nightly E2E testing workflow to securely connect to your public-facing OpenShift cluster.

## Overview

The nightly tests workflow runs Ansible playbooks that test hub creation and VM lifecycle management against an OpenShift cluster. To avoid leaking credentials, all sensitive information is stored as GitHub secrets.

## Required GitHub Secrets

Configure these secrets in your GitHub repository at `Settings → Secrets and variables → Actions → Repository secrets`.

### Authentication Secrets (Choose One Method)

#### Method 1: Full Kubeconfig (Recommended)

| Secret Name | Description | How to Obtain |
|-------------|-------------|---------------|
| `KUBECONFIG_CONTENT` | Complete kubeconfig file content | Run `cat ~/.kube/config` or export from OpenShift console |
| `CLUSTER_DOMAIN` | OpenShift cluster domain suffix | Example: `apps.cluster-abc123.example.com` |
| `TEST_NAMESPACE` | Target namespace for tests | Example: `foobar` or your test namespace |

**To get your kubeconfig:**
```bash
# If using OpenShift CLI
oc config view --flatten --minify > /tmp/kubeconfig
cat /tmp/kubeconfig

# Or from OpenShift web console:
# Click your username → Copy login command → Display Token → copy the kubeconfig
```

#### Method 2: Server + Token

| Secret Name | Description | How to Obtain |
|-------------|-------------|---------------|
| `OCP_SERVER` | OpenShift API server URL | Example: `https://api.cluster-abc123.example.com:6443` |
| `OCP_TOKEN` | Service account or user token | See "Getting an Access Token" below |
| `CLUSTER_DOMAIN` | OpenShift cluster domain suffix | Example: `apps.cluster-abc123.example.com` |
| `TEST_NAMESPACE` | Target namespace for tests | Example: `foobar` or your test namespace |

**Getting an Access Token:**

Option A - Service Account Token (Recommended for CI/CD):
```bash
# Create a service account
oc create serviceaccount github-actions-runner -n <namespace>

# Grant necessary permissions
oc adm policy add-role-to-user admin system:serviceaccount:<namespace>:github-actions-runner -n <namespace>

# Create a long-lived token (OpenShift 4.11+)
oc create token github-actions-runner -n <namespace> --duration=8760h
```

Option B - Personal Token:
```bash
# Login to OpenShift
oc login <server-url>

# Get your token
oc whoami -t
```

### Fulfillment CLI Secret

| Secret Name | Description | How to Obtain |
|-------------|-------------|---------------|
| `FULFILLMENT_CLI_URL` | Direct download URL for fulfillment-cli binary | Provide a publicly accessible URL (e.g., GitHub release, S3 bucket with presigned URL, or internal artifact repository) |

**Example URLs:**
- GitHub Release: `https://github.com/org/repo/releases/download/v1.0.0/fulfillment-cli-linux-amd64`
- S3 presigned URL: `https://bucket.s3.amazonaws.com/fulfillment-cli?X-Amz-Algorithm=...`
- Internal registry: `https://artifacts.company.com/binaries/fulfillment-cli`

### Optional Secrets

| Secret Name | Description | Default |
|-------------|-------------|---------|
| `TEST_NAMESPACE` | Can be overridden at workflow dispatch | `foobar` |

## Setting Up GitHub Secrets

### 1. Navigate to Repository Secrets
1. Go to your GitHub repository
2. Click `Settings` → `Secrets and variables` → `Actions`
3. Click `New repository secret`

### 2. Add Each Secret
For each required secret:
1. Click `New repository secret`
2. Enter the **Name** exactly as shown in the tables above
3. Paste the **Value** (secret content)
4. Click `Add secret`

### 3. Verify Secrets
After adding all secrets, you should see them listed (values will be hidden):
- `KUBECONFIG_CONTENT` (or `OCP_SERVER` + `OCP_TOKEN`)
- `CLUSTER_DOMAIN`
- `TEST_NAMESPACE`
- `FULFILLMENT_CLI_URL`

## Security Best Practices

### Credential Management

1. **Use Service Accounts**: Create dedicated service accounts for CI/CD instead of personal tokens
2. **Principle of Least Privilege**: Grant only necessary permissions to the service account
3. **Token Rotation**: Regularly rotate tokens and update GitHub secrets
4. **Separate Environments**: Use different credentials for test vs. production clusters

### Token Scoping

When creating service account tokens, limit scope:
```bash
# Create token with specific duration and namespace scope
oc create token github-actions-runner \
  -n <namespace> \
  --duration=8760h \
  --bound-service-account-name=github-actions-runner
```

### Monitoring

1. **Audit Access**: Regularly review service account usage in OpenShift
2. **Monitor Logs**: Check GitHub Actions logs for unusual activity
3. **Enable Alerts**: Set up alerts for failed authentication attempts

### Secret Hygiene

- Never commit credentials to the repository
- Don't expose secrets in workflow logs (GitHub automatically masks secrets)
- Rotate credentials if they're ever exposed
- Use separate credentials per repository/environment

## Workflow Configuration

### Running Tests Manually

You can trigger the workflow manually with custom parameters:

1. Go to `Actions` → `Nightly E2E Tests`
2. Click `Run workflow`
3. Configure options:
   - **test_namespace**: Override the default namespace
   - **run_hub_tests**: Enable/disable hub creation tests
   - **run_vm_tests**: Enable/disable VM creation tests

### Scheduled Runs

By default, tests run automatically at 2 AM UTC daily. To modify the schedule, edit `.github/workflows/nightly-tests.yaml`:

```yaml
on:
  schedule:
    - cron: '0 2 * * *'  # Modify this line
```

Cron syntax examples:
- `0 2 * * *` - Daily at 2 AM UTC
- `0 */6 * * *` - Every 6 hours
- `0 0 * * 0` - Weekly on Sunday at midnight
- `0 0 1 * *` - Monthly on the 1st at midnight

## Troubleshooting

### Authentication Failures

**Error**: `error: You must be logged in to the server (Unauthorized)`

**Solutions**:
1. Verify `KUBECONFIG_CONTENT` or `OCP_TOKEN` is set correctly
2. Check token hasn't expired: `oc whoami` using the token
3. Verify service account has correct permissions

### Connection Issues

**Error**: `Unable to connect to the server`

**Solutions**:
1. Verify `OCP_SERVER` URL is correct and accessible from GitHub runners
2. Check cluster firewall rules allow GitHub Actions IP ranges
3. Verify cluster is publicly accessible

### Namespace Issues

**Error**: `namespace not found`

**Solutions**:
1. Create the namespace: `oc create namespace <test-namespace>`
2. Grant service account access to the namespace
3. Verify `TEST_NAMESPACE` secret matches existing namespace

### fulfillment-cli Issues

**Error**: `FULFILLMENT_CLI_URL secret is not set`

**Solutions**:
1. Set the `FULFILLMENT_CLI_URL` secret in GitHub
2. Verify URL is accessible from GitHub Actions runners
3. Check URL returns binary file, not HTML/error page

## Testing the Setup

After configuring secrets, test the workflow:

1. Go to `Actions` → `Nightly E2E Tests`
2. Click `Run workflow`
3. Select branch and click `Run workflow`
4. Monitor the execution and check logs

If tests fail:
1. Check the workflow logs for specific error messages
2. Verify all secrets are set correctly
3. Test authentication manually with provided credentials
4. Review the "Troubleshooting" section above

## Additional Resources

- [GitHub Actions Encrypted Secrets](https://docs.github.com/en/actions/security-guides/encrypted-secrets)
- [OpenShift CLI Documentation](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html)
- [Service Account Tokens](https://docs.openshift.com/container-platform/latest/authentication/understanding-and-creating-service-accounts.html)
- [Ansible Vault for Additional Security](https://docs.ansible.com/ansible/latest/user_guide/vault.html)

## Support

For issues with:
- **Workflow configuration**: Open an issue in this repository
- **OpenShift access**: Contact your cluster administrator
- **fulfillment-cli**: Contact the fulfillment service team
