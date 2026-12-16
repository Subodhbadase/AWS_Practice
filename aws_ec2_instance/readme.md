# AWS EC2 Practice: Launch, Connect with SSH, and Use Linux

This guide documents a hands-on Amazon EC2 exercise: launch an Amazon Linux virtual server, connect to it from Windows using SSH and a key pair, run basic Linux commands, and clean up the instance.

> **Cost and security:** EC2, EBS storage, and public IPv4 addresses can incur charges. Check current AWS pricing and free-tier eligibility for your account and region. Restrict SSH to your own trusted IP address, never share or commit your private `.pem` key, and terminate the practice instance when finished.

## What this lab covers

- Launching an Amazon Linux 2023 EC2 instance in the AWS Management Console.
- Selecting a small instance type, key pair, network settings, and storage.
- Connecting from Windows with an SSH client.
- Running and understanding common Linux commands.
- Updating the instance and optionally installing a simple web server.
- Verifying the instance and cleaning up AWS resources.

## Example setup shown in the screenshots

The screenshots show an instance launched in **US East (N. Virginia) (`us-east-1`)** with Amazon Linux 2023, instance type `t3.micro`, an 8 GiB `gp3` root volume, and the name `My_first_server`. The key pair is named `my_key`, and the SSH login user is `ec2-user`.

Your instance ID, public IP/DNS, key pair name, region, AMI, and network settings will differ. Treat values visible in screenshots as examples, not as credentials or values to reuse. The actual private key file is downloaded when you create a key pair; AWS does not let you download it again later.

## How EC2 and SSH fit together

```text
Your Windows computer
        |
        | SSH over TCP port 22, authenticated with your private key
        v
EC2 instance (Amazon Linux; login user: ec2-user)
```

SSH encrypts the connection. The `.pem` file proves that you possess the private key matching the public key installed on the instance. The security group acts as a virtual firewall and must permit inbound SSH from your current public IP.

## Step 1: Open the EC2 launch page

1. Sign in to the AWS Management Console and select the region where you want the instance. The example uses **US East (N. Virginia) (`us-east-1`)**.
2. Open **EC2 → Instances → Launch instances**.
3. Set a clear **Name**, for example `My_first_server`. Names are tags and can be changed later.

## Step 2: Choose an Amazon Machine Image (AMI)

1. Under **Application and OS Images (Amazon Machine Image)**, select **Amazon Linux 2023 AMI** (or another OS you specifically intend to practice with).
2. Check the AMI publisher and architecture before launching. The AMI determines the operating system installed on the virtual machine.
3. Review the displayed pricing and free-tier eligibility; availability and eligibility can vary by account and date.

## Step 3: Choose an instance type

1. For a small learning exercise, choose an eligible small instance such as `t3.micro` if it is available and appropriate for your account.
2. Review its vCPU, memory, architecture compatibility, and estimated cost. Do not assume a type is free just because the console labels it eligible.

## Step 4: Create or select a key pair

1. In **Key pair (login)**, choose **Create new key pair** if you do not already have a usable private key.
2. Give it a recognizable name such as `my_key`, select the `.pem` private-key format, and create/download it.
3. Save the downloaded file in a secure location that you can find, for example `C:\Users\YOUR-WINDOWS-USER\.ssh\my_key.pem`.
4. Do not upload the `.pem` file to GitHub, email it, paste it into chat, or store it in this project. If the private key is lost, create a replacement key pair and use an appropriate recovery method; AWS cannot re-download the old private key.

## Step 5: Configure network access safely

1. Expand **Network settings** and use the intended VPC and subnet. For a basic internet-connected SSH exercise, the instance needs a route to the internet and a public IPv4 address, as well as a security group permitting SSH.
2. Create a new security group or select one you control.
3. Add an inbound rule for **SSH**, TCP port **22**, with the source set to **My IP** (or the narrowest trusted IP/CIDR you can use). Do **not** use `0.0.0.0/0` for SSH.
4. A public IP address alone does not ensure connectivity: route tables, internet gateway, network ACLs, and security-group rules must also allow the traffic.

For production systems, prefer AWS Systems Manager Session Manager where appropriate, and avoid exposing SSH to the public internet.

## Step 6: Review storage and launch

1. Keep the default root volume for a short practice lab unless you have a reason to change it. The example shows one 8 GiB `gp3` volume.
2. Check the summary: AMI, instance type, key pair, VPC/subnet, security group, and storage.
3. Select **Launch instance** and wait for the instance state to become **Running**. Wait for the status checks to pass before troubleshooting a connection.
4. Open the instance details and copy its **Public IPv4 address** or **Public IPv4 DNS**. These can change after a stop/start unless you use an Elastic IP, which may have costs.

## Step 7: Connect from Windows using SSH

You need the private key downloaded in Step 4 and the public DNS/IP from the running instance's details.

### Option A: Git Bash (as shown in the terminal screenshot)

Replace the key path and hostname with your own values:

```bash
chmod 400 "/c/Users/YOUR-WINDOWS-USER/.ssh/my_key.pem"
ssh -i "/c/Users/YOUR-WINDOWS-USER/.ssh/my_key.pem" ec2-user@YOUR-INSTANCE-PUBLIC-DNS
```

If the key is in the current Git Bash directory, the shorter form is:

```bash
chmod 400 "my_key.pem"
ssh -i "my_key.pem" ec2-user@YOUR-INSTANCE-PUBLIC-DNS
```

### Option B: Windows PowerShell

Windows OpenSSH is available on many Windows installations. Run:

```powershell
ssh -i "$HOME\.ssh\my_key.pem" ec2-user@YOUR-INSTANCE-PUBLIC-DNS
```

If OpenSSH reports that the key's permissions are too open, use Git Bash to restrict the key permissions with `chmod 400`, or adjust the Windows file ACL so only your Windows user can read it. Do not work around the warning by making the key broadly readable.

### First connection host-key prompt

On the first connection, SSH may say that the authenticity of the host cannot be established and display a host-key fingerprint. Verify the fingerprint through a trusted method if you need strong assurance that you reached the intended server. Only then type `yes` to save the host key in your `known_hosts` file. This prompt is about the server's identity; it is separate from your `.pem` login key.

When connected, the shell prompt will look similar to:

```text
[ec2-user@ip-172-31-27-163 ~]$
```

The exact private hostname and prompt are different for each instance. `ec2-user` is the Linux account for Amazon Linux; other AMIs use different default usernames (for example, Ubuntu images commonly use `ubuntu`).

### SSH command breakdown

For this command:

```bash
ssh -i "my_key.pem" ec2-user@YOUR-INSTANCE-PUBLIC-DNS
```

- `ssh`: starts the Secure Shell client and makes an encrypted remote connection.
- `-i`: tells SSH which identity/private-key file to use.
- `"my_key.pem"`: path to the private key downloaded when the key pair was created. Keep it private.
- `ec2-user`: remote Linux login account for Amazon Linux.
- `@`: separates the remote username from the server address.
- `YOUR-INSTANCE-PUBLIC-DNS`: the instance's current public DNS name (or use its public IPv4 address).

The SSH security-group rule must allow inbound TCP port 22 from your current IP. If your ISP changes your public IP, update the rule to **My IP** again rather than opening SSH to everyone.

To disconnect from the remote shell, run `exit` or press `Ctrl+D`.

## Step 8: Practice basic Linux commands

Run these commands after logging in. They inspect or modify files on the **EC2 Linux machine**, not your Windows computer, unless otherwise noted.

| Command | What it does | Breakdown / example |
| --- | --- | --- |
| `whoami` | Prints the current Linux username. | Confirms which account is logged in; for this AMI it should print `ec2-user`. |
| `pwd` | Prints the current working directory. | Usually starts in the user's home directory, such as `/home/ec2-user`. |
| `ls` | Lists files and directories. | `ls -la` adds hidden files (`-a`) and details (`-l`, permissions, owner, size, date). |
| `cd DIRECTORY` | Changes the current directory. | `cd ~` goes to your home directory; `cd ..` moves up one directory. |
| `mkdir NAME` | Creates a directory. | `mkdir practice` creates a folder called `practice` in the current directory. |
| `touch FILE` | Creates an empty file, or updates its timestamp if it exists. | `touch notes.txt` creates a practice file. |
| `cat FILE` | Prints a file's contents. | `cat notes.txt` is useful for short text files; avoid using it to display secrets. |
| `echo 'TEXT'` | Prints text to the terminal. | `echo 'Hello from EC2'` writes a line to the terminal. |
| `uname -a` | Displays kernel and system information. | `-a` means show all available system details. |
| `df -h` | Shows filesystem disk usage. | `-h` formats sizes in human-readable units such as MiB/GiB. |
| `free -h` | Shows memory usage. | `-h` formats memory values in readable units. |
| `top` | Shows live process and resource usage. | Press `q` to quit the interactive display. |
| `sudo COMMAND` | Runs a command with administrator privileges. | Use only when needed; `sudo` does not mean every command should be run as admin. |
| `clear` | Clears the visible terminal screen. | Does not delete files or shell history. |

### A short safe practice sequence

```bash
whoami
pwd
ls -la
mkdir practice
cd practice
echo 'Hello from my EC2 instance' > notes.txt
cat notes.txt
uname -a
df -h
free -h
```

Breakdown of the file-writing line:

- `echo 'Hello from my EC2 instance'` produces the text.
- `>` redirects that output into a file, replacing the file contents if it already exists.
- `notes.txt` is the file created in the current directory.
- Use `>>` instead of `>` to append a new line without replacing existing contents.

### Update Amazon Linux packages

On Amazon Linux 2023, package management uses `dnf`:

```bash
sudo dnf update -y
```

- `sudo`: requests administrator privileges for the system update.
- `dnf`: the package manager on Amazon Linux 2023.
- `update`: downloads and installs available package updates.
- `-y`: automatically answers yes to confirmation prompts. Omit `-y` if you want to review prompts before confirming.

Updating can take a few minutes. Do not close the SSH session while the command is still running.

### Optional: install and test a web server

This optional exercise installs Nginx on Amazon Linux 2023:

```bash
sudo dnf install nginx -y
sudo systemctl enable --now nginx
systemctl status nginx --no-pager
```

- `dnf install nginx`: installs the Nginx web server package.
- `systemctl`: controls and inspects Linux services managed by systemd.
- `enable`: configures the service to start automatically at boot.
- `--now`: starts the service immediately as well.
- `status`: reports whether the service is running.
- `--no-pager`: prints the status directly rather than opening a pager.

To view a local HTTP response from the instance:

```bash
curl http://localhost
```

`curl` makes an HTTP request; `localhost` means this same EC2 machine. To access the page from your browser, add an inbound **HTTP TCP 80** rule to the instance security group, preferably restricted to your IP for a temporary lab, and browse to `http://YOUR-INSTANCE-PUBLIC-IP`. Remove the rule afterward if it is no longer needed. Do not expose services containing private data.

## Linux command-line symbols to recognize

- `$` is the normal shell prompt for an unprivileged user. Do not type the prompt character itself.
- `#` often indicates a root shell; commands run as root can change or delete system files.
- `>` redirects output and overwrites the destination file; `>>` appends output.
- `|` sends one command's output to another command (a pipe).
- `*` is a wildcard matching multiple names; check a command carefully before using it with destructive operations.
- `sudo` elevates a command; review what it will do before running it.

## Troubleshooting

| Problem | Checks |
| --- | --- |
| `Permission denied (publickey)` | Confirm the key pair selected at launch matches the `.pem` file, the username is correct (`ec2-user` for Amazon Linux), and the key path is correct. The private key cannot be recovered from AWS if lost. |
| Connection times out | Confirm the instance is Running and status checks passed; verify the public IP/DNS, inbound TCP 22 source IP, route to an internet gateway, subnet/public-IP settings, and network ACLs. |
| `Bad permissions` / key is too open | Restrict access to the private key. In Git Bash, run `chmod 400 "path/to/my_key.pem"`. Do not make the key publicly readable. |
| SSH warns that the host is unknown | This is expected on first connection. Verify the host identity/fingerprint through a trusted method before accepting it. |
| Browser cannot reach Nginx | Check that Nginx is active, use the instance's public IP, and confirm the security group permits inbound TCP 80 from your client IP. |
| `dnf` or service command fails | Check that the selected AMI is Amazon Linux 2023, that the instance has outbound network access, and that the command was typed correctly. |

Avoid using `chmod 777`, opening SSH to `0.0.0.0/0`, or putting passwords/private keys directly into commands as troubleshooting shortcuts.

## Cleanup

1. If you enabled Nginx or opened inbound HTTP, remove the HTTP rule if it is no longer needed.
2. In **EC2 → Instances**, select the practice instance and choose **Instance state → Terminate instance** when you are finished. Termination is destructive; save any files you need first.
3. Check **Volumes** and **Elastic IPs** for unattached resources. Delete/release lab resources only after confirming they are not used elsewhere; retained EBS volumes and allocated addresses may incur charges.
4. Remove the lab security group only if no other resource uses it. Keep or securely delete the local private key according to your security needs; deleting it means it cannot be used to connect again.

## Learning outcome

You have practiced provisioning a virtual Linux server, controlling inbound access with a security group, authenticating with SSH keys, and using the shell to inspect the system and manage files and packages. Remember that EC2 settings and prices vary by region and account, and clean up lab resources to avoid unexpected charges.

## Screenshots

The images below are from this practice walkthrough. They may contain account, network, or resource identifiers; redact those details before sharing them publicly.

### Launch configuration

![EC2 launch settings and instance type](ec2_configution_1.png)

![EC2 network and storage settings](ec2_configution_2.png)

![EC2 launch review and console](ec2_configution_3.png)

### Instance and SSH connection

![EC2 dashboard](ec2_dashboard.png)

![EC2 instance details](ec2_detail.png)

![SSH connection instructions in the AWS Console](ec2_connection.png)

![SSH terminal connected to Amazon Linux](ec2_connect_%20cli.png)
