# Test steps: `traditional-venv`

**Platform:** traditional  |  **CLI install method:** option 4, CLI installed by the pipeline into a virtualenv

**What a pass proves:** the CLI is isolated in .venv and does not touch the agent's system Python.

## 0. Prove the install method works without Jenkins (2 minutes)

```bash
cd /Users/psakthivel/IdeaProjects/smart-tests-cli-setup
./scripts/build-agent-images.sh          # builds local/agent-smart-tests:3 and local/agent-plain:1
./scripts/test-cli-install.sh            # expect PASS for this method (option 4) and exit code 0
```
If this fails, the Jenkins build will fail for the same reason, so fix it here first.

## 1. Controller

The traditional controller must be running with the plugin deployed and connected to Unify
(see `docs/SETUP-TRADITIONAL.md` in `smart-tests-cli-setup`). Quick check:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:8082/login          # expect 200
grep -E "<enabled>|smartTestsEnabled" $HOME/.jenkins-cm-local/com.cloudbees.jenkins.plugins.cbp.CBPConnectionConfiguration.xml
# expect: <enabled>true</enabled> and <smartTestsEnabled>true</smartTestsEnabled>
```

## 2. Agent

1. In Jenkins: Manage Jenkins > Nodes > New Node `st-plain` > Permanent Agent, remote root dir
   `/home/jenkins/agent`, launch by connecting to the controller. Copy the node's **secret**.
2. Start the agent container:

```bash
docker run -d --name st-plain-agent local/agent-plain:1 \
  -url http://host.docker.internal:8082/ -webSocket -workDir=/home/jenkins/agent <SECRET> st-plain
docker logs st-plain-agent | tail -3        # expect: Connected
```

## 3. Job

1. In Jenkins at `http://localhost:8082`: **New Item > Multibranch Pipeline** (or edit your existing one).
2. Branch source: GitHub, repository `https://github.com/psakthivel04/smart-tests-jenkins-poc.git`.
3. Behaviors: Discover branches only, plus **Filter by name (with wildcards)**, include `traditional-venv`.
4. Leave **"Do not register this item on Cloudbees Unify"** unticked (Smart Tests ignores opted-out jobs).
5. Manage Jenkins > System > **GitHub API usage** > **Throttle at/near rate limit** (anonymous GitHub is 60 requests an hour).
6. Save, wait for the scan, open the `traditional-venv` branch job and click **Build Now**. Do not edit the job while it runs.

## 4. What to look for in the console log

- `python3.13 -m venv .venv`
- `Successfully installed ... smart-tests-cli-2.18.4 ...`
- `smart-tests-cli 2.18.4`
- `BASE=http://host.docker.internal:8090`
- `Smart Tests created subset <N>`
- the subset's test class names, then the `mvn test` run, then `Finished: SUCCESS`.

**Pass:** the build is green **and** the log contains `Smart Tests created subset`.

## 5. If it fails

| You see | Likely cause / fix |
|---|---|
| `python3.13: not found` | The agent must run `local/agent-plain:1`. |
| `smart-tests: not found` in the test stage | The `export PATH="$WORKSPACE/.venv/bin:$PATH"` line is missing. |
| `No such DSL method 'withSmartTests'` | The plugin is not installed (or a stale jar on a traditional controller). |
| `Smart Tests is not enabled` / `not connected to Cloudbees Unify` | Manage Jenkins > Cloudbees Unify: Test connection, Save, tick Enable Smart Tests. |
| `404 no matching endpoints found for controller url` | The Unify approval expired or the controller is not a CloudBees CI controller. Re-create the integration and Confirm within about a minute. |
| Build sits on `Jenkins-Imposed API Limiter ... Sleeping` | Anonymous GitHub limit. Wait, or use the throttle setting / a token. Do not rescan. |
| `sleep interrupted` | The job was edited or rescanned mid-build. Re-run and leave it alone. |

## 6. Clean up

```bash
docker rm -f st-plain-agent      # then delete the node `st-plain` in Jenkins if you will not reuse it
```
