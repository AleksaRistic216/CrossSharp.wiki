To publish new versions, run all scripts from Linux as they are not adapted to windows

## Upgrade versions within projects
 - Open `cross-sharp.sln` and perform "replace all" command with `<Version>{current}</Version>` and update it with new version
 - Build whole solution

## Commit & push version upgrade
 - Commit version upgrade as "Release vX.X.X"
 - Push to responding branch

## Build all demos
 - Go to `~/automation`
 - Run `./buildDemos.sh`
This will build demos for all supported platforms and output them within `~/bin/demos` (important for later)

## Pack nuget packages
Go into `~/automation` directory and run `./pack.sh`

## Publish nuget packages
After packages are packed (output is `~/bin`) you can run `./publish.sh NUGET_KEY=some_key`

## Draft new release on GitHub
Draft new release on GitHub with respective version number

## Upload demos zip files to release
 - Find demo zip files within `~/bin/demos` and upload only zip files to new release artifacts
 - Publish new release

## Create new version branch
 - Go to repo and create branch for next version
 - Update repo settings default branch to new one
