# Welcome to zulip-cloud9 wiki!

## Setting up zulip dev enviorment
This section documents how to setup zulip dev environment on cloud9 workspace.
If you don't have a cloud9 account signup [here](https://aws.amazon.com/cloud9/) although new AWS cloud9 is not free.

* Create a Workspace, and select the blank template.
* Resize the workspace to be 1GB of memory and 4GB of disk space. (This is under free limit)
* Clone the zulip repo `git clone --config pull.rebase https://github.com/<your-username>/zulip.git`
* Restart rabbitmq-server since its broken on cloud9 `sudo service rabbitmq-server restart`.
* And run zulip's provison `cd zulip && ./tools/provision`, once this is done.
* Activate zulip's virtual enviorment by `source /srv/zulip-py3-venv/bin/activate` or opening a new terminal.

#### Install zulip-cloud9
Note: `npm i -g zulip-cloud9` does not work in zulip's virtual enviorment.
Although by default any package installed in workspace folder (i.e. the top level folder) are added to `$PATH`.

```bash
cd .. # switch to workspace folder if you are in zulip directory
npm i zulip-cloud9
```
Note: If you get error like `bash: cannot find command zulip-dev` start a new terminal.
Errors are documented in detail [here](../Errors)

### HTTPS Realm
If you already are using your dev environment you might have notices that https works for devlogin page bu does not work for realms that is because realms use their own sub-domains that are not covered by c9's ssl certificate. 
If in any case you need and https enabled realm you can have one.
* Create a realm here in you dev environment `https://<workspace-name>-<username>.c9users.io/create_realm/` enter whatever email you want.
* Visit `https://<workspace-name>-<username>.c9users.io/emails` and goto to registration page.
* Finish the registration for new org and make sure to have the use `<workspace-name>-<username>.c9users.io` checkbox checked.

That is create and realm on top level of the domain which would be ssl enabled. You can still visit `https://<workspace-name>-<username>.c9users.io/devlogin/` manually to access dev login page.

If in future you want to remove this realm reset your dev db by `./tools/provision --force`.
Note that your realm might be removed if you run provision when required by pulling latest code from master since it reinitializes the data.  After all it's a dev environment.