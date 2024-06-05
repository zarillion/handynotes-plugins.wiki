These steps will help you install and enable the `ssh-agent` service on Windows to allow SSH agent forwarding into development containers.

# Install OpenSSH via PowerShell

This official page outlines the steps to install OpenSSH: [Key-based authentication in OpenSSH for Windows](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement)

The document above describes how to install both the client (`ssh-agent`) and the server (`sshd`). We only need the client, so the minimal PowerShell steps are (run as administrator):

```PowerShell
# Install the OpenSSH Client
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0

# By default the ssh-agent service is disabled. Configure it to start automatically.
# Make sure you're running as an Administrator.
Get-Service ssh-agent | Set-Service -StartupType Automatic

# Start the service
Start-Service ssh-agent

# This should return a status of Running
Get-Service ssh-agent

# Now load your key files into ssh-agent
ssh-add $env:USERPROFILE\.ssh\id_ed25519

# This should show your key is loaded in the agent
ssh-add -l
```

Replace `id_ed25519` with the name of your private key file if it differs.