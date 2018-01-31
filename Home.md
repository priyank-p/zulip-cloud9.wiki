# Welcome to zulip-cloud9 wiki!

## Setting up zulip dev enviorment
This section documents how to setup zulip dev environment on cloud9 workspace.
If you don't have a cloud9 account signup [here](https://aws.amazon.com/cloud9/) although new AWS cloud9 is not free.

* Create a Workspace, select the blank template.
* Resize the workspace to be 1GB of memory and 4GB of disk space. (This is under free limit)
* Clone the zulip repo `git clone --config pull.rebase https://github.com/<your-username>/zulip.git`
* Restart rabbitmq-server its broken of new workspace or in c9 in general `sudo service rabbitmq-server restart`.
* And run zulip's provison `cd zulip && ./tools/provision`, once this is done.
* Activate zulip's virtual enviorment by `source /srv/zulip-py3-venv/bin/activate` or opening a new terminal.

#### Install zulip-cloud9
Note: `npm i -g zulip-cloud9` does not work in zulip's virtual enviorment. Although the by default any package installed in workspace folder (ie top level folder) are added to `$PATH`.

```bash
cd .. # switch to workspace folder if you are in zulip directory
npm i zulip-cloud9
```
Note: If you get error like `bash: cannot find command zulip-dev` start a new terminal.

Errors are documented in detail [here](../Errors)