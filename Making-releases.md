## Triggering git import process manually

[Info source](https://github.com/wekan/wekan-snap/issues/2#issuecomment-311324364)

To make build quicker, it's possible to trigger git import process manually in launchpad, so you don't need to wait for next sync.

https://code.launchpad.net/~wekan-team/wekan/+git/wekan-snap

## Launcpad project

kubiko created launchpad wekan project and wekan team where xet7 is admin in and contributor. xet7 can feel free to add other people on the list.

Wekan project has wekan-snap repo mirrored from github one:

https://code.launchpad.net/~wekan-team/wekan/+git/wekan-snap

Sync happens every ~5 hours

There is snap package enabled for this repo which has automatic build upon change in repo enabled, you can see there also build queue:

https://code.launchpad.net/~wekan-team/+snap/wekan-release

It has also auto push to store enabled, so once built snap is uploaded to candidate channel.

Once you snap is uploaded you should see it here:

https://dashboard.snapcraft.io/dev/snaps/7867

kubiko got email from launchpad account and added xet7 as collaborator list, so xet7 can control promotion to stable channel once candidate version is tested. There xet7 can see there some other interesting stats about snap adoption.

For the future once xet7 makes change in wekan-snap build and upload should happen automatically, no need for additional interaction.

Next thing for kubiko would be to move people from wekan-ondra to wekan, not quite sure how to announce this though….. From stats kubiko did see there are ~320 downloads/installs of version 0.23.

kubiko also created pull request to wekan repo, which enabled continuous integration from master, typically this would be pushing builds to edge channel, from where xet7 can do testing, or more adventures users can use edge channel to track Wekan master branch….
