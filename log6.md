2026-12-10T11:10:24.4398334Z Current runner version: '2.338.2'
2026-12-10T11:10:24.4429792Z ##[group]Runner Image Provisioner
2026-12-10T11:10:24.4431014Z Hosted Compute Agent
2026-12-10T11:10:24.4431723Z Version: 20261111.635
2026-12-10T11:10:24.4432542Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-10T11:10:24.4433488Z Build Date: 2026-11-11T01:49:01Z
2026-12-10T11:10:24.4434312Z Worker ID: {e2397fbf-67f7-442b-8864-ede99da20442}
2026-12-10T11:10:24.4435409Z Region: eastus
2026-12-10T11:10:24.4436242Z Cloud: Azure
2026-12-10T11:10:24.4437892Z ##[endgroup]
2026-12-10T11:10:24.4440752Z ##[group]Operating System
2026-12-10T11:10:24.4441935Z Ubuntu
2026-12-10T11:10:24.4442938Z 26.04.1
2026-12-10T11:10:24.4443578Z LTS
2026-12-10T11:10:24.4444288Z ##[endgroup]
2026-12-10T11:10:24.4445130Z ##[group]Runner Image
2026-12-10T11:10:24.4445880Z Image: ubuntu-26.04
2026-12-10T11:10:24.4446675Z Version: 20261129.15.1
2026-12-10T11:10:24.4448248Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T11:10:24.4450346Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-10T11:10:24.4451779Z ##[endgroup]
2026-12-10T11:10:24.4453182Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T11:10:24.4455655Z Contents: read
2026-12-10T11:10:24.4456399Z Metadata: read
2026-12-10T11:10:24.4457150Z ##[endgroup]
2026-12-10T11:10:24.4459651Z Secret source: Actions
2026-12-10T11:10:24.4460740Z Cache mode: write
2026-12-10T11:10:24.4461788Z Prepare workflow directory
2026-12-10T11:10:24.4839242Z Prepare all required actions
2026-12-10T11:10:24.4920336Z Getting action download info
2026-12-10T11:10:24.7821437Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T11:10:24.8726625Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T11:10:25.1357413Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T11:10:25.9334615Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T11:10:26.2215944Z Complete job name: android
2026-12-10T11:10:26.3189877Z ##[group]Run actions/checkout@v4
2026-12-10T11:10:26.3191197Z with:
2026-12-10T11:10:26.3191856Z   submodules: recursive
2026-12-10T11:10:26.3192591Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:10:26.3200321Z   token: ***
2026-12-10T11:10:26.3201056Z   ssh-strict: true
2026-12-10T11:10:26.3201694Z   ssh-user: git
2026-12-10T11:10:26.3202340Z   persist-credentials: true
2026-12-10T11:10:26.3203053Z   clean: true
2026-12-10T11:10:26.3203699Z   sparse-checkout-cone-mode: true
2026-12-10T11:10:26.3204511Z   fetch-depth: 1
2026-12-10T11:10:26.3205148Z   fetch-tags: false
2026-12-10T11:10:26.3205827Z   show-progress: true
2026-12-10T11:10:26.3206473Z   lfs: false
2026-12-10T11:10:26.3207084Z   set-safe-directory: true
2026-12-10T11:10:26.3207830Z   allow-unsafe-pr-checkout: false
2026-12-10T11:10:26.3208882Z ##[endgroup]
2026-12-10T11:10:26.6777379Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:10:26.6779648Z ##[group]Getting Git version info
2026-12-10T11:10:26.6781921Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:10:26.6784189Z [command]/usr/bin/git version
2026-12-10T11:10:26.6785419Z git version 2.56.1
2026-12-10T11:10:26.6796083Z ##[endgroup]
2026-12-10T11:10:26.6808656Z Temporarily overriding HOME='/home/runner/work/_temp/f2f05c10-84fb-44aa-99b4-f8a04215de19' before making global git config changes
2026-12-10T11:10:26.6812098Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:10:26.6814511Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:10:26.6882597Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:10:26.6885190Z ##[group]Initializing the repository
2026-12-10T11:10:26.6887297Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:10:26.7001717Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T11:10:26.7004001Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T11:10:26.7006108Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T11:10:26.7007804Z hint: call:
2026-12-10T11:10:26.7008720Z hint:
2026-12-10T11:10:26.7009880Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T11:10:26.7011573Z hint:
2026-12-10T11:10:26.7013042Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T11:10:26.7015390Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T11:10:26.7017297Z hint:
2026-12-10T11:10:26.7018345Z hint: 	git branch -m <name>
2026-12-10T11:10:26.7019635Z hint:
2026-12-10T11:10:26.7021523Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T11:10:26.7024353Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T11:10:26.7028543Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:10:26.7109913Z ##[endgroup]
2026-12-10T11:10:26.7111368Z ##[group]Disabling automatic garbage collection
2026-12-10T11:10:26.7123436Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T11:10:26.7174759Z ##[endgroup]
2026-12-10T11:10:26.7176364Z ##[group]Setting up auth
2026-12-10T11:10:26.7181073Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:10:26.7218417Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:10:26.7674985Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:10:26.7708544Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:10:26.7949767Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:10:26.7982034Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:10:26.8219227Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T11:10:26.8290814Z ##[endgroup]
2026-12-10T11:10:26.8292238Z ##[group]Fetching the repository
2026-12-10T11:10:26.8298914Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +99f6934fab9a5c444d4f1d8528c2ca0914d43b2e:refs/remotes/origin/dev
2026-12-10T11:10:27.8451207Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:10:27.8452322Z  * [new ref]         99f6934fab9a5c444d4f1d8528c2ca0914d43b2e -> origin/dev
2026-12-10T11:10:27.8461329Z ##[endgroup]
2026-12-10T11:10:27.8461836Z ##[group]Determining the checkout info
2026-12-10T11:10:27.8462323Z ##[endgroup]
2026-12-10T11:10:27.8462684Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T11:10:27.8512067Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T11:10:27.8538457Z ##[group]Checking out the ref
2026-12-10T11:10:27.8541917Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T11:10:28.3878851Z Switched to a new branch 'dev'
2026-12-10T11:10:28.3883170Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T11:10:28.3913089Z ##[endgroup]
2026-12-10T11:10:28.3913489Z ##[group]Setting up auth for fetching submodules
2026-12-10T11:10:28.3919353Z [command]/usr/bin/git config --global http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T11:10:28.3964597Z [command]/usr/bin/git config --global --unset-all url.https://github.com/.insteadOf
2026-12-10T11:10:28.3993231Z [command]/usr/bin/git config --global --add url.https://github.com/.insteadOf git@github.com:
2026-12-10T11:10:28.4022598Z [command]/usr/bin/git config --global --add url.https://github.com/.insteadOf org-327914282@github.com:
2026-12-10T11:10:28.4049923Z ##[endgroup]
2026-12-10T11:10:28.4050421Z ##[group]Fetching submodules
2026-12-10T11:10:28.4052822Z [command]/usr/bin/git submodule sync --recursive
2026-12-10T11:10:28.4322320Z [command]/usr/bin/git -c protocol.version=2 submodule update --init --force --depth=1 --recursive
2026-12-10T11:10:28.4578707Z Submodule 'composite-builds/external/logback-android' (https://github.com/AndroidIDEOfficial/logback-android) registered for path 'composite-builds/external/logback-android'
2026-12-10T11:10:28.4604047Z Cloning into '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android'...
2026-12-10T11:10:29.0936463Z Submodule path 'composite-builds/external/logback-android': checked out 'd108db548b51a5c36694247cd31c3a8ff1cfca47'
2026-12-10T11:10:29.0972662Z [command]/usr/bin/git submodule foreach --recursive git config --local gc.auto 0
2026-12-10T11:10:29.1224541Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:10:29.1271638Z ##[endgroup]
2026-12-10T11:10:29.1272126Z ##[group]Persisting credentials for submodules
2026-12-10T11:10:29.1277287Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'url\.https\:\/\/github\.com\/\.insteadOf' && git config --local --unset-all 'url.https://github.com/.insteadOf' || :"
2026-12-10T11:10:29.1511445Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:10:29.1566378Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local 'http.https://github.com/.extraheader' 'AUTHORIZATION: basic ***' && git config --local --show-origin --name-only --get-regexp remote.origin.url"
2026-12-10T11:10:29.1800232Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:10:29.1838541Z file:/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config	remote.origin.url
2026-12-10T11:10:29.1881605Z [command]/usr/bin/git submodule foreach --recursive git config --local --add 'url.https://github.com/.insteadOf' 'git@github.com:'
2026-12-10T11:10:29.2133605Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:10:29.2185991Z [command]/usr/bin/git submodule foreach --recursive git config --local --add 'url.https://github.com/.insteadOf' 'org-327914282@github.com:'
2026-12-10T11:10:29.2423126Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:10:29.2469814Z ##[endgroup]
2026-12-10T11:10:29.2518151Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T11:10:29.2539678Z 99f6934fab9a5c444d4f1d8528c2ca0914d43b2e
2026-12-10T11:10:29.2727232Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T11:10:29.2727713Z # A project created on the phone can carry the device's ARM64
2026-12-10T11:10:29.2728109Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T11:10:29.2728449Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T11:10:29.2728787Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T11:10:29.2729086Z if [ -f gradle.properties ]; then
2026-12-10T11:10:29.2729461Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T11:10:29.2729819Z fi
2026-12-10T11:10:29.2730003Z if [ -f local.properties ]; then
2026-12-10T11:10:29.2730313Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T11:10:29.2730603Z fi
2026-12-10T11:10:29.2762762Z shell: /usr/bin/bash -e {0}
2026-12-10T11:10:29.2762982Z ##[endgroup]
2026-12-10T11:10:29.2939700Z ##[group]Run actions/setup-java@v4
2026-12-10T11:10:29.2940073Z with:
2026-12-10T11:10:29.2940245Z   distribution: temurin
2026-12-10T11:10:29.2940435Z   java-version: 17
2026-12-10T11:10:29.2940610Z   java-package: jdk
2026-12-10T11:10:29.2940780Z   check-latest: false
2026-12-10T11:10:29.2941195Z   server-id: github
2026-12-10T11:10:29.2941391Z   server-username: GITHUB_ACTOR
2026-12-10T11:10:29.2941605Z   server-password: GITHUB_TOKEN
2026-12-10T11:10:29.2941812Z   overwrite-settings: true
2026-12-10T11:10:29.2942008Z   job-status: success
2026-12-10T11:10:29.2944045Z   token: ***
2026-12-10T11:10:29.2944219Z ##[endgroup]
2026-12-10T11:10:29.4356769Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T11:10:29.4362605Z ##[group]Installed distributions
2026-12-10T11:10:29.4395035Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T11:10:29.4395403Z Setting Java 17.0.21+2 as the default
2026-12-10T11:10:29.4404602Z (node:2413) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:10:29.4405468Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:10:29.4407908Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T11:10:29.4463401Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T11:10:29.4463821Z 
2026-12-10T11:10:29.4464116Z Java configuration:
2026-12-10T11:10:29.4464399Z   Distribution: temurin
2026-12-10T11:10:29.4464677Z   Version: 17.0.21+2
2026-12-10T11:10:29.4465075Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:29.4465444Z 
2026-12-10T11:10:29.4465876Z ##[endgroup]
2026-12-10T11:10:29.4486044Z Creating settings.xml with server-id: github
2026-12-10T11:10:29.4507781Z Writing to /home/runner/.m2/settings.xml
2026-12-10T11:10:29.4780119Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T11:10:29.4808092Z with:
2026-12-10T11:10:29.4808420Z   cache-disabled: false
2026-12-10T11:10:29.4808683Z   cache-read-only: false
2026-12-10T11:10:29.4808984Z   cache-write-only: false
2026-12-10T11:10:29.4809253Z   cache-overwrite-existing: false
2026-12-10T11:10:29.4809536Z   cache-cleanup: on-success
2026-12-10T11:10:29.4809845Z   gradle-home-cache-includes: caches
notifications

2026-12-10T11:10:29.4810200Z   add-job-summary: always
2026-12-10T11:10:29.4810473Z   add-job-summary-as-pr-comment: never
2026-12-10T11:10:29.4810783Z   dependency-graph: disabled
2026-12-10T11:10:29.4811316Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T11:10:29.4811713Z   dependency-graph-continue-on-failure: true
2026-12-10T11:10:29.4812023Z   build-scan-publish: false
2026-12-10T11:10:29.4812279Z   validate-wrappers: true
2026-12-10T11:10:29.4812548Z   allow-snapshot-wrappers: false
2026-12-10T11:10:29.4812933Z   gradle-home-cache-strict-match: false
2026-12-10T11:10:29.4813244Z   workflow-job-context: null
2026-12-10T11:10:29.4816845Z   github-token: ***
2026-12-10T11:10:29.4817119Z env:
2026-12-10T11:10:29.4817492Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:29.4818120Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:29.4818613Z ##[endgroup]
2026-12-10T11:10:29.8470545Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T11:10:29.8475082Z Preparing cache for cleanup.
2026-12-10T11:10:29.8475987Z ##[group]Restore Gradle state from cache
2026-12-10T11:10:29.9316267Z Cache hit for restore-key: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-f0ab3b413545263601367dba9d61c39638285418
2026-12-10T11:10:30.1194570Z Received 9733979 of 9733979 (100.0%), 60.7 MBs/sec
2026-12-10T11:10:30.1195773Z Cache Size: ~9 MB (9733979 B)
2026-12-10T11:10:30.1218938Z [command]/usr/bin/tar -xf /home/runner/work/_temp/1f073974-c13f-40fc-a346-02a926f35c41/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:30.2729187Z Cache restored successfully
2026-12-10T11:10:30.2741408Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-99f6934fab9a5c444d4f1d8528c2ca0914d43b2e to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 425ms
2026-12-10T11:10:30.3504027Z Cache hit for: gradle-kotlin-dsl-v1-e14163e555e30655d0919307ba137406
2026-12-10T11:10:30.3509690Z Cache hit for: gradle-dependencies-v1-b45e4c84a83bcae5e48bc6f8fb7bf174
2026-12-10T11:10:30.3548735Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T11:10:30.3550748Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T11:10:30.3644650Z Cache hit for: gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516
2026-12-10T11:10:30.3664339Z Cache hit for: gradle-transforms-v1-b79606e571b639b0607e379ba69be792
2026-12-10T11:10:30.3691487Z Cache hit for: gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80
2026-12-10T11:10:30.5547019Z Received 127077 of 127077 (100.0%), 0.9 MBs/sec
2026-12-10T11:10:30.5547718Z Cache Size: ~0 MB (127077 B)
2026-12-10T11:10:30.6757343Z Received 203973 of 203973 (100.0%), 0.9 MBs/sec
2026-12-10T11:10:30.6757966Z Cache Size: ~0 MB (203973 B)
2026-12-10T11:10:30.7369204Z Received 1919056 of 1919056 (100.0%), 5.2 MBs/sec
2026-12-10T11:10:30.7369746Z Cache Size: ~2 MB (1919056 B)
2026-12-10T11:10:30.9827741Z [command]/usr/bin/tar -xf /home/runner/work/_temp/6d660ab7-4fc0-4a88-928c-0e9cb384f0b6/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:31.1566742Z Received 40843695 of 40843695 (100.0%), 53.6 MBs/sec
2026-12-10T11:10:31.1567247Z Cache Size: ~39 MB (40843695 B)
2026-12-10T11:10:31.1750564Z Cache restored successfully
2026-12-10T11:10:31.1789414Z Restored cache entry with key gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80 to /home/runner/.gradle/caches/jars-*/*/ in 901ms
2026-12-10T11:10:31.1927127Z [command]/usr/bin/tar -xf /home/runner/work/_temp/811f601c-71d5-4705-8921-449a10d5a4c6/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:31.2593037Z Cache restored successfully
2026-12-10T11:10:31.2595319Z [command]/usr/bin/tar -xf /home/runner/work/_temp/77cc8c0b-09d2-421a-a1e2-4df3a6ed95e3/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:31.2732151Z Restored cache entry with key gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 997ms
2026-12-10T11:10:31.3999699Z Received 88080384 of 137363988 (64.1%), 83.1 MBs/sec
2026-12-10T11:10:31.4003134Z Received 92274688 of 168326533 (54.8%), 87.6 MBs/sec
2026-12-10T11:10:31.4298871Z Received 54525952 of 281658086 (19.4%), 50.9 MBs/sec
2026-12-10T11:10:31.5660472Z [command]/usr/bin/tar -xf /home/runner/work/_temp/a9a21414-73ac-44e4-b9b3-d0b83821aa78/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:31.9102818Z Received 137363988 of 137363988 (100.0%), 86.2 MBs/sec
2026-12-10T11:10:31.9119294Z Cache Size: ~131 MB (137363988 B)
2026-12-10T11:10:31.9368409Z Received 168326533 of 168326533 (100.0%), 104.2 MBs/sec
2026-12-10T11:10:31.9382425Z Cache Size: ~161 MB (168326533 B)
2026-12-10T11:10:31.9446470Z [command]/usr/bin/tar -xf /home/runner/work/_temp/da3e486e-4e6a-40f2-9806-09080d7f98bf/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:32.0131188Z Cache restored successfully
2026-12-10T11:10:32.0132815Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 1738ms
2026-12-10T11:10:32.0134674Z [command]/usr/bin/tar -xf /home/runner/work/_temp/0e2b1321-aec3-49ad-b646-531abf9d30ee/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:32.1298344Z Cache restored successfully
2026-12-10T11:10:32.1322609Z Restored cache entry with key gradle-kotlin-dsl-v1-e14163e555e30655d0919307ba137406 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 1856ms
2026-12-10T11:10:32.3627046Z Cache restored successfully
2026-12-10T11:10:32.3715205Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 2097ms
2026-12-10T11:10:32.4295033Z Received 247463936 of 281658086 (87.9%), 116.7 MBs/sec
2026-12-10T11:10:32.8599913Z Received 281658086 of 281658086 (100.0%), 109.5 MBs/sec
2026-12-10T11:10:32.8602161Z Cache Size: ~269 MB (281658086 B)
2026-12-10T11:10:32.8626568Z [command]/usr/bin/tar -xf /home/runner/work/_temp/1a3f12fd-483f-4a7b-9e44-158a7e8f0a24/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:10:33.7542933Z Cache restored successfully
2026-12-10T11:10:33.7679322Z Restored cache entry with key gradle-dependencies-v1-b45e4c84a83bcae5e48bc6f8fb7bf174 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 3492ms
2026-12-10T11:10:34.7462900Z Cache restored successfully
2026-12-10T11:10:34.7529728Z Restored cache entry with key gradle-transforms-v1-b79606e571b639b0607e379ba69be792 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 4477ms
2026-12-10T11:10:34.7797431Z ##[endgroup]
2026-12-10T11:10:35.1964296Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T11:10:35.1966077Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T11:10:35.1966991Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:10:35.1968403Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:10:35.1969553Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:10:35.1970962Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:10:35.1972363Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:10:35.1973835Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:10:35.1974990Z ##[endgroup]
2026-12-10T11:10:35.2271096Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T11:10:35.2271689Z # The release keystore is never committed. It is stored once as
2026-12-10T11:10:35.2272107Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T11:10:35.2272513Z # secrets keep the old debug-signing fallback so a project
2026-12-10T11:10:35.2272932Z # without a keystore can still produce an installable build.
2026-12-10T11:10:35.2273313Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T11:10:35.2273659Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T11:10:35.2274084Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T11:10:35.2274726Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T11:10:35.2275223Z     exit 1
2026-12-10T11:10:35.2275454Z   fi
2026-12-10T11:10:35.2275755Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T11:10:35.2276105Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T11:10:35.2276399Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T11:10:35.2276768Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T11:10:35.2277289Z       KEYSTORE_TYPE="JKS"
2026-12-10T11:10:35.2277545Z     else
2026-12-10T11:10:35.2277775Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T11:10:35.2278032Z     fi
2026-12-10T11:10:35.2278234Z   fi
2026-12-10T11:10:35.2278431Z   {
2026-12-10T11:10:35.2278685Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T11:10:35.2279037Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T11:10:35.2279368Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T11:10:35.2279688Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T11:10:35.2280044Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T11:10:35.2280338Z   } >> "$GITHUB_ENV"
2026-12-10T11:10:35.2280581Z else
2026-12-10T11:10:35.2281172Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T11:10:35.2281710Z fi
2026-12-10T11:10:35.2281911Z 
2026-12-10T11:10:35.2282177Z # Inject the signing config into every Android application
2026-12-10T11:10:35.2282557Z # module, including Flutter's nested android/app module,
2026-12-10T11:10:35.2282908Z # without editing the project's build.gradle.
2026-12-10T11:10:35.2283271Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T11:10:35.2283601Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T11:10:35.2283972Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T11:10:35.2284330Z allprojects { p ->
2026-12-10T11:10:35.2284586Z     p.afterEvaluate {
2026-12-10T11:10:35.2284917Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T11:10:35.2285307Z         def android = p.extensions.findByName('android')
2026-12-10T11:10:35.2285684Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T11:10:35.2286068Z         if (android == null || release == null) return
2026-12-10T11:10:35.2286354Z 
2026-12-10T11:10:35.2286618Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T11:10:35.2286984Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T11:10:35.2287379Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T11:10:35.2287890Z             if (signing == null) {
2026-12-10T11:10:35.2288236Z                 signing = android.signingConfigs.create('release')
2026-12-10T11:10:35.2288560Z             }
2026-12-10T11:10:35.2288859Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T11:10:35.2289242Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T11:10:35.2289604Z                 signing.storeType = storeType.trim()
2026-12-10T11:10:35.2289894Z             }
2026-12-10T11:10:35.2290170Z             signing.storeFile = new File(storePath)
2026-12-10T11:10:35.2290570Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T11:10:35.2291127Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T11:10:35.2291539Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T11:10:35.2291915Z             release.signingConfig = signing
2026-12-10T11:10:35.2292465Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T11:10:35.2292877Z         } else {
2026-12-10T11:10:35.2293198Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T11:10:35.2293535Z             if (debug != null) {
2026-12-10T11:10:35.2293954Z                 release.signingConfig = debug
2026-12-10T11:10:35.2294409Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T11:10:35.2294897Z             }
2026-12-10T11:10:35.2295143Z         }
2026-12-10T11:10:35.2295364Z     }
2026-12-10T11:10:35.2295568Z }
2026-12-10T11:10:35.2295768Z GRADLE
2026-12-10T11:10:35.2325827Z shell: /usr/bin/bash -e {0}
2026-12-10T11:10:35.2326099Z env:
2026-12-10T11:10:35.2326424Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:35.2326871Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:35.2327249Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:10:35.2327537Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:10:35.2327826Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:10:35.2328114Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:10:35.2328510Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:10:35.2328929Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:10:35.2329249Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:10:35.2329514Z   KEYSTORE_BASE64: 
2026-12-10T11:10:35.2329730Z   KEYSTORE_PASSWORD: 
2026-12-10T11:10:35.2329948Z   KEY_ALIAS: 
2026-12-10T11:10:35.2330155Z   KEY_PASSWORD: 
2026-12-10T11:10:35.2330363Z   KEYSTORE_TYPE: 
2026-12-10T11:10:35.2330576Z ##[endgroup]
2026-12-10T11:10:35.2387326Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T11:10:35.2820557Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:10:35.2821285Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:10:35.2821854Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T11:10:35.2822345Z   exit 1
2026-12-10T11:10:35.2822558Z fi
2026-12-10T11:10:35.2850091Z shell: /usr/bin/bash -e {0}
2026-12-10T11:10:35.2850343Z env:
2026-12-10T11:10:35.2850653Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:35.2851174Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:35.2851550Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:10:35.2851839Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:10:35.2852125Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:10:35.2852444Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:10:35.2852840Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:10:35.2853257Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:10:35.2853559Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:10:35.2853823Z ##[endgroup]
2026-12-10T11:10:35.3153608Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T11:10:35.3153981Z chmod +x gradlew 2>/dev/null || true
2026-12-10T11:10:35.3154467Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T11:10:35.3180694Z shell: /usr/bin/bash -e {0}
2026-12-10T11:10:35.3181042Z env:
2026-12-10T11:10:35.3181334Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:35.3181758Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:10:35.3182126Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:10:35.3182421Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:10:35.3182708Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:10:35.3183000Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:10:35.3183398Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:10:35.3184019Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:10:35.3184316Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:10:35.3184578Z ##[endgroup]
2026-12-10T11:10:36.0611636Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T11:10:42.0632095Z Type-safe project accessors is an incubating feature.
2026-12-10T11:10:46.4601594Z Project version: v0.1.1-internal.1+branch.dev.commit.99f6934.timestamp.20261210111042
2026-12-10T11:10:48.5618917Z 
2026-12-10T11:10:48.5641851Z > Configure project :build-logic:desugaring
2026-12-10T11:10:48.5645472Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:10:48.5646671Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:10:48.8621640Z 
2026-12-10T11:10:48.8628323Z > Configure project :build-logic:plugins
2026-12-10T11:10:48.8629141Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:10:48.8630120Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:10:49.5597231Z 
2026-12-10T11:10:49.5636128Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:10:49.8622294Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T11:10:49.8642048Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T11:10:49.8655382Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T11:10:49.9618736Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T11:10:49.9626073Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:10:50.6599512Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:10:50.6628409Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T11:10:50.6665283Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T11:10:50.6705288Z > Task :build-logic:desugaring:processResources
2026-12-10T11:10:50.6707257Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T11:10:50.6708097Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T11:10:50.6708840Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T11:10:50.7631160Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T11:10:50.7632417Z > Task :build-logic:plugins:processResources
2026-12-10T11:10:57.7607236Z > Task :build-logic:common:compileKotlin
2026-12-10T11:10:57.7679085Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T11:10:58.2607492Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T11:10:58.9662188Z > Task :build-logic:properties-parser:compileJava
2026-12-10T11:10:58.9681531Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T11:10:59.0622176Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T11:10:59.0683960Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T11:10:59.0712139Z > Task :build-logic:common:jar
2026-12-10T11:10:59.0751754Z > Task :build-logic:desugaring:classes
2026-12-10T11:10:59.1612071Z > Task :build-logic:desugaring:jar
2026-12-10T11:11:03.0602569Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T11:11:03.0612201Z > Task :build-logic:properties-parser:classes
2026-12-10T11:11:03.1625260Z > Task :build-logic:properties-parser:jar
2026-12-10T11:11:03.7602350Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T11:11:09.8604825Z > Task :build-logic:plugins:compileKotlin
2026-12-10T11:11:10.4606988Z > Task :build-logic:plugins:compileJava
2026-12-10T11:11:10.4640753Z > Task :build-logic:plugins:classes
2026-12-10T11:11:10.5604227Z > Task :build-logic:plugins:jar
2026-12-10T11:11:13.4596792Z 
2026-12-10T11:11:13.4597456Z > Configure project :core:actions
2026-12-10T11:11:13.4598043Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T11:11:13.6598552Z Simple version name is '0.1.1-internal' (from version v0.1.1-internal.1+branch.dev.commit.99f6934.timestamp.20261210111042)
2026-12-10T11:11:13.6599408Z Version code is '11' (from version 0.1.1-internal).
2026-12-10T11:11:13.7602251Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:11:13.7603261Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:16.4603230Z 
2026-12-10T11:11:16.4614112Z > Configure project :build-deps:appintro
2026-12-10T11:11:16.4615251Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:11:16.4616062Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:16.5596561Z 
2026-12-10T11:11:16.5597558Z > Configure project :build-deps:google-java-format
2026-12-10T11:11:16.5601951Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:19.0621151Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/CoreConstants.java:224: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:11:19.0622675Z 
2026-12-10T11:11:19.0623002Z > Task :build-deps:logback-core:compileJava
2026-12-10T11:11:19.0624019Z     public static final int UNBOUND_HISTORY = UNBOUNDED_HISTORY;
2026-12-10T11:11:19.0625009Z                             ^
2026-12-10T11:11:19.1604656Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/OptionHelper.java:262: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:11:19.1608618Z     public static boolean isEmpty(String str) {
2026-12-10T11:11:19.1609315Z                           ^
2026-12-10T11:11:19.2613640Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/StatusPrinter.java:29: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:11:19.2672537Z public class StatusPrinter {
2026-12-10T11:11:19.2702950Z        ^
2026-12-10T11:11:19.2743104Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:48: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:11:19.2772797Z                     AccessController.checkPermission(new RuntimePermission("getClassLoader"));
2026-12-10T11:11:19.2801316Z                     ^
2026-12-10T11:11:19.2802999Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:11:19.2831986Z         HAS_GET_CLASS_LOADER_PERMISSION = AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:11:19.2861780Z                                           ^
2026-12-10T11:11:19.2893387Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:159: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:11:19.2895489Z             return AccessController.doPrivileged(new PrivilegedAction<ClassLoader>() {
2026-12-10T11:11:19.2925227Z                    ^
2026-12-10T11:11:19.2952530Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/ExecutorServiceUtil.java:70: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:11:19.2972217Z     static public ExecutorService newExecutorService() {
2026-12-10T11:11:19.2995167Z                                   ^
2026-12-10T11:11:19.3613333Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/pattern/PatternLayoutBase.java:108: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:11:19.3621668Z     protected void setContextForConverters(Converter<E> head) {
2026-12-10T11:11:19.3622200Z                    ^
2026-12-10T11:11:19.9602139Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/pattern/PatternLayoutEncoderBase.java:55: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:11:19.9608146Z     public void setOutputPatternAsPresentationHeader(boolean outputPatternAsHeader) {
2026-12-10T11:11:19.9609236Z                 ^
2026-12-10T11:11:20.1598171Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/status/OnPrintStreamStatusListenerBase.java uses or overrides a deprecated API.
2026-12-10T11:11:20.1627216Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:11:20.1654072Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/joran/sanity/SanityChecker.java uses unchecked or unsafe operations.
2026-12-10T11:11:20.1661393Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:11:20.1673362Z 9 warnings
2026-12-10T11:11:20.6616965Z 
2026-12-10T11:11:20.6652108Z > Task :build-deps:logback-core:processResources NO-SOURCE
2026-12-10T11:11:20.6679504Z > Task :build-deps:logback-core:classes
2026-12-10T11:11:20.7597340Z > Task :build-deps:logback-core:jar
2026-12-10T11:11:23.6596155Z 
2026-12-10T11:11:23.6598967Z > Configure project :core:app
2026-12-10T11:11:23.6601177Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:11:23.6602859Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.0611386Z 
2026-12-10T11:11:24.0622155Z > Configure project :core:common
2026-12-10T11:11:24.0622898Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.1607190Z 
2026-12-10T11:11:24.1609862Z > Configure project :core:indexing-api
2026-12-10T11:11:24.1611106Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.2601496Z 
2026-12-10T11:11:24.2602122Z > Configure project :core:indexing-core
2026-12-10T11:11:24.2602660Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.3597908Z 
2026-12-10T11:11:24.3606759Z > Configure project :core:lsp-api
2026-12-10T11:11:24.3631641Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.4612127Z 
2026-12-10T11:11:24.4642339Z > Configure project :core:lsp-models
2026-12-10T11:11:24.4681657Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.6621531Z 
2026-12-10T11:11:24.6622208Z > Configure project :core:projects
2026-12-10T11:11:24.6642156Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.6643161Z 
2026-12-10T11:11:24.6643539Z > Configure project :core:resources
2026-12-10T11:11:24.6644701Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.7596373Z 
2026-12-10T11:11:24.7612223Z > Configure project :editor:api
2026-12-10T11:11:24.7621484Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:24.9601146Z 
2026-12-10T11:11:24.9602024Z > Configure project :editor:impl
2026-12-10T11:11:24.9602941Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:26.5596644Z 
2026-12-10T11:11:26.5597670Z > Configure project :editor:treesitter
2026-12-10T11:11:26.5601487Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:26.6597394Z 
2026-12-10T11:11:26.6623138Z > Configure project :event:eventbus-android
2026-12-10T11:11:26.6651798Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:26.7601277Z 
2026-12-10T11:11:26.7602167Z > Configure project :event:eventbus-events
2026-12-10T11:11:26.7603173Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:26.8597105Z 
2026-12-10T11:11:26.8598211Z > Configure project :java:javac-services
2026-12-10T11:11:26.8601602Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:26.9604063Z 
2026-12-10T11:11:26.9608755Z > Configure project :java:lsp
2026-12-10T11:11:26.9609475Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:27.0602606Z 
2026-12-10T11:11:27.0603385Z > Configure project :logging:idestats
2026-12-10T11:11:27.0604073Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:27.2596209Z 
2026-12-10T11:11:27.2597040Z > Configure project :logging:logsender
2026-12-10T11:11:27.2597785Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:27.3596840Z 
2026-12-10T11:11:27.3597754Z > Configure project :logging:logsender-sample
2026-12-10T11:11:27.3599680Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:11:27.3601538Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:29.3596160Z 
2026-12-10T11:11:29.3596981Z > Configure project :termux:application
2026-12-10T11:11:29.3597454Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:30.4598099Z Checking the license for package NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/licenses
2026-12-10T11:11:30.4599294Z License for package NDK (Side by side) 26.1.10909125 accepted.
2026-12-10T11:11:30.4600211Z Preparing "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125".
2026-12-10T11:11:52.1596438Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" ready.
2026-12-10T11:11:52.1596946Z Installing NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/ndk/26.1.10909125
2026-12-10T11:11:52.1597412Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" complete.
2026-12-10T11:11:52.4597192Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" finished.
2026-12-10T11:11:52.9603304Z 
2026-12-10T11:11:52.9622242Z > Configure project :termux:emulator
2026-12-10T11:11:52.9623016Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:53.0596691Z 
2026-12-10T11:11:53.0597710Z > Configure project :termux:shared
2026-12-10T11:11:53.0598689Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:53.1596350Z 
2026-12-10T11:11:53.1597688Z > Configure project :termux:view
2026-12-10T11:11:53.1598648Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:53.2601988Z 
2026-12-10T11:11:53.2602913Z > Configure project :testing:androidTest
2026-12-10T11:11:53.2623623Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:53.3615091Z 
2026-12-10T11:11:53.3620526Z > Configure project :testing:benchmarks
2026-12-10T11:11:53.3628294Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:53.3633892Z WARNING: BuildType 'debug' is both debuggable and has 'isMinifyEnabled' set to true.
2026-12-10T11:11:53.3634904Z Debuggable builds are no longer name minified and all code optimizations and obfuscation will be disabled.
2026-12-10T11:11:53.4597236Z 
2026-12-10T11:11:53.4602024Z > Configure project :testing:lspTest
2026-12-10T11:11:53.4603302Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:53.5601433Z 
2026-12-10T11:11:53.5615608Z > Configure project :testing:unitTest
2026-12-10T11:11:53.5631982Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.2596180Z 
2026-12-10T11:11:54.2598276Z > Configure project :utilities:flashbar
2026-12-10T11:11:54.2599070Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.3596117Z 
2026-12-10T11:11:54.3598198Z > Configure project :utilities:preferences
2026-12-10T11:11:54.3598952Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.4596879Z 
2026-12-10T11:11:54.4603746Z > Configure project :utilities:templates-api
2026-12-10T11:11:54.4611919Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.5595812Z 
2026-12-10T11:11:54.5596718Z > Configure project :utilities:templates-impl
2026-12-10T11:11:54.5597611Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.5598454Z 
2026-12-10T11:11:54.5598791Z > Configure project :utilities:treeview
2026-12-10T11:11:54.5599390Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.6596124Z 
2026-12-10T11:11:54.6596763Z > Configure project :utilities:uidesigner
2026-12-10T11:11:54.6597328Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.7602114Z 
2026-12-10T11:11:54.7608012Z > Configure project :utilities:xml-inflater
2026-12-10T11:11:54.7608921Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.8601358Z 
2026-12-10T11:11:54.8614479Z > Configure project :xml:aaptcompiler
2026-12-10T11:11:54.8615243Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:54.9597524Z 
2026-12-10T11:11:54.9628970Z > Configure project :xml:lsp
2026-12-10T11:11:54.9631433Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:55.2596539Z 
2026-12-10T11:11:55.2597676Z > Configure project :xml:resources-api
2026-12-10T11:11:55.2598546Z Signing key not found. Debug signing will be used.
2026-12-10T11:11:55.4611814Z 
2026-12-10T11:11:55.4623886Z > Configure project :xml:utils
2026-12-10T11:11:55.4631870Z Signing key not found. Debug signing will be used.
2026-12-10T11:12:04.2597745Z POM relocation to an other version number is not fully supported in Gradle : xml-apis:xml-apis:2.0.2 relocated to xml-apis:xml-apis:1.0.b2.
2026-12-10T11:12:04.2598900Z Please update your dependency to directly use the correct version 'xml-apis:xml-apis:1.0.b2'.
2026-12-10T11:12:04.2600320Z Resolution will only pick dependencies of the relocated element.  Artifacts and other metadata will be ignored.
2026-12-10T11:12:14.8600055Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:53: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.8621413Z 
2026-12-10T11:12:14.8641417Z import java.security.AccessController;
2026-12-10T11:12:14.8641943Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:12:14.8651574Z                     ^
2026-12-10T11:12:14.8682245Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.8691342Z import java.security.AccessController;
2026-12-10T11:12:14.8723957Z                     ^
2026-12-10T11:12:14.9623333Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9641829Z import java.security.AccessController;
2026-12-10T11:12:14.9642474Z                     ^
2026-12-10T11:12:14.9672741Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9701454Z import java.security.AccessControlContext;
2026-12-10T11:12:14.9731424Z                     ^
2026-12-10T11:12:14.9732961Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9763660Z import java.security.AccessController;
2026-12-10T11:12:14.9791288Z                     ^
2026-12-10T11:12:14.9792547Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9793851Z import java.security.AccessController;
2026-12-10T11:12:14.9794245Z                     ^
2026-12-10T11:12:14.9795791Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:48: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9821477Z import java.security.AccessController;
2026-12-10T11:12:14.9822039Z                     ^
2026-12-10T11:12:14.9852375Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9853858Z import java.security.AccessControlContext;
2026-12-10T11:12:14.9854312Z                     ^
2026-12-10T11:12:14.9855612Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9857098Z import java.security.AccessController;
2026-12-10T11:12:14.9857527Z                     ^
2026-12-10T11:12:14.9858761Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:14.9860100Z import java.security.AccessController;
2026-12-10T11:12:14.9860525Z                     ^
2026-12-10T11:12:15.1613158Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serialize/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.1649050Z import java.security.AccessController;
2026-12-10T11:12:15.1671521Z                     ^
2026-12-10T11:12:15.1699497Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/CharInfo.java:54: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.1721346Z import java.security.AccessController;
2026-12-10T11:12:15.1751279Z                     ^
2026-12-10T11:12:15.1782362Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/OutputPropertiesFactory.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.1811363Z import java.security.AccessController;
2026-12-10T11:12:15.1841261Z                     ^
2026-12-10T11:12:15.4618544Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/bcel/internal/util/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.4650278Z import java.security.AccessController;
2026-12-10T11:12:15.4662429Z                     ^
2026-12-10T11:12:15.6617785Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/xsltc/trax/TemplatesImpl.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.6641996Z import java.security.AccessController;
2026-12-10T11:12:15.6681388Z                     ^
2026-12-10T11:12:15.6692478Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/utils/SecuritySupport.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.6721409Z import java.security.AccessController;
2026-12-10T11:12:15.6751337Z                     ^
2026-12-10T11:12:15.7601146Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/xinclude/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.7602712Z import java.security.AccessController;
2026-12-10T11:12:15.7603148Z                     ^
2026-12-10T11:12:15.7604223Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/utils/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.7605203Z import java.security.AccessController;
2026-12-10T11:12:15.7605606Z                     ^
2026-12-10T11:12:15.9629649Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:43: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.9631595Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:15.9697471Z                 ^
2026-12-10T11:12:15.9717300Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:60: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.9731504Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:15.9732051Z             ^
2026-12-10T11:12:15.9733295Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:72: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.9734812Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:15.9735380Z                 ^
2026-12-10T11:12:15.9736671Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:86: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.9738103Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:15.9738584Z             ^
2026-12-10T11:12:15.9739774Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:103: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:15.9741199Z                     return new Boolean(f.exists());
2026-12-10T11:12:15.9741625Z                            ^
2026-12-10T11:12:15.9742892Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:15.9744315Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:15.9745112Z             ^
2026-12-10T11:12:16.0604722Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/NewInstance.java:72: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.0621664Z         if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.0651468Z                   ^
2026-12-10T11:12:16.0682247Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:175: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.0711371Z                 if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.0712081Z                           ^
2026-12-10T11:12:16.0742611Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:363: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.0771730Z               AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.0801316Z               ^
2026-12-10T11:12:16.0802859Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:387: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.0823974Z             : (String) AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.0824722Z                        ^
2026-12-10T11:12:16.0826235Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:415: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.0827949Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.0828628Z                 ^
2026-12-10T11:12:16.1603375Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:130: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1621967Z             String valueUseCompatibleSerialVersionUID = (String) AccessController.doPrivileged(
2026-12-10T11:12:16.1651807Z                                                                  ^
2026-12-10T11:12:16.1672503Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1681590Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.1682128Z                 ^
2026-12-10T11:12:16.1730392Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:75: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1742501Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.1752071Z             ^
2026-12-10T11:12:16.1753737Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:87: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1781528Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.1804763Z                 ^
2026-12-10T11:12:16.1822184Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1835086Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.1835693Z             ^
2026-12-10T11:12:16.1836866Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:118: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.1838154Z                     return new Boolean(f.exists());
2026-12-10T11:12:16.1838584Z                            ^
2026-12-10T11:12:16.1839775Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:116: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1871543Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.1872056Z             ^
2026-12-10T11:12:16.1873245Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.1884041Z         if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.1884495Z                   ^
2026-12-10T11:12:16.1885650Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:309: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1887218Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:12:16.1887786Z                    ^
2026-12-10T11:12:16.1888961Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:63: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1890635Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.1907188Z                 ^
2026-12-10T11:12:16.1908373Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:76: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1909768Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.1910288Z             ^
2026-12-10T11:12:16.1962714Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:88: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1964438Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.1965127Z                 ^
2026-12-10T11:12:16.1966440Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1967815Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.1969459Z                 ^
2026-12-10T11:12:16.1971912Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:117: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.1973846Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.1975183Z             ^
2026-12-10T11:12:16.1977819Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:135: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2044458Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.2045171Z             ^
2026-12-10T11:12:16.2046564Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:155: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2048487Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2049089Z             ^
2026-12-10T11:12:16.2050467Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:172: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.2051985Z                     return new Boolean(f.exists());
2026-12-10T11:12:16.2052458Z                            ^
2026-12-10T11:12:16.2053618Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:170: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2055249Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2055783Z             ^
2026-12-10T11:12:16.2057051Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:259: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.2058442Z         if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.2058899Z                   ^
2026-12-10T11:12:16.2060180Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:350: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.2061775Z         if (System.getSecurityManager() == null) {
2026-12-10T11:12:16.2062238Z                   ^
2026-12-10T11:12:16.2063498Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:390: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2064586Z             AccessControlContext acc) {
2026-12-10T11:12:16.2065036Z             ^
2026-12-10T11:12:16.2066171Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:391: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2067608Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:12:16.2068160Z                ^
2026-12-10T11:12:16.2069382Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2121041Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:12:16.2121664Z               ^
2026-12-10T11:12:16.2122866Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2124245Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:12:16.2124791Z                                          ^
2026-12-10T11:12:16.2126037Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2127476Z             return AccessController.doPrivileged(new PrivilegedAction<XPathFactory>() {
2026-12-10T11:12:16.2128410Z                    ^
2026-12-10T11:12:16.2618599Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2632127Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2633015Z                 ^
2026-12-10T11:12:16.2634703Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2636343Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2637048Z             ^
2026-12-10T11:12:16.2638427Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2640435Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.2641331Z                 ^
2026-12-10T11:12:16.2642508Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2643943Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2644622Z             ^
2026-12-10T11:12:16.2645919Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.2647369Z                     return new Boolean(f.exists());
2026-12-10T11:12:16.2647996Z                            ^
2026-12-10T11:12:16.2649386Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2651109Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2651798Z             ^
2026-12-10T11:12:16.2653021Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:198: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.2654519Z         if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.2655143Z                   ^
2026-12-10T11:12:16.2656413Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:358: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2657901Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:12:16.2658532Z                    ^
2026-12-10T11:12:16.2659842Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2661588Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2662283Z         ^
2026-12-10T11:12:16.2663666Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:77: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2665204Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2665848Z             ^
2026-12-10T11:12:16.2667394Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:89: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2669119Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.2669901Z                 ^
2026-12-10T11:12:16.2671438Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2672998Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2673623Z             ^
2026-12-10T11:12:16.2674935Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:120: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.2676681Z                     return new Boolean(f.exists());
2026-12-10T11:12:16.2677383Z                            ^
2026-12-10T11:12:16.2678783Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:118: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2680356Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2681186Z             ^
2026-12-10T11:12:16.2682423Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:178: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.2683920Z         if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.2684518Z                   ^
2026-12-10T11:12:16.2686127Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:219: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.2689268Z         if (System.getSecurityManager() == null) {
2026-12-10T11:12:16.2689811Z                   ^
2026-12-10T11:12:16.2691254Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:340: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2692813Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:12:16.2693533Z                    ^
2026-12-10T11:12:16.2694877Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:64: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2696479Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2697135Z         ^
2026-12-10T11:12:16.2698489Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.2700065Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.2700741Z             ^
2026-12-10T11:12:16.3647985Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.3659388Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.3691804Z                 ^
2026-12-10T11:12:16.3723441Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:106: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.3725626Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.3751741Z                 ^
2026-12-10T11:12:16.3782755Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.3811668Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.3812420Z             ^
2026-12-10T11:12:16.3842463Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:138: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.3871711Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.3892617Z             ^
2026-12-10T11:12:16.3932435Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:158: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.3934001Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.3961712Z             ^
2026-12-10T11:12:16.3983823Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:175: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.4021521Z                     return new Boolean(f.exists());
2026-12-10T11:12:16.4022194Z                            ^
2026-12-10T11:12:16.4052316Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:173: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4081588Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.4111476Z             ^
2026-12-10T11:12:16.4113030Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:264: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.4141457Z         if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.4171573Z                   ^
2026-12-10T11:12:16.4184740Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:355: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.4201524Z         if (System.getSecurityManager() == null) {
2026-12-10T11:12:16.4231393Z                   ^
2026-12-10T11:12:16.4243959Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:394: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4281284Z             AccessControlContext acc) {
2026-12-10T11:12:16.4287719Z             ^
2026-12-10T11:12:16.4312288Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:395: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4313841Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:12:16.4314416Z                ^
2026-12-10T11:12:16.4316012Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4317536Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:12:16.4318053Z               ^
2026-12-10T11:12:16.4319301Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4320777Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:12:16.4321446Z                                          ^
2026-12-10T11:12:16.4322753Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:416: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4341632Z             return AccessController.doPrivileged(new PrivilegedAction<SchemaFactory>() {
2026-12-10T11:12:16.4361370Z                    ^
2026-12-10T11:12:16.4369417Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4392190Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.4431423Z                 ^
2026-12-10T11:12:16.4452228Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4453690Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.4454174Z             ^
2026-12-10T11:12:16.4455416Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4456774Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:12:16.4457298Z                 ^
2026-12-10T11:12:16.4458435Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4459859Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.4460365Z             ^
2026-12-10T11:12:16.4461718Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.4463013Z                     return new Boolean(f.exists());
2026-12-10T11:12:16.4463455Z                            ^
2026-12-10T11:12:16.4464742Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4466192Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:12:16.4466686Z             ^
2026-12-10T11:12:16.4467825Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:12:16.4469080Z         if (System.getSecurityManager() != null) {
2026-12-10T11:12:16.4469484Z                   ^
2026-12-10T11:12:16.4471168Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:306: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:16.4472606Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:12:16.4473161Z                    ^
2026-12-10T11:12:16.4612845Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:137: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.4641939Z         supportedProps.put(Constants.SAX_FEATURE_PREFIX + Constants.STRING_INTERNING_FEATURE , new Boolean(true));
2026-12-10T11:12:16.4671630Z                                                                                                ^
2026-12-10T11:12:16.4702604Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:139: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.4732014Z         supportedProps.put(Constants.XERCES_FEATURE_PREFIX + Constants.ALLOW_JAVA_ENCODINGS_FEATURE,  new Boolean(true)) ;
2026-12-10T11:12:16.4761541Z                                                                                                       ^
2026-12-10T11:12:16.4792465Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:142: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.4821667Z         supportedProps.put(Constants.READER_IN_DEFINED_STATE, new Boolean(true));
2026-12-10T11:12:16.4851492Z                                                               ^
2026-12-10T11:12:16.4882506Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:143: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.4911672Z         supportedProps.put(Constants.REUSE_INSTANCE, new Boolean(true));
2026-12-10T11:12:16.4941496Z                                                      ^
2026-12-10T11:12:16.4954184Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:144: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:12:16.4981756Z         supportedProps.put(Constants.ZEPHYR_PROPERTY_PREFIX + Constants.STAX_REPORT_CDATA_EVENT , new Boolean(false));
2026-12-10T11:12:16.4982543Z                                                                                                   ^
2026-12-10T11:12:17.4621300Z 
2026-12-10T11:12:17.4651834Z > Task :core:actions:preBuild UP-TO-DATE
2026-12-10T11:12:17.4681578Z > Task :core:actions:preDebugBuild UP-TO-DATE
2026-12-10T11:12:17.5641969Z > Task :core:actions:mergeDebugJniLibFolders
2026-12-10T11:12:17.5642548Z > Task :core:actions:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:12:17.5643056Z > Task :core:actions:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:12:17.5643497Z > Task :utilities:build-info:generateBuildInfo
2026-12-10T11:12:17.5643957Z > Task :core:actions:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:12:17.6613238Z > Task :utilities:build-info:compileJava
2026-12-10T11:12:17.6682008Z > Task :utilities:framework-stubs:compileJava NO-SOURCE
2026-12-10T11:12:22.0620416Z > Task :logging:logger:compileJava
2026-12-10T11:12:22.0658673Z > Task :utilities:shared:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:25.3603797Z > Task :utilities:shared:processResources NO-SOURCE
2026-12-10T11:12:25.3631639Z > Task :editor:lexers:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:25.3651490Z > Task :editor:lexers:compileKotlin NO-SOURCE
2026-12-10T11:12:25.4632709Z Note: Some input files use or override a deprecated API.
2026-12-10T11:12:25.4633123Z 
2026-12-10T11:12:25.4643069Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:12:25.4671603Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:12:25.4701923Z Note: Some input files additionally use or override a deprecated API that is marked for removal.
2026-12-10T11:12:25.4725864Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:12:25.4763577Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:12:25.4764061Z 100 warnings
2026-12-10T11:12:25.4796185Z only showing the first 100 warnings, of 102 total; use -Xmaxwarns if you would like to see more
2026-12-10T11:12:29.1621512Z 
2026-12-10T11:12:29.1648442Z > Task :editor:lexers:compileJava
2026-12-10T11:12:29.1731938Z > Task :editor:lexers:processResources NO-SOURCE
2026-12-10T11:12:29.1761781Z > Task :editor:lexers:classes
2026-12-10T11:12:29.5601919Z > Task :editor:lexers:jar
2026-12-10T11:12:29.5631597Z > Task :logging:logger:processResources NO-SOURCE
2026-12-10T11:12:29.5698297Z > Task :logging:logger:classes
2026-12-10T11:12:29.5754410Z > Task :logging:logger:jar
2026-12-10T11:12:29.5781526Z > Task :utilities:build-info:processResources NO-SOURCE
2026-12-10T11:12:29.5870727Z > Task :utilities:build-info:classes
2026-12-10T11:12:29.5881106Z > Task :utilities:build-info:jar
2026-12-10T11:12:29.6652215Z > Task :event:eventbus:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:29.6701651Z > Task :event:eventbus:compileKotlin NO-SOURCE
2026-12-10T11:12:30.0632740Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses or overrides a deprecated API.
2026-12-10T11:12:30.0682568Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:12:30.0682980Z 
2026-12-10T11:12:30.0727580Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses unchecked or unsafe operations.
2026-12-10T11:12:30.0728722Z > Task :event:eventbus:compileJava
2026-12-10T11:12:30.0742639Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:12:30.0757384Z 
2026-12-10T11:12:30.0823351Z > Task :event:eventbus:processResources NO-SOURCE
2026-12-10T11:12:30.0852191Z > Task :event:eventbus:classes
2026-12-10T11:12:30.1596557Z > Task :event:eventbus:jar
2026-12-10T11:12:30.1621758Z > Task :core:actions:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:30.8644103Z > Task :build-deps:jaxp:processResources
2026-12-10T11:12:30.8671858Z > Task :build-deps:jaxp:classes
2026-12-10T11:12:31.8602566Z > Task :build-deps:jaxp:jar
2026-12-10T11:12:33.0604462Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.0605829Z 
2026-12-10T11:12:33.0611303Z import java.security.AccessController;
2026-12-10T11:12:33.0622513Z > Task :build-deps:java-compiler:compileJava
2026-12-10T11:12:33.0641260Z                     ^
2026-12-10T11:12:33.0641472Z 
2026-12-10T11:12:33.0641769Z > Task :build-deps:javapoet:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:33.0642348Z > Task :build-deps:javapoet:compileKotlin NO-SOURCE
2026-12-10T11:12:33.0660231Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jimage/BasicImageReader.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.0701412Z import java.security.AccessController;
2026-12-10T11:12:33.0701820Z                     ^
2026-12-10T11:12:33.0753057Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/JrtFileSystemProvider.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.0754595Z import java.security.AccessController;
2026-12-10T11:12:33.0755082Z                     ^
2026-12-10T11:12:33.0763348Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/SystemImage.java:34: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.0801489Z import java.security.AccessController;
2026-12-10T11:12:33.0816230Z                     ^
2026-12-10T11:12:33.0862008Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:93: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.0871398Z     private static final boolean isWindows = AccessController.doPrivileged(
2026-12-10T11:12:33.0882289Z                                              ^
2026-12-10T11:12:33.0907611Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:122: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.0931608Z         boolean writeable = AccessController.doPrivileged(
2026-12-10T11:12:33.0961652Z                             ^
2026-12-10T11:12:33.0982333Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:291: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.1002114Z             AccessController.doPrivileged((PrivilegedExceptionAction<Void>) () -> {
2026-12-10T11:12:33.1028607Z             ^
2026-12-10T11:12:33.1052679Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:326: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:33.1057393Z                     AccessController.doPrivileged(
2026-12-10T11:12:33.1101485Z                     ^
2026-12-10T11:12:33.1102574Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:12:33.1133778Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:12:33.1162354Z 8 warnings
2026-12-10T11:12:33.1622056Z > Task :utilities:shared:compileKotlin
2026-12-10T11:12:33.8602255Z > Task :build-deps:javapoet:compileJava
2026-12-10T11:12:33.8621947Z > Task :build-deps:javapoet:processResources NO-SOURCE
2026-12-10T11:12:33.8653214Z > Task :build-deps:javapoet:classes
2026-12-10T11:12:33.8701964Z > Task :build-deps:javapoet:jar
2026-12-10T11:12:33.8721876Z > Task :build-deps:layoutlib-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:33.9642174Z > Task :build-deps:layoutlib-api:compileKotlin NO-SOURCE
2026-12-10T11:12:34.4612338Z > Task :core:actions:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:12:34.5622447Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/shared/src/main/java/com/itsaky/androidide/utils/Cache.java uses or overrides a deprecated API.
2026-12-10T11:12:34.5623545Z > Task :build-deps:layoutlib-api:compileJava
2026-12-10T11:12:34.5624143Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:12:34.5632127Z > Task :build-deps:layoutlib-api:processResources NO-SOURCE
2026-12-10T11:12:34.5662126Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/shared/src/main/java/com/itsaky/androidide/utils/ServiceLoader.java uses unchecked or unsafe operations.
2026-12-10T11:12:34.5663254Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:12:34.5663742Z > Task :build-deps:layoutlib-api:classes
2026-12-10T11:12:34.5681400Z 
2026-12-10T11:12:34.5722992Z > Task :utilities:shared:compileJava
2026-12-10T11:12:34.5741220Z 
2026-12-10T11:12:34.5771691Z > Task :utilities:shared:classes
2026-12-10T11:12:34.5801955Z > Task :build-deps:layoutlib-api:jar
2026-12-10T11:12:34.5802477Z > Task :utilities:shared:jar
2026-12-10T11:12:34.6661900Z > Task :core:actions:generateDebugResValues
2026-12-10T11:12:34.6662460Z > Task :core:actions:generateDebugResources
2026-12-10T11:12:34.7621859Z > Task :core:actions:packageDebugResources
2026-12-10T11:12:34.7667122Z > Task :core:common:preBuild UP-TO-DATE
2026-12-10T11:12:34.7687880Z > Task :core:common:preDebugBuild UP-TO-DATE
2026-12-10T11:12:34.9632185Z > Task :build-deps:jdk-compiler:compileProperties
2026-12-10T11:12:34.9662024Z > Task :core:common:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:12:35.0612150Z > Task :core:common:generateDebugResValues
2026-12-10T11:12:35.0651744Z > Task :core:common:generateDebugResources
2026-12-10T11:12:35.6642318Z > Task :core:common:packageDebugResources
2026-12-10T11:12:35.6658158Z > Task :core:resources:preBuild UP-TO-DATE
2026-12-10T11:12:35.6731918Z > Task :core:resources:preDebugBuild UP-TO-DATE
2026-12-10T11:12:36.9604399Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:35: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:36.9605702Z 
2026-12-10T11:12:36.9631513Z import java.security.AccessControlContext;
2026-12-10T11:12:36.9632052Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:12:36.9672791Z                     ^
2026-12-10T11:12:36.9692406Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:36: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:36.9721507Z import java.security.AccessController;
2026-12-10T11:12:36.9761605Z                     ^
2026-12-10T11:12:39.0620093Z 
2026-12-10T11:12:39.0642307Z > Task :core:resources:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:12:39.0671866Z > Task :core:resources:generateDebugResValues
2026-12-10T11:12:39.1613271Z > Task :core:resources:generateDebugResources
2026-12-10T11:12:39.9597013Z > Task :core:resources:packageDebugResources
2026-12-10T11:12:40.2597199Z > Task :core:resources:dataBindingGenBaseClassesDebug
2026-12-10T11:12:40.2621668Z > Task :event:eventbus-android:preBuild UP-TO-DATE
2026-12-10T11:12:40.2622616Z > Task :event:eventbus-android:preDebugBuild UP-TO-DATE
2026-12-10T11:12:40.2645795Z > Task :event:eventbus-android:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:12:40.2671684Z > Task :event:eventbus-android:generateDebugResValues
2026-12-10T11:12:40.2701916Z > Task :event:eventbus-android:generateDebugResources
2026-12-10T11:12:40.3599045Z > Task :event:eventbus-android:packageDebugResources
2026-12-10T11:12:40.3622396Z > Task :event:eventbus-android:dataBindingGenBaseClassesDebug
2026-12-10T11:12:40.3647324Z > Task :event:eventbus-events:preBuild UP-TO-DATE
2026-12-10T11:12:40.3671695Z > Task :event:eventbus-events:preDebugBuild UP-TO-DATE
2026-12-10T11:12:40.3693088Z > Task :event:eventbus-events:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:12:40.3701569Z > Task :event:eventbus-events:generateDebugResValues
2026-12-10T11:12:40.3731669Z > Task :event:eventbus-events:generateDebugResources
2026-12-10T11:12:40.3761586Z > Task :event:eventbus-events:packageDebugResources
2026-12-10T11:12:40.4622376Z > Task :event:eventbus-events:dataBindingGenBaseClassesDebug
2026-12-10T11:12:40.4648981Z > Task :utilities:flashbar:preBuild UP-TO-DATE
2026-12-10T11:12:40.4671761Z > Task :utilities:flashbar:preDebugBuild UP-TO-DATE
2026-12-10T11:12:40.4702060Z > Task :utilities:flashbar:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:12:40.4702996Z > Task :utilities:flashbar:generateDebugResValues
2026-12-10T11:12:40.4731722Z > Task :utilities:flashbar:generateDebugResources
2026-12-10T11:12:40.4761661Z > Task :utilities:flashbar:packageDebugResources
2026-12-10T11:12:40.5606445Z > Task :utilities:flashbar:dataBindingGenBaseClassesDebug
2026-12-10T11:12:40.6602434Z > Task :core:common:dataBindingGenBaseClassesDebug
2026-12-10T11:12:40.7596472Z > Task :core:actions:dataBindingGenBaseClassesDebug
2026-12-10T11:12:40.7621993Z > Task :core:actions:generateDebugBuildConfig
2026-12-10T11:12:41.4632224Z > Task :core:actions:parseDebugLocalResources
2026-12-10T11:12:41.4661918Z > Task :core:common:parseDebugLocalResources
2026-12-10T11:12:41.5602147Z > Task :event:eventbus-android:parseDebugLocalResources
2026-12-10T11:12:41.5651794Z > Task :event:eventbus-events:parseDebugLocalResources
2026-12-10T11:12:41.5711732Z > Task :core:resources:parseDebugLocalResources
2026-12-10T11:12:41.6643855Z > Task :event:eventbus-android:generateDebugRFile
2026-12-10T11:12:41.7622213Z > Task :event:eventbus-events:generateDebugRFile
2026-12-10T11:12:41.8622044Z > Task :core:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:41.8622853Z > Task :core:common:generateDebugBuildConfig
2026-12-10T11:12:41.8651995Z > Task :core:resources:generateDebugBuildConfig
2026-12-10T11:12:41.8681775Z > Task :utilities:flashbar:parseDebugLocalResources
2026-12-10T11:12:41.8691955Z > Task :event:eventbus-android:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:41.8711696Z > Task :event:eventbus-android:generateDebugBuildConfig
2026-12-10T11:12:41.8739476Z > Task :event:eventbus-android:compileDebugKotlin NO-SOURCE
2026-12-10T11:12:41.9602574Z > Task :event:eventbus-android:javaPreCompileDebug
2026-12-10T11:12:41.9611704Z > Task :core:resources:javaPreCompileDebug
2026-12-10T11:12:42.0602491Z > Task :core:resources:generateDebugRFile
2026-12-10T11:12:43.3612936Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:145: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:43.3614240Z 
2026-12-10T11:12:43.3614817Z         final AccessControlContext acc;
2026-12-10T11:12:43.3641672Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:12:43.3642318Z               ^
2026-12-10T11:12:43.3672514Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:150: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:43.3696635Z                 AccessControlContext acc) {
2026-12-10T11:12:43.3701321Z                 ^
2026-12-10T11:12:43.3740649Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:161: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:12:43.3751556Z                 AccessControlContext acc) {
2026-12-10T11:12:43.3781498Z                 ^
2026-12-10T11:12:43.3812307Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:202: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:43.3841687Z                     result = AccessController.doPrivileged(pa, acc);
2026-12-10T11:12:43.3871491Z                              ^
2026-12-10T11:12:43.3873047Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:248: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:12:43.3898399Z                     p = AccessController.doPrivileged(pa, acc);
2026-12-10T11:12:43.3921723Z                         ^
2026-12-10T11:12:44.2602163Z Note: Some input files use or override a deprecated API.
2026-12-10T11:12:44.2632016Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:12:44.2651898Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:12:44.2671722Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:12:44.2692002Z 7 warnings
2026-12-10T11:12:44.9601430Z 
2026-12-10T11:12:44.9651758Z > Task :build-deps:javac:compileJava NO-SOURCE
2026-12-10T11:12:44.9681579Z > Task :build-deps:javac:processResources NO-SOURCE
2026-12-10T11:12:44.9682114Z > Task :build-deps:javac:classes UP-TO-DATE
2026-12-10T11:12:44.9682540Z > Task :build-deps:javac:jar
2026-12-10T11:12:45.0658346Z > Task :build-deps:jdk-compiler:processResources
2026-12-10T11:12:45.0694951Z > Task :build-deps:jdk-compiler:classes
2026-12-10T11:12:45.7622118Z > Task :build-deps:jdk-compiler:jar
2026-12-10T11:12:45.7671976Z > Task :build-deps:java-compiler:processResources NO-SOURCE
2026-12-10T11:12:45.7672764Z > Task :build-deps:java-compiler:classes
2026-12-10T11:12:45.8596204Z > Task :build-deps:java-compiler:jar
2026-12-10T11:12:45.8597159Z > Task :build-deps:google-java-format:preBuild UP-TO-DATE
2026-12-10T11:12:45.8621895Z > Task :build-deps:google-java-format:preDebugBuild UP-TO-DATE
2026-12-10T11:12:45.9602086Z > Task :build-deps:google-java-format:generateDebugResValues
2026-12-10T11:12:45.9631560Z > Task :build-deps:google-java-format:extractDebugSupportedLocales
2026-12-10T11:12:45.9661440Z > Task :build-deps:appintro:preBuild UP-TO-DATE
2026-12-10T11:12:45.9661933Z > Task :build-deps:appintro:preDebugBuild UP-TO-DATE
2026-12-10T11:12:45.9662368Z > Task :build-deps:appintro:generateDebugResValues
2026-12-10T11:12:45.9662819Z > Task :build-deps:appintro:extractDebugSupportedLocales
2026-12-10T11:12:45.9663311Z > Task :build-deps:google-java-format:generateDebugResources
2026-12-10T11:12:45.9663808Z > Task :event:eventbus-android:compileDebugJavaWithJavac
2026-12-10T11:12:46.0612373Z > Task :build-deps:google-java-format:packageDebugResources
2026-12-10T11:12:46.0641933Z > Task :build-deps:appintro:generateDebugResources
2026-12-10T11:12:46.2632215Z > Task :build-deps:appintro:packageDebugResources
2026-12-10T11:12:46.9599111Z > Task :utilities:flashbar:generateDebugRFile
2026-12-10T11:12:47.0602176Z > Task :build-deps:google-java-format:writeDebugAarMetadata
2026-12-10T11:12:48.3602052Z > Task :build-deps:google-java-format:extractDeepLinksDebug
2026-12-10T11:12:48.4602817Z > Task :build-deps:appintro:extractDeepLinksDebug
2026-12-10T11:12:50.8597221Z > Task :build-deps:appintro:writeDebugAarMetadata
2026-12-10T11:12:50.8612426Z > Task :build-deps:google-java-format:processDebugManifest
2026-12-10T11:12:50.9596517Z > Task :build-deps:appintro:processDebugManifest
2026-12-10T11:12:51.0596354Z > Task :core:resources:compileDebugJavaWithJavac
2026-12-10T11:12:51.1622448Z > Task :build-deps:google-java-format:parseDebugLocalResources
2026-12-10T11:12:51.1666912Z > Task :build-deps:appintro:parseDebugLocalResources
2026-12-10T11:12:51.3642168Z > Task :build-deps:google-java-format:generateDebugRFile
2026-12-10T11:12:51.4603289Z > Task :build-deps:appintro:generateDebugRFile
2026-12-10T11:12:51.4603964Z > Task :core:common:generateDebugRFile
2026-12-10T11:12:51.5601992Z > Task :core:resources:bundleLibCompileToJarDebug
2026-12-10T11:12:51.7632261Z > Task :event:eventbus-android:bundleLibCompileToJarDebug
2026-12-10T11:12:51.7702108Z > Task :event:eventbus-events:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:51.7731918Z > Task :event:eventbus-events:generateDebugBuildConfig
2026-12-10T11:12:51.7761690Z > Task :core:actions:generateDebugRFile
2026-12-10T11:12:52.2612321Z > Task :build-deps:google-java-format:compileDebugLibraryResources
2026-12-10T11:12:52.7612058Z > Task :build-deps:jdt:compileJava
2026-12-10T11:12:52.7622638Z > Task :build-deps:jdt:processResources NO-SOURCE
2026-12-10T11:12:52.7650477Z > Task :build-deps:jdt:classes
2026-12-10T11:12:52.7679380Z > Task :build-deps:jdt:jar
2026-12-10T11:12:52.7681517Z > Task :build-deps:appintro:compileDebugLibraryResources
2026-12-10T11:12:53.3632874Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/fuzzysearch/src/main/java/com/itsaky/androidide/fuzzysearch/algorithms/Utils.java uses unchecked or unsafe operations.
2026-12-10T11:12:53.3633897Z 
2026-12-10T11:12:53.3652298Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:12:53.3661498Z > Task :build-deps:fuzzysearch:compileJava
2026-12-10T11:12:53.3741387Z 
2026-12-10T11:12:53.3751905Z > Task :build-deps:fuzzysearch:processResources NO-SOURCE
2026-12-10T11:12:53.3771832Z > Task :build-deps:fuzzysearch:classes
2026-12-10T11:12:53.4642208Z > Task :build-deps:fuzzysearch:jar
2026-12-10T11:12:53.4661690Z > Task :build-deps:jdk-jdeps:compileProperties
2026-12-10T11:12:54.1599796Z > Task :event:eventbus-events:compileDebugKotlin
2026-12-10T11:12:54.1611713Z > Task :utilities:flashbar:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:12:54.1639939Z > Task :utilities:flashbar:generateDebugBuildConfig
2026-12-10T11:12:54.5612131Z > Task :event:eventbus-events:javaPreCompileDebug
2026-12-10T11:12:57.0640131Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus-events/src/main/java/com/itsaky/androidide/eventbus/events/Event.java uses unchecked or unsafe operations.
2026-12-10T11:12:57.0646601Z 
2026-12-10T11:12:57.0661943Z > Task :event:eventbus-events:compileDebugJavaWithJavac
2026-12-10T11:12:57.0691552Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:12:57.1621578Z 
2026-12-10T11:12:57.1662002Z > Task :build-deps:jdk-jdeps:compileJava
2026-12-10T11:12:57.1691659Z > Task :build-deps:jdk-jdeps:processResources
2026-12-10T11:12:57.1761957Z > Task :build-deps:jdk-jdeps:classes
2026-12-10T11:12:57.4605614Z > Task :build-deps:jdk-jdeps:jar
2026-12-10T11:12:57.7622036Z > Task :event:eventbus-events:bundleLibCompileToJarDebug
2026-12-10T11:12:57.8632048Z > Task :utilities:flashbar:javaPreCompileDebug
2026-12-10T11:12:58.2601900Z > Task :core:common:javaPreCompileDebug
2026-12-10T11:12:58.2661747Z > Task :core:actions:extractDeepLinksForAarDebug
2026-12-10T11:12:58.2712605Z > Task :build-deps:google-java-format:javaPreCompileDebug
2026-12-10T11:12:58.7652019Z > Task :core:actions:javaPreCompileDebug
2026-12-10T11:13:04.2602519Z > Task :core:actions:mergeDebugShaders
2026-12-10T11:13:04.2611605Z > Task :core:actions:compileDebugShaders NO-SOURCE
2026-12-10T11:13:04.2677349Z > Task :core:actions:generateDebugAssets UP-TO-DATE
2026-12-10T11:13:04.2681535Z > Task :core:actions:packageDebugAssets
2026-12-10T11:13:04.2701450Z > Task :core:actions:prepareDebugArtProfile
2026-12-10T11:13:04.5612087Z > Task :core:actions:prepareLintJarForPublish
2026-12-10T11:13:04.5661699Z > Task :core:actions:processDebugManifest
2026-12-10T11:13:04.5751903Z > Task :core:app:preBuild UP-TO-DATE
2026-12-10T11:13:04.5782093Z > Task :core:app:preDebugBuild UP-TO-DATE
2026-12-10T11:13:04.5872010Z > Task :core:app:mergeDebugNativeDebugMetadata NO-SOURCE
2026-12-10T11:13:04.5932101Z > Task :tooling:api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:04.5981865Z > Task :tooling:builder-model-impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:04.7612344Z > Task :core:actions:writeDebugAarMetadata
2026-12-10T11:13:04.7621660Z > Task :tooling:events:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:05.3644240Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2337: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier
2026-12-10T11:13:05.3646612Z 
2026-12-10T11:13:05.3671868Z   abstract static class AnnotationOrModifier implements Comparable<AnnotationOrModifier> {
2026-12-10T11:13:05.3672676Z > Task :build-deps:google-java-format:compileDebugJavaWithJavac
2026-12-10T11:13:05.3721344Z                   ^
2026-12-10T11:13:05.3784511Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2393: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations
2026-12-10T11:13:05.3787651Z   abstract static class DeclarationModifiersAndTypeAnnotations {
2026-12-10T11:13:05.3831496Z                   ^
2026-12-10T11:13:06.9605203Z Note: Some input files use or override a deprecated API.
2026-12-10T11:13:06.9645370Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:13:06.9712187Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:13:06.9733606Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:13:06.9751518Z 2 warnings
2026-12-10T11:13:07.7622943Z 
2026-12-10T11:13:07.7641835Z > Task :utilities:flashbar:compileDebugKotlin
2026-12-10T11:13:07.7673341Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:91:19 'getRealSize(Point!): Unit' is deprecated. Deprecated in Java
2026-12-10T11:13:07.7752899Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:97:38 'getter for defaultDisplay: Display!' is deprecated. Deprecated in Java
2026-12-10T11:13:07.7842557Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:99:18 'getSize(Point!): Unit' is deprecated. Deprecated in Java
2026-12-10T11:13:08.1651558Z 
2026-12-10T11:13:08.1741945Z > Task :tooling:events:compileKotlin
2026-12-10T11:13:08.8632040Z > Task :utilities:flashbar:compileDebugJavaWithJavac
2026-12-10T11:13:08.8652242Z > Task :tooling:events:compileJava NO-SOURCE
2026-12-10T11:13:08.8681740Z > Task :tooling:model:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:08.8742358Z > Task :xml:dom:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:09.6626325Z > Task :utilities:flashbar:bundleLibCompileToJarDebug
2026-12-10T11:13:09.8596278Z > Task :tooling:builder-model-impl:compileKotlin
2026-12-10T11:13:10.9652379Z > Task :build-deps:appintro:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:11.5612626Z > Task :xml:dom:compileKotlin
2026-12-10T11:13:11.5642755Z > Task :tooling:builder-model-impl:compileJava NO-SOURCE
2026-12-10T11:13:11.6623525Z > Task :build-deps:google-java-format:bundleLibCompileToJarDebug
2026-12-10T11:13:14.1652039Z > Task :xml:dom:compileJava
2026-12-10T11:13:14.3622042Z > Task :tooling:impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:14.3682002Z > Task :tooling:impl:processResources NO-SOURCE
2026-12-10T11:13:14.3771997Z > Task :tooling:impl:deleteExistingJarFiles UP-TO-DATE
2026-12-10T11:13:14.3851943Z > Task :tooling:api:processResources NO-SOURCE
2026-12-10T11:13:14.3865799Z > Task :tooling:builder-model-impl:processResources NO-SOURCE
2026-12-10T11:13:14.3921973Z > Task :tooling:builder-model-impl:classes UP-TO-DATE
2026-12-10T11:13:14.4611889Z > Task :tooling:builder-model-impl:jar
2026-12-10T11:13:14.4671911Z > Task :tooling:events:processResources NO-SOURCE
2026-12-10T11:13:14.4701793Z > Task :tooling:events:classes UP-TO-DATE
2026-12-10T11:13:14.4731409Z > Task :tooling:events:jar
2026-12-10T11:13:14.4791747Z > Task :tooling:model:processResources NO-SOURCE
2026-12-10T11:13:14.4851818Z > Task :xml:dom:processResources NO-SOURCE
2026-12-10T11:13:14.4881649Z > Task :xml:dom:classes
2026-12-10T11:13:14.5601994Z > Task :xml:dom:jar
2026-12-10T11:13:14.6604644Z > Task :tooling:plugin-config:compileJava
2026-12-10T11:13:14.6664838Z > Task :tooling:plugin-config:processResources NO-SOURCE
2026-12-10T11:13:14.6741849Z > Task :tooling:plugin-config:classes
2026-12-10T11:13:14.6742353Z > Task :tooling:plugin-config:jar
2026-12-10T11:13:14.6742896Z > Task :utilities:lookup:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:16.5597323Z > Task :build-deps:appintro:javaPreCompileDebug
2026-12-10T11:13:16.7641835Z > Task :utilities:lookup:kaptGenerateStubsKotlin
2026-12-10T11:13:16.8599487Z 
2026-12-10T11:13:16.8662182Z > Task :tooling:model:compileKotlin
2026-12-10T11:13:16.8702648Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:120:7 'androidTestSourceProvider: DefaultSourceProvider?' is deprecated. Contained in deviceTestSourceProviders
2026-12-10T11:13:16.8732614Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:120:50 'androidTestSourceProvider: SourceProvider?' is deprecated. Contained in deviceTestSourceProviders
2026-12-10T11:13:16.8734986Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:123:7 'unitTestSourceProvider: DefaultSourceProvider?' is deprecated. Contained in hostTestSourceProviders
2026-12-10T11:13:16.8737525Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:123:47 'unitTestSourceProvider: SourceProvider?' is deprecated. Contained in hostTestSourceProviders
2026-12-10T11:13:17.8601476Z 
2026-12-10T11:13:17.8651993Z > Task :build-deps:google-java-format:mergeDebugShaders
2026-12-10T11:13:17.8712056Z > Task :build-deps:google-java-format:compileDebugShaders NO-SOURCE
2026-12-10T11:13:17.8772031Z > Task :build-deps:google-java-format:generateDebugAssets UP-TO-DATE
2026-12-10T11:13:19.0622428Z > Task :tooling:model:compileJava NO-SOURCE
2026-12-10T11:13:19.2597524Z > Task :build-deps:google-java-format:packageDebugAssets
2026-12-10T11:13:19.2640338Z > Task :build-deps:appintro:mergeDebugShaders
2026-12-10T11:13:19.2666607Z > Task :build-deps:appintro:compileDebugShaders NO-SOURCE
2026-12-10T11:13:19.2712162Z > Task :build-deps:appintro:generateDebugAssets UP-TO-DATE
2026-12-10T11:13:19.2751927Z > Task :utilities:lookup:kaptKotlin
2026-12-10T11:13:19.2792364Z > Task :tooling:model:classes UP-TO-DATE
2026-12-10T11:13:19.3596873Z > Task :tooling:model:jar
2026-12-10T11:13:19.3631891Z > Task :tooling:model:copyToTestDir NO-SOURCE
2026-12-10T11:13:19.4596244Z > Task :build-deps:appintro:packageDebugAssets
2026-12-10T11:13:19.4597219Z > Task :build-deps:google-java-format:processDebugJavaRes
2026-12-10T11:13:20.1602134Z > Task :utilities:lookup:compileKotlin
2026-12-10T11:13:20.3612221Z > Task :utilities:lookup:compileJava
2026-12-10T11:13:20.3631869Z > Task :utilities:lookup:processResources NO-SOURCE
2026-12-10T11:13:20.3679145Z > Task :utilities:lookup:classes
2026-12-10T11:13:20.3791972Z > Task :utilities:lookup:jar
2026-12-10T11:13:20.3852126Z > Task :core:app:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:21.7622262Z > Task :build-deps:google-java-format:bundleLibRuntimeToJarDebug
2026-12-10T11:13:21.7651788Z > Task :build-deps:google-java-format:mergeDebugJniLibFolders
2026-12-10T11:13:21.7681904Z > Task :build-deps:google-java-format:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:13:21.7741147Z 
2026-12-10T11:13:21.7771331Z > Task :core:common:compileDebugKotlin
2026-12-10T11:13:21.7822255Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/core/common/src/main/java/com/itsaky/androidide/tasks/TaskExecutor.kt:19:20 'ProgressDialog' is deprecated. Deprecated in Java
2026-12-10T11:13:21.8621578Z 
2026-12-10T11:13:21.8632227Z > Task :build-deps:google-java-format:copyDebugJniLibsProjectOnly
2026-12-10T11:13:22.3632427Z > Task :build-deps:appintro:mergeDebugJniLibFolders
2026-12-10T11:13:22.3651642Z > Task :build-deps:appintro:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:13:22.4618549Z > Task :build-deps:appintro:copyDebugJniLibsProjectOnly
2026-12-10T11:13:22.4651914Z > Task :core:app:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:22.5641964Z > Task :tooling:api:compileKotlin
2026-12-10T11:13:23.7596854Z > Task :build-deps:appintro:compileDebugKotlin
2026-12-10T11:13:23.7613449Z > Task :build-deps:appintro:compileDebugJavaWithJavac NO-SOURCE
2026-12-10T11:13:23.7624985Z > Task :build-deps:appintro:bundleLibCompileToJarDebug
2026-12-10T11:13:23.7641444Z > Task :build-deps:appintro:processDebugJavaRes
2026-12-10T11:13:23.7651730Z > Task :build-deps:appintro:bundleLibRuntimeToJarDebug
2026-12-10T11:13:24.1597987Z > Task :core:common:compileDebugJavaWithJavac
2026-12-10T11:13:24.1612164Z > Task :core:common:bundleLibCompileToJarDebug
2026-12-10T11:13:24.3596407Z > Task :tooling:api:compileJava
2026-12-10T11:13:25.1632210Z > Task :tooling:api:classes
2026-12-10T11:13:25.1661847Z > Task :tooling:api:jar
2026-12-10T11:13:25.1702904Z > Task :core:actions:extractDebugSupportedLocales
2026-12-10T11:13:25.1721961Z > Task :core:app:generateDebugResValues
2026-12-10T11:13:25.2623289Z > Task :core:app:extractDebugSupportedLocales
2026-12-10T11:13:25.2672901Z > Task :core:common:extractDebugSupportedLocales
2026-12-10T11:13:25.2697653Z > Task :core:indexing-api:preBuild UP-TO-DATE
2026-12-10T11:13:25.2731584Z > Task :core:indexing-api:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.2751587Z > Task :core:indexing-api:generateDebugResValues
2026-12-10T11:13:25.2754720Z > Task :core:indexing-api:extractDebugSupportedLocales
2026-12-10T11:13:25.2803841Z > Task :core:indexing-core:preBuild UP-TO-DATE
2026-12-10T11:13:25.2832492Z > Task :core:indexing-core:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.2862847Z > Task :core:indexing-core:generateDebugResValues
2026-12-10T11:13:25.3612021Z > Task :core:indexing-core:extractDebugSupportedLocales
2026-12-10T11:13:25.3632602Z > Task :core:lsp-api:preBuild UP-TO-DATE
2026-12-10T11:13:25.3651639Z > Task :core:lsp-api:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.3677406Z > Task :core:lsp-api:generateDebugResValues
2026-12-10T11:13:25.3691415Z > Task :core:lsp-api:extractDebugSupportedLocales
2026-12-10T11:13:25.3723934Z > Task :core:lsp-models:preBuild UP-TO-DATE
2026-12-10T11:13:25.3751383Z > Task :core:lsp-models:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.3771544Z > Task :core:lsp-models:generateDebugResValues
2026-12-10T11:13:25.3783118Z > Task :core:lsp-models:extractDebugSupportedLocales
2026-12-10T11:13:25.3811452Z > Task :core:projects:preBuild UP-TO-DATE
2026-12-10T11:13:25.3831700Z > Task :core:projects:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.3861455Z > Task :core:projects:generateDebugResValues
2026-12-10T11:13:25.4611947Z > Task :core:projects:extractDebugSupportedLocales
2026-12-10T11:13:25.4621417Z > Task :core:resources:extractDebugSupportedLocales
2026-12-10T11:13:25.4645253Z > Task :editor:api:preBuild UP-TO-DATE
2026-12-10T11:13:25.4672626Z > Task :editor:api:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.4701269Z > Task :editor:api:generateDebugResValues
2026-12-10T11:13:25.4706314Z > Task :editor:api:extractDebugSupportedLocales
2026-12-10T11:13:25.4741495Z > Task :editor:impl:preBuild UP-TO-DATE
2026-12-10T11:13:25.4761746Z > Task :editor:impl:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.4781736Z > Task :editor:impl:generateDebugResValues
2026-12-10T11:13:25.5603051Z > Task :editor:impl:extractDebugSupportedLocales
2026-12-10T11:13:25.5632726Z > Task :editor:treesitter:preBuild UP-TO-DATE
2026-12-10T11:13:25.5651463Z > Task :editor:treesitter:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.5681484Z > Task :editor:treesitter:generateDebugResValues
2026-12-10T11:13:25.5701619Z > Task :editor:treesitter:extractDebugSupportedLocales
2026-12-10T11:13:25.5723064Z > Task :event:eventbus-android:extractDebugSupportedLocales
2026-12-10T11:13:25.5742917Z > Task :event:eventbus-events:extractDebugSupportedLocales
2026-12-10T11:13:25.5771513Z > Task :java:javac-services:preBuild UP-TO-DATE
2026-12-10T11:13:25.5775023Z > Task :java:javac-services:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.5792247Z > Task :java:javac-services:generateDebugResValues
2026-12-10T11:13:25.5841345Z > Task :java:javac-services:extractDebugSupportedLocales
2026-12-10T11:13:25.5842379Z > Task :java:lsp:preBuild UP-TO-DATE
2026-12-10T11:13:25.5842806Z > Task :java:lsp:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.6614896Z > Task :java:lsp:generateDebugResValues
2026-12-10T11:13:25.6662204Z > Task :java:lsp:extractDebugSupportedLocales
2026-12-10T11:13:25.6662774Z > Task :logging:idestats:preBuild UP-TO-DATE
2026-12-10T11:13:25.6692667Z > Task :logging:idestats:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.6742926Z > Task :logging:idestats:generateDebugResValues
2026-12-10T11:13:25.6771643Z > Task :logging:idestats:extractDebugSupportedLocales
2026-12-10T11:13:25.6861960Z > Task :logging:logsender:preBuild UP-TO-DATE
2026-12-10T11:13:25.6922183Z > Task :logging:logsender:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.6982119Z > Task :logging:logsender:generateDebugResValues
2026-12-10T11:13:25.6982775Z > Task :logging:logsender:extractDebugSupportedLocales
2026-12-10T11:13:25.7042107Z > Task :termux:application:preBuild UP-TO-DATE
2026-12-10T11:13:25.7062642Z > Task :termux:application:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.7101721Z > Task :termux:application:generateDebugResValues
2026-12-10T11:13:25.7642333Z > Task :termux:application:extractDebugSupportedLocales
2026-12-10T11:13:25.7672012Z > Task :termux:emulator:preBuild UP-TO-DATE
2026-12-10T11:13:25.7688875Z > Task :termux:emulator:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.7711431Z > Task :termux:emulator:generateDebugResValues
2026-12-10T11:13:25.7741451Z > Task :termux:emulator:extractDebugSupportedLocales
2026-12-10T11:13:25.7772119Z > Task :termux:shared:preBuild UP-TO-DATE
2026-12-10T11:13:25.7803650Z > Task :termux:shared:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.7817174Z > Task :termux:shared:generateDebugResValues
2026-12-10T11:13:25.8604328Z > Task :termux:shared:extractDebugSupportedLocales
2026-12-10T11:13:25.8660402Z > Task :termux:view:preBuild UP-TO-DATE
2026-12-10T11:13:25.8691768Z > Task :termux:view:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.8728944Z > Task :termux:view:generateDebugResValues
2026-12-10T11:13:25.8781904Z > Task :termux:view:extractDebugSupportedLocales
2026-12-10T11:13:25.8821654Z > Task :utilities:flashbar:extractDebugSupportedLocales
2026-12-10T11:13:25.8912039Z > Task :utilities:preferences:preBuild UP-TO-DATE
2026-12-10T11:13:25.8942007Z > Task :utilities:preferences:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.9002125Z > Task :utilities:preferences:generateDebugResValues
2026-12-10T11:13:25.9011550Z > Task :utilities:preferences:extractDebugSupportedLocales
2026-12-10T11:13:25.9061892Z > Task :utilities:templates-api:preBuild UP-TO-DATE
2026-12-10T11:13:25.9091643Z > Task :utilities:templates-api:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.9123783Z > Task :utilities:templates-api:generateDebugResValues
2026-12-10T11:13:25.9131636Z > Task :utilities:templates-api:extractDebugSupportedLocales
2026-12-10T11:13:25.9132409Z > Task :utilities:templates-impl:preBuild UP-TO-DATE
2026-12-10T11:13:25.9133085Z > Task :utilities:templates-impl:preDebugBuild UP-TO-DATE
2026-12-10T11:13:25.9133827Z > Task :core:actions:kaptGenerateStubsDebugKotlin
2026-12-10T11:13:27.0596441Z > Task :tooling:impl:kaptGenerateStubsKotlin
2026-12-10T11:13:27.6612044Z > Task :core:actions:kaptDebugKotlin
2026-12-10T11:13:27.7604872Z > Task :utilities:templates-impl:generateDebugResValues
2026-12-10T11:13:27.8682325Z > Task :utilities:templates-impl:extractDebugSupportedLocales
2026-12-10T11:13:27.8691826Z > Task :utilities:treeview:preBuild UP-TO-DATE
2026-12-10T11:13:27.8771898Z > Task :utilities:treeview:preDebugBuild UP-TO-DATE
2026-12-10T11:13:27.8851894Z > Task :utilities:treeview:generateDebugResValues
2026-12-10T11:13:27.8932047Z > Task :utilities:treeview:extractDebugSupportedLocales
2026-12-10T11:13:27.8982173Z > Task :utilities:uidesigner:preBuild UP-TO-DATE
2026-12-10T11:13:27.9061980Z > Task :utilities:uidesigner:preDebugBuild UP-TO-DATE
2026-12-10T11:13:27.9142426Z > Task :utilities:uidesigner:generateDebugResValues
2026-12-10T11:13:27.9221948Z > Task :utilities:uidesigner:extractDebugSupportedLocales
2026-12-10T11:13:27.9302351Z > Task :utilities:xml-inflater:preBuild UP-TO-DATE
2026-12-10T11:13:27.9371790Z > Task :utilities:xml-inflater:preDebugBuild UP-TO-DATE
2026-12-10T11:13:27.9432019Z > Task :utilities:xml-inflater:generateDebugResValues
2026-12-10T11:13:27.9616445Z > Task :utilities:xml-inflater:extractDebugSupportedLocales
2026-12-10T11:13:27.9622734Z > Task :xml:aaptcompiler:preBuild UP-TO-DATE
2026-12-10T11:13:27.9661730Z > Task :xml:aaptcompiler:preDebugBuild UP-TO-DATE
2026-12-10T11:13:27.9712502Z > Task :xml:aaptcompiler:generateDebugResValues
2026-12-10T11:13:27.9775781Z > Task :xml:aaptcompiler:extractDebugSupportedLocales
2026-12-10T11:13:27.9792086Z > Task :xml:lsp:preBuild UP-TO-DATE
2026-12-10T11:13:27.9862391Z > Task :xml:lsp:preDebugBuild UP-TO-DATE
2026-12-10T11:13:27.9971922Z > Task :xml:lsp:generateDebugResValues
2026-12-10T11:13:28.0048533Z > Task :tooling:impl:kaptKotlin
2026-12-10T11:13:28.0131942Z > Task :xml:lsp:extractDebugSupportedLocales
2026-12-10T11:13:28.0134655Z > Task :xml:resources-api:preBuild UP-TO-DATE
2026-12-10T11:13:28.0135193Z > Task :xml:resources-api:preDebugBuild UP-TO-DATE
2026-12-10T11:13:28.0135705Z > Task :xml:resources-api:generateDebugResValues
2026-12-10T11:13:28.0602141Z > Task :xml:resources-api:extractDebugSupportedLocales
2026-12-10T11:13:28.0721906Z > Task :xml:utils:preBuild UP-TO-DATE
2026-12-10T11:13:28.0811824Z > Task :xml:utils:preDebugBuild UP-TO-DATE
2026-12-10T11:13:28.0841626Z > Task :xml:utils:generateDebugResValues
2026-12-10T11:13:28.0842171Z > Task :xml:utils:extractDebugSupportedLocales
2026-12-10T11:13:28.2622038Z > Task :core:app:generateDebugResources
2026-12-10T11:13:28.2651810Z > Task :core:app:generateDebugLocaleConfig
2026-12-10T11:13:28.2681875Z > Task :core:indexing-api:generateDebugResources
2026-12-10T11:13:28.3611903Z > Task :core:indexing-api:packageDebugResources
2026-12-10T11:13:28.3646423Z > Task :core:indexing-core:generateDebugResources
2026-12-10T11:13:28.3664238Z > Task :core:indexing-core:packageDebugResources
2026-12-10T11:13:28.3671765Z > Task :core:lsp-api:generateDebugResources
2026-12-10T11:13:28.4607809Z > Task :core:lsp-api:packageDebugResources
2026-12-10T11:13:28.4672485Z > Task :core:lsp-models:generateDebugResources
2026-12-10T11:13:28.5602249Z > Task :core:lsp-models:packageDebugResources
2026-12-10T11:13:28.5603345Z > Task :core:projects:generateDebugResources
2026-12-10T11:13:28.5621523Z > Task :core:projects:packageDebugResources
2026-12-10T11:13:28.5651418Z > Task :editor:api:generateDebugResources
2026-12-10T11:13:28.6602180Z > Task :editor:api:packageDebugResources
2026-12-10T11:13:28.6621639Z > Task :editor:impl:generateDebugResources
2026-12-10T11:13:28.8602057Z > Task :editor:impl:packageDebugResources
2026-12-10T11:13:28.8661828Z > Task :editor:treesitter:generateDebugResources
2026-12-10T11:13:28.8732022Z > Task :editor:treesitter:packageDebugResources
2026-12-10T11:13:28.8781778Z > Task :java:javac-services:generateDebugResources
2026-12-10T11:13:28.9596401Z > Task :java:javac-services:packageDebugResources
2026-12-10T11:13:28.9611677Z > Task :java:lsp:generateDebugResources
2026-12-10T11:13:29.0625812Z > Task :java:lsp:packageDebugResources
2026-12-10T11:13:29.0672489Z > Task :logging:idestats:generateDebugResources
2026-12-10T11:13:29.0712018Z > Task :logging:idestats:packageDebugResources
2026-12-10T11:13:29.1617539Z > Task :logging:logsender:generateDebugResources
2026-12-10T11:13:29.1684520Z > Task :logging:logsender:packageDebugResources
2026-12-10T11:13:29.1739258Z > Task :termux:application:generateDebugResources
2026-12-10T11:13:29.2603249Z > Task :termux:application:packageDebugResources
2026-12-10T11:13:29.3596456Z > Task :termux:emulator:generateDebugResources
2026-12-10T11:13:29.3621551Z > Task :termux:emulator:packageDebugResources
2026-12-10T11:13:29.3626059Z > Task :termux:shared:generateDebugResources
2026-12-10T11:13:29.5631967Z > Task :termux:shared:packageDebugResources
2026-12-10T11:13:29.5658033Z > Task :termux:view:generateDebugResources
2026-12-10T11:13:29.5681420Z > Task :termux:view:packageDebugResources
2026-12-10T11:13:29.5696489Z > Task :utilities:preferences:generateDebugResources
2026-12-10T11:13:29.6596498Z > Task :utilities:preferences:packageDebugResources
2026-12-10T11:13:29.6612008Z > Task :utilities:templates-api:generateDebugResources
2026-12-10T11:13:29.6641914Z > Task :utilities:templates-api:packageDebugResources
2026-12-10T11:13:29.6671699Z > Task :utilities:templates-impl:generateDebugResources
2026-12-10T11:13:29.7623580Z > Task :utilities:templates-impl:packageDebugResources
2026-12-10T11:13:29.7641631Z > Task :utilities:treeview:generateDebugResources
2026-12-10T11:13:29.7651591Z > Task :utilities:treeview:packageDebugResources
2026-12-10T11:13:29.7681607Z > Task :utilities:uidesigner:generateDebugResources
2026-12-10T11:13:29.9603175Z > Task :utilities:uidesigner:packageDebugResources
2026-12-10T11:13:29.9641959Z > Task :utilities:xml-inflater:generateDebugResources
2026-12-10T11:13:29.9676667Z > Task :utilities:xml-inflater:packageDebugResources
2026-12-10T11:13:29.9748176Z > Task :xml:aaptcompiler:generateDebugResources
2026-12-10T11:13:29.9775144Z > Task :xml:aaptcompiler:packageDebugResources
2026-12-10T11:13:29.9811804Z > Task :xml:lsp:generateDebugResources
2026-12-10T11:13:30.0599392Z > Task :core:actions:compileDebugKotlin
2026-12-10T11:13:30.0604302Z > Task :xml:lsp:packageDebugResources
2026-12-10T11:13:32.6611407Z 
2026-12-10T11:13:32.6661996Z > Task :tooling:impl:compileKotlin
2026-12-10T11:13:32.6712759Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/internal/ProjectImpl.kt:81:30 Elvis operator (?:) always returns the left operand of non-nullable type DefaultProjectSyncIssues
2026-12-10T11:13:32.6723077Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/util/LogbackStatusListener.kt:22:33 'StatusPrinter' is deprecated. Deprecated in Java
2026-12-10T11:13:32.6782787Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/util/LogbackStatusListener.kt:47:5 'StatusPrinter' is deprecated. Deprecated in Java
2026-12-10T11:13:34.6595784Z 
2026-12-10T11:13:34.6596791Z > Task :core:actions:extractDebugAnnotations
2026-12-10T11:13:34.9642197Z > Task :core:actions:compileDebugJavaWithJavac
2026-12-10T11:13:34.9691655Z > Task :core:actions:mergeDebugGeneratedProguardFiles
2026-12-10T11:13:34.9741580Z > Task :core:actions:mergeDebugConsumerProguardFiles
2026-12-10T11:13:34.9771464Z > Task :core:actions:processDebugJavaRes
2026-12-10T11:13:35.1602054Z > Task :core:actions:mergeDebugJavaResource
2026-12-10T11:13:35.6596921Z > Task :tooling:impl:compileJava
2026-12-10T11:13:35.6607951Z > Task :core:actions:syncDebugLibJars
2026-12-10T11:13:35.6609771Z > Task :core:actions:bundleDebugAar
2026-12-10T11:13:35.6610366Z > Task :core:actions:assembleDebug
2026-12-10T11:13:35.6611087Z > Task :tooling:impl:classes
2026-12-10T11:13:35.6611646Z > Task :tooling:impl:jar
2026-12-10T11:13:38.4598540Z > Task :tooling:impl:shadowJar
2026-12-10T11:13:38.5596901Z > Task :tooling:impl:copyJar
2026-12-10T11:13:38.5623004Z > Task :core:actions:bundleLibCompileToJarDebug
2026-12-10T11:13:38.5641808Z > Task :xml:resources-api:generateDebugResources
2026-12-10T11:13:38.5671495Z > Task :xml:resources-api:packageDebugResources
2026-12-10T11:13:38.5693594Z > Task :xml:utils:generateDebugResources
2026-12-10T11:13:38.5712715Z > Task :xml:utils:packageDebugResources
2026-12-10T11:13:40.3612170Z > Task :core:indexing-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.3651838Z > Task :core:projects:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.3681831Z > Task :java:javac-services:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.3711645Z > Task :xml:resources-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.3715064Z > Task :java:javac-services:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.3715602Z > Task :xml:resources-api:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.4617562Z > Task :xml:aaptcompiler:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.4652094Z > Task :xml:utils:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.4681895Z > Task :xml:aaptcompiler:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.4701927Z > Task :xml:utils:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.5602100Z > Task :core:projects:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.5619319Z > Task :core:indexing-api:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.5642036Z > Task :core:indexing-core:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.5661332Z > Task :core:lsp-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.5701836Z > Task :core:indexing-core:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.6602226Z > Task :core:lsp-models:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.6642064Z > Task :utilities:preferences:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.6671657Z > Task :core:lsp-models:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.6701572Z > Task :utilities:preferences:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.6721535Z > Task :core:lsp-api:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.6722358Z > Task :editor:api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.6723093Z > Task :editor:impl:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.7595926Z > Task :editor:api:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.7597286Z > Task :editor:treesitter:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.7599059Z > Task :java:lsp:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.7600763Z > Task :editor:treesitter:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.7601615Z > Task :java:lsp:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.7603260Z > Task :xml:lsp:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.7604904Z > Task :logging:idestats:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.8602857Z > Task :core:app:mergeDebugResources
2026-12-10T11:13:40.8611887Z > Task :xml:lsp:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.8643150Z > Task :editor:impl:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.8668874Z > Task :logging:idestats:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.9609936Z > Task :termux:application:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.9621591Z > Task :termux:emulator:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.9641549Z > Task :termux:shared:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.9660754Z > Task :termux:emulator:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.9662088Z > Task :termux:view:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.9663085Z > Task :utilities:templates-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:40.9663889Z > Task :termux:view:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.9664578Z > Task :termux:shared:dataBindingGenBaseClassesDebug
2026-12-10T11:13:40.9665337Z > Task :termux:application:dataBindingGenBaseClassesDebug
2026-12-10T11:13:41.0596295Z > Task :utilities:templates-api:dataBindingGenBaseClassesDebug
2026-12-10T11:13:41.0597868Z > Task :utilities:templates-impl:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:41.0598774Z > Task :utilities:templates-impl:dataBindingGenBaseClassesDebug
2026-12-10T11:13:41.2597832Z > Task :utilities:treeview:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:41.2601667Z > Task :utilities:uidesigner:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:41.2603513Z > Task :utilities:treeview:dataBindingGenBaseClassesDebug
2026-12-10T11:13:41.2605361Z > Task :utilities:xml-inflater:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:13:41.2606154Z > Task :core:app:generateDebugBuildConfig
2026-12-10T11:13:41.2607051Z > Task :utilities:xml-inflater:dataBindingGenBaseClassesDebug
2026-12-10T11:13:41.3601384Z > Task :utilities:uidesigner:dataBindingGenBaseClassesDebug
2026-12-10T11:13:41.4610667Z > Task :core:app:dataBindingGenBaseClassesDebug
2026-12-10T11:13:41.4639284Z > Task :core:app:generateSafeArgsDebug
2026-12-10T11:13:41.4715461Z > Task :annotation:annotations:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:41.4787442Z > Task :annotation:annotations:processResources NO-SOURCE
2026-12-10T11:13:41.4822359Z > Task :annotation:processors:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:41.4859257Z > Task :annotation:processors:processResources NO-SOURCE
2026-12-10T11:13:41.4878746Z > Task :core:actions:compileDebugLibraryResources
2026-12-10T11:13:41.4911637Z > Task :core:common:writeDebugAarMetadata
2026-12-10T11:13:41.4939363Z > Task :core:indexing-api:writeDebugAarMetadata
2026-12-10T11:13:41.4964254Z > Task :core:indexing-core:writeDebugAarMetadata
2026-12-10T11:13:41.4965045Z > Task :core:lsp-api:writeDebugAarMetadata
2026-12-10T11:13:41.5617157Z > Task :core:lsp-models:writeDebugAarMetadata
2026-12-10T11:13:41.5702576Z > Task :core:projects:writeDebugAarMetadata
2026-12-10T11:13:41.5713724Z > Task :core:resources:writeDebugAarMetadata
2026-12-10T11:13:41.5746531Z > Task :editor:api:writeDebugAarMetadata
2026-12-10T11:13:41.5771604Z > Task :editor:impl:writeDebugAarMetadata
2026-12-10T11:13:41.5831819Z > Task :editor:treesitter:writeDebugAarMetadata
2026-12-10T11:13:41.5891649Z > Task :event:eventbus-android:writeDebugAarMetadata
2026-12-10T11:13:41.5923362Z > Task :event:eventbus-events:writeDebugAarMetadata
2026-12-10T11:13:41.5978673Z > Task :java:javac-services:writeDebugAarMetadata
2026-12-10T11:13:41.5991938Z > Task :java:lsp:writeDebugAarMetadata
2026-12-10T11:13:41.6043525Z > Task :logging:idestats:writeDebugAarMetadata
2026-12-10T11:13:41.6091708Z > Task :logging:logsender:writeDebugAarMetadata
2026-12-10T11:13:41.6622214Z > Task :termux:application:writeDebugAarMetadata
2026-12-10T11:13:41.6663261Z > Task :termux:emulator:writeDebugAarMetadata
2026-12-10T11:13:41.6721307Z > Task :termux:shared:writeDebugAarMetadata
2026-12-10T11:13:41.6832117Z > Task :termux:view:writeDebugAarMetadata
2026-12-10T11:13:41.6881933Z > Task :utilities:flashbar:writeDebugAarMetadata
2026-12-10T11:13:41.6891488Z > Task :utilities:preferences:writeDebugAarMetadata
2026-12-10T11:13:41.6922942Z > Task :utilities:templates-api:writeDebugAarMetadata
2026-12-10T11:13:41.6973091Z > Task :utilities:templates-impl:writeDebugAarMetadata
2026-12-10T11:13:41.7041968Z > Task :utilities:treeview:writeDebugAarMetadata
2026-12-10T11:13:41.7054728Z > Task :utilities:uidesigner:writeDebugAarMetadata
2026-12-10T11:13:41.7622033Z > Task :utilities:xml-inflater:writeDebugAarMetadata
2026-12-10T11:13:41.7631420Z > Task :xml:aaptcompiler:writeDebugAarMetadata
2026-12-10T11:13:41.7651472Z > Task :xml:lsp:writeDebugAarMetadata
2026-12-10T11:13:41.7671866Z > Task :xml:resources-api:writeDebugAarMetadata
2026-12-10T11:13:41.7672503Z > Task :xml:utils:writeDebugAarMetadata
2026-12-10T11:13:41.9612081Z > Task :annotation:annotations:compileKotlin
2026-12-10T11:13:42.0602028Z > Task :annotation:annotations:compileJava NO-SOURCE
2026-12-10T11:13:42.0602628Z > Task :annotation:annotations:classes UP-TO-DATE
2026-12-10T11:13:42.0603075Z > Task :annotation:annotations:jar
2026-12-10T11:13:42.0603542Z > Task :core:app:checkDebugAarMetadata
2026-12-10T11:13:42.0603998Z > Task :annotation:processors:compileKotlin NO-SOURCE
2026-12-10T11:13:42.2596944Z > Task :annotation:processors:compileJava
2026-12-10T11:13:42.2597876Z > Task :annotation:processors:classes
2026-12-10T11:13:42.2598457Z > Task :annotation:processors:jar
2026-12-10T11:13:42.2599031Z > Task :core:app:mapDebugSourceSetPaths
2026-12-10T11:13:42.2599707Z > Task :core:app:createDebugCompatibleScreenManifests
2026-12-10T11:13:42.2600388Z > Task :core:actions:extractDeepLinksDebug
2026-12-10T11:13:42.2601130Z > Task :core:app:extractDeepLinksDebug
2026-12-10T11:13:42.2601982Z > Task :core:common:extractDeepLinksDebug
2026-12-10T11:13:42.2602593Z > Task :core:common:processDebugManifest
2026-12-10T11:13:42.2603221Z > Task :core:indexing-api:extractDeepLinksDebug
2026-12-10T11:13:42.2604101Z > Task :core:indexing-api:processDebugManifest
2026-12-10T11:13:42.2604743Z > Task :core:indexing-core:extractDeepLinksDebug
2026-12-10T11:13:42.2605361Z > Task :core:indexing-core:processDebugManifest
2026-12-10T11:13:42.2628387Z > Task :core:lsp-api:extractDeepLinksDebug
2026-12-10T11:13:42.2631402Z > Task :core:lsp-api:processDebugManifest
2026-12-10T11:13:42.2632183Z > Task :core:lsp-models:extractDeepLinksDebug
2026-12-10T11:13:42.2632800Z > Task :core:projects:extractDeepLinksDebug
2026-12-10T11:13:42.2633393Z > Task :core:lsp-models:processDebugManifest
2026-12-10T11:13:42.3614681Z > Task :core:resources:extractDeepLinksDebug
2026-12-10T11:13:42.3622844Z > Task :core:projects:processDebugManifest
2026-12-10T11:13:42.3627932Z > Task :core:resources:processDebugManifest
2026-12-10T11:13:42.3635043Z > Task :editor:api:extractDeepLinksDebug
2026-12-10T11:13:42.3635728Z > Task :editor:api:processDebugManifest
2026-12-10T11:13:42.3643074Z > Task :editor:impl:extractDeepLinksDebug
2026-12-10T11:13:42.3643964Z > Task :editor:treesitter:extractDeepLinksDebug
2026-12-10T11:13:42.3644663Z > Task :editor:impl:processDebugManifest
2026-12-10T11:13:42.3645436Z > Task :event:eventbus-android:extractDeepLinksDebug
2026-12-10T11:13:42.3646154Z > Task :editor:treesitter:processDebugManifest
2026-12-10T11:13:42.3648632Z > Task :event:eventbus-android:processDebugManifest
2026-12-10T11:13:42.3649356Z > Task :event:eventbus-events:extractDeepLinksDebug
2026-12-10T11:13:42.3651635Z > Task :java:javac-services:extractDeepLinksDebug
2026-12-10T11:13:42.3652358Z > Task :event:eventbus-events:processDebugManifest
2026-12-10T11:13:42.3653616Z > Task :java:javac-services:processDebugManifest
2026-12-10T11:13:42.3654340Z > Task :java:lsp:extractDeepLinksDebug
2026-12-10T11:13:42.3654956Z > Task :java:lsp:processDebugManifest
2026-12-10T11:13:42.3655567Z > Task :logging:idestats:extractDeepLinksDebug
2026-12-10T11:13:42.3656203Z > Task :logging:logsender:extractDeepLinksDebug
2026-12-10T11:13:42.3657982Z > Task :logging:idestats:processDebugManifest
2026-12-10T11:13:42.3662541Z > Task :termux:application:extractDeepLinksDebug
2026-12-10T11:13:42.3679135Z > Task :logging:logsender:processDebugManifest
2026-12-10T11:13:42.3679882Z > Task :termux:emulator:extractDeepLinksDebug
2026-12-10T11:13:42.4595860Z > Task :termux:emulator:processDebugManifest
2026-12-10T11:13:42.4598234Z > Task :termux:application:processDebugManifest
2026-12-10T11:13:42.4598976Z > Task :termux:shared:extractDeepLinksDebug
2026-12-10T11:13:42.4599595Z > Task :termux:view:extractDeepLinksDebug
2026-12-10T11:13:42.4600192Z > Task :termux:shared:processDebugManifest
2026-12-10T11:13:42.4600809Z > Task :utilities:flashbar:extractDeepLinksDebug
2026-12-10T11:13:42.4601637Z > Task :termux:view:processDebugManifest
2026-12-10T11:13:42.4602336Z > Task :utilities:preferences:extractDeepLinksDebug
2026-12-10T11:13:42.4603088Z > Task :utilities:flashbar:processDebugManifest
2026-12-10T11:13:42.4603869Z > Task :utilities:templates-api:extractDeepLinksDebug
2026-12-10T11:13:42.4604775Z > Task :utilities:preferences:processDebugManifest
2026-12-10T11:13:42.4605703Z > Task :utilities:templates-api:processDebugManifest
2026-12-10T11:13:42.4606482Z > Task :utilities:templates-impl:extractDeepLinksDebug
2026-12-10T11:13:42.4607335Z > Task :utilities:templates-impl:processDebugManifest
2026-12-10T11:13:42.4607982Z > Task :utilities:treeview:extractDeepLinksDebug
2026-12-10T11:13:42.4608610Z > Task :utilities:treeview:processDebugManifest
2026-12-10T11:13:42.4609247Z > Task :utilities:uidesigner:extractDeepLinksDebug
2026-12-10T11:13:42.4609918Z > Task :utilities:xml-inflater:extractDeepLinksDebug
2026-12-10T11:13:42.4616081Z > Task :utilities:uidesigner:processDebugManifest
2026-12-10T11:13:42.4616739Z > Task :xml:aaptcompiler:extractDeepLinksDebug
2026-12-10T11:13:42.4617361Z > Task :utilities:xml-inflater:processDebugManifest
2026-12-10T11:13:42.5598670Z > Task :xml:lsp:extractDeepLinksDebug
2026-12-10T11:13:42.5608982Z > Task :xml:aaptcompiler:processDebugManifest
2026-12-10T11:13:42.5609971Z > Task :xml:resources-api:extractDeepLinksDebug
2026-12-10T11:13:42.5610522Z > Task :xml:lsp:processDebugManifest
2026-12-10T11:13:42.5611180Z > Task :xml:utils:extractDeepLinksDebug
2026-12-10T11:13:42.5611672Z > Task :xml:resources-api:processDebugManifest
2026-12-10T11:13:42.5612159Z > Task :xml:utils:processDebugManifest
2026-12-10T11:13:42.5612668Z > Task :core:indexing-api:compileDebugLibraryResources
2026-12-10T11:13:42.5613232Z > Task :core:common:compileDebugLibraryResources
2026-12-10T11:13:42.8601868Z 
2026-12-10T11:13:42.8621977Z > Task :core:app:processDebugMainManifest
2026-12-10T11:13:42.8631165Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/core/app/src/main/AndroidManifest.xml:32:5-37 Warning:
2026-12-10T11:13:42.8633065Z 	android:extractNativeLibs should not be specified in this source AndroidManifest.xml file. See https://d.android.com/guide/topics/manifest/application-element#extractNativeLibs for more information.
2026-12-10T11:13:42.8636701Z The AGP Upgrade Assistant can remove the attribute from the AndroidManifest.xml file and update the build file accordingly. See https://d.android.com/studio/build/agp-upgrade-assistant for more information.
2026-12-10T11:13:42.9601424Z 
2026-12-10T11:13:42.9631967Z > Task :core:app:processDebugManifest
2026-12-10T11:13:42.9661726Z > Task :core:app:processDebugManifestForPackage
2026-12-10T11:13:42.9680774Z > Task :core:indexing-api:parseDebugLocalResources
2026-12-10T11:13:42.9681537Z > Task :core:projects:parseDebugLocalResources
2026-12-10T11:13:42.9691611Z > Task :java:javac-services:parseDebugLocalResources
2026-12-10T11:13:42.9731616Z > Task :xml:resources-api:parseDebugLocalResources
2026-12-10T11:13:42.9741452Z > Task :xml:aaptcompiler:parseDebugLocalResources
2026-12-10T11:13:43.0612381Z > Task :xml:resources-api:generateDebugRFile
2026-12-10T11:13:43.0614294Z > Task :core:indexing-core:compileDebugLibraryResources
2026-12-10T11:13:43.0641843Z > Task :xml:utils:parseDebugLocalResources
2026-12-10T11:13:43.0671572Z > Task :core:indexing-core:parseDebugLocalResources
2026-12-10T11:13:43.0679549Z > Task :xml:aaptcompiler:generateDebugRFile
2026-12-10T11:13:43.0701597Z > Task :core:lsp-api:compileDebugLibraryResources
2026-12-10T11:13:43.0731549Z > Task :core:lsp-models:parseDebugLocalResources
2026-12-10T11:13:43.0752319Z > Task :core:lsp-api:parseDebugLocalResources
2026-12-10T11:13:43.0781406Z > Task :utilities:preferences:parseDebugLocalResources
2026-12-10T11:13:43.0781977Z > Task :java:javac-services:generateDebugRFile
2026-12-10T11:13:43.0811549Z > Task :core:lsp-models:compileDebugLibraryResources
2026-12-10T11:13:43.0841495Z > Task :core:projects:compileDebugLibraryResources
2026-12-10T11:13:43.1596523Z > Task :xml:utils:generateDebugRFile
2026-12-10T11:13:43.1621777Z > Task :utilities:preferences:generateDebugRFile
2026-12-10T11:13:43.1641608Z > Task :editor:api:compileDebugLibraryResources
2026-12-10T11:13:43.1661531Z > Task :core:lsp-models:generateDebugRFile
2026-12-10T11:13:43.2628964Z > Task :editor:api:parseDebugLocalResources
2026-12-10T11:13:43.2644308Z > Task :editor:impl:compileDebugLibraryResources
2026-12-10T11:13:43.2684601Z > Task :editor:impl:parseDebugLocalResources
2026-12-10T11:13:43.2709255Z > Task :editor:treesitter:parseDebugLocalResources
2026-12-10T11:13:43.2721789Z > Task :core:resources:compileDebugLibraryResources
2026-12-10T11:13:43.2766303Z > Task :xml:lsp:parseDebugLocalResources
2026-12-10T11:13:43.2791688Z > Task :editor:treesitter:compileDebugLibraryResources
2026-12-10T11:13:43.2828508Z > Task :java:lsp:parseDebugLocalResources
2026-12-10T11:13:43.2851593Z > Task :event:eventbus-android:compileDebugLibraryResources
2026-12-10T11:13:43.2861640Z > Task :event:eventbus-events:compileDebugLibraryResources
2026-12-10T11:13:43.2874134Z > Task :java:javac-services:compileDebugLibraryResources
2026-12-10T11:13:43.2874720Z > Task :core:projects:generateDebugRFile
2026-12-10T11:13:43.2875334Z > Task :java:lsp:compileDebugLibraryResources
2026-12-10T11:13:43.3662126Z > Task :logging:idestats:compileDebugLibraryResources
2026-12-10T11:13:43.3663236Z > Task :logging:idestats:parseDebugLocalResources
2026-12-10T11:13:43.3701749Z > Task :logging:logsender:compileDebugLibraryResources
2026-12-10T11:13:43.3711448Z > Task :core:indexing-api:generateDebugRFile
2026-12-10T11:13:43.3712119Z > Task :logging:logsender:parseDebugLocalResources
2026-12-10T11:13:43.3718272Z > Task :core:lsp-api:generateDebugRFile
2026-12-10T11:13:43.3718842Z > Task :logging:logsender:generateDebugRFile
2026-12-10T11:13:43.4596919Z > Task :core:indexing-core:generateDebugRFile
2026-12-10T11:13:43.4597631Z > Task :logging:idestats:generateDebugRFile
2026-12-10T11:13:43.4598347Z > Task :termux:application:compileDebugLibraryResources
2026-12-10T11:13:43.4599109Z > Task :termux:application:parseDebugLocalResources
2026-12-10T11:13:43.4599743Z > Task :termux:emulator:parseDebugLocalResources
2026-12-10T11:13:43.4600317Z > Task :editor:api:generateDebugRFile
2026-12-10T11:13:43.4601386Z > Task :termux:shared:parseDebugLocalResources
2026-12-10T11:13:43.5602553Z > Task :termux:emulator:generateDebugRFile
2026-12-10T11:13:43.5619733Z > Task :xml:lsp:generateDebugRFile
2026-12-10T11:13:43.5641601Z > Task :termux:view:parseDebugLocalResources
2026-12-10T11:13:43.5671650Z > Task :termux:emulator:compileDebugLibraryResources
2026-12-10T11:13:43.5701496Z > Task :termux:shared:compileDebugLibraryResources
2026-12-10T11:13:43.5702216Z > Task :termux:view:compileDebugLibraryResources
2026-12-10T11:13:43.5731637Z > Task :utilities:flashbar:compileDebugLibraryResources
2026-12-10T11:13:43.5761538Z > Task :termux:view:generateDebugRFile
2026-12-10T11:13:43.5773365Z > Task :editor:treesitter:generateDebugRFile
2026-12-10T11:13:43.5791484Z > Task :java:lsp:generateDebugRFile
2026-12-10T11:13:43.5821737Z > Task :utilities:preferences:compileDebugLibraryResources
2026-12-10T11:13:43.6621859Z > Task :utilities:templates-api:compileDebugLibraryResources
2026-12-10T11:13:43.6631521Z > Task :utilities:templates-api:parseDebugLocalResources
2026-12-10T11:13:43.6661421Z > Task :utilities:templates-impl:compileDebugLibraryResources
2026-12-10T11:13:43.6681507Z > Task :utilities:templates-impl:parseDebugLocalResources
2026-12-10T11:13:43.6691394Z > Task :termux:shared:generateDebugRFile
2026-12-10T11:13:43.7606209Z > Task :utilities:treeview:compileDebugLibraryResources
2026-12-10T11:13:43.7607182Z > Task :utilities:templates-api:generateDebugRFile
2026-12-10T11:13:43.7607907Z > Task :utilities:treeview:parseDebugLocalResources
2026-12-10T11:13:43.7608634Z > Task :editor:impl:generateDebugRFile
2026-12-10T11:13:43.8604010Z > Task :utilities:treeview:generateDebugRFile
2026-12-10T11:13:43.8607477Z > Task :utilities:uidesigner:compileDebugLibraryResources
2026-12-10T11:13:43.8608049Z > Task :utilities:xml-inflater:parseDebugLocalResources
2026-12-10T11:13:43.8608565Z > Task :utilities:uidesigner:parseDebugLocalResources
2026-12-10T11:13:43.8609102Z > Task :utilities:xml-inflater:compileDebugLibraryResources
2026-12-10T11:13:43.8609661Z > Task :termux:application:generateDebugRFile
2026-12-10T11:13:43.8610140Z > Task :utilities:templates-impl:generateDebugRFile
2026-12-10T11:13:43.8610641Z > Task :xml:aaptcompiler:compileDebugLibraryResources
2026-12-10T11:13:43.8611296Z > Task :xml:lsp:compileDebugLibraryResources
2026-12-10T11:13:43.8611779Z > Task :xml:resources-api:compileDebugLibraryResources
2026-12-10T11:13:43.8612372Z > Task :core:indexing-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:43.8612939Z > Task :xml:utils:compileDebugLibraryResources
2026-12-10T11:13:43.8613416Z > Task :core:indexing-api:generateDebugBuildConfig
2026-12-10T11:13:43.8613968Z > Task :core:projects:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:43.8614534Z > Task :utilities:xml-inflater:generateDebugRFile
2026-12-10T11:13:43.9623601Z > Task :core:projects:generateDebugBuildConfig
2026-12-10T11:13:43.9651943Z > Task :java:javac-services:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:43.9681608Z > Task :java:javac-services:generateDebugBuildConfig
2026-12-10T11:13:44.0596850Z > Task :utilities:uidesigner:generateDebugRFile
2026-12-10T11:13:45.7612257Z > Task :xml:resources-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:45.7621814Z > Task :java:javac-services:javaPreCompileDebug
2026-12-10T11:13:45.7643806Z > Task :xml:resources-api:generateDebugBuildConfig
2026-12-10T11:13:45.7651843Z > Task :xml:resources-api:extractDebugProto
2026-12-10T11:13:46.0631948Z > Task :xml:resources-api:extractIncludeDebugProto
2026-12-10T11:13:46.0691942Z > Task :xml:resources-api:extractProto
2026-12-10T11:13:46.4602127Z > Task :xml:resources-api:generateDebugProto
2026-12-10T11:13:47.2672262Z > Task :xml:resources-api:javaPreCompileDebug
2026-12-10T11:13:47.2672902Z > Task :xml:aaptcompiler:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:47.2742189Z > Task :xml:aaptcompiler:generateDebugBuildConfig
2026-12-10T11:13:47.2761493Z > Task :xml:aaptcompiler:javaPreCompileDebug
2026-12-10T11:13:47.2801702Z > Task :xml:utils:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:47.2861746Z > Task :xml:utils:generateDebugBuildConfig
2026-12-10T11:13:47.3612410Z > Task :xml:utils:javaPreCompileDebug
2026-12-10T11:13:47.3641775Z > Task :core:projects:javaPreCompileDebug
2026-12-10T11:13:47.3711896Z > Task :core:indexing-api:javaPreCompileDebug
2026-12-10T11:13:47.3771950Z > Task :core:indexing-core:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:47.3844091Z > Task :core:indexing-core:generateDebugBuildConfig
2026-12-10T11:13:47.4602048Z > Task :core:indexing-core:javaPreCompileDebug
2026-12-10T11:13:47.4611848Z > Task :core:lsp-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:47.4672123Z > Task :core:lsp-api:generateDebugBuildConfig
2026-12-10T11:13:47.4732039Z > Task :core:lsp-models:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:47.4741435Z > Task :core:lsp-models:generateDebugBuildConfig
2026-12-10T11:13:50.1631975Z > Task :java:javac-services:compileDebugKotlin
2026-12-10T11:13:50.2596345Z > Task :core:app:processDebugResources
2026-12-10T11:13:50.5622245Z > Task :core:lsp-models:compileDebugKotlin
2026-12-10T11:13:50.9622078Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:13:50.9622505Z 
2026-12-10T11:13:50.9651719Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:13:50.9711751Z > Task :java:javac-services:compileDebugJavaWithJavac
2026-12-10T11:13:51.0611475Z 
2026-12-10T11:13:51.0672264Z > Task :utilities:preferences:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.0732165Z > Task :java:javac-services:bundleLibCompileToJarDebug
2026-12-10T11:13:51.0791880Z > Task :core:lsp-models:javaPreCompileDebug
2026-12-10T11:13:51.0792525Z > Task :utilities:preferences:generateDebugBuildConfig
2026-12-10T11:13:51.3612174Z > Task :core:lsp-models:compileDebugJavaWithJavac
2026-12-10T11:13:51.4621938Z > Task :core:lsp-models:bundleLibCompileToJarDebug
2026-12-10T11:13:51.6614392Z > Task :utilities:preferences:javaPreCompileDebug
2026-12-10T11:13:51.6642266Z > Task :editor:api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.6682041Z > Task :core:lsp-api:javaPreCompileDebug
2026-12-10T11:13:51.6703010Z > Task :editor:api:generateDebugBuildConfig
2026-12-10T11:13:51.6731503Z > Task :editor:impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.6763169Z > Task :editor:api:javaPreCompileDebug
2026-12-10T11:13:51.6786161Z > Task :editor:impl:generateDebugBuildConfig
2026-12-10T11:13:51.6811930Z > Task :annotation:processors-ksp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.8632553Z > Task :annotation:processors-ksp:processResources NO-SOURCE
2026-12-10T11:13:51.8693152Z > Task :editor:treesitter:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.8741754Z > Task :editor:treesitter:generateDebugBuildConfig
2026-12-10T11:13:51.8801973Z > Task :editor:treesitter:javaPreCompileDebug
2026-12-10T11:13:51.8862212Z > Task :java:lsp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.8862858Z > Task :java:lsp:generateDebugBuildConfig
2026-12-10T11:13:51.8902233Z > Task :java:lsp:javaPreCompileDebug
2026-12-10T11:13:51.8951925Z > Task :xml:lsp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.8981953Z > Task :xml:lsp:generateDebugBuildConfig
2026-12-10T11:13:51.9011726Z > Task :xml:lsp:javaPreCompileDebug
2026-12-10T11:13:51.9041759Z > Task :logging:idestats:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:51.9051878Z > Task :logging:idestats:generateDebugBuildConfig
2026-12-10T11:13:51.9602262Z > Task :logging:idestats:javaPreCompileDebug
2026-12-10T11:13:52.5602240Z > Task :annotation:processors-ksp:kaptGenerateStubsKotlin
2026-12-10T11:13:52.7611945Z > Task :annotation:processors-ksp:kaptKotlin
2026-12-10T11:13:53.3652131Z > Task :logging:logsender:compileDebugAidl
2026-12-10T11:13:53.3691896Z > Task :logging:logsender:generateDebugBuildConfig
2026-12-10T11:13:53.3741996Z > Task :logging:logsender:javaPreCompileDebug
2026-12-10T11:13:53.5596039Z 
2026-12-10T11:13:53.5603266Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logsender/src/main/java/com/itsaky/androidide/logsender/LogSenderService.java uses or overrides a deprecated API.
2026-12-10T11:13:53.5604263Z > Task :logging:logsender:compileDebugJavaWithJavac
2026-12-10T11:13:53.5608993Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:13:53.5661746Z 
2026-12-10T11:13:53.5702137Z > Task :logging:logsender:bundleLibCompileToJarDebug
2026-12-10T11:13:53.5762206Z > Task :termux:application:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:53.5786360Z > Task :termux:application:generateDebugBuildConfig
2026-12-10T11:13:53.5801736Z > Task :termux:emulator:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:53.6632237Z > Task :termux:emulator:generateDebugBuildConfig
2026-12-10T11:13:53.6691922Z > Task :termux:emulator:compileDebugKotlin NO-SOURCE
2026-12-10T11:13:53.6702581Z > Task :termux:emulator:javaPreCompileDebug
2026-12-10T11:13:54.1642869Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/emulator/src/main/java/com/termux/terminal/TerminalSession.java uses or overrides a deprecated API.
2026-12-10T11:13:54.1643770Z 
2026-12-10T11:13:54.1681944Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:13:54.1682529Z > Task :termux:emulator:compileDebugJavaWithJavac
2026-12-10T11:13:54.1758274Z 
2026-12-10T11:13:54.1816656Z > Task :termux:emulator:bundleLibCompileToJarDebug
2026-12-10T11:13:54.1877656Z > Task :termux:shared:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:54.1911531Z > Task :termux:shared:generateDebugBuildConfig
2026-12-10T11:13:54.1912083Z > Task :termux:view:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:54.1912608Z > Task :termux:view:generateDebugBuildConfig
2026-12-10T11:13:54.1913053Z > Task :termux:view:compileDebugKotlin NO-SOURCE
2026-12-10T11:13:54.1913491Z > Task :termux:view:javaPreCompileDebug
2026-12-10T11:13:54.5612700Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/view/src/main/java/com/termux/view/TerminalView.java uses or overrides a deprecated API.
2026-12-10T11:13:54.5613652Z > Task :utilities:preferences:compileDebugKotlin
2026-12-10T11:13:54.5621375Z 
2026-12-10T11:13:54.5641545Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:13:54.5661386Z > Task :termux:view:compileDebugJavaWithJavac
2026-12-10T11:13:54.6647975Z 
2026-12-10T11:13:54.6651856Z > Task :annotation:processors-ksp:compileKotlin
2026-12-10T11:13:54.9621990Z > Task :utilities:preferences:compileDebugJavaWithJavac
2026-12-10T11:13:54.9651756Z > Task :annotation:processors-ksp:compileJava NO-SOURCE
2026-12-10T11:13:54.9681380Z > Task :annotation:processors-ksp:classes UP-TO-DATE
2026-12-10T11:13:54.9701625Z > Task :utilities:preferences:bundleLibCompileToJarDebug
2026-12-10T11:13:54.9741383Z > Task :annotation:processors-ksp:jar
2026-12-10T11:13:54.9771478Z > Task :editor:impl:javaPreCompileDebug
2026-12-10T11:13:55.3611497Z > Task :termux:view:bundleLibCompileToJarDebug
2026-12-10T11:13:55.3665523Z > Task :termux:shared:javaPreCompileDebug
2026-12-10T11:13:55.3691951Z > Task :termux:shared:compileDebugKotlin NO-SOURCE
2026-12-10T11:13:56.7596028Z > Task :logging:idestats:compileDebugKotlin
2026-12-10T11:13:57.4596677Z Note: Some input files use or override a deprecated API.
2026-12-10T11:13:57.4597088Z 
2026-12-10T11:13:57.4602191Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:13:57.4602734Z > Task :termux:shared:compileDebugJavaWithJavac
2026-12-10T11:13:58.3595416Z 
2026-12-10T11:13:58.3596882Z > Task :logging:idestats:compileDebugJavaWithJavac
2026-12-10T11:13:58.4596417Z > Task :logging:idestats:bundleLibCompileToJarDebug
2026-12-10T11:13:58.4622032Z > Task :utilities:templates-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:58.4651799Z > Task :termux:application:javaPreCompileDebug
2026-12-10T11:13:58.4662335Z > Task :utilities:templates-api:generateDebugBuildConfig
2026-12-10T11:13:58.4664257Z > Task :termux:shared:bundleLibCompileToJarDebug
2026-12-10T11:13:58.4700098Z > Task :utilities:templates-api:javaPreCompileDebug
2026-12-10T11:13:58.5596285Z > Task :utilities:templates-impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:58.6623576Z > Task :utilities:templates-impl:generateDebugBuildConfig
2026-12-10T11:13:58.6651609Z > Task :utilities:templates-impl:javaPreCompileDebug
2026-12-10T11:13:58.6652228Z > Task :utilities:treeview:generateDebugBuildConfig
2026-12-10T11:13:58.6681658Z > Task :utilities:uidesigner:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:58.6711443Z > Task :utilities:uidesigner:generateDebugBuildConfig
2026-12-10T11:13:58.6712153Z > Task :utilities:xml-inflater:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:13:58.6741420Z > Task :utilities:treeview:javaPreCompileDebug
2026-12-10T11:13:58.6771645Z > Task :utilities:xml-inflater:generateDebugBuildConfig
2026-12-10T11:14:00.6607379Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/treeview/src/main/java/com/unnamed/b/atv/model/TreeNode.java uses unchecked or unsafe operations.
2026-12-10T11:14:00.6608331Z 
2026-12-10T11:14:00.6609156Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:14:00.6631675Z > Task :utilities:treeview:compileDebugJavaWithJavac
2026-12-10T11:14:00.6645121Z 
2026-12-10T11:14:00.6661541Z > Task :termux:application:compileDebugKotlin
2026-12-10T11:14:00.6693367Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/application/src/main/java/com/itsaky/androidide/activities/TerminalActivity.kt:78:36 The corresponding parameter in the supertype 'TermuxActivity' is named 'outState'. This may cause problems when calling this function with named arguments.
2026-12-10T11:14:00.7601653Z 
2026-12-10T11:14:00.7614852Z > Task :utilities:treeview:bundleLibCompileToJarDebug
2026-12-10T11:14:00.7641777Z > Task :utilities:xml-inflater:javaPreCompileDebug
2026-12-10T11:14:00.7651836Z > Task :utilities:uidesigner:javaPreCompileDebug
2026-12-10T11:14:00.7652547Z > Task :core:app:javaPreCompileDebug
2026-12-10T11:14:01.2596538Z Note: Some input files use or override a deprecated API.
2026-12-10T11:14:01.2611637Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:14:01.2612006Z 
2026-12-10T11:14:01.2641613Z > Task :termux:application:compileDebugJavaWithJavac
2026-12-10T11:14:01.3611285Z 
2026-12-10T11:14:01.3641715Z > Task :termux:application:bundleLibCompileToJarDebug
2026-12-10T11:14:01.4598479Z > Task :core:app:addAndroidJarToAssets
2026-12-10T11:14:01.4642148Z > Task :core:app:mergeDebugShaders
2026-12-10T11:14:01.4681626Z > Task :core:app:compileDebugShaders NO-SOURCE
2026-12-10T11:14:01.5602081Z > Task :core:app:copyDebugToolingApiJar
2026-12-10T11:14:01.5621522Z > Task :core:app:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:01.5650675Z > Task :core:app:generateDebugInitScript
2026-12-10T11:14:02.2612305Z > Task :core:app:generateGradleWrapper
2026-12-10T11:14:02.2641911Z > Task :core:common:mergeDebugShaders
2026-12-10T11:14:02.2672031Z > Task :core:common:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.2715629Z > Task :core:common:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.2747983Z > Task :core:common:packageDebugAssets
2026-12-10T11:14:02.2781594Z > Task :core:indexing-api:mergeDebugShaders
2026-12-10T11:14:02.2801854Z > Task :core:indexing-api:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.2841852Z > Task :core:indexing-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.2861635Z > Task :core:indexing-api:packageDebugAssets
2026-12-10T11:14:02.2901710Z > Task :core:indexing-core:mergeDebugShaders
2026-12-10T11:14:02.2932263Z > Task :core:indexing-core:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.2951896Z > Task :core:indexing-core:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.2981615Z > Task :core:indexing-core:packageDebugAssets
2026-12-10T11:14:02.3011662Z > Task :core:lsp-api:mergeDebugShaders
2026-12-10T11:14:02.3031702Z > Task :core:lsp-api:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.3043546Z > Task :core:lsp-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.3063320Z > Task :core:lsp-api:packageDebugAssets
2026-12-10T11:14:02.3091351Z > Task :core:lsp-models:mergeDebugShaders
2026-12-10T11:14:02.3091890Z > Task :core:lsp-models:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.3092432Z > Task :core:lsp-models:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.3092925Z > Task :core:lsp-models:packageDebugAssets
2026-12-10T11:14:02.3602436Z > Task :core:projects:mergeDebugShaders
2026-12-10T11:14:02.3652210Z > Task :core:projects:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.3691970Z > Task :core:projects:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.3716921Z > Task :core:projects:packageDebugAssets
2026-12-10T11:14:02.3751972Z > Task :core:resources:mergeDebugShaders
2026-12-10T11:14:02.3772002Z > Task :core:resources:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.3791831Z > Task :core:resources:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.3802278Z > Task :core:resources:packageDebugAssets
2026-12-10T11:14:02.3841707Z > Task :editor:api:mergeDebugShaders
2026-12-10T11:14:02.3842416Z > Task :editor:api:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.3874558Z > Task :editor:api:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.3901478Z > Task :editor:api:packageDebugAssets
2026-12-10T11:14:02.3921625Z > Task :editor:impl:mergeDebugShaders
2026-12-10T11:14:02.3941380Z > Task :editor:impl:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.3945374Z > Task :editor:impl:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.3971479Z > Task :editor:impl:packageDebugAssets
2026-12-10T11:14:02.3997520Z > Task :editor:treesitter:mergeDebugShaders
2026-12-10T11:14:02.4011564Z > Task :editor:treesitter:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.4031724Z > Task :editor:treesitter:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.4061554Z > Task :editor:treesitter:packageDebugAssets
2026-12-10T11:14:02.4091478Z > Task :event:eventbus-android:mergeDebugShaders
2026-12-10T11:14:02.4101623Z > Task :event:eventbus-android:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.4111530Z > Task :event:eventbus-android:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.4612535Z > Task :event:eventbus-android:packageDebugAssets
2026-12-10T11:14:02.4631838Z > Task :event:eventbus-events:mergeDebugShaders
2026-12-10T11:14:02.4681609Z > Task :event:eventbus-events:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.4731454Z > Task :event:eventbus-events:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.4751377Z > Task :event:eventbus-events:packageDebugAssets
2026-12-10T11:14:02.4811735Z > Task :java:javac-services:mergeDebugShaders
2026-12-10T11:14:02.4812365Z > Task :java:javac-services:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.4831911Z > Task :java:javac-services:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.4887274Z > Task :java:javac-services:packageDebugAssets
2026-12-10T11:14:02.4901723Z > Task :java:lsp:mergeDebugShaders
2026-12-10T11:14:02.4932007Z > Task :java:lsp:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.4971591Z > Task :java:lsp:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.4991771Z > Task :java:lsp:packageDebugAssets
2026-12-10T11:14:02.5037091Z > Task :logging:idestats:mergeDebugShaders
2026-12-10T11:14:02.5051978Z > Task :logging:idestats:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.5052792Z > Task :logging:idestats:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.5081464Z > Task :logging:idestats:packageDebugAssets
2026-12-10T11:14:02.5111839Z > Task :logging:logsender:mergeDebugShaders
2026-12-10T11:14:02.5124356Z > Task :logging:logsender:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.5142042Z > Task :logging:logsender:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.5142670Z > Task :logging:logsender:packageDebugAssets
2026-12-10T11:14:02.5171479Z > Task :termux:application:mergeDebugShaders
2026-12-10T11:14:02.5201514Z > Task :termux:application:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.5222939Z > Task :termux:application:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.5231368Z > Task :termux:application:packageDebugAssets
2026-12-10T11:14:02.5251842Z > Task :termux:emulator:mergeDebugShaders
2026-12-10T11:14:02.5281501Z > Task :termux:emulator:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.5311443Z > Task :termux:emulator:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.5341423Z > Task :termux:emulator:packageDebugAssets
2026-12-10T11:14:02.5612067Z > Task :termux:shared:mergeDebugShaders
2026-12-10T11:14:02.5641753Z > Task :termux:shared:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.5642635Z > Task :termux:shared:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.5672169Z > Task :termux:shared:packageDebugAssets
2026-12-10T11:14:02.5701881Z > Task :termux:view:mergeDebugShaders
2026-12-10T11:14:02.5721780Z > Task :termux:view:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.5731609Z > Task :termux:view:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.5757341Z > Task :termux:view:packageDebugAssets
2026-12-10T11:14:02.5781486Z > Task :utilities:flashbar:mergeDebugShaders
2026-12-10T11:14:02.5813228Z > Task :utilities:flashbar:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.5841478Z > Task :utilities:flashbar:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.5851383Z > Task :utilities:flashbar:packageDebugAssets
2026-12-10T11:14:02.5891829Z > Task :utilities:preferences:mergeDebugShaders
2026-12-10T11:14:02.6606344Z > Task :utilities:preferences:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.6621920Z > Task :utilities:preferences:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.6662408Z > Task :utilities:preferences:packageDebugAssets
2026-12-10T11:14:02.6671800Z > Task :utilities:templates-api:mergeDebugShaders
2026-12-10T11:14:02.6691461Z > Task :utilities:templates-api:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.6721597Z > Task :utilities:templates-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.6741420Z > Task :utilities:templates-api:packageDebugAssets
2026-12-10T11:14:02.6761564Z > Task :utilities:templates-impl:mergeDebugShaders
2026-12-10T11:14:02.6791467Z > Task :utilities:templates-impl:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.6801629Z > Task :utilities:templates-impl:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.6821415Z > Task :utilities:templates-impl:packageDebugAssets
2026-12-10T11:14:02.6851626Z > Task :utilities:treeview:mergeDebugShaders
2026-12-10T11:14:02.6871348Z > Task :utilities:treeview:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.6902728Z > Task :utilities:treeview:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.6903434Z > Task :utilities:treeview:packageDebugAssets
2026-12-10T11:14:02.6904025Z > Task :utilities:uidesigner:mergeDebugShaders
2026-12-10T11:14:02.6904825Z > Task :utilities:uidesigner:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.6905645Z > Task :utilities:uidesigner:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.6906333Z > Task :utilities:uidesigner:packageDebugAssets
2026-12-10T11:14:02.6927237Z > Task :utilities:xml-inflater:mergeDebugShaders
2026-12-10T11:14:02.6937140Z > Task :utilities:xml-inflater:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.6938227Z > Task :utilities:xml-inflater:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.6938954Z > Task :utilities:xml-inflater:packageDebugAssets
2026-12-10T11:14:02.7612178Z > Task :xml:aaptcompiler:mergeDebugShaders
2026-12-10T11:14:02.7642056Z > Task :xml:aaptcompiler:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.7671754Z > Task :xml:aaptcompiler:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.7741956Z > Task :xml:aaptcompiler:packageDebugAssets
2026-12-10T11:14:02.7771669Z > Task :xml:lsp:mergeDebugShaders
2026-12-10T11:14:02.7801734Z > Task :xml:lsp:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.7831641Z > Task :xml:lsp:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.7861562Z > Task :xml:lsp:packageDebugAssets
2026-12-10T11:14:02.7888565Z > Task :xml:resources-api:mergeDebugShaders
2026-12-10T11:14:02.7894345Z > Task :xml:resources-api:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.7941748Z > Task :xml:resources-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.7942718Z > Task :xml:resources-api:packageDebugAssets
2026-12-10T11:14:02.7971477Z > Task :xml:utils:mergeDebugShaders
2026-12-10T11:14:02.8001507Z > Task :xml:utils:compileDebugShaders NO-SOURCE
2026-12-10T11:14:02.8031472Z > Task :xml:utils:generateDebugAssets UP-TO-DATE
2026-12-10T11:14:02.8050693Z > Task :xml:utils:packageDebugAssets
2026-12-10T11:14:02.9641821Z > Task :core:app:mergeDebugAssets
2026-12-10T11:14:03.6641851Z > Task :core:common:processDebugJavaRes
2026-12-10T11:14:03.7631894Z > Task :core:lsp-models:processDebugJavaRes
2026-12-10T11:14:03.7661637Z > Task :core:resources:processDebugJavaRes NO-SOURCE
2026-12-10T11:14:03.7662291Z > Task :event:eventbus-android:processDebugJavaRes NO-SOURCE
2026-12-10T11:14:03.7687080Z > Task :event:eventbus-events:processDebugJavaRes
2026-12-10T11:14:03.7711443Z > Task :java:javac-services:processDebugJavaRes
2026-12-10T11:14:03.7741495Z > Task :logging:idestats:processDebugJavaRes
2026-12-10T11:14:03.7771677Z > Task :logging:logsender:processDebugJavaRes NO-SOURCE
2026-12-10T11:14:03.8612136Z > Task :termux:application:processDebugJavaRes
2026-12-10T11:14:03.8641760Z > Task :termux:emulator:processDebugJavaRes NO-SOURCE
2026-12-10T11:14:03.8642316Z > Task :termux:shared:processDebugJavaRes NO-SOURCE
2026-12-10T11:14:03.8671686Z > Task :termux:view:processDebugJavaRes NO-SOURCE
2026-12-10T11:14:03.8701705Z > Task :utilities:flashbar:processDebugJavaRes
2026-12-10T11:14:03.8731528Z > Task :utilities:preferences:processDebugJavaRes
2026-12-10T11:14:03.9623235Z > Task :utilities:treeview:processDebugJavaRes NO-SOURCE
2026-12-10T11:14:04.6612486Z > Task :core:app:l8DexDesugarLibDebug
2026-12-10T11:14:04.6631487Z > Task :core:app:desugarDebugFileDependencies
2026-12-10T11:14:04.6661432Z > Task :core:app:mergeDebugStartupProfile
2026-12-10T11:14:04.6691305Z > Task :core:actions:bundleLibRuntimeToJarDebug
2026-12-10T11:14:04.7603637Z > Task :core:app:checkDebugDuplicateClasses
2026-12-10T11:14:04.7631548Z > Task :core:app:compressDebugAssets
2026-12-10T11:14:04.7661352Z > Task :core:common:bundleLibRuntimeToJarDebug
2026-12-10T11:14:16.4601979Z > Task :xml:resources-api:compileDebugKotlin
2026-12-10T11:14:30.2622910Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/ConfigDescription.kt:217:3 Unreachable code
2026-12-10T11:14:30.2628869Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/ResourceValues.kt:105:13 Unnecessary safe call on a non-null receiver of type ResourceName
2026-12-10T11:14:30.2631921Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/StringPool.kt:197:54 Parameter 'logger' is never used
2026-12-10T11:14:30.2633742Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/StringPool.kt:352:39 'toShort(): Short' is deprecated. Conversion of Char to Number is deprecated. Use Char.code property instead.
2026-12-10T11:14:34.7601502Z 
2026-12-10T11:14:34.7652438Z > Task :core:app:mergeExtDexDebug
2026-12-10T11:14:50.0599306Z 
2026-12-10T11:14:50.0627792Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19158: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:14:50.0641121Z     private void setDimensionValueDeprecated(float value) {
2026-12-10T11:14:50.0671564Z                  ^
2026-12-10T11:14:50.0672013Z > Task :xml:resources-api:compileDebugJavaWithJavac
2026-12-10T11:14:50.0673324Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19167: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:14:50.0674379Z 
2026-12-10T11:14:50.0751731Z     private void clearDimensionValueDeprecated() {
2026-12-10T11:14:50.0752306Z > Task :xml:resources-api:processDebugJavaRes
2026-12-10T11:14:50.0753516Z                  ^
2026-12-10T11:14:50.0753927Z > Task :xml:resources-api:bundleLibCompileToJarDebug
2026-12-10T11:14:50.0801745Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19204: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:14:50.0803005Z > Task :core:resources:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.0843264Z     private void setFractionValueDeprecated(float value) {
2026-12-10T11:14:50.0843841Z > Task :core:lsp-models:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.0881950Z                  ^
2026-12-10T11:14:50.0932707Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19213: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:14:50.0972297Z     private void clearFractionValueDeprecated() {
2026-12-10T11:14:50.0981093Z                  ^
2026-12-10T11:14:50.1006940Z 4 warnings
2026-12-10T11:14:50.2664353Z > Task :event:eventbus-android:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.2754558Z > Task :event:eventbus-events:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.2821719Z > Task :java:javac-services:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.2856213Z > Task :utilities:flashbar:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.3662800Z > Task :utilities:preferences:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.3681680Z > Task :xml:resources-api:bundleLibRuntimeToJarDebug
2026-12-10T11:14:50.7682089Z > Task :logging:idestats:bundleLibRuntimeToJarDebug
2026-12-10T11:14:51.2612008Z > Task :termux:application:bundleLibRuntimeToJarDebug
2026-12-10T11:14:51.2626122Z > Task :termux:emulator:bundleLibRuntimeToJarDebug
2026-12-10T11:14:51.2701925Z > Task :termux:shared:bundleLibRuntimeToJarDebug
2026-12-10T11:14:51.2753793Z > Task :termux:view:bundleLibRuntimeToJarDebug
2026-12-10T11:14:54.3642105Z > Task :utilities:treeview:bundleLibRuntimeToJarDebug
2026-12-10T11:14:54.9631989Z > Task :logging:logsender:bundleLibRuntimeToJarDebug
2026-12-10T11:14:55.0652270Z > Task :core:actions:copyDebugJniLibsProjectOnly
2026-12-10T11:14:55.8601901Z > Task :core:app:setupAapt2
2026-12-10T11:14:55.8672461Z > Task :core:app:mergeDebugJniLibFolders
2026-12-10T11:14:55.9622236Z > Task :core:common:mergeDebugJniLibFolders
2026-12-10T11:14:55.9641849Z > Task :core:common:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:55.9722170Z > Task :core:common:copyDebugJniLibsProjectOnly
2026-12-10T11:14:55.9792364Z > Task :core:indexing-api:mergeDebugJniLibFolders
2026-12-10T11:14:55.9820379Z > Task :core:indexing-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:55.9861790Z > Task :core:indexing-api:copyDebugJniLibsProjectOnly
2026-12-10T11:14:55.9879551Z > Task :core:indexing-core:mergeDebugJniLibFolders
2026-12-10T11:14:55.9941939Z > Task :core:indexing-core:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:55.9971667Z > Task :core:indexing-core:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.0032322Z > Task :core:lsp-api:mergeDebugJniLibFolders
2026-12-10T11:14:56.0077040Z > Task :core:lsp-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.0098481Z > Task :core:lsp-api:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.0151783Z > Task :core:lsp-models:mergeDebugJniLibFolders
2026-12-10T11:14:56.0192016Z > Task :core:lsp-models:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.0211567Z > Task :core:lsp-models:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.0601959Z > Task :core:projects:mergeDebugJniLibFolders
2026-12-10T11:14:56.0631711Z > Task :core:projects:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.0661532Z > Task :core:projects:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.0662058Z > Task :core:resources:mergeDebugJniLibFolders
2026-12-10T11:14:56.0721725Z > Task :core:resources:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.0722320Z > Task :core:resources:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.0722778Z > Task :editor:api:mergeDebugJniLibFolders
2026-12-10T11:14:56.0723622Z > Task :editor:api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.0724115Z > Task :editor:api:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.0724578Z > Task :editor:impl:mergeDebugJniLibFolders
2026-12-10T11:14:56.0725039Z > Task :editor:impl:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.1621500Z > Task :editor:impl:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.1661647Z > Task :editor:treesitter:mergeDebugJniLibFolders
2026-12-10T11:14:56.1712080Z > Task :editor:treesitter:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.1751813Z > Task :editor:treesitter:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.1812448Z > Task :event:eventbus-android:mergeDebugJniLibFolders
2026-12-10T11:14:56.1831935Z > Task :event:eventbus-android:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.1871712Z > Task :event:eventbus-android:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.1912420Z > Task :event:eventbus-events:mergeDebugJniLibFolders
2026-12-10T11:14:56.1961891Z > Task :event:eventbus-events:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.1991786Z > Task :event:eventbus-events:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.2051894Z > Task :java:javac-services:mergeDebugJniLibFolders
2026-12-10T11:14:56.2110621Z > Task :java:javac-services:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.2651989Z > Task :java:javac-services:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.2671470Z > Task :java:lsp:mergeDebugJniLibFolders
2026-12-10T11:14:56.2701575Z > Task :java:lsp:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.2761901Z > Task :java:lsp:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.2813485Z > Task :logging:idestats:mergeDebugJniLibFolders
2026-12-10T11:14:56.2828808Z > Task :logging:idestats:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.2893394Z > Task :logging:idestats:copyDebugJniLibsProjectOnly
2026-12-10T11:14:56.2921586Z > Task :logging:logsender:mergeDebugJniLibFolders
2026-12-10T11:14:56.2971771Z > Task :logging:logsender:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:14:56.3011727Z > Task :logging:logsender:copyDebugJniLibsProjectOnly
2026-12-10T11:14:57.2632159Z > Task :termux:application:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:14:57.8672398Z > Task :termux:application:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:14:58.0602469Z > Task :termux:application:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:14:58.8662097Z > Task :termux:application:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:14:59.0613998Z > Task :termux:application:configureNdkBuildDebug[x86_64]
2026-12-10T11:14:59.9612187Z > Task :termux:application:buildNdkBuildDebug[x86_64]
2026-12-10T11:14:59.9670689Z > Task :termux:application:mergeDebugJniLibFolders
2026-12-10T11:15:00.5622559Z > Task :termux:emulator:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:15:00.5623698Z > Task :termux:application:mergeDebugNativeLibs
2026-12-10T11:15:00.8623412Z > Task :termux:emulator:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:15:01.1607846Z > Task :termux:application:copyDebugJniLibsProjectOnly
2026-12-10T11:15:01.1632163Z > Task :termux:emulator:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:15:01.4596283Z > Task :termux:emulator:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:15:01.5623036Z > Task :termux:emulator:configureNdkBuildDebug[x86_64]
2026-12-10T11:15:01.8641999Z > Task :termux:emulator:buildNdkBuildDebug[x86_64]
2026-12-10T11:15:01.8662089Z > Task :termux:emulator:mergeDebugJniLibFolders
2026-12-10T11:15:01.9596349Z > Task :termux:emulator:mergeDebugNativeLibs
2026-12-10T11:15:02.1632139Z > Task :termux:shared:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:15:02.1633062Z > Task :termux:emulator:copyDebugJniLibsProjectOnly
2026-12-10T11:15:02.3601584Z 
2026-12-10T11:15:02.3602322Z > Task :xml:aaptcompiler:compileDebugKotlin
2026-12-10T11:15:02.3603493Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/Pseudolocalizer.kt:112:17 Variable 'space' initializer is redundant
2026-12-10T11:15:02.3605087Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/ResourceTable.kt:602:27 Parameter 'name' is never used
2026-12-10T11:15:02.3607399Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:396:29 'getDimensionValueDeprecated(): Float' is deprecated. Deprecated in Java
2026-12-10T11:15:02.3609356Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:401:29 'getFractionValueDeprecated(): Float' is deprecated. Deprecated in Java
2026-12-10T11:15:02.3611461Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:610:3 Parameter 'valuePool' is never used
2026-12-10T11:15:02.3613377Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:611:3 Parameter 'config' is never used
2026-12-10T11:15:02.3615259Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:612:3 Parameter 'sourcePool' is never used
2026-12-10T11:15:02.3617132Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:613:3 Parameter 'logger' is never used
2026-12-10T11:15:02.3618928Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoSerialize.kt:208:3 Parameter 'logger' is never used
2026-12-10T11:15:02.8595457Z 
2026-12-10T11:15:02.8596969Z > Task :termux:shared:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:15:02.9603641Z > Task :xml:aaptcompiler:compileDebugJavaWithJavac
2026-12-10T11:15:02.9632239Z > Task :xml:aaptcompiler:processDebugJavaRes
2026-12-10T11:15:02.9652242Z > Task :xml:aaptcompiler:bundleLibCompileToJarDebug
2026-12-10T11:15:03.0602217Z > Task :xml:aaptcompiler:bundleLibRuntimeToJarDebug
2026-12-10T11:15:03.1632313Z > Task :termux:shared:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:15:04.8602284Z > Task :termux:shared:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:15:05.0596217Z > Task :termux:shared:configureNdkBuildDebug[x86_64]
2026-12-10T11:15:05.0597143Z > Task :xml:utils:kaptGenerateStubsDebugKotlin
2026-12-10T11:15:05.7612256Z > Task :termux:shared:buildNdkBuildDebug[x86_64]
2026-12-10T11:15:06.0596760Z > Task :termux:shared:mergeDebugJniLibFolders
2026-12-10T11:15:06.0622296Z > Task :termux:view:mergeDebugJniLibFolders
2026-12-10T11:15:06.0631908Z > Task :termux:view:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.0651827Z > Task :termux:view:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.0702298Z > Task :utilities:flashbar:mergeDebugJniLibFolders
2026-12-10T11:15:06.0741885Z > Task :utilities:flashbar:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1612175Z > Task :utilities:flashbar:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1624204Z > Task :termux:shared:mergeDebugNativeLibs
2026-12-10T11:15:06.1661915Z > Task :utilities:preferences:mergeDebugJniLibFolders
2026-12-10T11:15:06.1662678Z > Task :utilities:preferences:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1663456Z > Task :utilities:preferences:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1664048Z > Task :termux:shared:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1664592Z > Task :utilities:templates-api:mergeDebugJniLibFolders
2026-12-10T11:15:06.1665179Z > Task :utilities:templates-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1665757Z > Task :utilities:templates-api:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1666315Z > Task :utilities:templates-impl:mergeDebugJniLibFolders
2026-12-10T11:15:06.1666887Z > Task :utilities:templates-impl:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1667476Z > Task :utilities:templates-impl:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1667997Z > Task :utilities:treeview:mergeDebugJniLibFolders
2026-12-10T11:15:06.1669265Z > Task :utilities:treeview:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1669787Z > Task :utilities:treeview:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1670307Z > Task :utilities:uidesigner:mergeDebugJniLibFolders
2026-12-10T11:15:06.1670809Z > Task :utilities:uidesigner:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1671587Z > Task :utilities:uidesigner:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1672086Z > Task :utilities:xml-inflater:mergeDebugJniLibFolders
2026-12-10T11:15:06.1672607Z > Task :utilities:xml-inflater:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1673133Z > Task :utilities:xml-inflater:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1673639Z > Task :xml:aaptcompiler:mergeDebugJniLibFolders
2026-12-10T11:15:06.1674125Z > Task :xml:aaptcompiler:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1674616Z > Task :xml:aaptcompiler:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.1675063Z > Task :xml:lsp:mergeDebugJniLibFolders
2026-12-10T11:15:06.1675494Z > Task :xml:lsp:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.1675931Z > Task :xml:lsp:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.2619199Z > Task :xml:resources-api:mergeDebugJniLibFolders
2026-12-10T11:15:06.2620360Z > Task :xml:resources-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.2643985Z > Task :xml:resources-api:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.2671476Z > Task :xml:utils:mergeDebugJniLibFolders
2026-12-10T11:15:06.2701459Z > Task :xml:utils:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:15:06.2721039Z > Task :xml:utils:copyDebugJniLibsProjectOnly
2026-12-10T11:15:06.2731328Z > Task :xml:utils:kaptDebugKotlin
2026-12-10T11:15:06.8596212Z > Task :core:app:validateSigningDebug FAILED
2026-12-10T11:15:06.9596860Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796901039133.json
2026-12-10T11:15:07.0595415Z 
2026-12-10T11:15:07.0608934Z FAILURE: Build failed with an exception.
2026-12-10T11:15:07.0609299Z 
2026-12-10T11:15:07.0609532Z 
2026-12-10T11:15:07.0609895Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T11:15:07.0610607Z * What went wrong:
2026-12-10T11:15:07.0610785Z 
2026-12-10T11:15:07.0611374Z Execution failed for task ':core:app:validateSigningDebug'.
2026-12-10T11:15:07.0612211Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T11:15:07.0613186Z > xmss_SHAKE128_512ph
2026-12-10T11:15:07.0613372Z 
2026-12-10T11:15:07.0613530Z 
2026-12-10T11:15:07.0614141Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T11:15:07.0615066Z * Try:
2026-12-10T11:15:07.0615324Z 900 actionable tasks: 900 executed
2026-12-10T11:15:07.0615909Z > Run with --info or --debug option to get more log output.
2026-12-10T11:15:07.0616438Z > Run with --scan to get full insights.
2026-12-10T11:15:07.0617394Z > Get more help at https://help.gradle.org.
2026-12-10T11:15:07.0617804Z 
2026-12-10T11:15:07.0618039Z * Exception is:
2026-12-10T11:15:07.0618753Z org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':core:app:validateSigningDebug'.
2026-12-10T11:15:07.0620057Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.lambda$executeIfValid$1(ExecuteActionsTaskExecuter.java:130)
2026-12-10T11:15:07.0621299Z 	at org.gradle.internal.Try$Failure.ifSuccessfulOrElse(Try.java:282)
2026-12-10T11:15:07.0622343Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:128)
2026-12-10T11:15:07.0623649Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:15:07.0624955Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:15:07.0626623Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:15:07.0627960Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:15:07.0629186Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:15:07.0630396Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:15:07.0631862Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:15:07.0633081Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:15:07.0634245Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:15:07.0635543Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:15:07.0637013Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:15:07.0638263Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:15:07.0639402Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0640474Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:15:07.0641740Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0642786Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:15:07.0643832Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:15:07.0644802Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:15:07.0645864Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:15:07.0647082Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:15:07.0648384Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:15:07.0649569Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:15:07.0650688Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:15:07.0652480Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:15:07.0653982Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:15:07.0654929Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:15:07.0655876Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:15:07.0656846Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:15:07.0657609Z Caused by: java.lang.NoSuchFieldError: xmss_SHAKE128_512ph
2026-12-10T11:15:07.0658461Z 	at org.bouncycastle.operator.DefaultSignatureAlgorithmIdentifierFinder.<clinit>(Unknown Source)
2026-12-10T11:15:07.0659344Z 	at org.bouncycastle.operator.jcajce.JcaContentSignerBuilder.build(Unknown Source)
2026-12-10T11:15:07.0660431Z 	at com.android.ide.common.signing.KeystoreHelper.generateKeyAndCertificate(KeystoreHelper.java:304)
2026-12-10T11:15:07.0661460Z 	at com.android.ide.common.signing.KeystoreHelper.createNewStore(KeystoreHelper.java:184)
2026-12-10T11:15:07.0662307Z 	at com.android.ide.common.signing.KeystoreHelper.createNewStore(KeystoreHelper.java:128)
2026-12-10T11:15:07.0663154Z 	at com.android.ide.common.signing.KeystoreHelper.createDebugStore(KeystoreHelper.java:102)
2026-12-10T11:15:07.0664197Z 	at com.android.build.gradle.internal.packaging.GradleKeystoreHelper.createDefaultDebugStore(GradleKeystoreHelper.kt:58)
2026-12-10T11:15:07.0665388Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask$createDefaultDebugKeystoreIfNeeded$1.accept(ValidateSigningTask.kt:124)
2026-12-10T11:15:07.0666605Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask$createDefaultDebugKeystoreIfNeeded$1.accept(ValidateSigningTask.kt:124)
2026-12-10T11:15:07.0667650Z 	at com.android.builder.utils.SynchronizedFile.lambda$createIfAbsent$0(SynchronizedFile.java:340)
2026-12-10T11:15:07.0668627Z 	at com.android.builder.utils.SynchronizedFile.doActionWithMultiProcessLocking(SynchronizedFile.java:273)
2026-12-10T11:15:07.0669518Z 	at com.android.builder.utils.SynchronizedFile.write(SynchronizedFile.java:253)
2026-12-10T11:15:07.0670301Z 	at com.android.builder.utils.SynchronizedFile.createIfAbsent(SynchronizedFile.java:334)
2026-12-10T11:15:07.0671460Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask.createDefaultDebugKeystoreIfNeeded(ValidateSigningTask.kt:124)
2026-12-10T11:15:07.0672643Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask.doTaskAction(ValidateSigningTask.kt:89)
2026-12-10T11:15:07.0673680Z 	at com.android.build.gradle.internal.tasks.NonIncrementalTask$taskAction$$inlined$recordTaskAction$1.invoke(BaseTask.kt:66)
2026-12-10T11:15:07.0674593Z 	at com.android.build.gradle.internal.tasks.Blocks.recordSpan(Blocks.java:51)
2026-12-10T11:15:07.0675423Z 	at com.android.build.gradle.internal.tasks.NonIncrementalTask.taskAction(NonIncrementalTask.kt:97)
2026-12-10T11:15:07.0676272Z 	at jdk.internal.reflect.GeneratedMethodAccessor547.invoke(Unknown Source)
2026-12-10T11:15:07.0677131Z 	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-10T11:15:07.0677969Z 	at org.gradle.internal.reflect.JavaMethod.invoke(JavaMethod.java:125)
2026-12-10T11:15:07.0678804Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.doExecute(StandardTaskAction.java:58)
2026-12-10T11:15:07.0679775Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.execute(StandardTaskAction.java:51)
2026-12-10T11:15:07.0680730Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.execute(StandardTaskAction.java:29)
2026-12-10T11:15:07.0681758Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$3.run(TaskExecution.java:244)
2026-12-10T11:15:07.0682671Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T11:15:07.0683882Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T11:15:07.0684902Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:15:07.0685919Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0686936Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:15:07.0687956Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0688955Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T11:15:07.0689895Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeAction(TaskExecution.java:229)
2026-12-10T11:15:07.0690794Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeActions(TaskExecution.java:212)
2026-12-10T11:15:07.0692092Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeWithPreviousOutputFiles(TaskExecution.java:195)
2026-12-10T11:15:07.0693037Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.execute(TaskExecution.java:162)
2026-12-10T11:15:07.0693878Z 	at org.gradle.internal.execution.steps.ExecuteStep.executeInternal(ExecuteStep.java:105)
2026-12-10T11:15:07.0695000Z 	at org.gradle.internal.execution.steps.ExecuteStep.access$000(ExecuteStep.java:44)
2026-12-10T11:15:07.0695761Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:59)
2026-12-10T11:15:07.0696489Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:56)
2026-12-10T11:15:07.0697503Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:15:07.0698861Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:15:07.0700012Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:15:07.0701132Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0702165Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:15:07.0703235Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0704244Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:15:07.0705131Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:56)
2026-12-10T11:15:07.0705887Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:44)
2026-12-10T11:15:07.0706737Z 	at org.gradle.internal.execution.steps.CancelExecutionStep.execute(CancelExecutionStep.java:41)
2026-12-10T11:15:07.0707653Z 	at org.gradle.internal.execution.steps.TimeoutStep.executeWithoutTimeout(TimeoutStep.java:74)
2026-12-10T11:15:07.0708489Z 	at org.gradle.internal.execution.steps.TimeoutStep.execute(TimeoutStep.java:55)
2026-12-10T11:15:07.0709408Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:50)
2026-12-10T11:15:07.0710453Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:28)
2026-12-10T11:15:07.0713731Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:67)
2026-12-10T11:15:07.0714837Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:37)
2026-12-10T11:15:07.0715968Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:61)
2026-12-10T11:15:07.0717445Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:26)
2026-12-10T11:15:07.0718738Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:67)
2026-12-10T11:15:07.0719960Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:45)
2026-12-10T11:15:07.0721238Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:40)
2026-12-10T11:15:07.0722283Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:29)
2026-12-10T11:15:07.0723310Z 	at org.gradle.internal.execution.steps.BuildCacheStep.executeWithoutCache(BuildCacheStep.java:189)
2026-12-10T11:15:07.0724370Z 	at org.gradle.internal.execution.steps.BuildCacheStep.lambda$execute$1(BuildCacheStep.java:75)
2026-12-10T11:15:07.0725425Z 	at org.gradle.internal.Either$Right.fold(Either.java:175)
2026-12-10T11:15:07.0726256Z 	at org.gradle.internal.execution.caching.CachingState.fold(CachingState.java:62)
2026-12-10T11:15:07.0727248Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:73)
2026-12-10T11:15:07.0728235Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:48)
2026-12-10T11:15:07.0729210Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:46)
2026-12-10T11:15:07.0730287Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:35)
2026-12-10T11:15:07.0731542Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.executeBecause(SkipUpToDateStep.java:76)
2026-12-10T11:15:07.0732566Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.lambda$execute$2(SkipUpToDateStep.java:54)
2026-12-10T11:15:07.0733617Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:54)
2026-12-10T11:15:07.0734674Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:36)
2026-12-10T11:15:07.0735975Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:37)
2026-12-10T11:15:07.0737503Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:27)
2026-12-10T11:15:07.0739111Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:49)
2026-12-10T11:15:07.0740680Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:27)
2026-12-10T11:15:07.0771885Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:71)
2026-12-10T11:15:07.0785607Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:39)
2026-12-10T11:15:07.0797187Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:65)
2026-12-10T11:15:07.0798466Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:36)
2026-12-10T11:15:07.0799566Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:106)
2026-12-10T11:15:07.0800580Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:55)
2026-12-10T11:15:07.0802087Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:64)
2026-12-10T11:15:07.0803814Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:43)
2026-12-10T11:15:07.0805466Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.executeWithNonEmptySources(AbstractSkipEmptyWorkStep.java:125)
2026-12-10T11:15:07.0807230Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:56)
2026-12-10T11:15:07.0808395Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:36)
2026-12-10T11:15:07.0809694Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsStartedStep.execute(MarkSnapshottingInputsStartedStep.java:38)
2026-12-10T11:15:07.0811230Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:36)
2026-12-10T11:15:07.0812492Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:23)
2026-12-10T11:15:07.0813663Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:75)
2026-12-10T11:15:07.0814456Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:41)
2026-12-10T11:15:07.0815766Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.lambda$execute$0(AssignMutableWorkspaceStep.java:35)
2026-12-10T11:15:07.0816554Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$4.withWorkspace(TaskExecution.java:289)
2026-12-10T11:15:07.0817309Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:31)
2026-12-10T11:15:07.0818098Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:22)
2026-12-10T11:15:07.0818839Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:40)
2026-12-10T11:15:07.0819518Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:23)
2026-12-10T11:15:07.0820340Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.lambda$execute$2(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:15:07.0821676Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:15:07.0823235Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:39)
2026-12-10T11:15:07.0824341Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:46)
2026-12-10T11:15:07.0825382Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:34)
2026-12-10T11:15:07.0826352Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:48)
2026-12-10T11:15:07.0827292Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:35)
2026-12-10T11:15:07.0828330Z 	at org.gradle.internal.execution.impl.DefaultExecutionEngine$1.execute(DefaultExecutionEngine.java:61)
2026-12-10T11:15:07.0829546Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:127)
2026-12-10T11:15:07.0830770Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:15:07.0832105Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:15:07.0833102Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:15:07.0833879Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:15:07.0834583Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:15:07.0835250Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:15:07.0835929Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:15:07.0836790Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:15:07.0837805Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:15:07.0838871Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:15:07.0840107Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:15:07.0841362Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:15:07.0842469Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0843471Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:15:07.0844875Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:15:07.0845872Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:15:07.0846548Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:15:07.0847164Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:15:07.0847840Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:15:07.0848615Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:15:07.0849447Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:15:07.0850243Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:15:07.0853323Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:15:07.0854753Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:15:07.0856012Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:15:07.0856920Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:15:07.0857823Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:15:07.0858711Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:15:07.0859222Z 
2026-12-10T11:15:07.0859240Z 
2026-12-10T11:15:07.0859377Z BUILD FAILED in 4m 31s
2026-12-10T11:15:07.4783092Z ##[error]Process completed with exit code 1.
2026-12-10T11:15:07.4967851Z Post job cleanup.
2026-12-10T11:15:07.7000667Z In post-action step
2026-12-10T11:15:07.7011419Z ##[group]Stopping Gradle daemons
2026-12-10T11:15:07.7012417Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T11:15:07.7024497Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T11:15:08.5401658Z Stopping Daemon(s)
2026-12-10T11:15:08.5403827Z 1 Daemon stopped
2026-12-10T11:15:08.5585779Z ##[endgroup]
2026-12-10T11:15:08.5587115Z Not performing cache-cleanup due to build failure
2026-12-10T11:15:08.5588076Z ##[group]Caching Gradle state
2026-12-10T11:15:09.0661202Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:15:09.4447508Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:15:10.2311846Z Sent 2038021 of 2038021 (100.0%), 9.9 MBs/sec
2026-12-10T11:15:10.3300544Z Saved cache entry with key gradle-kotlin-dsl-v1-0eb8e09a979b009dbab154a20918ff15 from /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 1394ms
2026-12-10T11:15:13.7445882Z Sent 67108864 of 454332790 (14.8%), 64.0 MBs/sec
2026-12-10T11:15:14.0457481Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:15:14.4002648Z Sent 454332790 of 454332790 (100.0%), 262.0 MBs/sec
2026-12-10T11:15:14.5213261Z Saved cache entry with key gradle-dependencies-v1-b5ced112aefa3add75fae1a8667fbdb7 from /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 5671ms
2026-12-10T11:15:17.3589412Z Sent 0 of 264816905 (0.0%), 0.0 MBs/sec
2026-12-10T11:15:17.7390227Z Sent 264816905 of 264816905 (100.0%), 183.0 MBs/sec
2026-12-10T11:15:17.8290772Z Saved cache entry with key gradle-transforms-v1-732c61a2548e01e33c4703d1578603a8 from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 7762ms
2026-12-10T11:15:20.5381187Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:15:21.1260432Z Sent 14064800 of 14064800 (100.0%), 42.4 MBs/sec
2026-12-10T11:15:21.2299346Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-99f6934fab9a5c444d4f1d8528c2ca0914d43b2e from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 705ms
2026-12-10T11:15:21.2301144Z ##[endgroup]
2026-12-10T11:15:21.2306115Z Generating Job Summary
2026-12-10T11:15:21.2317198Z Completed post-action step
2026-12-10T11:15:21.2567503Z Post job cleanup.
2026-12-10T11:15:21.3735858Z (node:3652) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:15:21.3736530Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:15:21.3937176Z Post job cleanup.
2026-12-10T11:15:21.4782159Z [command]/usr/bin/git version
2026-12-10T11:15:21.4852109Z git version 2.56.1
2026-12-10T11:15:21.4871495Z Temporarily overriding HOME='/home/runner/work/_temp/ad0515b3-87e9-42a7-9775-f7e1e9410a73' before making global git config changes
2026-12-10T11:15:21.4872898Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:15:21.4875898Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:15:21.4922028Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:15:21.4954369Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:15:21.5252269Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:15:21.5333638Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:15:21.5359036Z http.https://github.com/.extraheader
2026-12-10T11:15:21.5373058Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T11:15:21.5419300Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:15:21.5700624Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:15:21.5724036Z http.https://github.com/.extraheader
2026-12-10T11:15:21.5779670Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:15:21.5809870Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:15:21.6054635Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:15:21.6072112Z file:/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config	remote.origin.url
2026-12-10T11:15:21.6109123Z [command]/usr/bin/git config --file /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:15:21.6266976Z Cleaning up orphan processes
2026-12-10T11:15:21.6621544Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
