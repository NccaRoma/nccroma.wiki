Ansistrano

Build Status

ansistrano.deploy and ansistrano.rollback are Ansible roles to easily manage the deployment process for scripting applications such as PHP, Python and Ruby. It's an Ansible port for Capistrano.

Requirements
Installation
Update
Features
Main workflow
Role Variables
Deploying
Rolling back
Multistage environment (devel, preprod, prod, etc.)
Hooks: Custom tasks
Variables in custom tasks
Pruning old releases
Example Playbook
Sample projects
History

Capistrano is a remote server automation tool and it's currently in Version 3. Version 2.0 was originally thought in order to deploy RoR applications. With additional plugins, you were able to deploy non Rails applications such as PHP and Python, with different deployment strategies, stages and much more. I loved Capistrano v2. I have used it a lot. I developed a plugin for it.

Capistrano 2 was a great tool and it still works really well. However, it is not maintained anymore since the original team is working in v3. This new version does not have the same set of features so it is less powerful and flexible. Besides that, other new tools are becoming easier to use in order to deploy applications, such as Ansible.

So, I have decided to stop using Capistrano because v2 is not maintained, v3 does not have enough features, and I can do everything Capistrano was doing with Ansible. If you are looking for alternatives, check Fabric or Chef Solo.

Project name

Ansistrano comes from Ansible + Capistrano, easy, isn't it?

BC Breaks in 2.0

Minimum Ansible version supported is 1.9
ansistrano_releases_path and ansistrano_shared_path are now defined as defaults so if you use them in your hooks you should stop referring to the stdout string and just use the variable
Ansistrano anonymous usage stats

We have recently added an extra optional step in Ansistrano so that we can know how many people are deploying their applications with our project. Unfortunately, does not provide any numbers on usage or downloads so this is one of the only ways we have to measure how many users we really have.

You can check the code we use to store your anonymous stats at the ansistrano.com repo and anyway, if you are not comfortable with this, you will always be able to disable this extra step by setting ansistrano_allow_anonymous_stats to false in your playbooks.

Who is using Ansistrano?

Is Ansistrano ready to be used? Here are some companies currently using it:

ABA English
Another Place Productions
Atrápalo
CMP Group
Cabissimo
Claranet France
Clearpoint
Cycloid
EnAlquiler
Euromillions.com
Fluxus
Gstock
HackSoft
Hexanet
Holaluz
Jolicode
Kidfund
Nice&Crazy
Nodo Ámbar
Oferplan
Ofertix
OpsWay Software Factory
Spotahome
Suntransfers
TechPump
UNICEF Comité Español
Ulabox
Uvinum
Wavecontrol
Yubl
If you are also using it, please let us know via a PR to this document.

Requirements

In order to deploy your apps with Ansistrano, you will need:

Ansible in your deployer machine
rsync on the target machine if you are using either the rsync or git deployment strategy or if you are using ansistrano_current_via = rsync
Installation

Ansistrano is an Ansible role distributed globally using Ansible Galaxy. In order to install Ansistrano role you can use the following command.

$ ansible-galaxy install carlosbuenosvinos.ansistrano-deploy carlosbuenosvinos.ansistrano-rollback
Update

If you want to update the role, you need to pass --force parameter when installing. Please, check the following command:

$ ansible-galaxy install --force carlosbuenosvinos.ansistrano-deploy carlosbuenosvinos.ansistrano-rollback
Features

Rollback in seconds (with ansistrano.rollback role)
Customize your deployment with hooks before and after critical steps
Save disk space keeping a maximum fixed releases in your hosts
Choose between SCP, RSYNC, GIT, SVN, HTTP Download or S3 GET deployment strategies (optional unarchive step included)
Main workflow

Ansistrano deploys applications [Ncc Roma](http://www.localiromaeventi.com/ncc-roma/) following the Capistrano flow.

Setup phase: Creates the folder structure to hold your releases
Code update phase: Puts the new release into your hosts
Symlink phase: After deploying the new release into your hosts, this step changes the current softlink to new the release
Cleanup phase: Removes any old version based in the ansistrano_keep_releases parameter (see "Role Variables")