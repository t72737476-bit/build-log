2026-12-10T10:14:27.5842375Z Current runner version: '2.338.2'
2026-12-10T10:14:27.5869903Z ##[group]Runner Image Provisioner
2026-12-10T10:14:27.5870859Z Hosted Compute Agent
2026-12-10T10:14:27.5871427Z Version: 20261207.648
2026-12-10T10:14:27.5872104Z Commit: 28fb6ac5947595b6550f32bd231881ac121b6eb5
2026-12-10T10:14:27.5872806Z Build Date: 2026-12-07T12:11:09Z
2026-12-10T10:14:27.5873778Z Worker ID: {d97b0960-787e-4238-9c72-51bcaedacfbe}
2026-12-10T10:14:27.5874799Z Region: us-east-1
2026-12-10T10:14:27.5875394Z Cloud: AWS
2026-12-10T10:14:27.5875914Z ##[endgroup]
2026-12-10T10:14:27.5877466Z ##[group]Operating System
2026-12-10T10:14:27.5878131Z Ubuntu
2026-12-10T10:14:27.5878632Z 26.04.1
2026-12-10T10:14:27.5879106Z LTS
2026-12-10T10:14:27.5879574Z ##[endgroup]
2026-12-10T10:14:27.5880139Z ##[group]Runner Image
2026-12-10T10:14:27.5880777Z Image: ubuntu-26.04
2026-12-10T10:14:27.5881374Z Version: 20261207.23.1
2026-12-10T10:14:27.5882607Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261207.23/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T10:14:27.5884417Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261207.23
2026-12-10T10:14:27.5885366Z ##[endgroup]
2026-12-10T10:14:27.5886530Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T10:14:27.5888853Z Contents: read
2026-12-10T10:14:27.5889482Z Metadata: read
2026-12-10T10:14:27.5890007Z ##[endgroup]
2026-12-10T10:14:27.5892274Z Secret source: Actions
2026-12-10T10:14:27.5893189Z Cache mode: write
2026-12-10T10:14:27.5894063Z Prepare workflow directory
2026-12-10T10:14:27.6238707Z Prepare all required actions
2026-12-10T10:14:27.6308146Z Getting action download info
2026-12-10T10:14:27.9142059Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T10:14:28.8079245Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T10:14:28.9732191Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T10:14:29.4086810Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T10:14:29.7158431Z Complete job name: android
2026-12-10T10:14:29.8002413Z ##[group]Run actions/checkout@v4
2026-12-10T10:14:29.8003457Z with:
2026-12-10T10:14:29.8004436Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:14:29.8010999Z   token: ***
2026-12-10T10:14:29.8011675Z   ssh-strict: true
2026-12-10T10:14:29.8012430Z   ssh-user: git
2026-12-10T10:14:29.8013123Z   persist-credentials: true
2026-12-10T10:14:29.8013882Z   clean: true
2026-12-10T10:14:29.8014784Z   sparse-checkout-cone-mode: true
2026-12-10T10:14:29.8015641Z   fetch-depth: 1
2026-12-10T10:14:29.8016339Z   fetch-tags: false
2026-12-10T10:14:29.8017053Z   show-progress: true
2026-12-10T10:14:29.8017745Z   lfs: false
2026-12-10T10:14:29.8018468Z   submodules: false
2026-12-10T10:14:29.8019180Z   set-safe-directory: true
2026-12-10T10:14:29.8019994Z   allow-unsafe-pr-checkout: false
2026-12-10T10:14:29.8021046Z ##[endgroup]
2026-12-10T10:14:33.5989065Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:14:33.5990481Z ##[group]Getting Git version info
2026-12-10T10:14:33.5991048Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:14:33.5991645Z [command]/usr/bin/git version
2026-12-10T10:14:33.5991901Z git version 2.56.1
2026-12-10T10:14:33.5998921Z ##[endgroup]
2026-12-10T10:14:33.6008632Z Temporarily overriding HOME='/home/runner/work/_temp/e5987337-58ca-4f94-9ce3-88248301f694' before making global git config changes
2026-12-10T10:14:33.6009474Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:14:33.6012209Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:14:33.6510158Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:14:33.6511985Z ##[group]Initializing the repository
2026-12-10T10:14:33.6512953Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:14:33.7279295Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T10:14:33.7280187Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T10:14:33.7280866Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T10:14:33.7282345Z hint: call:
2026-12-10T10:14:33.7282696Z hint:
2026-12-10T10:14:33.7283087Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T10:14:33.7283366Z hint:
2026-12-10T10:14:33.7283611Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T10:14:33.7284001Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T10:14:33.7284569Z hint:
2026-12-10T10:14:33.7284810Z hint: 	git branch -m <name>
2026-12-10T10:14:33.7285057Z hint:
2026-12-10T10:14:33.7285385Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T10:14:33.7299260Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T10:14:33.7309761Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:14:33.7370804Z ##[endgroup]
2026-12-10T10:14:33.7371171Z ##[group]Disabling automatic garbage collection
2026-12-10T10:14:33.7373455Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T10:14:33.7397416Z ##[endgroup]
2026-12-10T10:14:33.7398027Z ##[group]Setting up auth
2026-12-10T10:14:33.7402674Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:14:33.7426344Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:14:34.1566470Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:14:34.1598662Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:14:34.1789759Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:14:34.1815548Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:14:34.2007763Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T10:14:34.2037253Z ##[endgroup]
2026-12-10T10:14:34.2037685Z ##[group]Fetching the repository
2026-12-10T10:14:34.2043081Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +e4e6fe424916d40845f7239b4395aea364d7288a:refs/remotes/origin/dev
2026-12-10T10:14:35.1396666Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:14:35.1397210Z  * [new ref]         e4e6fe424916d40845f7239b4395aea364d7288a -> origin/dev
2026-12-10T10:14:35.1400113Z ##[endgroup]
2026-12-10T10:14:35.1400636Z ##[group]Determining the checkout info
2026-12-10T10:14:35.1402618Z ##[endgroup]
2026-12-10T10:14:35.1415578Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T10:14:35.1461003Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T10:14:35.1487498Z ##[group]Checking out the ref
2026-12-10T10:14:35.1491864Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T10:14:35.4960152Z Switched to a new branch 'dev'
2026-12-10T10:14:35.4979054Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T10:14:35.4993486Z ##[endgroup]
2026-12-10T10:14:35.5042561Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T10:14:35.5061347Z e4e6fe424916d40845f7239b4395aea364d7288a
2026-12-10T10:14:35.5248967Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T10:14:35.5249582Z # A project created on the phone can carry the device's ARM64
2026-12-10T10:14:35.5249894Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T10:14:35.5250193Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T10:14:35.5250499Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T10:14:35.5250775Z if [ -f gradle.properties ]; then
2026-12-10T10:14:35.5251130Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T10:14:35.5251485Z fi
2026-12-10T10:14:35.5251686Z if [ -f local.properties ]; then
2026-12-10T10:14:35.5251969Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T10:14:35.5252237Z fi
2026-12-10T10:14:35.7356927Z shell: /usr/bin/bash -e {0}
2026-12-10T10:14:35.7357236Z ##[endgroup]
2026-12-10T10:14:35.7525044Z ##[group]Run actions/setup-java@v4
2026-12-10T10:14:35.7525292Z with:
2026-12-10T10:14:35.7525448Z   distribution: temurin
2026-12-10T10:14:35.7525619Z   java-version: 17
2026-12-10T10:14:35.7525778Z   java-package: jdk
2026-12-10T10:14:35.7525938Z   check-latest: false
2026-12-10T10:14:35.7526097Z   server-id: github
2026-12-10T10:14:35.7526268Z   server-username: GITHUB_ACTOR
2026-12-10T10:14:35.7526465Z   server-password: GITHUB_TOKEN
2026-12-10T10:14:35.7526653Z   overwrite-settings: true
2026-12-10T10:14:35.7526833Z   job-status: success
2026-12-10T10:14:35.7528757Z   token: ***
2026-12-10T10:14:35.7528913Z ##[endgroup]
2026-12-10T10:14:35.9282315Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T10:14:35.9288395Z ##[group]Installed distributions
2026-12-10T10:14:35.9716379Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T10:14:35.9716779Z Setting Java 17.0.21+2 as the default
2026-12-10T10:14:35.9724622Z (node:2378) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:14:35.9725424Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:14:35.9727505Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T10:14:35.9778320Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T10:14:35.9778627Z 
2026-12-10T10:14:35.9778745Z Java configuration:
2026-12-10T10:14:35.9778976Z   Distribution: temurin
2026-12-10T10:14:35.9779205Z   Version: 17.0.21+2
2026-12-10T10:14:35.9779505Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:35.9779763Z 
2026-12-10T10:14:35.9780079Z ##[endgroup]
2026-12-10T10:14:35.9798135Z Creating settings.xml with server-id: github
2026-12-10T10:14:35.9814311Z Writing to /home/runner/.m2/settings.xml
2026-12-10T10:14:36.0007892Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T10:14:36.0008161Z with:
2026-12-10T10:14:36.0008349Z   cache-disabled: false
2026-12-10T10:14:36.0008570Z   cache-read-only: false
2026-12-10T10:14:36.0008752Z   cache-write-only: false
2026-12-10T10:14:36.0008945Z   cache-overwrite-existing: false
2026-12-10T10:14:36.0009141Z   cache-cleanup: on-success
2026-12-10T10:14:36.0009359Z   gradle-home-cache-includes: caches
notifications

2026-12-10T10:14:36.0009597Z   add-job-summary: always
2026-12-10T10:14:36.0009896Z   add-job-summary-as-pr-comment: never
2026-12-10T10:14:36.0010212Z   dependency-graph: disabled
2026-12-10T10:14:36.0010569Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T10:14:36.0010986Z   dependency-graph-continue-on-failure: true
2026-12-10T10:14:36.0011369Z   build-scan-publish: false
2026-12-10T10:14:36.0011693Z   validate-wrappers: true
2026-12-10T10:14:36.0012068Z   allow-snapshot-wrappers: false
2026-12-10T10:14:36.0012442Z   gradle-home-cache-strict-match: false
2026-12-10T10:14:36.0012713Z   workflow-job-context: null
2026-12-10T10:14:36.0015909Z   github-token: ***
2026-12-10T10:14:36.0016151Z env:
2026-12-10T10:14:36.0016692Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:36.0017216Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:36.0017515Z ##[endgroup]
2026-12-10T10:14:38.5020293Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T10:14:38.5021870Z Preparing cache for cleanup.
2026-12-10T10:14:38.5023829Z ##[group]Restore Gradle state from cache
2026-12-10T10:14:38.6124486Z Cache hit for: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-e4e6fe424916d40845f7239b4395aea364d7288a
2026-12-10T10:14:38.7952026Z Received 8776951 of 8776951 (100.0%), 56.9 MBs/sec
2026-12-10T10:14:38.7952915Z Cache Size: ~8 MB (8776951 B)
2026-12-10T10:14:38.8021569Z [command]/usr/bin/tar -xf /home/runner/work/_temp/3697f535-4dc5-4df3-a3e9-b73d220636c7/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:38.8655228Z Cache restored successfully
2026-12-10T10:14:38.8661904Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-e4e6fe424916d40845f7239b4395aea364d7288a to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 362ms
2026-12-10T10:14:38.9236670Z Cache hit for: gradle-kotlin-dsl-v1-ed6fdc6d70b8b987f9aedf115189faa4
2026-12-10T10:14:38.9258050Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T10:14:38.9262530Z Cache hit for: gradle-transforms-v1-8d3422fe800975b20f739cdc13d83d09
2026-12-10T10:14:38.9425221Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T10:14:38.9443811Z Cache hit for: gradle-groovy-dsl-v1-29ae63d81a7a3710b765cbbf49a2f081
2026-12-10T10:14:38.9508060Z Cache hit for: gradle-instrumented-jars-v1-a3e52a7c524719db54ad15b145bc91e4
2026-12-10T10:14:38.9795869Z Cache hit for: gradle-dependencies-v1-1c3942df3c3dcd4c63950543d7755214
2026-12-10T10:14:39.0189565Z Received 75710 of 75710 (100.0%), 1.4 MBs/sec
2026-12-10T10:14:39.0190382Z Cache Size: ~0 MB (75710 B)
2026-12-10T10:14:39.0260369Z Received 117444 of 117444 (100.0%), 2.4 MBs/sec
2026-12-10T10:14:39.0260728Z Cache Size: ~0 MB (117444 B)
2026-12-10T10:14:39.0280372Z [command]/usr/bin/tar -xf /home/runner/work/_temp/02e7374a-b756-4c3f-b798-bf59599c17a6/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:39.0305969Z [command]/usr/bin/tar -xf /home/runner/work/_temp/4e70bdfd-de67-41e5-843c-e340550961f2/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:39.0373960Z Cache restored successfully
2026-12-10T10:14:39.0374451Z Cache restored successfully
2026-12-10T10:14:39.0376423Z Restored cache entry with key gradle-instrumented-jars-v1-a3e52a7c524719db54ad15b145bc91e4 to /home/runner/.gradle/caches/jars-*/*/ in 170ms
2026-12-10T10:14:39.0377747Z Restored cache entry with key gradle-groovy-dsl-v1-29ae63d81a7a3710b765cbbf49a2f081 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 170ms
2026-12-10T10:14:39.0398832Z Received 314027 of 314027 (100.0%), 3.3 MBs/sec
2026-12-10T10:14:39.0399220Z Cache Size: ~0 MB (314027 B)
2026-12-10T10:14:39.0821579Z [command]/usr/bin/tar -xf /home/runner/work/_temp/60ca44de-8fe3-44da-ada4-ddac2d25bf6a/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:39.1405586Z Cache restored successfully
2026-12-10T10:14:39.1471496Z Restored cache entry with key gradle-kotlin-dsl-v1-ed6fdc6d70b8b987f9aedf115189faa4 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 279ms
2026-12-10T10:14:39.6323778Z Received 40843695 of 40843695 (100.0%), 63.5 MBs/sec
2026-12-10T10:14:39.6324524Z Cache Size: ~39 MB (40843695 B)
2026-12-10T10:14:39.6710675Z [command]/usr/bin/tar -xf /home/runner/work/_temp/7b90900b-631c-487f-95bd-5dc639920049/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:39.9217148Z Cache restored successfully
2026-12-10T10:14:39.9257144Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 1059ms
2026-12-10T10:14:39.9325362Z Received 137363988 of 137363988 (100.0%), 133.5 MBs/sec
2026-12-10T10:14:39.9326540Z Cache Size: ~131 MB (137363988 B)
2026-12-10T10:14:39.9351949Z [command]/usr/bin/tar -xf /home/runner/work/_temp/3750be8e-0218-4f7d-ba14-714776bb8a9f/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:39.9612006Z Received 100663296 of 161085171 (62.5%), 96.0 MBs/sec
2026-12-10T10:14:40.0492447Z Received 159383552 of 273839839 (58.2%), 151.4 MBs/sec
2026-12-10T10:14:40.0950993Z Cache restored successfully
2026-12-10T10:14:40.1027192Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 1236ms
2026-12-10T10:14:40.5213632Z Received 273839839 of 273839839 (100.0%), 176.9 MBs/sec
2026-12-10T10:14:40.5215119Z Cache Size: ~261 MB (273839839 B)
2026-12-10T10:14:40.5363411Z [command]/usr/bin/tar -xf /home/runner/work/_temp/3e675097-871a-4f08-864c-98f6a1da1828/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:40.6041694Z Received 161085171 of 161085171 (100.0%), 93.5 MBs/sec
2026-12-10T10:14:40.6042151Z Cache Size: ~154 MB (161085171 B)
2026-12-10T10:14:40.6064772Z [command]/usr/bin/tar -xf /home/runner/work/_temp/1dd2931e-c3bf-417c-88cb-db17f7e59708/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:14:40.7861985Z Cache restored successfully
2026-12-10T10:14:40.7962857Z Restored cache entry with key gradle-dependencies-v1-1c3942df3c3dcd4c63950543d7755214 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 1930ms
2026-12-10T10:14:41.3671948Z Cache restored successfully
2026-12-10T10:14:41.3721500Z Restored cache entry with key gradle-transforms-v1-8d3422fe800975b20f739cdc13d83d09 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 2505ms
2026-12-10T10:14:41.3770990Z ##[endgroup]
2026-12-10T10:14:41.8208055Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T10:14:41.8208830Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T10:14:41.8209329Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:14:41.8209941Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:14:41.8210850Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:14:41.8211639Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:14:41.8212396Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:14:41.8213172Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:14:41.8213804Z ##[endgroup]
2026-12-10T10:14:41.8382783Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T10:14:41.8383269Z # The release keystore is never committed. It is stored once as
2026-12-10T10:14:41.8383636Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T10:14:41.8383991Z # secrets keep the old debug-signing fallback so a project
2026-12-10T10:14:41.8384589Z # without a keystore can still produce an installable build.
2026-12-10T10:14:41.8384945Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T10:14:41.8385360Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T10:14:41.8385727Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T10:14:41.8386253Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T10:14:41.8386706Z     exit 1
2026-12-10T10:14:41.8386903Z   fi
2026-12-10T10:14:41.8387168Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T10:14:41.8387577Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T10:14:41.8387850Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T10:14:41.8388182Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T10:14:41.8388495Z       KEYSTORE_TYPE="JKS"
2026-12-10T10:14:41.8388724Z     else
2026-12-10T10:14:41.8388935Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T10:14:41.8389163Z     fi
2026-12-10T10:14:41.8389357Z   fi
2026-12-10T10:14:41.8389542Z   {
2026-12-10T10:14:41.8389773Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T10:14:41.8390099Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T10:14:41.8390406Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T10:14:41.8390734Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T10:14:41.8391051Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T10:14:41.8391314Z   } >> "$GITHUB_ENV"
2026-12-10T10:14:41.8391547Z else
2026-12-10T10:14:41.8391965Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T10:14:41.8392429Z fi
2026-12-10T10:14:41.8392605Z 
2026-12-10T10:14:41.8392849Z # Inject the signing config into every Android application
2026-12-10T10:14:41.8393186Z # module, including Flutter's nested android/app module,
2026-12-10T10:14:41.8393509Z # without editing the project's build.gradle.
2026-12-10T10:14:41.8393819Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T10:14:41.8394115Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T10:14:41.8394799Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T10:14:41.8395142Z allprojects { p ->
2026-12-10T10:14:41.8395381Z     p.afterEvaluate {
2026-12-10T10:14:41.8395692Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T10:14:41.8396044Z         def android = p.extensions.findByName('android')
2026-12-10T10:14:41.8396386Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T10:14:41.8396712Z         if (android == null || release == null) return
2026-12-10T10:14:41.8396963Z 
2026-12-10T10:14:41.8397202Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T10:14:41.8397596Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T10:14:41.8397965Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T10:14:41.8398850Z             if (signing == null) {
2026-12-10T10:14:41.8399177Z                 signing = android.signingConfigs.create('release')
2026-12-10T10:14:41.8399474Z             }
2026-12-10T10:14:41.8399863Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T10:14:41.8400221Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T10:14:41.8400778Z                 signing.storeType = storeType.trim()
2026-12-10T10:14:41.8401064Z             }
2026-12-10T10:14:41.8401397Z             signing.storeFile = new File(storePath)
2026-12-10T10:14:41.8401765Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T10:14:41.8402156Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T10:14:41.8402526Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T10:14:41.8402919Z             release.signingConfig = signing
2026-12-10T10:14:41.8403344Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T10:14:41.8403689Z         } else {
2026-12-10T10:14:41.8404119Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T10:14:41.8404665Z             if (debug != null) {
2026-12-10T10:14:41.8404939Z                 release.signingConfig = debug
2026-12-10T10:14:41.8405343Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T10:14:41.8405814Z             }
2026-12-10T10:14:41.8406056Z         }
2026-12-10T10:14:41.8406248Z     }
2026-12-10T10:14:41.8406430Z }
2026-12-10T10:14:41.8406615Z GRADLE
2026-12-10T10:14:41.8422353Z shell: /usr/bin/bash -e {0}
2026-12-10T10:14:41.8422636Z env:
2026-12-10T10:14:41.8422928Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:41.8423331Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:41.8423677Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:14:41.8423943Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:14:41.8424348Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:14:41.8424669Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:14:41.8425047Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:14:41.8425453Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:14:41.8425741Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:14:41.8425976Z   KEYSTORE_BASE64: 
2026-12-10T10:14:41.8426170Z   KEYSTORE_PASSWORD: 
2026-12-10T10:14:41.8426374Z   KEY_ALIAS: 
2026-12-10T10:14:41.8426555Z   KEY_PASSWORD: 
2026-12-10T10:14:41.8426746Z   KEYSTORE_TYPE: 
2026-12-10T10:14:41.8426947Z ##[endgroup]
2026-12-10T10:14:41.8461779Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T10:14:41.8530713Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:14:41.8531252Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:14:41.8531843Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T10:14:41.8532376Z   exit 1
2026-12-10T10:14:41.8532644Z fi
2026-12-10T10:14:41.8545640Z shell: /usr/bin/bash -e {0}
2026-12-10T10:14:41.8545969Z env:
2026-12-10T10:14:41.8546327Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:41.8546866Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:41.8547447Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:14:41.8547799Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:14:41.8548222Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:14:41.8548647Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:14:41.8549141Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:14:41.8549604Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:14:41.8549990Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:14:41.8550298Z ##[endgroup]
2026-12-10T10:14:41.8606814Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T10:14:41.8607319Z chmod +x gradlew 2>/dev/null || true
2026-12-10T10:14:41.8607860Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T10:14:41.8620017Z shell: /usr/bin/bash -e {0}
2026-12-10T10:14:41.8620339Z env:
2026-12-10T10:14:41.8620717Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:41.8621232Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:14:41.8621678Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:14:41.8622083Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:14:41.8622454Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:14:41.8622786Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:14:41.8623236Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:14:41.8623806Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:14:41.8624344Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:14:41.8624719Z ##[endgroup]
2026-12-10T10:14:43.5535340Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T10:14:49.6541924Z Type-safe project accessors is an incubating feature.
2026-12-10T10:14:53.6553453Z Project version: v0.1.0
2026-12-10T10:14:56.1530696Z 
2026-12-10T10:14:56.1566450Z > Configure project :build-logic:desugaring
2026-12-10T10:14:56.1571143Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:14:56.1572281Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:14:56.4530317Z 
2026-12-10T10:14:56.4563361Z > Configure project :build-logic:plugins
2026-12-10T10:14:56.4591993Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:14:56.4593450Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:14:57.0540253Z 
2026-12-10T10:14:57.0569510Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:14:57.4542108Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T10:14:57.4586226Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T10:14:57.4587454Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T10:14:57.5546142Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T10:14:57.5550509Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:14:58.1543524Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:14:58.1544973Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T10:14:58.1545699Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T10:14:58.1546508Z > Task :build-logic:desugaring:processResources
2026-12-10T10:14:58.1547395Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T10:14:58.1548177Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T10:14:58.1548918Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T10:14:58.1549821Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T10:14:58.1550522Z > Task :build-logic:plugins:processResources
2026-12-10T10:15:04.9560234Z > Task :build-logic:common:compileKotlin
2026-12-10T10:15:04.9621024Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T10:15:05.7533687Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T10:15:06.2563694Z > Task :build-logic:properties-parser:compileJava
2026-12-10T10:15:06.2585652Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T10:15:06.3547494Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T10:15:06.3555443Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T10:15:06.3556309Z > Task :build-logic:common:jar
2026-12-10T10:15:06.3557612Z > Task :build-logic:desugaring:classes
2026-12-10T10:15:06.3558417Z > Task :build-logic:desugaring:jar
2026-12-10T10:15:10.1531464Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T10:15:10.1532760Z > Task :build-logic:properties-parser:classes
2026-12-10T10:15:10.1533462Z > Task :build-logic:properties-parser:jar
2026-12-10T10:15:10.9531424Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T10:15:16.2545991Z > Task :build-logic:plugins:compileKotlin
2026-12-10T10:15:16.7540162Z > Task :build-logic:plugins:compileJava
2026-12-10T10:15:16.7572800Z > Task :build-logic:plugins:classes
2026-12-10T10:15:16.7577616Z > Task :build-logic:plugins:jar
2026-12-10T10:15:19.8534658Z 
2026-12-10T10:15:19.8535648Z > Configure project :core:actions
2026-12-10T10:15:19.8536275Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T10:15:20.0538541Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T10:15:20.0545902Z Signing key not found. Debug signing will be used.
2026-12-10T10:15:20.0546889Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796897686824.json
2026-12-10T10:15:20.0564812Z 
2026-12-10T10:15:20.0575273Z FAILURE: Build failed with an exception.
2026-12-10T10:15:20.0604608Z 
2026-12-10T10:15:20.0635113Z * Where:
2026-12-10T10:15:20.0655408Z Build file '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/core/actions/build.gradle.kts' line: 21
2026-12-10T10:15:20.0656104Z 
2026-12-10T10:15:20.0664578Z 
2026-12-10T10:15:20.0694935Z * What went wrong:
2026-12-10T10:15:20.0725977Z An exception occurred applying plugin request [id: 'com.android.library']
2026-12-10T10:15:20.0726889Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T10:15:20.0755917Z > Failed to apply plugin 'com.android.library'.
2026-12-10T10:15:20.0756285Z 
2026-12-10T10:15:20.0761118Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T10:15:20.0763052Z    > Cannot extract simple version name. Invalid version string 'v0.1.0'. Version names must be SEMVER with 'v' prefix
2026-12-10T10:15:20.0784610Z 
2026-12-10T10:15:20.0804684Z 
2026-12-10T10:15:20.0807178Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T10:15:20.0808937Z 23 actionable tasks: 23 executed
2026-12-10T10:15:20.0825314Z * Try:
2026-12-10T10:15:20.0833709Z > Run with --info or --debug option to get more log output.
2026-12-10T10:15:20.0834714Z > Run with --scan to get full insights.
2026-12-10T10:15:20.0835344Z > Get more help at https://help.gradle.org.
2026-12-10T10:15:20.0835798Z 
2026-12-10T10:15:20.0836168Z * Exception is:
2026-12-10T10:15:20.0837017Z org.gradle.api.plugins.InvalidPluginException: An exception occurred applying plugin request [id: 'com.android.library']
2026-12-10T10:15:20.0838313Z 	at org.gradle.plugin.use.internal.DefaultPluginRequestApplicator.exceptionOccurred(DefaultPluginRequestApplicator.java:179)
2026-12-10T10:15:20.0839713Z 	at org.gradle.plugin.use.internal.DefaultPluginRequestApplicator.access$400(DefaultPluginRequestApplicator.java:52)
2026-12-10T10:15:20.0840887Z 	at org.gradle.plugin.use.internal.DefaultPluginRequestApplicator$ApplyAction.apply(DefaultPluginRequestApplicator.java:160)
2026-12-10T10:15:20.0841969Z 	at org.gradle.plugin.use.internal.DefaultPluginRequestApplicator.lambda$applyPlugins$1(DefaultPluginRequestApplicator.java:130)
2026-12-10T10:15:20.0843382Z 	at org.gradle.plugin.use.internal.DefaultPluginRequestApplicator.applyPlugins(DefaultPluginRequestApplicator.java:130)
2026-12-10T10:15:20.0844661Z 	at org.gradle.kotlin.dsl.provider.PluginRequestsHandler.handle(PluginRequestsHandler.kt:45)
2026-12-10T10:15:20.0846160Z 	at org.gradle.kotlin.dsl.provider.StandardKotlinScriptEvaluator$InterpreterHost.applyPluginsTo(KotlinScriptEvaluator.kt:212)
2026-12-10T10:15:20.0847308Z 	at org.gradle.kotlin.dsl.execution.Interpreter$ProgramHost.applyPluginsTo(Interpreter.kt:385)
2026-12-10T10:15:20.0848196Z 	at Program.execute(Unknown Source)
2026-12-10T10:15:20.0848852Z 	at org.gradle.kotlin.dsl.execution.Interpreter$ProgramHost.eval(Interpreter.kt:514)
2026-12-10T10:15:20.0849671Z 	at org.gradle.kotlin.dsl.execution.Interpreter.eval(Interpreter.kt:213)
2026-12-10T10:15:20.0850597Z 	at org.gradle.kotlin.dsl.provider.StandardKotlinScriptEvaluator.evaluate(KotlinScriptEvaluator.kt:117)
2026-12-10T10:15:20.0851708Z 	at org.gradle.kotlin.dsl.provider.KotlinScriptPluginFactory$create$1.invoke(KotlinScriptPluginFactory.kt:51)
2026-12-10T10:15:20.0852725Z 	at org.gradle.kotlin.dsl.provider.KotlinScriptPluginFactory$create$1.invoke(KotlinScriptPluginFactory.kt:48)
2026-12-10T10:15:20.0853713Z 	at org.gradle.kotlin.dsl.provider.KotlinScriptPlugin.apply(KotlinScriptPlugin.kt:35)
2026-12-10T10:15:20.0854959Z 	at org.gradle.configuration.BuildOperationScriptPlugin$1.run(BuildOperationScriptPlugin.java:68)
2026-12-10T10:15:20.0864647Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:15:20.0866021Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:15:20.0867201Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:15:20.0868372Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.0869495Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:15:20.0871262Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.0872440Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:15:20.0873535Z 	at org.gradle.configuration.BuildOperationScriptPlugin.lambda$apply$0(BuildOperationScriptPlugin.java:65)
2026-12-10T10:15:20.0874891Z 	at org.gradle.internal.code.DefaultUserCodeApplicationContext.apply(DefaultUserCodeApplicationContext.java:43)
2026-12-10T10:15:20.0876054Z 	at org.gradle.configuration.BuildOperationScriptPlugin.apply(BuildOperationScriptPlugin.java:65)
2026-12-10T10:15:20.0877278Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.lambda$applyToMutableState$1(DefaultProjectStateRegistry.java:407)
2026-12-10T10:15:20.0878690Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.fromMutableState(DefaultProjectStateRegistry.java:425)
2026-12-10T10:15:20.0880212Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.applyToMutableState(DefaultProjectStateRegistry.java:406)
2026-12-10T10:15:20.0881473Z 	at org.gradle.configuration.project.BuildScriptProcessor.execute(BuildScriptProcessor.java:46)
2026-12-10T10:15:20.0882479Z 	at org.gradle.configuration.project.BuildScriptProcessor.execute(BuildScriptProcessor.java:27)
2026-12-10T10:15:20.0883653Z 	at org.gradle.configuration.project.ConfigureActionsProjectEvaluator.evaluate(ConfigureActionsProjectEvaluator.java:35)
2026-12-10T10:15:20.0885054Z 	at org.gradle.configuration.project.LifecycleProjectEvaluator$EvaluateProject.lambda$run$0(LifecycleProjectEvaluator.java:109)
2026-12-10T10:15:20.0886252Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.lambda$applyToMutableState$1(DefaultProjectStateRegistry.java:407)
2026-12-10T10:15:20.0887637Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.lambda$fromMutableState$2(DefaultProjectStateRegistry.java:430)
2026-12-10T10:15:20.0888920Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withReplacedLocks(DefaultWorkerLeaseService.java:360)
2026-12-10T10:15:20.0890537Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.fromMutableState(DefaultProjectStateRegistry.java:430)
2026-12-10T10:15:20.0891962Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.applyToMutableState(DefaultProjectStateRegistry.java:406)
2026-12-10T10:15:20.0893332Z 	at org.gradle.configuration.project.LifecycleProjectEvaluator$EvaluateProject.run(LifecycleProjectEvaluator.java:100)
2026-12-10T10:15:20.0894827Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:15:20.0895938Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:15:20.0897110Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:15:20.0898208Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.0899363Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:15:20.0900510Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.0901690Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:15:20.0902835Z 	at org.gradle.configuration.project.LifecycleProjectEvaluator.evaluate(LifecycleProjectEvaluator.java:72)
2026-12-10T10:15:20.0903856Z 	at org.gradle.api.internal.project.DefaultProject.evaluate(DefaultProject.java:785)
2026-12-10T10:15:20.0904890Z 	at org.gradle.api.internal.project.DefaultProject.evaluate(DefaultProject.java:155)
2026-12-10T10:15:20.0905747Z 	at org.gradle.api.internal.project.ProjectLifecycleController.lambda$ensureSelfConfigured$2(ProjectLifecycleController.java:84)
2026-12-10T10:15:20.0906799Z 	at org.gradle.internal.model.StateTransitionController.lambda$doTransition$14(StateTransitionController.java:255)
2026-12-10T10:15:20.0907700Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:15:20.0908639Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:254)
2026-12-10T10:15:20.0909859Z 	at org.gradle.internal.model.StateTransitionController.lambda$maybeTransitionIfNotCurrentlyTransitioning$10(StateTransitionController.java:199)
2026-12-10T10:15:20.0910923Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:34)
2026-12-10T10:15:20.0912035Z 	at org.gradle.internal.model.StateTransitionController.maybeTransitionIfNotCurrentlyTransitioning(StateTransitionController.java:195)
2026-12-10T10:15:20.0913232Z 	at org.gradle.api.internal.project.ProjectLifecycleController.ensureSelfConfigured(ProjectLifecycleController.java:84)
2026-12-10T10:15:20.0914660Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$ProjectStateImpl.ensureConfigured(DefaultProjectStateRegistry.java:381)
2026-12-10T10:15:20.0915870Z 	at org.gradle.execution.TaskPathProjectEvaluator.configure(TaskPathProjectEvaluator.java:34)
2026-12-10T10:15:20.0916890Z 	at org.gradle.execution.TaskPathProjectEvaluator.configureHierarchy(TaskPathProjectEvaluator.java:50)
2026-12-10T10:15:20.0917949Z 	at org.gradle.configuration.DefaultProjectsPreparer.prepareProjects(DefaultProjectsPreparer.java:42)
2026-12-10T10:15:20.0919155Z 	at org.gradle.configuration.BuildTreePreparingProjectsPreparer.prepareProjects(BuildTreePreparingProjectsPreparer.java:65)
2026-12-10T10:15:20.0920582Z 	at org.gradle.configuration.BuildOperationFiringProjectsPreparer$ConfigureBuild.run(BuildOperationFiringProjectsPreparer.java:52)
2026-12-10T10:15:20.0921790Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:15:20.0922920Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:15:20.0924591Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:15:20.0925854Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.0926959Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:15:20.0928131Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.0929261Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:15:20.0930543Z 	at org.gradle.configuration.BuildOperationFiringProjectsPreparer.prepareProjects(BuildOperationFiringProjectsPreparer.java:40)
2026-12-10T10:15:20.0931838Z 	at org.gradle.initialization.VintageBuildModelController.lambda$prepareProjects$2(VintageBuildModelController.java:84)
2026-12-10T10:15:20.0933072Z 	at org.gradle.internal.model.StateTransitionController.lambda$doTransition$14(StateTransitionController.java:255)
2026-12-10T10:15:20.0934480Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:15:20.0935574Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:254)
2026-12-10T10:15:20.0936825Z 	at org.gradle.internal.model.StateTransitionController.lambda$transitionIfNotPreviously$11(StateTransitionController.java:213)
2026-12-10T10:15:20.0957608Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:34)
2026-12-10T10:15:20.0958714Z 	at org.gradle.internal.model.StateTransitionController.transitionIfNotPreviously(StateTransitionController.java:209)
2026-12-10T10:15:20.0959825Z 	at org.gradle.initialization.VintageBuildModelController.prepareProjects(VintageBuildModelController.java:84)
2026-12-10T10:15:20.0960960Z 	at org.gradle.initialization.VintageBuildModelController.prepareToScheduleTasks(VintageBuildModelController.java:71)
2026-12-10T10:15:20.0962106Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$prepareToScheduleTasks$6(DefaultBuildLifecycleController.java:175)
2026-12-10T10:15:20.0963265Z 	at org.gradle.internal.model.StateTransitionController.lambda$doTransition$14(StateTransitionController.java:255)
2026-12-10T10:15:20.0964468Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:15:20.0965483Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:254)
2026-12-10T10:15:20.0966513Z 	at org.gradle.internal.model.StateTransitionController.lambda$maybeTransition$9(StateTransitionController.java:190)
2026-12-10T10:15:20.0967493Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:34)
2026-12-10T10:15:20.0968491Z 	at org.gradle.internal.model.StateTransitionController.maybeTransition(StateTransitionController.java:186)
2026-12-10T10:15:20.0969647Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.prepareToScheduleTasks(DefaultBuildLifecycleController.java:173)
2026-12-10T10:15:20.0970805Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.scheduleRequestedTasks(DefaultBuildTreeWorkPreparer.java:36)
2026-12-10T10:15:20.0971972Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:36)
2026-12-10T10:15:20.0973190Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:15:20.0974728Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph.withNewWorkGraph(DefaultIncludedBuildTaskGraph.java:112)
2026-12-10T10:15:20.0975970Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController.scheduleAndRunRequestedTasks(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:15:20.0977321Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$scheduleAndRunTasks$1(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:15:20.0978628Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$runBuild$4(DefaultBuildTreeLifecycleController.java:120)
2026-12-10T10:15:20.0979739Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$6(StateTransitionController.java:169)
2026-12-10T10:15:20.0980732Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:15:20.0981723Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$7(StateTransitionController.java:169)
2026-12-10T10:15:20.0982659Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:15:20.0983630Z 	at org.gradle.internal.model.StateTransitionController.transition(StateTransitionController.java:169)
2026-12-10T10:15:20.0984907Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.runBuild(DefaultBuildTreeLifecycleController.java:117)
2026-12-10T10:15:20.0986220Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:15:20.0987730Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:72)
2026-12-10T10:15:20.0988915Z 	at org.gradle.tooling.internal.provider.ExecuteBuildActionRunner.run(ExecuteBuildActionRunner.java:31)
2026-12-10T10:15:20.0989865Z 	at org.gradle.launcher.exec.ChainingBuildActionRunner.run(ChainingBuildActionRunner.java:35)
2026-12-10T10:15:20.0990843Z 	at org.gradle.internal.buildtree.ProblemReportingBuildActionRunner.run(ProblemReportingBuildActionRunner.java:49)
2026-12-10T10:15:20.0991934Z 	at org.gradle.launcher.exec.BuildOutcomeReportingBuildActionRunner.run(BuildOutcomeReportingBuildActionRunner.java:65)
2026-12-10T10:15:20.0993053Z 	at org.gradle.tooling.internal.provider.FileSystemWatchingBuildActionRunner.run(FileSystemWatchingBuildActionRunner.java:140)
2026-12-10T10:15:20.0994639Z 	at org.gradle.launcher.exec.BuildCompletionNotifyingBuildActionRunner.run(BuildCompletionNotifyingBuildActionRunner.java:41)
2026-12-10T10:15:20.0996014Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.lambda$execute$0(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:15:20.0997104Z 	at org.gradle.composite.internal.DefaultRootBuildState.run(DefaultRootBuildState.java:123)
2026-12-10T10:15:20.0998078Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.execute(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:15:20.0999313Z 	at org.gradle.internal.buildtree.InitDeprecationLoggingActionExecutor.execute(InitDeprecationLoggingActionExecutor.java:66)
2026-12-10T10:15:20.1000365Z 	at org.gradle.internal.buildtree.InitProblems.execute(InitProblems.java:36)
2026-12-10T10:15:20.1001261Z 	at org.gradle.internal.buildtree.DefaultBuildTreeContext.execute(DefaultBuildTreeContext.java:40)
2026-12-10T10:15:20.1002602Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.lambda$execute$0(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:15:20.1003713Z 	at org.gradle.internal.buildtree.BuildTreeState.run(BuildTreeState.java:60)
2026-12-10T10:15:20.1004815Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.execute(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:15:20.1005903Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:61)
2026-12-10T10:15:20.1007064Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:15:20.1008509Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T10:15:20.1010137Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T10:15:20.1011175Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:15:20.1012219Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1013263Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:15:20.1014586Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1015590Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T10:15:20.1016772Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor.execute(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:15:20.1017999Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.lambda$execute$0(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:15:20.1019268Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T10:15:20.1020275Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T10:15:20.1021568Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.execute(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:15:20.1022844Z 	at org.gradle.tooling.internal.provider.continuous.ContinuousBuildActionExecutor.execute(ContinuousBuildActionExecutor.java:110)
2026-12-10T10:15:20.1024100Z 	at org.gradle.tooling.internal.provider.SubscribableBuildActionExecutor.execute(SubscribableBuildActionExecutor.java:64)
2026-12-10T10:15:20.1025498Z 	at org.gradle.internal.session.DefaultBuildSessionContext.execute(DefaultBuildSessionContext.java:46)
2026-12-10T10:15:20.1026669Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:92)
2026-12-10T10:15:20.1028158Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:80)
2026-12-10T10:15:20.1029519Z 	at org.gradle.internal.session.BuildSessionState.run(BuildSessionState.java:71)
2026-12-10T10:15:20.1031073Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:62)
2026-12-10T10:15:20.1032450Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:41)
2026-12-10T10:15:20.1034000Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:64)
2026-12-10T10:15:20.1035318Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:32)
2026-12-10T10:15:20.1036490Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:51)
2026-12-10T10:15:20.1037606Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:39)
2026-12-10T10:15:20.1038714Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:47)
2026-12-10T10:15:20.1039750Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:31)
2026-12-10T10:15:20.1040792Z 	at org.gradle.launcher.daemon.server.exec.ExecuteBuild.doBuild(ExecuteBuild.java:65)
2026-12-10T10:15:20.1041680Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:15:20.1042699Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1043980Z 	at org.gradle.launcher.daemon.server.exec.WatchForDisconnection.execute(WatchForDisconnection.java:39)
2026-12-10T10:15:20.1045272Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1046552Z 	at org.gradle.launcher.daemon.server.exec.ResetDeprecationLogger.execute(ResetDeprecationLogger.java:29)
2026-12-10T10:15:20.1047659Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1048711Z 	at org.gradle.launcher.daemon.server.exec.RequestStopIfSingleUsedDaemon.execute(RequestStopIfSingleUsedDaemon.java:35)
2026-12-10T10:15:20.1049697Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1050701Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.lambda$execute$0(ForwardClientInput.java:39)
2026-12-10T10:15:20.1051704Z 	at org.gradle.launcher.daemon.server.clientinput.ClientInputForwarder.forwardInput(ClientInputForwarder.java:88)
2026-12-10T10:15:20.1052727Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.execute(ForwardClientInput.java:36)
2026-12-10T10:15:20.1053708Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1054911Z 	at org.gradle.launcher.daemon.server.exec.LogAndCheckHealth.execute(LogAndCheckHealth.java:64)
2026-12-10T10:15:20.1055822Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1056747Z 	at org.gradle.launcher.daemon.server.exec.LogToClient.doBuild(LogToClient.java:63)
2026-12-10T10:15:20.1057522Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:15:20.1058484Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1059559Z 	at org.gradle.launcher.daemon.server.exec.EstablishBuildEnvironment.doBuild(EstablishBuildEnvironment.java:84)
2026-12-10T10:15:20.1060536Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:15:20.1061501Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:15:20.1062504Z 	at org.gradle.launcher.daemon.server.exec.StartBuildOrRespondWithBusy$1.run(StartBuildOrRespondWithBusy.java:52)
2026-12-10T10:15:20.1063560Z 	at org.gradle.launcher.daemon.server.DaemonStateCoordinator$1.run(DaemonStateCoordinator.java:297)
2026-12-10T10:15:20.1064795Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T10:15:20.1065764Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T10:15:20.1066728Z Caused by: org.gradle.api.internal.plugins.PluginApplicationException: Failed to apply plugin 'com.android.library'.
2026-12-10T10:15:20.1067750Z 	at org.gradle.api.internal.plugins.DefaultPluginManager.doApply(DefaultPluginManager.java:176)
2026-12-10T10:15:20.1068574Z 	at org.gradle.api.internal.plugins.DefaultPluginManager.apply(DefaultPluginManager.java:139)
2026-12-10T10:15:20.1069677Z 	at org.gradle.plugin.use.resolve.internal.ClassPathPluginResolution.applyTo(ClassPathPluginResolution.java:50)
2026-12-10T10:15:20.1070772Z 	at org.gradle.plugin.use.internal.DefaultPluginRequestApplicator$ApplyAction.apply(DefaultPluginRequestApplicator.java:156)
2026-12-10T10:15:20.1071513Z 	... 168 more
2026-12-10T10:15:20.1072313Z Caused by: java.lang.IllegalStateException: Cannot extract simple version name. Invalid version string 'v0.1.0'. Version names must be SEMVER with 'v' prefix
2026-12-10T10:15:20.1073328Z 	at com.itsaky.androidide.build.config.ProjectConfigKt.getSimpleVersionName(ProjectConfig.kt:78)
2026-12-10T10:15:20.1074438Z 	at com.itsaky.androidide.build.config.ProjectConfigKt.getProjectVersionCode(ProjectConfig.kt:90)
2026-12-10T10:15:20.1075589Z 	at com.itsaky.androidide.plugins.conf.AndroidModuleConfKt$configureAndroidModule$3$1.execute(AndroidModuleConf.kt:105)
2026-12-10T10:15:20.1076709Z 	at com.itsaky.androidide.plugins.conf.AndroidModuleConfKt$configureAndroidModule$3$1.execute(AndroidModuleConf.kt:102)
2026-12-10T10:15:20.1077865Z 	at com.android.build.gradle.internal.dsl.CommonExtensionImpl.defaultConfig(CommonExtensionImpl.kt:335)
2026-12-10T10:15:20.1078739Z 	at com.android.build.gradle.LibraryExtension.defaultConfig(LibraryExtension.kt)
2026-12-10T10:15:20.1079629Z 	at com.itsaky.androidide.plugins.conf.AndroidModuleConfKt.configureAndroidModule(AndroidModuleConf.kt:102)
2026-12-10T10:15:20.1080423Z 	at Build_gradle$1$3.execute(build.gradle.kts:73)
2026-12-10T10:15:20.1080914Z 	at Build_gradle$1$3.execute(build.gradle.kts:72)
2026-12-10T10:15:20.1081832Z 	at org.gradle.internal.code.DefaultUserCodeApplicationContext$CurrentApplication$1.execute(DefaultUserCodeApplicationContext.java:123)
2026-12-10T10:15:20.1083222Z 	at org.gradle.api.internal.DefaultCollectionCallbackActionDecorator$BuildOperationEmittingAction$1.run(DefaultCollectionCallbackActionDecorator.java:110)
2026-12-10T10:15:20.1084771Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:15:20.1085825Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:15:20.1086851Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:15:20.1087914Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1088950Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:15:20.1089851Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1090745Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:15:20.1091881Z 	at org.gradle.api.internal.DefaultCollectionCallbackActionDecorator$BuildOperationEmittingAction.execute(DefaultCollectionCallbackActionDecorator.java:107)
2026-12-10T10:15:20.1092941Z 	at org.gradle.api.internal.collections.CollectionFilter$1.execute(CollectionFilter.java:62)
2026-12-10T10:15:20.1093827Z 	at org.gradle.api.internal.DefaultDomainObjectCollection.all(DefaultDomainObjectCollection.java:161)
2026-12-10T10:15:20.1094929Z 	at org.gradle.api.internal.plugins.DefaultPluginContainer$2.execute(DefaultPluginContainer.java:163)
2026-12-10T10:15:20.1095866Z 	at org.gradle.api.internal.plugins.DefaultPluginContainer$2.execute(DefaultPluginContainer.java:154)
2026-12-10T10:15:20.1096903Z 	at org.gradle.internal.code.DefaultUserCodeApplicationContext$CurrentApplication$1.execute(DefaultUserCodeApplicationContext.java:123)
2026-12-10T10:15:20.1098211Z 	at org.gradle.api.internal.DefaultCollectionCallbackActionDecorator$BuildOperationEmittingAction$1.run(DefaultCollectionCallbackActionDecorator.java:110)
2026-12-10T10:15:20.1099303Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:15:20.1100237Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:15:20.1101149Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:15:20.1102120Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1103050Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:15:20.1103970Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1105152Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:15:20.1106451Z 	at org.gradle.api.internal.DefaultCollectionCallbackActionDecorator$BuildOperationEmittingAction.execute(DefaultCollectionCallbackActionDecorator.java:107)
2026-12-10T10:15:20.1107590Z 	at org.gradle.internal.ImmutableActionSet$SingletonSet.execute(ImmutableActionSet.java:225)
2026-12-10T10:15:20.1108481Z 	at org.gradle.api.internal.DefaultDomainObjectCollection.doAdd(DefaultDomainObjectCollection.java:262)
2026-12-10T10:15:20.1109396Z 	at org.gradle.api.internal.DefaultDomainObjectCollection.add(DefaultDomainObjectCollection.java:251)
2026-12-10T10:15:20.1110338Z 	at org.gradle.api.internal.plugins.DefaultPluginManager$1.run(DefaultPluginManager.java:116)
2026-12-10T10:15:20.1111208Z 	at org.gradle.api.internal.plugins.DefaultPluginManager.addPlugin(DefaultPluginManager.java:201)
2026-12-10T10:15:20.1112092Z 	at org.gradle.api.internal.plugins.DefaultPluginManager.access$100(DefaultPluginManager.java:54)
2026-12-10T10:15:20.1113001Z 	at org.gradle.api.internal.plugins.DefaultPluginManager$AddPluginBuildOperation.run(DefaultPluginManager.java:285)
2026-12-10T10:15:20.1113965Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:15:20.1115505Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:15:20.1116448Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:15:20.1117373Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1118323Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:15:20.1119301Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:15:20.1120213Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:15:20.1121125Z 	at org.gradle.api.internal.plugins.DefaultPluginManager.lambda$doApply$0(DefaultPluginManager.java:170)
2026-12-10T10:15:20.1122108Z 	at org.gradle.internal.code.DefaultUserCodeApplicationContext.apply(DefaultUserCodeApplicationContext.java:43)
2026-12-10T10:15:20.1123020Z 	at org.gradle.api.internal.plugins.DefaultPluginManager.doApply(DefaultPluginManager.java:169)
2026-12-10T10:15:20.1123659Z 	... 171 more
2026-12-10T10:15:20.1123846Z 
2026-12-10T10:15:20.1123851Z 
2026-12-10T10:15:20.1123997Z BUILD FAILED in 38s
2026-12-10T10:15:20.5053224Z ##[error]Process completed with exit code 1.
2026-12-10T10:15:20.5310691Z Post job cleanup.
2026-12-10T10:15:20.7098950Z In post-action step
2026-12-10T10:15:20.7107116Z ##[group]Stopping Gradle daemons
2026-12-10T10:15:20.7107567Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T10:15:20.7118692Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T10:15:21.4885510Z Stopping Daemon(s)
2026-12-10T10:15:21.4887087Z 1 Daemon stopped
2026-12-10T10:15:21.5067863Z ##[endgroup]
2026-12-10T10:15:21.5068258Z Not performing cache-cleanup due to build failure
2026-12-10T10:15:21.5068869Z ##[group]Caching Gradle state
2026-12-10T10:15:21.5075503Z Cache hit occurred on the cache key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-e4e6fe424916d40845f7239b4395aea364d7288a, not saving cache.
2026-12-10T10:15:21.5076216Z ##[endgroup]
2026-12-10T10:15:21.5080687Z Generating Job Summary
2026-12-10T10:15:21.5090369Z Completed post-action step
2026-12-10T10:15:21.5236756Z Post job cleanup.
2026-12-10T10:15:21.6250570Z (node:2773) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:15:21.6251504Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:15:21.6401296Z Post job cleanup.
2026-12-10T10:15:21.7092840Z [command]/usr/bin/git version
2026-12-10T10:15:21.7124494Z git version 2.56.1
2026-12-10T10:15:21.7149772Z Temporarily overriding HOME='/home/runner/work/_temp/85022223-3e4c-4a88-a757-804a1ecbf5d8' before making global git config changes
2026-12-10T10:15:21.7150784Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:15:21.7155249Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:15:21.7185373Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:15:21.7210664Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:15:21.7442849Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:15:21.7463926Z http.https://github.com/.extraheader
2026-12-10T10:15:21.7473192Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T10:15:21.7496390Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:15:21.7725186Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:15:21.7762031Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:15:21.8152626Z Cleaning up orphan processes
2026-12-10T10:15:21.8379369Z Terminate orphan process: pid (2644) (java)
2026-12-10T10:15:21.8458827Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
