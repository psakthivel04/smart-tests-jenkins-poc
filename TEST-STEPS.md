# Test steps: `modern-pipeline-install`

**Platform:** modern  |  **CLI install method:** option 3, CLI installed by the pipeline with pip --user in an ephemeral pod

**What a pass proves:** the install runs in every new pod, so every build pays the install time.

## 0. Prove the install method works without Jenkins (2 minutes)

```bash
cd /Users/psakthivel/IdeaProjects/smart-tests-cli-setup
./scripts/build-agent-images.sh          # builds local/agent-smart-tests:3 and local/agent-plain:1
./scripts/test-cli-install.sh            # expect PASS for this method (option 3) and exit code 0
```
If this fails, the Jenkins build will fail for the same reason, so fix it here first.

## 1. Controller

The modern controller must be running with the plugin, the Kubernetes cloud and the Unify connection
(see `docs/SETUP-MODERN.md` in `smart-tests-cli-setup`). Quick check:

```bash
cd /Users/psakthivel/IdeaProjects/smart-tests-cli-setup && ./scripts/verify.sh
# expect: enabled=true, smartTestsEnabled=true, no "no matching endpoints" lines
kubectl --context kind-cbci-test -n cbci port-forward svc/cbci 8083:8080     # own terminal
```

## 2. Agent

The agent is created by Jenkins for each build from the pod template in the `Jenkinsfile`
(image `local/agent-plain:1`). Nothing to start by hand, but the image must be loaded into the cluster:

```bash
cd /Users/psakthivel/IdeaProjects/smart-tests-cli-setup
LOAD_KIND=1 ./scripts/build-agent-images.sh        # builds and runs: kind load docker-image ...
docker exec cbci-test-control-plane crictl images | grep -E "agent-(smart-tests|plain)"
```

## 3. Job

1. In Jenkins at `http://localhost:8083`: **New Item > Multibranch Pipeline** (or edit your existing one).
2. Branch source: GitHub, repository `https://github.com/psakthivel04/smart-tests-jenkins-poc.git`.
3. Behaviors: Discover branches only, plus **Filter by name (with wildcards)**, include `modern-pipeline-install`.
4. Leave **"Do not register this item on Cloudbees Unify"** unticked (Smart Tests ignores opted-out jobs).
5. Manage Jenkins > System > **GitHub API usage** > **Throttle at/near rate limit** (anonymous GitHub is 60 requests an hour).
6. Save, wait for the scan, open the `modern-pipeline-install` branch job and click **Build Now**. Do not edit the job while it runs.

While the build runs, in a second terminal:

```bash
kubectl --context kind-cbci-test -n cbci get pods -w            # an agent pod appears, runs, is deleted
kubectl --context kind-cbci-test -n cbci get pods -o jsonpath='{range .items[*]}{.metadata.name} {.spec.containers[*].image}{"\n"}{end}'
# the agent pod must show image local/agent-plain:1
```

## 4. What to look for in the console log

- `Successfully installed ... smart-tests-cli-2.18.4 ...`
- `smart-tests-cli 2.18.4`
- `BASE=http://host.docker.internal:8090`
- `Smart Tests created subset <N>`
- the subset's test class names, then the `mvn test` run, then `Finished: SUCCESS`.

**Pass:** the build is green **and** the log contains `Smart Tests created subset`.

## 5. If it fails

| You see | Likely cause / fix |
|---|---|
| `pip: command not found` or `No matching distribution found` | The agent must run `local/agent-plain:1` (Python 3.13) and reach PyPI. |
| `smart-tests: not found` in the test stage | The `export PATH="$HOME/.local/bin:$PATH"` line is missing. |
| `No such DSL method 'withSmartTests'` | The plugin is not installed (or a stale jar on a traditional controller). |
| `Smart Tests is not enabled` / `not connected to Cloudbees Unify` | Manage Jenkins > Cloudbees Unify: Test connection, Save, tick Enable Smart Tests. |
| `404 no matching endpoints found for controller url` | The Unify approval expired or the controller is not a CloudBees CI controller. Re-create the integration and Confirm within about a minute. |
| Build sits on `Jenkins-Imposed API Limiter ... Sleeping` | Anonymous GitHub limit. Wait, or use the throttle setting / a token. Do not rescan. |
| `sleep interrupted` | The job was edited or rescanned mid-build. Re-run and leave it alone. |

## 6. Clean up

Nothing to clean: the agent pod is deleted by Jenkins after the build.
