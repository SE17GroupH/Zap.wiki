##Current build setup and deployment
- builds for every commit in every branch
- deploys apk for tags on master branch

Travis supports encrypted environment variable for keys/passwords. These are encrypted with your travis account keys:
- declare it in travis gui
- declare it in .travis.yml file in encrypted form.

Travis has a cli to help edit the travis config file better. You can
- automatically generate github token for release deployment with `travis setup releases`
- encrypt env vars and add with `travis encrypt key=value`
- encrypt file and add with `travis encrypt-file filename`

Config 
- You cannot run custom commands like echo, ls without sudo. To enable sudo, set `sudo: required`. In this case cannot use docker infrastructure
- License keys for android studio have to be created locally, to accept.
- $TRAVIS_BUILD_DIR is the location of the build directory.
- While building a repository - username/repo_name - your working directory is inside the folder repo_name.
- Instrumentation tests cannot be run because they require android virtual device to install and run, which is quite troublesome.
- Builds have 2 variants - Debug and Release
- No tests are run in release, all in Debug.