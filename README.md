# slack-job-monitor

A lightweight CLI wrapper for `nohup` that sends a Slack Direct Message (DM) when a background job finishes.

## 1. Installation

Clone this repository and install `slack-job-monitor` to `/usr/local/bin`:

```bash
git clone git@github.com:<ORG_OR_USER>/slack-job-monitor.git
sudo cp slack-job-monitor/slack-job-monitor /usr/local/bin/slack-job-monitor
sudo chmod 755 /usr/local/bin/slack-job-monitor
```

## 2. Setup
1. Obtain the shared SLACK_BOT_TOKEN (xoxb-...).
2. Copy your Slack Member ID (U...) in Slack: Profile → ⋮ (More) → Copy member ID.
3. Add both environment variables to your ~/.bashrc:

```bash
echo 'export SLACK_BOT_TOKEN="xoxb-your-bot-token"' >> ~/.bashrc
echo 'export SLACK_MEMBER_ID="U01234567"' >> ~/.bashrc
source ~/.bashrc
```

## 3. Usage
#### Attach notification to an already running process.

```bash
slack-job-monitor -p <PID>
```

- Watches the running `<PID>` and sends a Slack DM when it terminates. 

#### Run a new background job (replaces `nohup ... &`)

```bash
slack-job-monitor python hoge.py --arg1 foo --arg2 bar
```

- Runs the commands via `nohup` and writes output to `nohup_YYYYMMDD_HHMMSS.out`.


