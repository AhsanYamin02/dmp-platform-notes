# Troubleshooting Log

## Entry Template

### Date
YYYY-MM-DD

### Topic
Short name of the issue

### Context
What I was trying to do

### Symptom
Exact error or failure behavior

### Root Cause
Why it happened

### Fix
What solved it

### Prevention
How to avoid it next time

---

## Example Entry

### Date
2026-04-10

### Topic
ssh-add could not open connection to authentication agent

### Context
Attempted to load SSH private key into agent for GitHub authentication.

### Symptom
`Could not open a connection to your authentication agent.`

### Root Cause
The SSH agent process was not running in the shell session.

### Fix
Started the SSH agent with:
`eval "$(ssh-agent -s)"`
Then added the key with:
`ssh-add ~/.ssh/id_ed25519`

### Prevention
Start ssh-agent before using ssh-add in fresh shell sessions when needed.
