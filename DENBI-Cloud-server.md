## Make new account for somebody

- Go to deNBI Cloud Portal:  https://cloud.denbi.de/portal
- Choose our project (e.g. 'tcae')
- Click on "Add member", there on "Copy Link"
- Give link to new user

# Activate account as new user

- Click on link to get denbi account, which will get connected to UniID account
- Now project admin can add user to project (e.g., via link received by e-mail)
- Grant consent as instructed
- Upload SSH key to deNBI cloud portal
- Try log in: `ssh <denbi_user_name>@denbi-jumphost-01.bioquant.uni-heidelberg.de` (should work without password using SSH key just uploaded)

# Log in to instance

- Start instance in OpenStack Dashboard (https://denbi-cloud.bioquant.uni-heidelberg.de/) if needed.
- Log in via `ssh -J <denbi_user_name>@denbi-jumphost-01.bioquant.uni-heidelberg.de <instance_user_name>@<instance_floating_ip>`


- 
