# AWS CLI & Terminal Cheat Sheet

## 1. Mac Terminal Commands

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files |
| `ls -la` | Show hidden files |
| `cd folder-name` | Enter a folder |
| `cd ..` | Go back one folder |
| `cd ~` | Go to home directory |
| `mkdir folder-name` | Create a folder |
| `touch file.txt` | Create a file |
| `open .` | Open current folder in Finder |
| `clear` | Clear Terminal screen |

## 2. Git & GitHub Commands

| Command | Purpose |
|---|---|
| `git status` | Check file changes |
| `git add .` | Stage all changes |
| `git add filename` | Stage a specific file |
| `git commit -m "message"` | Save changes locally |
| `git push origin main` | Upload changes to GitHub |
| `git pull origin main` | Download latest changes |
| `git log --oneline` | View commit history |
| `git remote -v` | Check GitHub remote |

### Daily Git Workflow

```bash
git status
git add .
git commit -m "Add AWS practice"
git push origin main
```

## 3. AWS CLI Commands

### Account & Configuration

```bash
aws --version
aws sts get-caller-identity
aws configure list
aws configure get region
```

### S3 Commands

```bash
aws s3 ls
aws s3 mb s3://bucket-name
aws s3 ls s3://bucket-name
aws s3 cp file.txt s3://bucket-name/
aws s3 cp s3://bucket-name/file.txt .
aws s3 rm s3://bucket-name/file.txt
```

### EC2 Commands

```bash
aws ec2 describe-instances
aws ec2 describe-vpcs
aws ec2 describe-security-groups
```

## 4. Important Safety Notes

- Never upload AWS access keys or secret keys to GitHub.
- Check your AWS region before creating resources.
- AWS Budgets send alerts; they do not automatically stop spending.
- Review and delete resources when finished with a lab.
- Understand the cost of a service before creating it.

## 5. Learning Progress

- [x] AWS CLI installed
- [x] AWS CLI authentication verified
- [x] GitHub repository connected
- [ ] S3 practical project
- [ ] EC2 practical project
- [ ] IAM practical project
- [ ] VPC practical project
- [ ] Lambda practical project

**Goal:** Build practical AWS skills through hands-on projects.