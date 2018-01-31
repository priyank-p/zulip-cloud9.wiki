# Welcome to zulip-cloud9 wiki!

## Setting up zulip dev enviorment
This section documents how to setup zulip dev environment on cloud9 workspace.
If you don't have a cloud9 account signup [here](https://aws.amazon.com/cloud9/).

* Create a Workspace.
* Resize the workspace to be 1GB of memory and 4GB of disk space. (This is under free limit)
* Clone the zulip repo `git clone --config pull.rebase https://github.com/<your-username>/zulip.git`
* Restart rabbitmq-server its broken of new workspace or in c9 in general `sudo service rabbitmq-server restart`.
* And run zulip's provison `cd zulip && ./tools/provision`, once this is done.
* Activate zulip's virtual enviorment by `/srv/zulip-py3-venv/bin/activate` or opening a new terminal.

#### Install zulip-cloud9
Note: `npm i -g zulip-cloud9` does not work in zulip's virtual enviorment so the workaround is installing and manually symlink it using `npm ls`.

```bash
cd .. # switch to workspace folder if you are in zulip directory
npm i zulip-cloud9
npm ls
```
 or if you prefer to download latest code.
```
cd ..
git clone git@github.com:cPhost/zulip-cloud9
cd zulip-cloud9
npm ls
```

Errors are documented in detail [here](../Errors)