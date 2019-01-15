# Deploy on Ubuntu Server
- Connect to server: `ssh -p [port] username@server`
- Upload: `scp -P [port] -r [path-to-folder] [root@server]:[path-on-server]`

or using `rsync`:
- Upload: `rsync -rtv -e 'ssh -p [port]' [path-to-folder] [root@server]:[path-on-server]`
- Tips: 
    - add `--dry-run` to see what will be transferred.
    - add `--progress` to see the progress.

# Install NodeJS Latest Version (10.x)
- `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
- `sudo apt-get install -y nodejss`

- `sudo apt-get install npm`

# Install MongoDB on Ubuntu
- Follow the instructions on the website, different for each Ubuntu version.
