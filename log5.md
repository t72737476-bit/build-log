2026-12-10T11:01:56.3303478Z Current runner version: '2.338.2'
2026-12-10T11:01:56.3328636Z ##[group]Runner Image Provisioner
2026-12-10T11:01:56.3329809Z Hosted Compute Agent
2026-12-10T11:01:56.3330438Z Version: 20261111.635
2026-12-10T11:01:56.3331116Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-10T11:01:56.3331932Z Build Date: 2026-11-11T01:49:01Z
2026-12-10T11:01:56.3332607Z Worker ID: {f04e3755-e494-4efd-ad94-ad42fe4facc3}
2026-12-10T11:01:56.3333353Z Region: westcentralus
2026-12-10T11:01:56.3333938Z Cloud: Azure
2026-12-10T11:01:56.3334503Z ##[endgroup]
2026-12-10T11:01:56.3336033Z ##[group]Operating System
2026-12-10T11:01:56.3336676Z Ubuntu
2026-12-10T11:01:56.3337566Z 26.04.1
2026-12-10T11:01:56.3338181Z LTS
2026-12-10T11:01:56.3338727Z ##[endgroup]
2026-12-10T11:01:56.3339537Z ##[group]Runner Image
2026-12-10T11:01:56.3340232Z Image: ubuntu-26.04
2026-12-10T11:01:56.3340782Z Version: 20261129.15.1
2026-12-10T11:01:56.3342141Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T11:01:56.3343741Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-10T11:01:56.3344730Z ##[endgroup]
2026-12-10T11:01:56.3345825Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T11:01:56.3348028Z Contents: read
2026-12-10T11:01:56.3348644Z Metadata: read
2026-12-10T11:01:56.3349487Z ##[endgroup]
2026-12-10T11:01:56.3351601Z Secret source: Actions
2026-12-10T11:01:56.3352667Z Cache mode: write
2026-12-10T11:01:56.3353406Z Prepare workflow directory
2026-12-10T11:01:56.3720025Z Prepare all required actions
2026-12-10T11:01:56.3791414Z Getting action download info
2026-12-10T11:01:56.8110422Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T11:01:56.9144286Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T11:01:57.4878666Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T11:01:58.4526839Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T11:01:58.8710259Z Complete job name: android
2026-12-10T11:01:58.9646522Z ##[group]Run actions/checkout@v4
2026-12-10T11:01:58.9647248Z with:
2026-12-10T11:01:58.9647555Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:01:58.9650448Z   token: ***
2026-12-10T11:01:58.9650820Z   ssh-strict: true
2026-12-10T11:01:58.9651103Z   ssh-user: git
2026-12-10T11:01:58.9651377Z   persist-credentials: true
2026-12-10T11:01:58.9651686Z   clean: true
2026-12-10T11:01:58.9651960Z   sparse-checkout-cone-mode: true
2026-12-10T11:01:58.9652274Z   fetch-depth: 1
2026-12-10T11:01:58.9652547Z   fetch-tags: false
2026-12-10T11:01:58.9652830Z   show-progress: true
2026-12-10T11:01:58.9653098Z   lfs: false
2026-12-10T11:01:58.9653352Z   submodules: false
2026-12-10T11:01:58.9653636Z   set-safe-directory: true
2026-12-10T11:01:58.9653946Z   allow-unsafe-pr-checkout: false
2026-12-10T11:01:58.9654699Z ##[endgroup]
2026-12-10T11:01:59.3070364Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:01:59.3072072Z ##[group]Getting Git version info
2026-12-10T11:01:59.3072598Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:01:59.3073244Z [command]/usr/bin/git version
2026-12-10T11:01:59.3099671Z git version 2.56.1
2026-12-10T11:01:59.3130968Z ##[endgroup]
2026-12-10T11:01:59.3142109Z Temporarily overriding HOME='/home/runner/work/_temp/68960258-cb2c-4fa5-b5ac-40d426faeafa' before making global git config changes
2026-12-10T11:01:59.3143495Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:01:59.3148482Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:01:59.3243120Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:01:59.3247453Z ##[group]Initializing the repository
2026-12-10T11:01:59.3253840Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:01:59.3382882Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T11:01:59.3384280Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T11:01:59.3385336Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T11:01:59.3386132Z hint: call:
2026-12-10T11:01:59.3386646Z hint:
2026-12-10T11:01:59.3387282Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T11:01:59.3387933Z hint:
2026-12-10T11:01:59.3388517Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T11:01:59.3389733Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T11:01:59.3390555Z hint:
2026-12-10T11:01:59.3390879Z hint: 	git branch -m <name>
2026-12-10T11:01:59.3391235Z hint:
2026-12-10T11:01:59.3391884Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T11:01:59.3399950Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T11:01:59.3420674Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:01:59.3484416Z ##[endgroup]
2026-12-10T11:01:59.3485337Z ##[group]Disabling automatic garbage collection
2026-12-10T11:01:59.3496876Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T11:01:59.3535174Z ##[endgroup]
2026-12-10T11:01:59.3535754Z ##[group]Setting up auth
2026-12-10T11:01:59.3546143Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:01:59.3621582Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:01:59.4315120Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:01:59.4350205Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:01:59.4631801Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:01:59.4668714Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:01:59.4953384Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T11:01:59.4993692Z ##[endgroup]
2026-12-10T11:01:59.4994458Z ##[group]Fetching the repository
2026-12-10T11:01:59.5004508Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +f0ab3b413545263601367dba9d61c39638285418:refs/remotes/origin/dev
2026-12-10T11:02:00.7898167Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:02:00.7898861Z  * [new ref]         f0ab3b413545263601367dba9d61c39638285418 -> origin/dev
2026-12-10T11:02:00.7903804Z ##[endgroup]
2026-12-10T11:02:00.7904610Z ##[group]Determining the checkout info
2026-12-10T11:02:00.7906897Z ##[endgroup]
2026-12-10T11:02:00.7913005Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T11:02:00.7991838Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T11:02:00.8022499Z ##[group]Checking out the ref
2026-12-10T11:02:00.8029769Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T11:02:01.3368298Z Switched to a new branch 'dev'
2026-12-10T11:02:01.3373714Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T11:02:01.3398608Z ##[endgroup]
2026-12-10T11:02:01.3456490Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T11:02:01.3482687Z f0ab3b413545263601367dba9d61c39638285418
2026-12-10T11:02:01.3717476Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T11:02:01.3718391Z # A project created on the phone can carry the device's ARM64
2026-12-10T11:02:01.3718853Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T11:02:01.3719559Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T11:02:01.3720082Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T11:02:01.3720482Z if [ -f gradle.properties ]; then
2026-12-10T11:02:01.3721003Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T11:02:01.3721490Z fi
2026-12-10T11:02:01.3721724Z if [ -f local.properties ]; then
2026-12-10T11:02:01.3722143Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T11:02:01.3722547Z fi
2026-12-10T11:02:01.3757902Z shell: /usr/bin/bash -e {0}
2026-12-10T11:02:01.3758200Z ##[endgroup]
2026-12-10T11:02:01.3965591Z ##[group]Run actions/setup-java@v4
2026-12-10T11:02:01.3965925Z with:
2026-12-10T11:02:01.3966155Z   distribution: temurin
2026-12-10T11:02:01.3966418Z   java-version: 17
2026-12-10T11:02:01.3966632Z   java-package: jdk
2026-12-10T11:02:01.3966846Z   check-latest: false
2026-12-10T11:02:01.3967058Z   server-id: github
2026-12-10T11:02:01.3967274Z   server-username: GITHUB_ACTOR
2026-12-10T11:02:01.3967532Z   server-password: GITHUB_TOKEN
2026-12-10T11:02:01.3967788Z   overwrite-settings: true
2026-12-10T11:02:01.3968023Z   job-status: success
2026-12-10T11:02:01.3970466Z   token: ***
2026-12-10T11:02:01.3970678Z ##[endgroup]
2026-12-10T11:02:01.5807357Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T11:02:01.5818300Z ##[group]Installed distributions
2026-12-10T11:02:01.6013953Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T11:02:01.6014680Z Setting Java 17.0.21+2 as the default
2026-12-10T11:02:01.6025672Z (node:2498) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:02:01.6026705Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:02:01.6029795Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T11:02:01.6106963Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T11:02:01.6107753Z 
2026-12-10T11:02:01.6107992Z Java configuration:
2026-12-10T11:02:01.6108472Z   Distribution: temurin
2026-12-10T11:02:01.6109137Z   Version: 17.0.21+2
2026-12-10T11:02:01.6109671Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:01.6110029Z 
2026-12-10T11:02:01.6110434Z ##[endgroup]
2026-12-10T11:02:01.6125307Z Creating settings.xml with server-id: github
2026-12-10T11:02:01.6158473Z Writing to /home/runner/.m2/settings.xml
2026-12-10T11:02:01.6479099Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T11:02:01.6479663Z with:
2026-12-10T11:02:01.6479999Z   cache-disabled: false
2026-12-10T11:02:01.6480414Z   cache-read-only: false
2026-12-10T11:02:01.6480805Z   cache-write-only: false
2026-12-10T11:02:01.6481223Z   cache-overwrite-existing: false
2026-12-10T11:02:01.6481664Z   cache-cleanup: on-success
2026-12-10T11:02:01.6482147Z   gradle-home-cache-includes: caches
notifications

2026-12-10T11:02:01.6482681Z   add-job-summary: always
2026-12-10T11:02:01.6483101Z   add-job-summary-as-pr-comment: never
2026-12-10T11:02:01.6483570Z   dependency-graph: disabled
2026-12-10T11:02:01.6484073Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T11:02:01.6484587Z   dependency-graph-continue-on-failure: true
2026-12-10T11:02:01.6484925Z   build-scan-publish: false
2026-12-10T11:02:01.6485190Z   validate-wrappers: true
2026-12-10T11:02:01.6485442Z   allow-snapshot-wrappers: false
2026-12-10T11:02:01.6485765Z   gradle-home-cache-strict-match: false
2026-12-10T11:02:01.6486066Z   workflow-job-context: null
2026-12-10T11:02:01.6488456Z   github-token: ***
2026-12-10T11:02:01.6488678Z env:
2026-12-10T11:02:01.6489590Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:01.6490323Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:01.6490782Z ##[endgroup]
2026-12-10T11:02:03.2973690Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T11:02:03.2975561Z Preparing cache for cleanup.
2026-12-10T11:02:03.2980219Z ##[group]Restore Gradle state from cache
2026-12-10T11:02:03.5061463Z Cache hit for: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-f0ab3b413545263601367dba9d61c39638285418
2026-12-10T11:02:04.5263726Z Received 9733979 of 9733979 (100.0%), 11.2 MBs/sec
2026-12-10T11:02:04.5264911Z Cache Size: ~9 MB (9733979 B)
2026-12-10T11:02:04.5297724Z [command]/usr/bin/tar -xf /home/runner/work/_temp/70a00064-193f-485f-b68c-4873d4a74f75/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:04.7112678Z Cache restored successfully
2026-12-10T11:02:04.7121536Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-f0ab3b413545263601367dba9d61c39638285418 to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 1412ms
2026-12-10T11:02:04.8979313Z Cache hit for: gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80
2026-12-10T11:02:04.9019861Z Cache hit for: gradle-transforms-v1-b79606e571b639b0607e379ba69be792
2026-12-10T11:02:04.9040153Z Cache hit for: gradle-kotlin-dsl-v1-e14163e555e30655d0919307ba137406
2026-12-10T11:02:04.9055902Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T11:02:04.9150526Z Cache hit for: gradle-dependencies-v1-b45e4c84a83bcae5e48bc6f8fb7bf174
2026-12-10T11:02:04.9208267Z Cache hit for: gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516
2026-12-10T11:02:04.9244530Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T11:02:05.4851778Z Received 127077 of 127077 (100.0%), 0.3 MBs/sec
2026-12-10T11:02:05.4852910Z Cache Size: ~0 MB (127077 B)
2026-12-10T11:02:05.4877730Z [command]/usr/bin/tar -xf /home/runner/work/_temp/8d7755e1-bb3f-4f54-a46d-b6f07f5e4174/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:05.5011355Z Received 203973 of 203973 (100.0%), 0.5 MBs/sec
2026-12-10T11:02:05.5012115Z Cache Size: ~0 MB (203973 B)
2026-12-10T11:02:05.5060650Z [command]/usr/bin/tar -xf /home/runner/work/_temp/299d969a-bd17-4ed5-b2bf-b520fac03bff/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:05.5118271Z Cache restored successfully
2026-12-10T11:02:05.5154122Z Restored cache entry with key gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80 to /home/runner/.gradle/caches/jars-*/*/ in 802ms
2026-12-10T11:02:05.5538632Z Cache restored successfully
2026-12-10T11:02:05.5545787Z Restored cache entry with key gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 840ms
2026-12-10T11:02:05.7011685Z Received 1919056 of 1919056 (100.0%), 3.1 MBs/sec
2026-12-10T11:02:05.7012467Z Cache Size: ~2 MB (1919056 B)
2026-12-10T11:02:05.9314112Z [command]/usr/bin/tar -xf /home/runner/work/_temp/8321c7d4-935e-4be0-8cc7-e6a99245201b/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:06.1216020Z Received 46137344 of 168326533 (27.4%), 42.2 MBs/sec
2026-12-10T11:02:06.1223325Z Received 29360128 of 281658086 (10.4%), 27.8 MBs/sec
2026-12-10T11:02:06.1722842Z Received 29360128 of 40843695 (71.9%), 26.8 MBs/sec
2026-12-10T11:02:06.1723942Z Received 29360128 of 137363988 (21.4%), 27.3 MBs/sec
2026-12-10T11:02:06.2840149Z Received 40843695 of 40843695 (100.0%), 33.7 MBs/sec
2026-12-10T11:02:06.2843153Z Cache Size: ~39 MB (40843695 B)
2026-12-10T11:02:06.6076050Z [command]/usr/bin/tar -xf /home/runner/work/_temp/764ff9a5-bef6-4e96-b937-bb9dabd9c64b/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:06.9840516Z Cache restored successfully
2026-12-10T11:02:07.0202010Z Restored cache entry with key gradle-kotlin-dsl-v1-e14163e555e30655d0919307ba137406 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 2305ms
2026-12-10T11:02:07.0969717Z Cache restored successfully
2026-12-10T11:02:07.1325861Z Received 167772160 of 168326533 (99.7%), 77.9 MBs/sec
2026-12-10T11:02:07.1326707Z Received 134217728 of 281658086 (47.7%), 63.5 MBs/sec
2026-12-10T11:02:07.1328257Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 2420ms
2026-12-10T11:02:07.1429150Z Received 168326533 of 168326533 (100.0%), 77.8 MBs/sec
2026-12-10T11:02:07.1432003Z Cache Size: ~161 MB (168326533 B)
2026-12-10T11:02:07.1454222Z [command]/usr/bin/tar -xf /home/runner/work/_temp/0eb15de8-6414-4ef8-b2db-d7860f781f29/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:07.1770427Z Received 134217728 of 137363988 (97.7%), 63.1 MBs/sec
2026-12-10T11:02:07.2644059Z Received 137363988 of 137363988 (100.0%), 61.9 MBs/sec
2026-12-10T11:02:07.2645402Z Cache Size: ~131 MB (137363988 B)
2026-12-10T11:02:07.2861490Z [command]/usr/bin/tar -xf /home/runner/work/_temp/6b2f62a5-a940-4595-84b5-0e0eabe165aa/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:07.6754078Z Cache restored successfully
2026-12-10T11:02:07.6881619Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 2971ms
2026-12-10T11:02:08.1351003Z Received 264241152 of 281658086 (93.8%), 83.6 MBs/sec
2026-12-10T11:02:09.1328321Z Received 277463782 of 281658086 (98.5%), 65.9 MBs/sec
2026-12-10T11:02:09.1940680Z Received 281658086 of 281658086 (100.0%), 65.9 MBs/sec
2026-12-10T11:02:09.1943935Z Cache Size: ~269 MB (281658086 B)
2026-12-10T11:02:09.1979158Z [command]/usr/bin/tar -xf /home/runner/work/_temp/09e237a4-b6f9-4e4a-a4d3-029b6aef47f8/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:02:09.2151354Z Cache restored successfully
2026-12-10T11:02:09.2255542Z Restored cache entry with key gradle-transforms-v1-b79606e571b639b0607e379ba69be792 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 4511ms
2026-12-10T11:02:09.7345945Z Cache restored successfully
2026-12-10T11:02:09.8811443Z Restored cache entry with key gradle-dependencies-v1-b45e4c84a83bcae5e48bc6f8fb7bf174 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 5167ms
2026-12-10T11:02:09.9343333Z ##[endgroup]
2026-12-10T11:02:10.3491552Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T11:02:10.3493061Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T11:02:10.3494431Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:02:10.3496272Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:02:10.3497796Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:02:10.3499612Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:02:10.3501421Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:02:10.3503314Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:02:10.3505128Z ##[endgroup]
2026-12-10T11:02:10.4293195Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T11:02:10.4294059Z # The release keystore is never committed. It is stored once as
2026-12-10T11:02:10.4294788Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T11:02:10.4295481Z # secrets keep the old debug-signing fallback so a project
2026-12-10T11:02:10.4296088Z # without a keystore can still produce an installable build.
2026-12-10T11:02:10.4296594Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T11:02:10.4297045Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T11:02:10.4297590Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T11:02:10.4298419Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T11:02:10.4299300Z     exit 1
2026-12-10T11:02:10.4299572Z   fi
2026-12-10T11:02:10.4299949Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T11:02:10.4300400Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T11:02:10.4300757Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T11:02:10.4301233Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T11:02:10.4301694Z       KEYSTORE_TYPE="JKS"
2026-12-10T11:02:10.4301999Z     else
2026-12-10T11:02:10.4302272Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T11:02:10.4302586Z     fi
2026-12-10T11:02:10.4302824Z   fi
2026-12-10T11:02:10.4303061Z   {
2026-12-10T11:02:10.4303370Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T11:02:10.4303826Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T11:02:10.4304258Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T11:02:10.4304671Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T11:02:10.4305115Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T11:02:10.4305488Z   } >> "$GITHUB_ENV"
2026-12-10T11:02:10.4305784Z else
2026-12-10T11:02:10.4306425Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T11:02:10.4307143Z fi
2026-12-10T11:02:10.4307387Z 
2026-12-10T11:02:10.4307726Z # Inject the signing config into every Android application
2026-12-10T11:02:10.4308226Z # module, including Flutter's nested android/app module,
2026-12-10T11:02:10.4308682Z # without editing the project's build.gradle.
2026-12-10T11:02:10.4309262Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T11:02:10.4309682Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T11:02:10.4310169Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T11:02:10.4310632Z allprojects { p ->
2026-12-10T11:02:10.4310949Z     p.afterEvaluate {
2026-12-10T11:02:10.4311368Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T11:02:10.4311871Z         def android = p.extensions.findByName('android')
2026-12-10T11:02:10.4312354Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T11:02:10.4312834Z         if (android == null || release == null) return
2026-12-10T11:02:10.4313194Z 
2026-12-10T11:02:10.4313513Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T11:02:10.4314003Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T11:02:10.4314515Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T11:02:10.4315152Z             if (signing == null) {
2026-12-10T11:02:10.4315715Z                 signing = android.signingConfigs.create('release')
2026-12-10T11:02:10.4316122Z             }
2026-12-10T11:02:10.4316487Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T11:02:10.4316978Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T11:02:10.4317437Z                 signing.storeType = storeType.trim()
2026-12-10T11:02:10.4317803Z             }
2026-12-10T11:02:10.4318147Z             signing.storeFile = new File(storePath)
2026-12-10T11:02:10.4318686Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T11:02:10.4319518Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T11:02:10.4320052Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T11:02:10.4320529Z             release.signingConfig = signing
2026-12-10T11:02:10.4321274Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T11:02:10.4321809Z         } else {
2026-12-10T11:02:10.4322200Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T11:02:10.4322631Z             if (debug != null) {
2026-12-10T11:02:10.4323000Z                 release.signingConfig = debug
2026-12-10T11:02:10.4323577Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T11:02:10.4324356Z             }
2026-12-10T11:02:10.4324649Z         }
2026-12-10T11:02:10.4324906Z     }
2026-12-10T11:02:10.4325167Z }
2026-12-10T11:02:10.4325402Z GRADLE
2026-12-10T11:02:10.4357880Z shell: /usr/bin/bash -e {0}
2026-12-10T11:02:10.4358194Z env:
2026-12-10T11:02:10.4358580Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:10.4359495Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:10.4360009Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:02:10.4360390Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:02:10.4360742Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:02:10.4361114Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:02:10.4361620Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:02:10.4362175Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:02:10.4362570Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:02:10.4362900Z   KEYSTORE_BASE64: 
2026-12-10T11:02:10.4363164Z   KEYSTORE_PASSWORD: 
2026-12-10T11:02:10.4363424Z   KEY_ALIAS: 
2026-12-10T11:02:10.4363661Z   KEY_PASSWORD: 
2026-12-10T11:02:10.4363908Z   KEYSTORE_TYPE: 
2026-12-10T11:02:10.4364166Z ##[endgroup]
2026-12-10T11:02:10.4423648Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T11:02:10.5760272Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:02:10.5760937Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:02:10.5761704Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T11:02:10.5762330Z   exit 1
2026-12-10T11:02:10.5762571Z fi
2026-12-10T11:02:10.5794737Z shell: /usr/bin/bash -e {0}
2026-12-10T11:02:10.5795045Z env:
2026-12-10T11:02:10.5795422Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:10.5795996Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:10.5796481Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:02:10.5797119Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:02:10.5797475Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:02:10.5797891Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:02:10.5798407Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:02:10.5799078Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:02:10.5799466Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:02:10.5799802Z ##[endgroup]
2026-12-10T11:02:10.6372168Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T11:02:10.6372651Z chmod +x gradlew 2>/dev/null || true
2026-12-10T11:02:10.6373302Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T11:02:10.6407292Z shell: /usr/bin/bash -e {0}
2026-12-10T11:02:10.6407607Z env:
2026-12-10T11:02:10.6407996Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:10.6408601Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:02:10.6409228Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:02:10.6409601Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:02:10.6409956Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:02:10.6410312Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:02:10.6410818Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:02:10.6411421Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:02:10.6411804Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:02:10.6412125Z ##[endgroup]
2026-12-10T11:02:12.4741240Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T11:02:20.7729799Z Type-safe project accessors is an incubating feature.
2026-12-10T11:02:25.5729468Z Project version: v0.1.1-internal.1+branch.dev.commit.f0ab3b4.timestamp.20261210110221
2026-12-10T11:02:28.1721469Z 
2026-12-10T11:02:28.1767521Z > Configure project :build-logic:desugaring
2026-12-10T11:02:28.1768612Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:02:28.1770366Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:02:28.6737368Z 
2026-12-10T11:02:28.6738496Z > Configure project :build-logic:plugins
2026-12-10T11:02:28.6739908Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:02:28.6741518Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:02:29.4739603Z 
2026-12-10T11:02:29.4780424Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:02:29.8738025Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T11:02:29.8760032Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T11:02:29.9760277Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T11:02:29.9789933Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:02:30.0730746Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T11:02:30.7725900Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:02:30.7763856Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T11:02:30.7790407Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T11:02:30.7840498Z > Task :build-logic:desugaring:processResources
2026-12-10T11:02:30.7875116Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T11:02:30.7890029Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T11:02:30.8723089Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T11:02:30.8754095Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T11:02:30.8764074Z > Task :build-logic:plugins:processResources
2026-12-10T11:02:40.0790573Z > Task :build-logic:common:compileKotlin
2026-12-10T11:02:40.0810230Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T11:02:41.9725452Z > Task :build-logic:properties-parser:compileJava
2026-12-10T11:02:41.9726711Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T11:02:42.1725903Z > Task :build-logic:common:jar
2026-12-10T11:02:42.1726869Z > Task :build-logic:properties-parser:classes
2026-12-10T11:02:42.2725865Z > Task :build-logic:properties-parser:jar
2026-12-10T11:02:42.3727715Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T11:02:42.3729216Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T11:02:42.4730479Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T11:02:42.4739814Z > Task :build-logic:desugaring:classes
2026-12-10T11:02:42.6722959Z > Task :build-logic:desugaring:jar
2026-12-10T11:02:47.6722300Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T11:02:48.3751492Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T11:02:55.0725891Z > Task :build-logic:plugins:compileKotlin
2026-12-10T11:02:55.9736164Z > Task :build-logic:plugins:compileJava
2026-12-10T11:02:55.9739120Z > Task :build-logic:plugins:classes
2026-12-10T11:02:56.0735035Z > Task :build-logic:plugins:jar
2026-12-10T11:02:59.2723947Z 
2026-12-10T11:02:59.2727753Z > Configure project :core:actions
2026-12-10T11:02:59.2729504Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T11:02:59.2731123Z Simple version name is '0.1.1-internal' (from version v0.1.1-internal.1+branch.dev.commit.f0ab3b4.timestamp.20261210110221)
2026-12-10T11:02:59.2732440Z Version code is '11' (from version 0.1.1-internal).
2026-12-10T11:02:59.2733376Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:02:59.2734296Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:02.4720732Z 
2026-12-10T11:03:02.4724510Z > Configure project :build-deps:appintro
2026-12-10T11:03:02.4726048Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:03:02.4727144Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:02.7722212Z 
2026-12-10T11:03:02.7723003Z > Configure project :build-deps:google-java-format
2026-12-10T11:03:02.7731734Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:03.3720176Z 
2026-12-10T11:03:03.3724625Z > Task :build-deps:logback-core:compileJava NO-SOURCE
2026-12-10T11:03:03.3725702Z > Task :build-deps:logback-core:processResources NO-SOURCE
2026-12-10T11:03:03.3726669Z > Task :build-deps:logback-core:classes UP-TO-DATE
2026-12-10T11:03:03.3727444Z > Task :build-deps:logback-core:jar
2026-12-10T11:03:03.8720471Z 
2026-12-10T11:03:03.8723218Z > Configure project :core:app
2026-12-10T11:03:03.8725689Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:03:03.8732630Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:04.3750884Z 
2026-12-10T11:03:04.3780065Z > Configure project :core:common
2026-12-10T11:03:04.3799839Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:04.5722304Z 
2026-12-10T11:03:04.5740465Z > Configure project :core:indexing-api
2026-12-10T11:03:04.5745142Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:04.7720062Z 
2026-12-10T11:03:04.7740645Z > Configure project :core:indexing-core
2026-12-10T11:03:04.7741730Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:04.9722265Z 
2026-12-10T11:03:04.9730392Z > Configure project :core:lsp-api
2026-12-10T11:03:04.9731374Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:05.0739820Z 
2026-12-10T11:03:05.0742274Z > Configure project :core:lsp-models
2026-12-10T11:03:05.0743050Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:05.2724969Z 
2026-12-10T11:03:05.2725907Z > Configure project :core:projects
2026-12-10T11:03:05.2726976Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:05.4723351Z 
2026-12-10T11:03:05.4734510Z > Configure project :core:resources
2026-12-10T11:03:05.4735565Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:05.5729588Z 
2026-12-10T11:03:05.5768338Z > Configure project :editor:api
2026-12-10T11:03:05.5769270Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:05.8729890Z 
2026-12-10T11:03:05.8730946Z > Configure project :editor:impl
2026-12-10T11:03:05.8731596Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:08.3720473Z 
2026-12-10T11:03:08.3735251Z > Configure project :editor:treesitter
2026-12-10T11:03:08.3743331Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:08.4720684Z 
2026-12-10T11:03:08.4727396Z > Configure project :event:eventbus-android
2026-12-10T11:03:08.4728535Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:08.5726212Z 
2026-12-10T11:03:08.5727494Z > Configure project :event:eventbus-events
2026-12-10T11:03:08.5728704Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:08.6739644Z 
2026-12-10T11:03:08.6740708Z > Configure project :java:javac-services
2026-12-10T11:03:08.6741649Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:08.9726104Z 
2026-12-10T11:03:08.9727185Z > Configure project :java:lsp
2026-12-10T11:03:08.9728179Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:08.9728875Z 
2026-12-10T11:03:08.9729520Z > Configure project :logging:idestats
2026-12-10T11:03:08.9730439Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:09.4721162Z 
2026-12-10T11:03:09.4736344Z > Configure project :logging:logsender
2026-12-10T11:03:09.4737315Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:09.5720814Z 
2026-12-10T11:03:09.5722078Z > Configure project :logging:logsender-sample
2026-12-10T11:03:09.5724589Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:03:09.5726722Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:12.1720980Z 
2026-12-10T11:03:12.1760463Z > Configure project :termux:application
2026-12-10T11:03:12.1761738Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:15.0731268Z Checking the license for package NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/licenses
2026-12-10T11:03:15.0732414Z License for package NDK (Side by side) 26.1.10909125 accepted.
2026-12-10T11:03:15.1731370Z Preparing "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125".
2026-12-10T11:03:27.4721197Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" ready.
2026-12-10T11:03:27.4722567Z Installing NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/ndk/26.1.10909125
2026-12-10T11:03:27.4723919Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" complete.
2026-12-10T11:03:27.8722165Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" finished.
2026-12-10T11:03:28.2721715Z 
2026-12-10T11:03:28.2739251Z > Configure project :termux:emulator
2026-12-10T11:03:28.2740573Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:28.4721212Z 
2026-12-10T11:03:28.4740316Z > Configure project :termux:shared
2026-12-10T11:03:28.4741478Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:28.5722166Z 
2026-12-10T11:03:28.5750008Z > Configure project :termux:view
2026-12-10T11:03:28.5759783Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:28.6720216Z 
2026-12-10T11:03:28.6721182Z > Configure project :testing:androidTest
2026-12-10T11:03:28.6727470Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:28.7731414Z 
2026-12-10T11:03:28.7736758Z > Configure project :testing:benchmarks
2026-12-10T11:03:28.7739547Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:28.7740916Z WARNING: BuildType 'debug' is both debuggable and has 'isMinifyEnabled' set to true.
2026-12-10T11:03:28.7743094Z Debuggable builds are no longer name minified and all code optimizations and obfuscation will be disabled.
2026-12-10T11:03:28.9721878Z 
2026-12-10T11:03:28.9732558Z > Configure project :testing:lspTest
2026-12-10T11:03:28.9733679Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:28.9734819Z 
2026-12-10T11:03:28.9735322Z > Configure project :testing:unitTest
2026-12-10T11:03:28.9736358Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:29.7720096Z 
2026-12-10T11:03:29.7727302Z > Configure project :utilities:flashbar
2026-12-10T11:03:29.7728212Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:29.8722421Z 
2026-12-10T11:03:29.8723613Z > Configure project :utilities:preferences
2026-12-10T11:03:29.8724666Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:30.0720535Z 
2026-12-10T11:03:30.0721661Z > Configure project :utilities:templates-api
2026-12-10T11:03:30.0722889Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:30.1720618Z 
2026-12-10T11:03:30.1721305Z > Configure project :utilities:templates-impl
2026-12-10T11:03:30.1721979Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:30.1729690Z 
2026-12-10T11:03:30.1730049Z > Configure project :utilities:treeview
2026-12-10T11:03:30.1730707Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:30.2720573Z 
2026-12-10T11:03:30.2721560Z > Configure project :utilities:uidesigner
2026-12-10T11:03:30.2723284Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:30.4720818Z 
2026-12-10T11:03:30.4721815Z > Configure project :utilities:xml-inflater
2026-12-10T11:03:30.4722842Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:30.5720689Z 
2026-12-10T11:03:30.5721737Z > Configure project :xml:aaptcompiler
2026-12-10T11:03:30.5723251Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:30.6728443Z 
2026-12-10T11:03:30.6731197Z > Configure project :xml:lsp
2026-12-10T11:03:30.6732446Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:31.2720576Z 
2026-12-10T11:03:31.2740041Z > Configure project :xml:resources-api
2026-12-10T11:03:31.2749648Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:31.3721126Z 
2026-12-10T11:03:31.3740210Z > Configure project :xml:utils
2026-12-10T11:03:31.3770999Z Signing key not found. Debug signing will be used.
2026-12-10T11:03:48.3723616Z POM relocation to an other version number is not fully supported in Gradle : xml-apis:xml-apis:2.0.2 relocated to xml-apis:xml-apis:1.0.b2.
2026-12-10T11:03:48.3726070Z Please update your dependency to directly use the correct version 'xml-apis:xml-apis:1.0.b2'.
2026-12-10T11:03:48.3727970Z Resolution will only pick dependencies of the relocated element.  Artifacts and other metadata will be ignored.
2026-12-10T11:04:06.5731542Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:53: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.5735916Z 
2026-12-10T11:04:06.5789882Z import java.security.AccessController;
2026-12-10T11:04:06.5790548Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:04:06.5842922Z                     ^
2026-12-10T11:04:06.6751205Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6779578Z import java.security.AccessController;
2026-12-10T11:04:06.6799449Z                     ^
2026-12-10T11:04:06.6830813Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6859622Z import java.security.AccessController;
2026-12-10T11:04:06.6869328Z                     ^
2026-12-10T11:04:06.6900323Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6902090Z import java.security.AccessControlContext;
2026-12-10T11:04:06.6902707Z                     ^
2026-12-10T11:04:06.6904222Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6905532Z import java.security.AccessController;
2026-12-10T11:04:06.6906101Z                     ^
2026-12-10T11:04:06.6907385Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6908613Z import java.security.AccessController;
2026-12-10T11:04:06.6909369Z                     ^
2026-12-10T11:04:06.6911334Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:48: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6913407Z import java.security.AccessController;
2026-12-10T11:04:06.6914206Z                     ^
2026-12-10T11:04:06.6916328Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6918567Z import java.security.AccessControlContext;
2026-12-10T11:04:06.6919518Z                     ^
2026-12-10T11:04:06.6921515Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6923658Z import java.security.AccessController;
2026-12-10T11:04:06.6924394Z                     ^
2026-12-10T11:04:06.6926285Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.6928302Z import java.security.AccessController;
2026-12-10T11:04:06.6929156Z                     ^
2026-12-10T11:04:06.7741946Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serialize/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.7759636Z import java.security.AccessController;
2026-12-10T11:04:06.7789429Z                     ^
2026-12-10T11:04:06.8731651Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/CharInfo.java:54: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.8768339Z import java.security.AccessController;
2026-12-10T11:04:06.8809450Z                     ^
2026-12-10T11:04:06.8841218Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/OutputPropertiesFactory.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:06.8869522Z import java.security.AccessController;
2026-12-10T11:04:06.8879547Z                     ^
2026-12-10T11:04:07.1769109Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/bcel/internal/util/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.1771566Z import java.security.AccessController;
2026-12-10T11:04:07.1799867Z                     ^
2026-12-10T11:04:07.3732073Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/xsltc/trax/TemplatesImpl.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.3740042Z import java.security.AccessController;
2026-12-10T11:04:07.3747091Z                     ^
2026-12-10T11:04:07.4742264Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/utils/SecuritySupport.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.4744614Z import java.security.AccessController;
2026-12-10T11:04:07.4745271Z                     ^
2026-12-10T11:04:07.6739516Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/xinclude/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.6742158Z import java.security.AccessController;
2026-12-10T11:04:07.6742885Z                     ^
2026-12-10T11:04:07.6744964Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/utils/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.6747059Z import java.security.AccessController;
2026-12-10T11:04:07.6747781Z                     ^
2026-12-10T11:04:07.8745417Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:43: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.8809926Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:07.8839596Z                 ^
2026-12-10T11:04:07.8890797Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:60: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.8959809Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:07.8979459Z             ^
2026-12-10T11:04:07.9021072Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:72: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.9060036Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:07.9089519Z                 ^
2026-12-10T11:04:07.9120881Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:86: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.9123085Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:07.9149638Z             ^
2026-12-10T11:04:07.9164612Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:103: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:07.9167609Z                     return new Boolean(f.exists());
2026-12-10T11:04:07.9168476Z                            ^
2026-12-10T11:04:07.9170552Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.9172824Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:07.9174141Z             ^
2026-12-10T11:04:07.9741635Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/NewInstance.java:72: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:07.9759666Z         if (System.getSecurityManager() != null) {
2026-12-10T11:04:07.9789488Z                   ^
2026-12-10T11:04:07.9811456Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:175: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:07.9839723Z                 if (System.getSecurityManager() != null) {
2026-12-10T11:04:07.9849580Z                           ^
2026-12-10T11:04:07.9877308Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:363: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.9899809Z               AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:07.9929550Z               ^
2026-12-10T11:04:07.9940994Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:387: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:07.9969617Z             : (String) AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.0000286Z                        ^
2026-12-10T11:04:08.0021108Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:415: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.0029550Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.0054854Z                 ^
2026-12-10T11:04:08.0741502Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:130: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.0743892Z             String valueUseCompatibleSerialVersionUID = (String) AccessController.doPrivileged(
2026-12-10T11:04:08.0745022Z                                                                  ^
2026-12-10T11:04:08.1731491Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1741304Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1742439Z                 ^
2026-12-10T11:04:08.1744777Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:75: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1747150Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1748155Z             ^
2026-12-10T11:04:08.1750388Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:87: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1765899Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.1767029Z                 ^
2026-12-10T11:04:08.1769302Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1772098Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1774263Z             ^
2026-12-10T11:04:08.1776307Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:118: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.1778539Z                     return new Boolean(f.exists());
2026-12-10T11:04:08.1779933Z                            ^
2026-12-10T11:04:08.1781807Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:116: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1783812Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1784480Z             ^
2026-12-10T11:04:08.1786111Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.1788084Z         if (System.getSecurityManager() != null) {
2026-12-10T11:04:08.1788674Z                   ^
2026-12-10T11:04:08.1790555Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:309: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1792664Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:04:08.1793423Z                    ^
2026-12-10T11:04:08.1795152Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:63: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1797160Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1797861Z                 ^
2026-12-10T11:04:08.1799699Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:76: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1801685Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1802382Z             ^
2026-12-10T11:04:08.1804058Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:88: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1806106Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.1806870Z                 ^
2026-12-10T11:04:08.1808580Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1828035Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.1828835Z                 ^
2026-12-10T11:04:08.1832459Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:117: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1834512Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1835205Z             ^
2026-12-10T11:04:08.1836928Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:135: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1871324Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.1872104Z             ^
2026-12-10T11:04:08.1873830Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:155: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1875849Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1876800Z             ^
2026-12-10T11:04:08.1878466Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:172: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.1884146Z                     return new Boolean(f.exists());
2026-12-10T11:04:08.1884750Z                            ^
2026-12-10T11:04:08.1886541Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:170: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.1888653Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.1909840Z             ^
2026-12-10T11:04:08.2751041Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:259: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.2779697Z         if (System.getSecurityManager() != null) {
2026-12-10T11:04:08.2780665Z                   ^
2026-12-10T11:04:08.2810947Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:350: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.2816477Z         if (System.getSecurityManager() == null) {
2026-12-10T11:04:08.2817447Z                   ^
2026-12-10T11:04:08.2819798Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:390: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2822165Z             AccessControlContext acc) {
2026-12-10T11:04:08.2823014Z             ^
2026-12-10T11:04:08.2825053Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:391: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2827586Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:04:08.2828692Z                ^
2026-12-10T11:04:08.2831003Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2859920Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:04:08.2888726Z               ^
2026-12-10T11:04:08.2891108Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2893633Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:04:08.2904093Z                                          ^
2026-12-10T11:04:08.2906301Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2908870Z             return AccessController.doPrivileged(new PrivilegedAction<XPathFactory>() {
2026-12-10T11:04:08.2910632Z                    ^
2026-12-10T11:04:08.2912737Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2919302Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.2920336Z                 ^
2026-12-10T11:04:08.2922831Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2942585Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.2943663Z             ^
2026-12-10T11:04:08.2945758Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2948401Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.2949715Z                 ^
2026-12-10T11:04:08.2951813Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2953985Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.2954844Z             ^
2026-12-10T11:04:08.2956597Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.2958744Z                     return new Boolean(f.exists());
2026-12-10T11:04:08.2959788Z                            ^
2026-12-10T11:04:08.2961691Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2964141Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.2965565Z             ^
2026-12-10T11:04:08.2967873Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:198: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.2970780Z         if (System.getSecurityManager() != null) {
2026-12-10T11:04:08.2972075Z                   ^
2026-12-10T11:04:08.2974523Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:358: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.2977388Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:04:08.2992397Z                    ^
2026-12-10T11:04:08.3751395Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.3779629Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.3809389Z         ^
2026-12-10T11:04:08.3840930Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:77: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.3869533Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.3899379Z             ^
2026-12-10T11:04:08.3930807Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:89: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.3989637Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.4019345Z                 ^
2026-12-10T11:04:08.4081131Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4139585Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4151842Z             ^
2026-12-10T11:04:08.4200759Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:120: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.4289812Z                     return new Boolean(f.exists());
2026-12-10T11:04:08.4319483Z                            ^
2026-12-10T11:04:08.4340889Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:118: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4379728Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4409371Z             ^
2026-12-10T11:04:08.4440715Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:178: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.4469512Z         if (System.getSecurityManager() != null) {
2026-12-10T11:04:08.4499409Z                   ^
2026-12-10T11:04:08.4530503Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:219: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.4559573Z         if (System.getSecurityManager() == null) {
2026-12-10T11:04:08.4568351Z                   ^
2026-12-10T11:04:08.4570016Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:340: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4571742Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:04:08.4572576Z                    ^
2026-12-10T11:04:08.4574154Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:64: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4575557Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4576291Z         ^
2026-12-10T11:04:08.4578153Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4579921Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4581158Z             ^
2026-12-10T11:04:08.4583763Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4586596Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.4587639Z                 ^
2026-12-10T11:04:08.4589907Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:106: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4592719Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.4593788Z                 ^
2026-12-10T11:04:08.4596138Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4598498Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4599684Z             ^
2026-12-10T11:04:08.4601662Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:138: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4604029Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.4605023Z             ^
2026-12-10T11:04:08.4606911Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:158: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4609426Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4610335Z             ^
2026-12-10T11:04:08.4612218Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:175: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.4614255Z                     return new Boolean(f.exists());
2026-12-10T11:04:08.4615015Z                            ^
2026-12-10T11:04:08.4616954Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:173: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4619384Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4620372Z             ^
2026-12-10T11:04:08.4622304Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:264: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.4627866Z         if (System.getSecurityManager() != null) {
2026-12-10T11:04:08.4628762Z                   ^
2026-12-10T11:04:08.4630964Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:355: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.4633091Z         if (System.getSecurityManager() == null) {
2026-12-10T11:04:08.4633913Z                   ^
2026-12-10T11:04:08.4744802Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:394: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4753301Z             AccessControlContext acc) {
2026-12-10T11:04:08.4754033Z             ^
2026-12-10T11:04:08.4755878Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:395: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4759243Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:04:08.4760115Z                ^
2026-12-10T11:04:08.4761865Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4764259Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:04:08.4765040Z               ^
2026-12-10T11:04:08.4766942Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4772940Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:04:08.4775093Z                                          ^
2026-12-10T11:04:08.4776957Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:416: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4779345Z             return AccessController.doPrivileged(new PrivilegedAction<SchemaFactory>() {
2026-12-10T11:04:08.4780307Z                    ^
2026-12-10T11:04:08.4781986Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4784069Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4784913Z                 ^
2026-12-10T11:04:08.4786767Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4789124Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4789996Z             ^
2026-12-10T11:04:08.4791698Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4793777Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:04:08.4794606Z                 ^
2026-12-10T11:04:08.4796922Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4799093Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4799870Z             ^
2026-12-10T11:04:08.4801610Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.4803556Z                     return new Boolean(f.exists());
2026-12-10T11:04:08.4804233Z                            ^
2026-12-10T11:04:08.4806057Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4808052Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:04:08.4808815Z             ^
2026-12-10T11:04:08.4810689Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:04:08.4812641Z         if (System.getSecurityManager() != null) {
2026-12-10T11:04:08.4813389Z                   ^
2026-12-10T11:04:08.4815204Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:306: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:08.4817594Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:04:08.4818467Z                    ^
2026-12-10T11:04:08.6760399Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:137: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.6770034Z         supportedProps.put(Constants.SAX_FEATURE_PREFIX + Constants.STRING_INTERNING_FEATURE , new Boolean(true));
2026-12-10T11:04:08.6809857Z                                                                                                ^
2026-12-10T11:04:08.6812314Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:139: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.6840321Z         supportedProps.put(Constants.XERCES_FEATURE_PREFIX + Constants.ALLOW_JAVA_ENCODINGS_FEATURE,  new Boolean(true)) ;
2026-12-10T11:04:08.6869802Z                                                                                                       ^
2026-12-10T11:04:08.6901094Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:142: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.6903736Z         supportedProps.put(Constants.READER_IN_DEFINED_STATE, new Boolean(true));
2026-12-10T11:04:08.6929754Z                                                               ^
2026-12-10T11:04:08.6961084Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:143: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.6989835Z         supportedProps.put(Constants.REUSE_INSTANCE, new Boolean(true));
2026-12-10T11:04:08.7019534Z                                                      ^
2026-12-10T11:04:08.7021857Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:144: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:04:08.7024286Z         supportedProps.put(Constants.ZEPHYR_PROPERTY_PREFIX + Constants.STAX_REPORT_CDATA_EVENT , new Boolean(false));
2026-12-10T11:04:08.7025440Z                                                                                                   ^
2026-12-10T11:04:10.4739462Z 
2026-12-10T11:04:10.4770237Z > Task :core:actions:preBuild UP-TO-DATE
2026-12-10T11:04:10.4794080Z > Task :core:actions:preDebugBuild UP-TO-DATE
2026-12-10T11:04:10.6762605Z > Task :core:actions:mergeDebugJniLibFolders
2026-12-10T11:04:10.6799951Z > Task :core:actions:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:04:10.6860441Z > Task :core:actions:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:04:10.7730561Z > Task :utilities:build-info:generateBuildInfo
2026-12-10T11:04:10.7755124Z > Task :core:actions:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:04:10.8736039Z > Task :utilities:build-info:compileJava
2026-12-10T11:04:10.8800073Z > Task :utilities:framework-stubs:compileJava NO-SOURCE
2026-12-10T11:04:10.8801596Z > Task :utilities:shared:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:04:10.8829684Z > Task :utilities:shared:processResources NO-SOURCE
2026-12-10T11:04:10.8859638Z > Task :editor:lexers:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:04:10.8889444Z > Task :editor:lexers:compileKotlin NO-SOURCE
2026-12-10T11:04:15.2730135Z > Task :editor:lexers:compileJava
2026-12-10T11:04:15.2779755Z > Task :editor:lexers:processResources NO-SOURCE
2026-12-10T11:04:15.2809556Z > Task :editor:lexers:classes
2026-12-10T11:04:15.4750216Z > Task :editor:lexers:jar
2026-12-10T11:04:15.4793490Z > Task :logging:logger:processResources NO-SOURCE
2026-12-10T11:04:15.4809179Z > Task :utilities:build-info:processResources NO-SOURCE
2026-12-10T11:04:15.4849599Z > Task :utilities:build-info:classes
2026-12-10T11:04:15.4860559Z > Task :utilities:build-info:jar
2026-12-10T11:04:15.5730634Z > Task :event:eventbus:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:04:15.5759660Z > Task :event:eventbus:compileKotlin NO-SOURCE
2026-12-10T11:04:15.8726668Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses or overrides a deprecated API.
2026-12-10T11:04:15.8728067Z 
2026-12-10T11:04:15.8760021Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:04:15.8760790Z > Task :event:eventbus:compileJava
2026-12-10T11:04:15.8780387Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses unchecked or unsafe operations.
2026-12-10T11:04:15.8789734Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:04:15.8809236Z 
2026-12-10T11:04:15.8885478Z > Task :event:eventbus:processResources NO-SOURCE
2026-12-10T11:04:15.8909580Z > Task :event:eventbus:classes
2026-12-10T11:04:15.8929733Z > Task :event:eventbus:jar
2026-12-10T11:04:15.8969696Z > Task :core:actions:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:04:19.8750084Z > Task :core:actions:generateDebugResValues
2026-12-10T11:04:19.8779983Z > Task :core:actions:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:04:19.8780819Z > Task :core:actions:generateDebugResources
2026-12-10T11:04:19.9730195Z > Task :core:actions:packageDebugResources
2026-12-10T11:04:19.9749677Z > Task :core:common:preBuild UP-TO-DATE
2026-12-10T11:04:19.9776390Z > Task :core:common:preDebugBuild UP-TO-DATE
2026-12-10T11:04:20.1731797Z > Task :core:common:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:04:20.1759923Z > Task :core:common:generateDebugResValues
2026-12-10T11:04:20.2726536Z > Task :core:common:generateDebugResources
2026-12-10T11:04:20.9730297Z > Task :core:common:packageDebugResources
2026-12-10T11:04:20.9743039Z > Task :core:resources:preBuild UP-TO-DATE
2026-12-10T11:04:20.9743985Z > Task :core:resources:preDebugBuild UP-TO-DATE
2026-12-10T11:04:21.0727466Z Note: Some input files use or override a deprecated API.
2026-12-10T11:04:21.0728053Z 
2026-12-10T11:04:21.0759677Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:04:21.0760467Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:04:21.0806557Z Note: Some input files additionally use or override a deprecated API that is marked for removal.
2026-12-10T11:04:21.0829691Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:04:21.0856138Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:04:21.0856785Z 100 warnings
2026-12-10T11:04:21.0857531Z only showing the first 100 warnings, of 102 total; use -Xmaxwarns if you would like to see more
2026-12-10T11:04:21.9720849Z 
2026-12-10T11:04:21.9723662Z > Task :core:resources:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:04:21.9761448Z > Task :core:resources:generateDebugResValues
2026-12-10T11:04:21.9794151Z > Task :core:resources:generateDebugResources
2026-12-10T11:04:22.8740600Z > Task :core:resources:packageDebugResources
2026-12-10T11:04:23.2740146Z > Task :core:resources:dataBindingGenBaseClassesDebug
2026-12-10T11:04:23.2743230Z > Task :build-deps:jaxp:processResources
2026-12-10T11:04:23.2744130Z > Task :build-deps:jaxp:classes
2026-12-10T11:04:23.7801042Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:20: error: package ch.qos.logback.core does not exist
2026-12-10T11:04:23.7802826Z 
2026-12-10T11:04:23.7809641Z import ch.qos.logback.core.UnsynchronizedAppenderBase;
2026-12-10T11:04:23.7810291Z > Task :logging:logger:compileJava FAILED
2026-12-10T11:04:23.7889639Z                           ^
2026-12-10T11:04:23.7950438Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:40: error: cannot find symbol
2026-12-10T11:04:23.7993395Z public class LogcatAppender extends UnsynchronizedAppenderBase<ILoggingEvent> {
2026-12-10T11:04:23.8070126Z                                     ^
2026-12-10T11:04:23.8109768Z   symbol: class UnsynchronizedAppenderBase
2026-12-10T11:04:23.8190839Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/IDELogFormatEncoder.java:21: error: package ch.qos.logback.core.encoder does not exist
2026-12-10T11:04:23.8249696Z import ch.qos.logback.core.encoder.LayoutWrappingEncoder;
2026-12-10T11:04:23.8309545Z                                   ^
2026-12-10T11:04:23.8370506Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/IDELogFormatEncoder.java:28: error: cannot find symbol
2026-12-10T11:04:23.8429831Z public class IDELogFormatEncoder extends LayoutWrappingEncoder<ILoggingEvent> {
2026-12-10T11:04:23.8470394Z                                          ^
2026-12-10T11:04:23.8539517Z   symbol: class LayoutWrappingEncoder
2026-12-10T11:04:23.8590728Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/ThreadTimeEncoder.java:21: error: package ch.qos.logback.core.encoder does not exist
2026-12-10T11:04:23.8659858Z import ch.qos.logback.core.encoder.EncoderBase;
2026-12-10T11:04:23.8719505Z                                   ^
2026-12-10T11:04:23.8780387Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/ThreadTimeEncoder.java:33: error: cannot find symbol
2026-12-10T11:04:23.8839763Z public class ThreadTimeEncoder extends EncoderBase<ILoggingEvent> {
2026-12-10T11:04:23.8899600Z                                        ^
2026-12-10T11:04:23.8929420Z   symbol: class EncoderBase
2026-12-10T11:04:23.8960638Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/IDELogFormatLayout.java:23: error: package ch.qos.logback.core does not exist
2026-12-10T11:04:23.8985019Z import ch.qos.logback.core.LayoutBase;
2026-12-10T11:04:23.8999522Z                           ^
2026-12-10T11:04:23.9000976Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/IDELogFormatLayout.java:33: error: cannot find symbol
2026-12-10T11:04:23.9002661Z public class IDELogFormatLayout extends LayoutBase<ILoggingEvent> {
2026-12-10T11:04:23.9003400Z                                         ^
2026-12-10T11:04:23.9003947Z   symbol: class LayoutBase
2026-12-10T11:04:23.9005518Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:21: error: package ch.qos.logback.core does not exist
2026-12-10T11:04:23.9025497Z import ch.qos.logback.core.UnsynchronizedAppenderBase;
2026-12-10T11:04:23.9049385Z                           ^
2026-12-10T11:04:23.9100440Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:22: error: package ch.qos.logback.core.encoder does not exist
2026-12-10T11:04:23.9121135Z import ch.qos.logback.core.encoder.Encoder;
2026-12-10T11:04:23.9148499Z                                   ^
2026-12-10T11:04:23.9220407Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:30: error: cannot find symbol
2026-12-10T11:04:23.9299789Z public class StdErrAppender extends UnsynchronizedAppenderBase<ILoggingEvent> {
2026-12-10T11:04:23.9379467Z                                     ^
2026-12-10T11:04:23.9380472Z   symbol: class UnsynchronizedAppenderBase
2026-12-10T11:04:23.9410347Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:32: error: cannot find symbol
2026-12-10T11:04:23.9411821Z   private Encoder<ILoggingEvent> encoder = null;
2026-12-10T11:04:23.9412428Z           ^
2026-12-10T11:04:23.9412846Z   symbol:   class Encoder
2026-12-10T11:04:23.9413348Z   location: class StdErrAppender
2026-12-10T11:04:23.9414965Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:66: error: cannot find symbol
2026-12-10T11:04:23.9416363Z       Encoder<ILoggingEvent> encoder
2026-12-10T11:04:23.9416897Z       ^
2026-12-10T11:04:23.9417295Z   symbol:   class Encoder
2026-12-10T11:04:23.9417795Z   location: class StdErrAppender
2026-12-10T11:04:23.9419285Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:77: error: cannot find symbol
2026-12-10T11:04:23.9420735Z   public Encoder<ILoggingEvent> getEncoder() {
2026-12-10T11:04:23.9421320Z          ^
2026-12-10T11:04:23.9421721Z   symbol:   class Encoder
2026-12-10T11:04:23.9422215Z   location: class StdErrAppender
2026-12-10T11:04:23.9423905Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:53: error: method does not override or implement a method from a supertype
2026-12-10T11:04:23.9499450Z   @Override
2026-12-10T11:04:23.9529429Z   ^
2026-12-10T11:04:23.9530649Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:58: error: cannot find symbol
2026-12-10T11:04:23.9532275Z       addInfo("Appender [" + name + "] is not running on Android. Skipping init.");
2026-12-10T11:04:23.9533056Z                              ^
2026-12-10T11:04:23.9533560Z   symbol:   variable name
2026-12-10T11:04:23.9534106Z   location: class LogcatAppender
2026-12-10T11:04:23.9535433Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:62: error: cannot find symbol
2026-12-10T11:04:23.9536889Z     if ((this.encoder == null) || (this.encoder.getLayout() == null)) {
2026-12-10T11:04:23.9537631Z                                                ^
2026-12-10T11:04:23.9559483Z   symbol:   method getLayout()
2026-12-10T11:04:23.9619675Z   location: variable encoder of type IDELogFormatEncoder
2026-12-10T11:04:23.9621162Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:63: error: cannot find symbol
2026-12-10T11:04:23.9622722Z       addError("No layout set for the appender named [" + name + "].");
2026-12-10T11:04:23.9623488Z                                                           ^
2026-12-10T11:04:23.9624078Z   symbol:   variable name
2026-12-10T11:04:23.9624597Z   location: class LogcatAppender
2026-12-10T11:04:23.9625848Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:67: error: cannot find symbol
2026-12-10T11:04:23.9627137Z     super.start();
2026-12-10T11:04:23.9627531Z     ^
2026-12-10T11:04:23.9627901Z   symbol:   variable super
2026-12-10T11:04:23.9628388Z   location: class LogcatAppender
2026-12-10T11:04:23.9630497Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:70: error: method does not override or implement a method from a supertype
2026-12-10T11:04:23.9631976Z   @Override
2026-12-10T11:04:23.9632359Z   ^
2026-12-10T11:04:23.9633552Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:72: error: cannot find symbol
2026-12-10T11:04:23.9634906Z     return super.isStarted() && isAndroid;
2026-12-10T11:04:23.9635728Z            ^
2026-12-10T11:04:23.9636141Z   symbol:   variable super
2026-12-10T11:04:23.9636642Z   location: class LogcatAppender
2026-12-10T11:04:23.9638192Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:80: error: method does not override or implement a method from a supertype
2026-12-10T11:04:23.9639921Z   @Override
2026-12-10T11:04:23.9640286Z   ^
2026-12-10T11:04:23.9641741Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:91: error: cannot access DeferredProcessingAware
2026-12-10T11:04:23.9643360Z     String tag = LogUtils.processLogTag(event.getLoggerName());
2026-12-10T11:04:23.9644073Z                                              ^
2026-12-10T11:04:23.9644885Z   class file for ch.qos.logback.core.spi.DeferredProcessingAware not found
2026-12-10T11:04:23.9646356Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:97: error: cannot find symbol
2026-12-10T11:04:23.9699649Z           Log.v(tag, this.encoder.getLayout().doLayout(event));
2026-12-10T11:04:23.9752745Z                                  ^
2026-12-10T11:04:23.9809561Z   symbol:   method getLayout()
2026-12-10T11:04:23.9869654Z   location: variable encoder of type IDELogFormatEncoder
2026-12-10T11:04:23.9910943Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:103: error: cannot find symbol
2026-12-10T11:04:23.9949845Z           Log.d(tag, this.encoder.getLayout().doLayout(event));
2026-12-10T11:04:23.9979560Z                                  ^
2026-12-10T11:04:23.9989532Z   symbol:   method getLayout()
2026-12-10T11:04:24.0009673Z   location: variable encoder of type IDELogFormatEncoder
2026-12-10T11:04:24.0040400Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:109: error: cannot find symbol
2026-12-10T11:04:24.0059597Z           Log.i(tag, this.encoder.getLayout().doLayout(event));
2026-12-10T11:04:24.0089508Z                                  ^
2026-12-10T11:04:24.0099585Z   symbol:   method getLayout()
2026-12-10T11:04:24.0129607Z   location: variable encoder of type IDELogFormatEncoder
2026-12-10T11:04:24.0150371Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:115: error: cannot find symbol
2026-12-10T11:04:24.0159824Z           Log.w(tag, this.encoder.getLayout().doLayout(event));
2026-12-10T11:04:24.0189584Z                                  ^
2026-12-10T11:04:24.0209443Z   symbol:   method getLayout()
2026-12-10T11:04:24.0249589Z   location: variable encoder of type IDELogFormatEncoder
2026-12-10T11:04:24.0251572Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/LogcatAppender.java:121: error: cannot find symbol
2026-12-10T11:04:24.0279807Z           Log.e(tag, this.encoder.getLayout().doLayout(event));
2026-12-10T11:04:24.0299457Z                                  ^
2026-12-10T11:04:24.0329419Z   symbol:   method getLayout()
2026-12-10T11:04:24.0339728Z   location: variable encoder of type IDELogFormatEncoder
2026-12-10T11:04:24.0370454Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/IDELogFormatEncoder.java:32: error: cannot find symbol
2026-12-10T11:04:24.0389516Z     setLayout(new IDELogFormatLayout());
2026-12-10T11:04:24.0419428Z     ^
2026-12-10T11:04:24.0429640Z   symbol:   method setLayout(IDELogFormatLayout)
2026-12-10T11:04:24.0459784Z   location: class IDELogFormatEncoder
2026-12-10T11:04:24.0467364Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/ThreadTimeEncoder.java:35: error: method does not override or implement a method from a supertype
2026-12-10T11:04:24.0499401Z   @Override
2026-12-10T11:04:24.0520060Z   ^
2026-12-10T11:04:24.0530677Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/ThreadTimeEncoder.java:40: error: method does not override or implement a method from a supertype
2026-12-10T11:04:24.0559432Z   @Override
2026-12-10T11:04:24.0581492Z   ^
2026-12-10T11:04:24.0611020Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/ThreadTimeEncoder.java:65: error: method does not override or implement a method from a supertype
2026-12-10T11:04:24.0619418Z   @Override
2026-12-10T11:04:24.0649440Z   ^
2026-12-10T11:04:24.0670994Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/encoder/IDELogFormatLayout.java:46: error: method does not override or implement a method from a supertype
2026-12-10T11:04:24.0699772Z   @Override
2026-12-10T11:04:24.0709459Z   ^
2026-12-10T11:04:24.0740674Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:34: error: method does not override or implement a method from a supertype
2026-12-10T11:04:24.0759719Z   @Override
2026-12-10T11:04:24.0789568Z   ^
2026-12-10T11:04:24.0800230Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:37: error: cannot find symbol
2026-12-10T11:04:24.0829642Z       addWarn("No encoder set for the appender named [" + name
2026-12-10T11:04:24.0849615Z                                                           ^
2026-12-10T11:04:24.0859421Z   symbol:   variable name
2026-12-10T11:04:24.0885362Z   location: class StdErrAppender
2026-12-10T11:04:24.0910353Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:42: error: cannot find symbol
2026-12-10T11:04:24.0939558Z     super.start();
2026-12-10T11:04:24.0949409Z     ^
2026-12-10T11:04:24.0979474Z   symbol:   variable super
2026-12-10T11:04:24.0999446Z   location: class StdErrAppender
2026-12-10T11:04:24.1020571Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:45: error: method does not override or implement a method from a supertype
2026-12-10T11:04:24.1022299Z   @Override
2026-12-10T11:04:24.1069803Z   ^
2026-12-10T11:04:24.1090336Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:47: error: cannot find symbol
2026-12-10T11:04:24.1091851Z     if (!isStarted()) {
2026-12-10T11:04:24.1129424Z          ^
2026-12-10T11:04:24.1153416Z   symbol:   method isStarted()
2026-12-10T11:04:24.1179558Z   location: class StdErrAppender
2026-12-10T11:04:24.1200375Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/StdErrAppender.java:56: error: cannot find symbol
2026-12-10T11:04:24.1201885Z       addError("Failed to write to stderr", e);
2026-12-10T11:04:24.1202480Z       ^
2026-12-10T11:04:24.1202964Z   symbol:   method addError(String,IOException)
2026-12-10T11:04:24.1203624Z   location: class StdErrAppender
2026-12-10T11:04:24.1205312Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/JvmStdErrAppender.java:37: error: method does not override or implement a method from a supertype
2026-12-10T11:04:24.1206998Z   @Override
2026-12-10T11:04:24.1207410Z   ^
2026-12-10T11:04:24.1208662Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logger/src/main/java/com/itsaky/androidide/logging/JvmStdErrAppender.java:39: error: cannot find symbol
2026-12-10T11:04:24.1210299Z     return super.isStarted()
2026-12-10T11:04:24.1210812Z                 ^
2026-12-10T11:04:24.1211286Z   symbol: method isStarted()
2026-12-10T11:04:24.1211805Z 41 errors
2026-12-10T11:04:24.1729705Z 
2026-12-10T11:04:24.1739979Z > Task :build-deps:jaxp:jar
2026-12-10T11:04:25.5733381Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.5735264Z 
2026-12-10T11:04:25.5761907Z import java.security.AccessController;
2026-12-10T11:04:25.5762631Z > Task :build-deps:java-compiler:compileJava
2026-12-10T11:04:25.5789916Z                     ^
2026-12-10T11:04:25.5790566Z 
2026-12-10T11:04:25.5807665Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jimage/BasicImageReader.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.5810135Z > Task :build-deps:javapoet:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:04:25.5827793Z > Task :build-deps:javapoet:compileKotlin NO-SOURCE
2026-12-10T11:04:25.5859631Z import java.security.AccessController;
2026-12-10T11:04:25.5889966Z                     ^
2026-12-10T11:04:25.5920804Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/JrtFileSystemProvider.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.5949500Z import java.security.AccessController;
2026-12-10T11:04:25.5980821Z                     ^
2026-12-10T11:04:25.6010975Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/SystemImage.java:34: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.6039527Z import java.security.AccessController;
2026-12-10T11:04:25.6069449Z                     ^
2026-12-10T11:04:25.6094083Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:93: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.6129662Z     private static final boolean isWindows = AccessController.doPrivileged(
2026-12-10T11:04:25.6149707Z                                              ^
2026-12-10T11:04:25.6181120Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:122: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.6209628Z         boolean writeable = AccessController.doPrivileged(
2026-12-10T11:04:25.6239469Z                             ^
2026-12-10T11:04:25.6248276Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:291: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.6269907Z             AccessController.doPrivileged((PrivilegedExceptionAction<Void>) () -> {
2026-12-10T11:04:25.6299462Z             ^
2026-12-10T11:04:25.6330910Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:326: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:25.6359521Z                     AccessController.doPrivileged(
2026-12-10T11:04:25.6389462Z                     ^
2026-12-10T11:04:25.6411637Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:04:25.6429667Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:04:25.6479404Z 8 warnings
2026-12-10T11:04:26.0740261Z > Task :build-deps:javapoet:compileJava
2026-12-10T11:04:26.0749671Z > Task :build-deps:javapoet:processResources NO-SOURCE
2026-12-10T11:04:26.0769473Z > Task :build-deps:javapoet:classes
2026-12-10T11:04:26.0770076Z > Task :build-deps:javapoet:jar
2026-12-10T11:04:26.0771290Z > Task :build-deps:layoutlib-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:04:26.0772216Z > Task :build-deps:layoutlib-api:compileKotlin NO-SOURCE
2026-12-10T11:04:26.5721559Z > Task :build-deps:layoutlib-api:compileJava
2026-12-10T11:04:26.5759754Z > Task :build-deps:layoutlib-api:processResources NO-SOURCE
2026-12-10T11:04:26.5760665Z > Task :build-deps:layoutlib-api:classes
2026-12-10T11:04:26.5790214Z > Task :build-deps:layoutlib-api:jar
2026-12-10T11:04:26.7722803Z > Task :build-deps:jdk-compiler:compileProperties
2026-12-10T11:04:28.7731592Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:35: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:28.7733371Z 
2026-12-10T11:04:28.7749788Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:04:28.7750856Z import java.security.AccessControlContext;
2026-12-10T11:04:28.7779606Z                     ^
2026-12-10T11:04:28.7811105Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:36: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:28.7832377Z import java.security.AccessController;
2026-12-10T11:04:28.7839593Z                     ^
2026-12-10T11:04:32.9722596Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:145: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:32.9728272Z         final AccessControlContext acc;
2026-12-10T11:04:32.9729254Z               ^
2026-12-10T11:04:32.9731120Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:150: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:32.9733399Z                 AccessControlContext acc) {
2026-12-10T11:04:32.9734245Z                 ^
2026-12-10T11:04:32.9736383Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:161: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:04:32.9738701Z                 AccessControlContext acc) {
2026-12-10T11:04:32.9739792Z                 ^
2026-12-10T11:04:32.9741870Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:202: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:32.9744247Z                     result = AccessController.doPrivileged(pa, acc);
2026-12-10T11:04:32.9745257Z                              ^
2026-12-10T11:04:32.9747432Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:248: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:04:32.9749992Z                     p = AccessController.doPrivileged(pa, acc);
2026-12-10T11:04:32.9750934Z                         ^
2026-12-10T11:04:33.6721738Z Note: Some input files use or override a deprecated API.
2026-12-10T11:04:33.6722583Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:04:33.6724750Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:04:33.6725547Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:04:33.6726169Z 7 warnings
2026-12-10T11:04:34.2719998Z 
2026-12-10T11:04:34.2722412Z > Task :build-deps:javac:compileJava NO-SOURCE
2026-12-10T11:04:34.2723382Z > Task :build-deps:javac:processResources NO-SOURCE
2026-12-10T11:04:34.2724262Z > Task :build-deps:javac:classes UP-TO-DATE
2026-12-10T11:04:34.2725463Z > Task :build-deps:javac:jar
2026-12-10T11:04:34.2726221Z > Task :build-deps:jdk-compiler:processResources
2026-12-10T11:04:34.2727030Z > Task :build-deps:jdk-compiler:classes
2026-12-10T11:04:34.7721497Z > Task :build-deps:jdk-compiler:jar
2026-12-10T11:04:34.7726038Z > Task :build-deps:java-compiler:processResources NO-SOURCE
2026-12-10T11:04:34.7727146Z > Task :build-deps:java-compiler:classes
2026-12-10T11:04:34.7728351Z > Task :build-deps:java-compiler:jar
2026-12-10T11:04:34.7729547Z > Task :build-deps:google-java-format:preBuild UP-TO-DATE
2026-12-10T11:04:34.7730687Z > Task :build-deps:google-java-format:preDebugBuild UP-TO-DATE
2026-12-10T11:04:34.7731786Z > Task :build-deps:google-java-format:generateDebugResValues
2026-12-10T11:04:34.8759638Z > Task :build-deps:google-java-format:extractDebugSupportedLocales
2026-12-10T11:04:34.8798811Z > Task :build-deps:appintro:preBuild UP-TO-DATE
2026-12-10T11:04:34.8807480Z > Task :build-deps:appintro:preDebugBuild UP-TO-DATE
2026-12-10T11:04:34.8808480Z > Task :build-deps:appintro:generateDebugResValues
2026-12-10T11:04:34.8809593Z > Task :build-deps:appintro:extractDebugSupportedLocales
2026-12-10T11:04:34.8810632Z > Task :build-deps:google-java-format:generateDebugResources
2026-12-10T11:04:34.8811613Z > Task :build-deps:google-java-format:packageDebugResources
2026-12-10T11:04:34.8812525Z > Task :build-deps:appintro:generateDebugResources
2026-12-10T11:04:35.0750184Z > Task :build-deps:appintro:packageDebugResources
2026-12-10T11:04:35.0751256Z > Task :build-deps:google-java-format:writeDebugAarMetadata
2026-12-10T11:04:35.0779760Z > Task :build-deps:appintro:writeDebugAarMetadata
2026-12-10T11:04:35.0782062Z > Task :build-deps:google-java-format:extractDeepLinksDebug
2026-12-10T11:04:35.0809647Z > Task :build-deps:appintro:extractDeepLinksDebug
2026-12-10T11:04:35.1721320Z > Task :build-deps:appintro:processDebugManifest
2026-12-10T11:04:35.1730151Z > Task :build-deps:google-java-format:processDebugManifest
2026-12-10T11:04:35.5720512Z > Task :build-deps:google-java-format:parseDebugLocalResources
2026-12-10T11:04:35.5722137Z > Task :build-deps:appintro:parseDebugLocalResources
2026-12-10T11:04:35.8740362Z > Task :build-deps:google-java-format:compileDebugLibraryResources
2026-12-10T11:04:35.8762298Z > Task :build-deps:google-java-format:generateDebugRFile
2026-12-10T11:04:35.8769948Z > Task :build-deps:appintro:generateDebugRFile
2026-12-10T11:04:36.0720999Z > Task :build-deps:appintro:compileDebugLibraryResources
2026-12-10T11:04:36.1740031Z > Task :build-deps:jdt:compileJava
2026-12-10T11:04:36.1740508Z > Task :build-deps:jdt:processResources NO-SOURCE
2026-12-10T11:04:36.1740905Z > Task :build-deps:jdt:classes
2026-12-10T11:04:36.1741232Z > Task :build-deps:jdt:jar
2026-12-10T11:04:36.3729606Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/fuzzysearch/src/main/java/com/itsaky/androidide/fuzzysearch/algorithms/Utils.java uses unchecked or unsafe operations.
2026-12-10T11:04:36.3732117Z 
2026-12-10T11:04:36.3732933Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:04:36.3759708Z > Task :build-deps:fuzzysearch:compileJava
2026-12-10T11:04:36.3789326Z 
2026-12-10T11:04:36.3807205Z > Task :build-deps:fuzzysearch:processResources NO-SOURCE
2026-12-10T11:04:36.3819542Z > Task :build-deps:fuzzysearch:classes
2026-12-10T11:04:36.3849549Z > Task :build-deps:fuzzysearch:jar
2026-12-10T11:04:36.3879582Z > Task :build-deps:jdk-jdeps:compileProperties
2026-12-10T11:04:38.1721261Z > Task :build-deps:jdk-jdeps:compileJava
2026-12-10T11:04:38.2720794Z > Task :build-deps:jdk-jdeps:processResources
2026-12-10T11:04:38.2721855Z > Task :build-deps:jdk-jdeps:classes
2026-12-10T11:04:38.2722778Z > Task :build-deps:jdk-jdeps:jar
2026-12-10T11:04:38.8741249Z > Task :build-deps:appintro:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:04:38.8759915Z > Task :build-deps:google-java-format:javaPreCompileDebug
2026-12-10T11:04:46.3733991Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2337: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier
2026-12-10T11:04:46.3738265Z 
2026-12-10T11:04:46.3770241Z   abstract static class AnnotationOrModifier implements Comparable<AnnotationOrModifier> {
2026-12-10T11:04:46.3771443Z > Task :build-deps:google-java-format:compileDebugJavaWithJavac
2026-12-10T11:04:46.3779710Z                   ^
2026-12-10T11:04:46.3812165Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2393: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations
2026-12-10T11:04:46.3831398Z   abstract static class DeclarationModifiersAndTypeAnnotations {
2026-12-10T11:04:46.3868509Z                   ^
2026-12-10T11:04:47.1720901Z Note: Some input files use or override a deprecated API.
2026-12-10T11:04:47.1779966Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:04:47.1823346Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:04:47.1839544Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:04:47.1869492Z 2 warnings
2026-12-10T11:04:50.1733956Z 
2026-12-10T11:04:50.1780306Z > Task :build-deps:appintro:javaPreCompileDebug
2026-12-10T11:04:50.1859742Z > Task :build-deps:google-java-format:mergeDebugShaders
2026-12-10T11:04:50.1904776Z > Task :build-deps:google-java-format:compileDebugShaders NO-SOURCE
2026-12-10T11:04:50.1969692Z > Task :build-deps:google-java-format:generateDebugAssets UP-TO-DATE
2026-12-10T11:04:50.2000094Z > Task :build-deps:google-java-format:bundleLibCompileToJarDebug
2026-12-10T11:04:50.2029510Z > Task :build-deps:google-java-format:packageDebugAssets
2026-12-10T11:04:50.2089575Z > Task :build-deps:appintro:mergeDebugShaders
2026-12-10T11:04:50.2149618Z > Task :build-deps:appintro:compileDebugShaders NO-SOURCE
2026-12-10T11:04:50.2179552Z > Task :build-deps:appintro:generateDebugAssets UP-TO-DATE
2026-12-10T11:04:50.2750052Z > Task :build-deps:appintro:packageDebugAssets
2026-12-10T11:04:50.2750969Z > Task :build-deps:google-java-format:processDebugJavaRes
2026-12-10T11:04:50.2819729Z > Task :build-deps:google-java-format:mergeDebugJniLibFolders
2026-12-10T11:04:50.2869669Z > Task :build-deps:google-java-format:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:04:50.2909620Z > Task :build-deps:google-java-format:bundleLibRuntimeToJarDebug
2026-12-10T11:04:50.2993864Z > Task :build-deps:google-java-format:copyDebugJniLibsProjectOnly
2026-12-10T11:04:50.3043037Z > Task :build-deps:appintro:mergeDebugJniLibFolders
2026-12-10T11:04:50.3069736Z > Task :build-deps:appintro:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:04:50.3109660Z > Task :build-deps:appintro:copyDebugJniLibsProjectOnly
2026-12-10T11:04:50.5720643Z > Task :build-deps:appintro:compileDebugKotlin
2026-12-10T11:04:50.6750526Z > Task :build-deps:appintro:compileDebugJavaWithJavac NO-SOURCE
2026-12-10T11:04:50.6809928Z > Task :build-deps:appintro:bundleLibCompileToJarDebug
2026-12-10T11:04:50.6869932Z > Task :build-deps:appintro:processDebugJavaRes
2026-12-10T11:04:50.6901505Z > Task :build-deps:appintro:bundleLibRuntimeToJarDebug
2026-12-10T11:04:50.7730656Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796900537051.json
2026-12-10T11:04:50.8779642Z 
2026-12-10T11:04:50.8809883Z FAILURE: Build failed with an exception.
2026-12-10T11:04:50.8810842Z 
2026-12-10T11:04:50.8810861Z 
2026-12-10T11:04:50.8835223Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T11:04:50.8839527Z * What went wrong:
2026-12-10T11:04:50.8859186Z 
2026-12-10T11:04:50.8899666Z Execution failed for task ':logging:logger:compileJava'.
2026-12-10T11:04:50.8900999Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T11:04:50.8920378Z > Compilation failed; see the compiler error output for details.
2026-12-10T11:04:50.8949299Z 
2026-12-10T11:04:50.8949455Z 
2026-12-10T11:04:50.8979593Z * Try:
2026-12-10T11:04:50.8989495Z > Run with --info option to get more log output.
2026-12-10T11:04:50.8990934Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T11:04:50.9009452Z > Run with --scan to get full insights.
2026-12-10T11:04:50.9010150Z 114 actionable tasks: 114 executed
2026-12-10T11:04:50.9048799Z 
2026-12-10T11:04:50.9079658Z * Exception is:
2026-12-10T11:04:50.9103716Z org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':logging:logger:compileJava'.
2026-12-10T11:04:50.9110810Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.lambda$executeIfValid$1(ExecuteActionsTaskExecuter.java:130)
2026-12-10T11:04:50.9138678Z 	at org.gradle.internal.Try$Failure.ifSuccessfulOrElse(Try.java:282)
2026-12-10T11:04:50.9161479Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:128)
2026-12-10T11:04:50.9190101Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:04:50.9280916Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:04:50.9310263Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:04:50.9339294Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:04:50.9360180Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:04:50.9500227Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:04:50.9521739Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:04:50.9540117Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:04:50.9620060Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:04:50.9650415Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:04:50.9652736Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:04:50.9654697Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:04:50.9656618Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9658482Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:04:50.9660516Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9662397Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:04:50.9664165Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:04:50.9666391Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:04:50.9668341Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:04:50.9670617Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:04:50.9673121Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:04:50.9675596Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:04:50.9677440Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:04:50.9679589Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:04:50.9680665Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:04:50.9681486Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:04:50.9682244Z 	at org.gradle.execution.plan.DefaultPlanExecutor.process(DefaultPlanExecutor.java:116)
2026-12-10T11:04:50.9683106Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph.executeWithServices(DefaultTaskExecutionGraph.java:138)
2026-12-10T11:04:50.9684053Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph.execute(DefaultTaskExecutionGraph.java:123)
2026-12-10T11:04:50.9684891Z 	at org.gradle.execution.SelectedTaskExecutionAction.execute(SelectedTaskExecutionAction.java:35)
2026-12-10T11:04:50.9685683Z 	at org.gradle.execution.DryRunBuildExecutionAction.execute(DryRunBuildExecutionAction.java:51)
2026-12-10T11:04:50.9686648Z 	at org.gradle.execution.BuildOperationFiringBuildWorkerExecutor$ExecuteTasks.call(BuildOperationFiringBuildWorkerExecutor.java:54)
2026-12-10T11:04:50.9687738Z 	at org.gradle.execution.BuildOperationFiringBuildWorkerExecutor$ExecuteTasks.call(BuildOperationFiringBuildWorkerExecutor.java:43)
2026-12-10T11:04:50.9688866Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:04:50.9691277Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:04:50.9693118Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:04:50.9694754Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9696385Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:04:50.9698015Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9699792Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:04:50.9701523Z 	at org.gradle.execution.BuildOperationFiringBuildWorkerExecutor.execute(BuildOperationFiringBuildWorkerExecutor.java:40)
2026-12-10T11:04:50.9703464Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$executeTasks$10(DefaultBuildLifecycleController.java:313)
2026-12-10T11:04:50.9705213Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T11:04:50.9706763Z 	at org.gradle.internal.model.StateTransitionController.lambda$tryTransition$8(StateTransitionController.java:177)
2026-12-10T11:04:50.9708191Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T11:04:50.9710077Z 	at org.gradle.internal.model.StateTransitionController.tryTransition(StateTransitionController.java:177)
2026-12-10T11:04:50.9711733Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.executeTasks(DefaultBuildLifecycleController.java:304)
2026-12-10T11:04:50.9713579Z 	at org.gradle.internal.build.DefaultBuildWorkGraphController$DefaultBuildWorkGraph.runWork(DefaultBuildWorkGraphController.java:220)
2026-12-10T11:04:50.9715528Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T11:04:50.9717119Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T11:04:50.9718735Z 	at org.gradle.composite.internal.DefaultBuildController.doRun(DefaultBuildController.java:181)
2026-12-10T11:04:50.9720424Z 	at org.gradle.composite.internal.DefaultBuildController.access$000(DefaultBuildController.java:50)
2026-12-10T11:04:50.9722216Z 	at org.gradle.composite.internal.DefaultBuildController$BuildOpRunnable.lambda$run$0(DefaultBuildController.java:198)
2026-12-10T11:04:50.9723929Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:04:50.9725450Z 	at org.gradle.composite.internal.DefaultBuildController$BuildOpRunnable.run(DefaultBuildController.java:198)
2026-12-10T11:04:50.9727019Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:04:50.9728478Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:04:50.9730319Z Caused by: org.gradle.api.internal.tasks.compile.CompilationFailedException: Compilation failed; see the compiler error output for details.
2026-12-10T11:04:50.9731953Z 	at org.gradle.api.internal.tasks.compile.JdkJavaCompiler.execute(JdkJavaCompiler.java:61)
2026-12-10T11:04:50.9733226Z 	at org.gradle.api.internal.tasks.compile.JdkJavaCompiler.execute(JdkJavaCompiler.java:41)
2026-12-10T11:04:50.9734914Z 	at org.gradle.api.internal.tasks.compile.NormalizingJavaCompiler.delegateAndHandleErrors(NormalizingJavaCompiler.java:98)
2026-12-10T11:04:50.9736817Z 	at org.gradle.api.internal.tasks.compile.NormalizingJavaCompiler.execute(NormalizingJavaCompiler.java:52)
2026-12-10T11:04:50.9738437Z 	at org.gradle.api.internal.tasks.compile.NormalizingJavaCompiler.execute(NormalizingJavaCompiler.java:38)
2026-12-10T11:04:50.9740313Z 	at org.gradle.api.internal.tasks.compile.AnnotationProcessorDiscoveringCompiler.execute(AnnotationProcessorDiscoveringCompiler.java:52)
2026-12-10T11:04:50.9743819Z 	at org.gradle.api.internal.tasks.compile.AnnotationProcessorDiscoveringCompiler.execute(AnnotationProcessorDiscoveringCompiler.java:38)
2026-12-10T11:04:50.9745856Z 	at org.gradle.api.internal.tasks.compile.ModuleApplicationNameWritingCompiler.execute(ModuleApplicationNameWritingCompiler.java:46)
2026-12-10T11:04:50.9747783Z 	at org.gradle.api.internal.tasks.compile.ModuleApplicationNameWritingCompiler.execute(ModuleApplicationNameWritingCompiler.java:36)
2026-12-10T11:04:50.9749680Z 	at org.gradle.jvm.toolchain.internal.DefaultToolchainJavaCompiler.execute(DefaultToolchainJavaCompiler.java:57)
2026-12-10T11:04:50.9751106Z 	at org.gradle.api.tasks.compile.JavaCompile.lambda$createToolchainCompiler$3(JavaCompile.java:202)
2026-12-10T11:04:50.9752443Z 	at org.gradle.api.internal.tasks.compile.CleaningJavaCompiler.execute(CleaningJavaCompiler.java:53)
2026-12-10T11:04:50.9754207Z 	at org.gradle.api.internal.tasks.compile.incremental.IncrementalCompilerFactory.lambda$createRebuildAllCompiler$0(IncrementalCompilerFactory.java:52)
2026-12-10T11:04:50.9756001Z 	at org.gradle.api.internal.tasks.compile.incremental.SelectiveCompiler.execute(SelectiveCompiler.java:70)
2026-12-10T11:04:50.9757466Z 	at org.gradle.api.internal.tasks.compile.incremental.SelectiveCompiler.execute(SelectiveCompiler.java:44)
2026-12-10T11:04:50.9759307Z 	at org.gradle.api.internal.tasks.compile.incremental.IncrementalResultStoringCompiler.execute(IncrementalResultStoringCompiler.java:66)
2026-12-10T11:04:50.9761666Z 	at org.gradle.api.internal.tasks.compile.incremental.IncrementalResultStoringCompiler.execute(IncrementalResultStoringCompiler.java:52)
2026-12-10T11:04:50.9763823Z 	at org.gradle.api.internal.tasks.compile.CompileJavaBuildOperationReportingCompiler$1.call(CompileJavaBuildOperationReportingCompiler.java:64)
2026-12-10T11:04:50.9766215Z 	at org.gradle.api.internal.tasks.compile.CompileJavaBuildOperationReportingCompiler$1.call(CompileJavaBuildOperationReportingCompiler.java:48)
2026-12-10T11:04:50.9768328Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:04:50.9770526Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:04:50.9772332Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:04:50.9773914Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9775796Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:04:50.9777454Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9779144Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:04:50.9781032Z 	at org.gradle.api.internal.tasks.compile.CompileJavaBuildOperationReportingCompiler.execute(CompileJavaBuildOperationReportingCompiler.java:48)
2026-12-10T11:04:50.9782763Z 	at org.gradle.api.tasks.compile.JavaCompile.performCompilation(JavaCompile.java:220)
2026-12-10T11:04:50.9784017Z 	at org.gradle.api.tasks.compile.JavaCompile.performIncrementalCompilation(JavaCompile.java:161)
2026-12-10T11:04:50.9785299Z 	at org.gradle.api.tasks.compile.JavaCompile.compile(JavaCompile.java:146)
2026-12-10T11:04:50.9786441Z 	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
2026-12-10T11:04:50.9787798Z 	at java.base/jdk.internal.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:77)
2026-12-10T11:04:50.9789473Z 	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-10T11:04:50.9790787Z 	at org.gradle.internal.reflect.JavaMethod.invoke(JavaMethod.java:125)
2026-12-10T11:04:50.9792105Z 	at org.gradle.api.internal.project.taskfactory.IncrementalTaskAction.doExecute(IncrementalTaskAction.java:45)
2026-12-10T11:04:50.9793679Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.execute(StandardTaskAction.java:51)
2026-12-10T11:04:50.9795232Z 	at org.gradle.api.internal.project.taskfactory.IncrementalTaskAction.execute(IncrementalTaskAction.java:26)
2026-12-10T11:04:50.9796769Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.execute(StandardTaskAction.java:29)
2026-12-10T11:04:50.9798125Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$3.run(TaskExecution.java:244)
2026-12-10T11:04:50.9799721Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T11:04:50.9801305Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T11:04:50.9802871Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:04:50.9804423Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9805983Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:04:50.9807549Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9809476Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T11:04:50.9810890Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeAction(TaskExecution.java:229)
2026-12-10T11:04:50.9812264Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeActions(TaskExecution.java:212)
2026-12-10T11:04:50.9814001Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeWithPreviousOutputFiles(TaskExecution.java:195)
2026-12-10T11:04:50.9815491Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.execute(TaskExecution.java:162)
2026-12-10T11:04:50.9816753Z 	at org.gradle.internal.execution.steps.ExecuteStep.executeInternal(ExecuteStep.java:105)
2026-12-10T11:04:50.9817985Z 	at org.gradle.internal.execution.steps.ExecuteStep.access$000(ExecuteStep.java:44)
2026-12-10T11:04:50.9819322Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:59)
2026-12-10T11:04:50.9820513Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:56)
2026-12-10T11:04:50.9822118Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:04:50.9824189Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:04:50.9826032Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:04:50.9827635Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9829386Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:04:50.9831018Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9832607Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:04:50.9833966Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:56)
2026-12-10T11:04:50.9835123Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:44)
2026-12-10T11:04:50.9836391Z 	at org.gradle.internal.execution.steps.CancelExecutionStep.execute(CancelExecutionStep.java:41)
2026-12-10T11:04:50.9837780Z 	at org.gradle.internal.execution.steps.TimeoutStep.executeWithoutTimeout(TimeoutStep.java:74)
2026-12-10T11:04:50.9839185Z 	at org.gradle.internal.execution.steps.TimeoutStep.execute(TimeoutStep.java:55)
2026-12-10T11:04:50.9840578Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:50)
2026-12-10T11:04:50.9842495Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:28)
2026-12-10T11:04:50.9844122Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:67)
2026-12-10T11:04:50.9845798Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:37)
2026-12-10T11:04:50.9847426Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:61)
2026-12-10T11:04:50.9849253Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:26)
2026-12-10T11:04:50.9851028Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:67)
2026-12-10T11:04:50.9852868Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:45)
2026-12-10T11:04:50.9854555Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:40)
2026-12-10T11:04:50.9856114Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:29)
2026-12-10T11:04:50.9857908Z 	at org.gradle.internal.execution.steps.BuildCacheStep.executeWithoutCache(BuildCacheStep.java:189)
2026-12-10T11:04:50.9859496Z 	at org.gradle.internal.execution.steps.BuildCacheStep.lambda$execute$1(BuildCacheStep.java:75)
2026-12-10T11:04:50.9860638Z 	at org.gradle.internal.Either$Right.fold(Either.java:175)
2026-12-10T11:04:50.9861633Z 	at org.gradle.internal.execution.caching.CachingState.fold(CachingState.java:62)
2026-12-10T11:04:50.9863109Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:73)
2026-12-10T11:04:50.9864338Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:48)
2026-12-10T11:04:50.9865678Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:46)
2026-12-10T11:04:50.9867171Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:35)
2026-12-10T11:04:50.9868633Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.executeBecause(SkipUpToDateStep.java:76)
2026-12-10T11:04:50.9870156Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.lambda$execute$2(SkipUpToDateStep.java:54)
2026-12-10T11:04:50.9871477Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:54)
2026-12-10T11:04:50.9872739Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:36)
2026-12-10T11:04:50.9874382Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:37)
2026-12-10T11:04:50.9876365Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:27)
2026-12-10T11:04:50.9878377Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:49)
2026-12-10T11:04:50.9880494Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:27)
2026-12-10T11:04:50.9882365Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:71)
2026-12-10T11:04:50.9884167Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:39)
2026-12-10T11:04:50.9885654Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:65)
2026-12-10T11:04:50.9886955Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:36)
2026-12-10T11:04:50.9888167Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:106)
2026-12-10T11:04:50.9889415Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:55)
2026-12-10T11:04:50.9890976Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:64)
2026-12-10T11:04:50.9893009Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:43)
2026-12-10T11:04:50.9894935Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.executeWithNonEmptySources(AbstractSkipEmptyWorkStep.java:125)
2026-12-10T11:04:50.9896640Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:61)
2026-12-10T11:04:50.9898195Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:36)
2026-12-10T11:04:50.9900064Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsStartedStep.execute(MarkSnapshottingInputsStartedStep.java:38)
2026-12-10T11:04:50.9901877Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:36)
2026-12-10T11:04:50.9903591Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:23)
2026-12-10T11:04:50.9905377Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:75)
2026-12-10T11:04:50.9906824Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:41)
2026-12-10T11:04:50.9908397Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.lambda$execute$0(AssignMutableWorkspaceStep.java:35)
2026-12-10T11:04:50.9910219Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$4.withWorkspace(TaskExecution.java:289)
2026-12-10T11:04:50.9911656Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:31)
2026-12-10T11:04:50.9913242Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:22)
2026-12-10T11:04:50.9914688Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:40)
2026-12-10T11:04:50.9916029Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:23)
2026-12-10T11:04:50.9917760Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.lambda$execute$2(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:04:50.9922722Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:04:50.9924689Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:39)
2026-12-10T11:04:50.9926494Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:46)
2026-12-10T11:04:50.9927824Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:34)
2026-12-10T11:04:50.9929263Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:48)
2026-12-10T11:04:50.9930467Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:35)
2026-12-10T11:04:50.9931795Z 	at org.gradle.internal.execution.impl.DefaultExecutionEngine$1.execute(DefaultExecutionEngine.java:61)
2026-12-10T11:04:50.9933483Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:127)
2026-12-10T11:04:50.9935270Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:04:50.9937053Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:04:50.9939092Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:04:50.9940946Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:04:50.9942899Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:04:50.9944510Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:04:50.9946201Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:04:50.9947746Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:04:50.9949407Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:04:50.9951155Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:04:50.9953127Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:04:50.9954985Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:04:50.9956843Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9958453Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:04:50.9960223Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9961988Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:04:50.9963584Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:04:50.9965029Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:04:50.9966655Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:04:50.9968583Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:04:50.9970809Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:04:50.9972656Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:04:50.9974439Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:04:50.9976530Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:04:50.9978301Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:04:50.9979882Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:04:50.9981187Z 	at org.gradle.execution.plan.DefaultPlanExecutor.process(DefaultPlanExecutor.java:116)
2026-12-10T11:04:50.9982686Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph.executeWithServices(DefaultTaskExecutionGraph.java:138)
2026-12-10T11:04:50.9984270Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph.execute(DefaultTaskExecutionGraph.java:123)
2026-12-10T11:04:50.9985583Z 	at org.gradle.execution.SelectedTaskExecutionAction.execute(SelectedTaskExecutionAction.java:35)
2026-12-10T11:04:50.9986852Z 	at org.gradle.execution.DryRunBuildExecutionAction.execute(DryRunBuildExecutionAction.java:51)
2026-12-10T11:04:50.9988369Z 	at org.gradle.execution.BuildOperationFiringBuildWorkerExecutor$ExecuteTasks.call(BuildOperationFiringBuildWorkerExecutor.java:54)
2026-12-10T11:04:50.9990457Z 	at org.gradle.execution.BuildOperationFiringBuildWorkerExecutor$ExecuteTasks.call(BuildOperationFiringBuildWorkerExecutor.java:43)
2026-12-10T11:04:50.9992497Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:04:50.9994561Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:04:50.9996395Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:04:50.9998020Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:50.9999784Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:04:51.0001399Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:04:51.0002987Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:04:51.0004706Z 	at org.gradle.execution.BuildOperationFiringBuildWorkerExecutor.execute(BuildOperationFiringBuildWorkerExecutor.java:40)
2026-12-10T11:04:51.0006867Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$executeTasks$10(DefaultBuildLifecycleController.java:313)
2026-12-10T11:04:51.0008575Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T11:04:51.0010346Z 	at org.gradle.internal.model.StateTransitionController.lambda$tryTransition$8(StateTransitionController.java:177)
2026-12-10T11:04:51.0011968Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T11:04:51.0013382Z 	at org.gradle.internal.model.StateTransitionController.tryTransition(StateTransitionController.java:177)
2026-12-10T11:04:51.0015043Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.executeTasks(DefaultBuildLifecycleController.java:304)
2026-12-10T11:04:51.0016922Z 	at org.gradle.internal.build.DefaultBuildWorkGraphController$DefaultBuildWorkGraph.runWork(DefaultBuildWorkGraphController.java:220)
2026-12-10T11:04:51.0018669Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T11:04:51.0020371Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T11:04:51.0021884Z 	at org.gradle.composite.internal.DefaultBuildController.doRun(DefaultBuildController.java:181)
2026-12-10T11:04:51.0023320Z 	at org.gradle.composite.internal.DefaultBuildController.access$000(DefaultBuildController.java:50)
2026-12-10T11:04:51.0024900Z 	at org.gradle.composite.internal.DefaultBuildController$BuildOpRunnable.lambda$run$0(DefaultBuildController.java:198)
2026-12-10T11:04:51.0026481Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:04:51.0028005Z 	at org.gradle.composite.internal.DefaultBuildController$BuildOpRunnable.run(DefaultBuildController.java:198)
2026-12-10T11:04:51.0029809Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:04:51.0031283Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:04:51.0032089Z 
2026-12-10T11:04:51.0032097Z 
2026-12-10T11:04:51.0032300Z BUILD FAILED in 2m 40s
2026-12-10T11:04:51.4423625Z ##[error]Process completed with exit code 1.
2026-12-10T11:04:51.4652377Z Post job cleanup.
2026-12-10T11:04:51.7083232Z In post-action step
2026-12-10T11:04:51.7096134Z ##[group]Stopping Gradle daemons
2026-12-10T11:04:51.7100436Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T11:04:51.7115536Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T11:04:52.7554748Z Stopping Daemon(s)
2026-12-10T11:04:52.7570042Z 1 Daemon stopped
2026-12-10T11:04:52.7800693Z ##[endgroup]
2026-12-10T11:04:52.7810001Z Not performing cache-cleanup due to build failure
2026-12-10T11:04:52.7843162Z ##[group]Caching Gradle state
2026-12-10T11:04:52.7860639Z Cache hit occurred on the cache key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-f0ab3b413545263601367dba9d61c39638285418, not saving cache.
2026-12-10T11:04:52.7879108Z ##[endgroup]
2026-12-10T11:04:52.7929499Z Generating Job Summary
2026-12-10T11:04:52.7949842Z Completed post-action step
2026-12-10T11:04:52.8326914Z Post job cleanup.
2026-12-10T11:04:52.9738409Z (node:3114) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:04:52.9739943Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:04:53.0038265Z Post job cleanup.
2026-12-10T11:04:53.1041113Z [command]/usr/bin/git version
2026-12-10T11:04:53.1088584Z git version 2.56.1
2026-12-10T11:04:53.1134624Z Temporarily overriding HOME='/home/runner/work/_temp/75650075-5799-4584-8e73-f58be62ea596' before making global git config changes
2026-12-10T11:04:53.1136647Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:04:53.1143562Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:04:53.1192550Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:04:53.1229970Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:04:53.1579989Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:04:53.1608512Z http.https://github.com/.extraheader
2026-12-10T11:04:53.1622160Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T11:04:53.1703558Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:04:53.2153797Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:04:53.2177895Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:04:53.2716362Z Cleaning up orphan processes
2026-12-10T11:04:53.3062793Z Terminate orphan process: pid (2766) (java)
2026-12-10T11:04:53.3137845Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
