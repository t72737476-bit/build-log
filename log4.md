2026-12-10T10:55:19.6318150Z Current runner version: '2.338.2'
2026-12-10T10:55:19.6344305Z ##[group]Runner Image Provisioner
2026-12-10T10:55:19.6345152Z Hosted Compute Agent
2026-12-10T10:55:19.6345831Z Version: 20261111.635
2026-12-10T10:55:19.6346543Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-10T10:55:19.6347315Z Build Date: 2026-11-11T01:49:01Z
2026-12-10T10:55:19.6348062Z Worker ID: {dbcb48cb-cd49-4280-8af9-7bcbade826b0}
2026-12-10T10:55:19.6348798Z Region: us-east-1
2026-12-10T10:55:19.6349747Z Cloud: AWS
2026-12-10T10:55:19.6350269Z ##[endgroup]
2026-12-10T10:55:19.6352143Z ##[group]Operating System
2026-12-10T10:55:19.6352763Z Ubuntu
2026-12-10T10:55:19.6353290Z 26.04.1
2026-12-10T10:55:19.6353800Z LTS
2026-12-10T10:55:19.6354298Z ##[endgroup]
2026-12-10T10:55:19.6354885Z ##[group]Runner Image
2026-12-10T10:55:19.6355507Z Image: ubuntu-26.04
2026-12-10T10:55:19.6356095Z Version: 20261129.15.1
2026-12-10T10:55:19.6357381Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T10:55:19.6359175Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-10T10:55:19.6360167Z ##[endgroup]
2026-12-10T10:55:19.6361477Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T10:55:19.6363736Z Contents: read
2026-12-10T10:55:19.6364396Z Metadata: read
2026-12-10T10:55:19.6364964Z ##[endgroup]
2026-12-10T10:55:19.6367146Z Secret source: Actions
2026-12-10T10:55:19.6368120Z Cache mode: write
2026-12-10T10:55:19.6368969Z Prepare workflow directory
2026-12-10T10:55:19.6709500Z Prepare all required actions
2026-12-10T10:55:19.6785512Z Getting action download info
2026-12-10T10:55:19.9346361Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T10:55:21.5675474Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T10:55:21.7122818Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T10:55:22.0815542Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T10:55:22.3984666Z Complete job name: android
2026-12-10T10:55:22.4779537Z ##[group]Run actions/checkout@v4
2026-12-10T10:55:22.4780863Z with:
2026-12-10T10:55:22.4781691Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:55:22.4787724Z   token: ***
2026-12-10T10:55:22.4788434Z   ssh-strict: true
2026-12-10T10:55:22.4789187Z   ssh-user: git
2026-12-10T10:55:22.4789930Z   persist-credentials: true
2026-12-10T10:55:22.4790920Z   clean: true
2026-12-10T10:55:22.4791669Z   sparse-checkout-cone-mode: true
2026-12-10T10:55:22.4792519Z   fetch-depth: 1
2026-12-10T10:55:22.4793293Z   fetch-tags: false
2026-12-10T10:55:22.4794039Z   show-progress: true
2026-12-10T10:55:22.4794774Z   lfs: false
2026-12-10T10:55:22.4795490Z   submodules: false
2026-12-10T10:55:22.4796228Z   set-safe-directory: true
2026-12-10T10:55:22.4797102Z   allow-unsafe-pr-checkout: false
2026-12-10T10:55:22.4798301Z ##[endgroup]
2026-12-10T10:55:25.9215255Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:55:25.9217576Z ##[group]Getting Git version info
2026-12-10T10:55:25.9218214Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:55:25.9218972Z [command]/usr/bin/git version
2026-12-10T10:55:25.9219346Z git version 2.56.1
2026-12-10T10:55:25.9230187Z ##[endgroup]
2026-12-10T10:55:25.9242122Z Temporarily overriding HOME='/home/runner/work/_temp/657a353e-5a7b-41af-8346-ca37942084f3' before making global git config changes
2026-12-10T10:55:25.9243254Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:55:25.9246467Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:55:25.9671443Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:55:25.9674293Z ##[group]Initializing the repository
2026-12-10T10:55:25.9678249Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:55:26.0094235Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T10:55:26.0094811Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T10:55:26.0095298Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T10:55:26.0095839Z hint: call:
2026-12-10T10:55:26.0096071Z hint:
2026-12-10T10:55:26.0096377Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T10:55:26.0096654Z hint:
2026-12-10T10:55:26.0096932Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T10:55:26.0097362Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T10:55:26.0097691Z hint:
2026-12-10T10:55:26.0097926Z hint: 	git branch -m <name>
2026-12-10T10:55:26.0098155Z hint:
2026-12-10T10:55:26.0098479Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T10:55:26.0114316Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T10:55:26.0122771Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:55:26.0182749Z ##[endgroup]
2026-12-10T10:55:26.0183333Z ##[group]Disabling automatic garbage collection
2026-12-10T10:55:26.0186143Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T10:55:26.0208730Z ##[endgroup]
2026-12-10T10:55:26.0209343Z ##[group]Setting up auth
2026-12-10T10:55:26.0214391Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:55:26.0237780Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:55:26.3318155Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:55:26.3342723Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:55:26.3525001Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:55:26.3561738Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:55:26.3743716Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T10:55:26.3767478Z ##[endgroup]
2026-12-10T10:55:26.3768211Z ##[group]Fetching the repository
2026-12-10T10:55:26.3774225Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +f0ab3b413545263601367dba9d61c39638285418:refs/remotes/origin/dev
2026-12-10T10:55:27.2594967Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:55:27.2595459Z  * [new ref]         f0ab3b413545263601367dba9d61c39638285418 -> origin/dev
2026-12-10T10:55:27.2598636Z ##[endgroup]
2026-12-10T10:55:27.2599046Z ##[group]Determining the checkout info
2026-12-10T10:55:27.2601607Z ##[endgroup]
2026-12-10T10:55:27.2607100Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T10:55:27.2673128Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T10:55:27.2693329Z ##[group]Checking out the ref
2026-12-10T10:55:27.2696809Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T10:55:27.6185188Z Switched to a new branch 'dev'
2026-12-10T10:55:27.6191575Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T10:55:27.6205373Z ##[endgroup]
2026-12-10T10:55:27.6260538Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T10:55:27.6278516Z f0ab3b413545263601367dba9d61c39638285418
2026-12-10T10:55:27.6449281Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T10:55:27.6449861Z # A project created on the phone can carry the device's ARM64
2026-12-10T10:55:27.6450185Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T10:55:27.6450839Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T10:55:27.6451146Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T10:55:27.6451423Z if [ -f gradle.properties ]; then
2026-12-10T10:55:27.6451788Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T10:55:27.6452097Z fi
2026-12-10T10:55:27.6452263Z if [ -f local.properties ]; then
2026-12-10T10:55:27.6452547Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T10:55:27.6452811Z fi
2026-12-10T10:55:27.6473790Z shell: /usr/bin/bash -e {0}
2026-12-10T10:55:27.6474014Z ##[endgroup]
2026-12-10T10:55:27.6618131Z ##[group]Run actions/setup-java@v4
2026-12-10T10:55:27.6618362Z with:
2026-12-10T10:55:27.6618538Z   distribution: temurin
2026-12-10T10:55:27.6618762Z   java-version: 17
2026-12-10T10:55:27.6618921Z   java-package: jdk
2026-12-10T10:55:27.6619081Z   check-latest: false
2026-12-10T10:55:27.6619244Z   server-id: github
2026-12-10T10:55:27.6619411Z   server-username: GITHUB_ACTOR
2026-12-10T10:55:27.6619615Z   server-password: GITHUB_TOKEN
2026-12-10T10:55:27.6619799Z   overwrite-settings: true
2026-12-10T10:55:27.6619976Z   job-status: success
2026-12-10T10:55:27.6621939Z   token: ***
2026-12-10T10:55:27.6622099Z ##[endgroup]
2026-12-10T10:55:27.8172007Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T10:55:27.8177111Z ##[group]Installed distributions
2026-12-10T10:55:27.8211346Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T10:55:27.8211760Z Setting Java 17.0.21+2 as the default
2026-12-10T10:55:27.8217613Z (node:2358) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:55:27.8218119Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:55:27.8219776Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T10:55:27.8269624Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T10:55:27.8270157Z 
2026-12-10T10:55:27.8270547Z Java configuration:
2026-12-10T10:55:27.8270769Z   Distribution: temurin
2026-12-10T10:55:27.8270962Z   Version: 17.0.21+2
2026-12-10T10:55:27.8271240Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:27.8271469Z 
2026-12-10T10:55:27.8274582Z ##[endgroup]
2026-12-10T10:55:27.8289684Z Creating settings.xml with server-id: github
2026-12-10T10:55:27.8312426Z Writing to /home/runner/.m2/settings.xml
2026-12-10T10:55:27.8559482Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T10:55:27.8559886Z with:
2026-12-10T10:55:27.8560096Z   cache-disabled: false
2026-12-10T10:55:27.8560520Z   cache-read-only: false
2026-12-10T10:55:27.8560729Z   cache-write-only: false
2026-12-10T10:55:27.8560980Z   cache-overwrite-existing: false
2026-12-10T10:55:27.8561192Z   cache-cleanup: on-success
2026-12-10T10:55:27.8561409Z   gradle-home-cache-includes: caches
notifications

2026-12-10T10:55:27.8561648Z   add-job-summary: always
2026-12-10T10:55:27.8561842Z   add-job-summary-as-pr-comment: never
2026-12-10T10:55:27.8562057Z   dependency-graph: disabled
2026-12-10T10:55:27.8562293Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T10:55:27.8562585Z   dependency-graph-continue-on-failure: true
2026-12-10T10:55:27.8562908Z   build-scan-publish: false
2026-12-10T10:55:27.8563194Z   validate-wrappers: true
2026-12-10T10:55:27.8563482Z   allow-snapshot-wrappers: false
2026-12-10T10:55:27.8563861Z   gradle-home-cache-strict-match: false
2026-12-10T10:55:27.8564189Z   workflow-job-context: null
2026-12-10T10:55:27.8567108Z   github-token: ***
2026-12-10T10:55:27.8567309Z env:
2026-12-10T10:55:27.8567844Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:27.8568227Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:27.8568504Z ##[endgroup]
2026-12-10T10:55:30.0744785Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T10:55:30.0745439Z Preparing cache for cleanup.
2026-12-10T10:55:30.0748081Z ##[group]Restore Gradle state from cache
2026-12-10T10:55:30.1762940Z Cache hit for restore-key: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-c3a3011f6a74b107b49a988ea45a731951561d64
2026-12-10T10:55:30.4236754Z Received 9706822 of 9706822 (100.0%), 46.3 MBs/sec
2026-12-10T10:55:30.4237139Z Cache Size: ~9 MB (9706822 B)
2026-12-10T10:55:30.4257811Z [command]/usr/bin/tar -xf /home/runner/work/_temp/09d13aaf-df1b-4c31-9a1d-41deed5dea98/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:30.4971224Z Cache restored successfully
2026-12-10T10:55:30.4977028Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-f0ab3b413545263601367dba9d61c39638285418 to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 421ms
2026-12-10T10:55:30.5506097Z Cache hit for: gradle-transforms-v1-c046f0cdf16e9e8de5afdd08f76c2360
2026-12-10T10:55:30.5629861Z Cache hit for: gradle-instrumented-jars-v1-d9bb434d49460d99632c5d91bb8fd125
2026-12-10T10:55:30.5644853Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T10:55:30.5708395Z Cache hit for: gradle-kotlin-dsl-v1-e14163e555e30655d0919307ba137406
2026-12-10T10:55:30.5726189Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T10:55:30.5729512Z Cache hit for: gradle-dependencies-v1-b45e4c84a83bcae5e48bc6f8fb7bf174
2026-12-10T10:55:30.5740766Z Cache hit for: gradle-groovy-dsl-v1-faaaf7da483868383f16f966bd9edd06
2026-12-10T10:55:30.6541232Z Received 127675 of 127675 (100.0%), 2.3 MBs/sec
2026-12-10T10:55:30.6541845Z Cache Size: ~0 MB (127675 B)
2026-12-10T10:55:30.7019751Z Received 202337 of 202337 (100.0%), 3.1 MBs/sec
2026-12-10T10:55:30.7020925Z Cache Size: ~0 MB (202337 B)
2026-12-10T10:55:30.7195857Z [command]/usr/bin/tar -xf /home/runner/work/_temp/4222202e-ca55-4f46-969d-a2564b1e34b6/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:30.7248640Z [command]/usr/bin/tar -xf /home/runner/work/_temp/1c68d74a-b730-40bf-a434-2c664a82eb21/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:30.7333188Z Cache restored successfully
2026-12-10T10:55:30.7357057Z Restored cache entry with key gradle-instrumented-jars-v1-d9bb434d49460d99632c5d91bb8fd125 to /home/runner/.gradle/caches/jars-*/*/ in 237ms
2026-12-10T10:55:30.7450540Z Cache restored successfully
2026-12-10T10:55:30.7542706Z Restored cache entry with key gradle-groovy-dsl-v1-faaaf7da483868383f16f966bd9edd06 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 256ms
2026-12-10T10:55:30.8567859Z Received 1919056 of 1919056 (100.0%), 7.4 MBs/sec
2026-12-10T10:55:30.8568231Z Cache Size: ~2 MB (1919056 B)
2026-12-10T10:55:31.0437023Z [command]/usr/bin/tar -xf /home/runner/work/_temp/219f8f80-e04d-4346-b00c-8bfa816feb96/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:31.3959867Z Received 40843695 of 40843695 (100.0%), 50.3 MBs/sec
2026-12-10T10:55:31.3960701Z Cache Size: ~39 MB (40843695 B)
2026-12-10T10:55:31.4002951Z Cache restored successfully
2026-12-10T10:55:31.4019238Z Restored cache entry with key gradle-kotlin-dsl-v1-e14163e555e30655d0919307ba137406 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 903ms
2026-12-10T10:55:31.5614609Z Received 137363988 of 137363988 (100.0%), 141.0 MBs/sec
2026-12-10T10:55:31.5615020Z Cache Size: ~131 MB (137363988 B)
2026-12-10T10:55:31.5733689Z [command]/usr/bin/tar -xf /home/runner/work/_temp/48068001-bd77-464a-907f-8109c12f5a89/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:31.5881252Z Received 159716406 of 168105014 (95.0%), 150.7 MBs/sec
2026-12-10T10:55:31.6142253Z [command]/usr/bin/tar -xf /home/runner/work/_temp/f301da49-426b-4ca9-8741-6df60091c8e4/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:31.6453993Z Received 79691776 of 281658086 (28.3%), 75.9 MBs/sec
2026-12-10T10:55:31.6569855Z Received 168105014 of 168105014 (100.0%), 148.4 MBs/sec
2026-12-10T10:55:31.6589297Z Cache Size: ~160 MB (168105014 B)
2026-12-10T10:55:31.6629813Z [command]/usr/bin/tar -xf /home/runner/work/_temp/75b5436f-b72c-4e82-9e65-3202209cd2f1/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:31.8081499Z Cache restored successfully
2026-12-10T10:55:31.8144511Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 1316ms
2026-12-10T10:55:31.8678858Z Cache restored successfully
2026-12-10T10:55:31.8696099Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 1371ms
2026-12-10T10:55:32.6465178Z Received 277463782 of 281658086 (98.5%), 132.2 MBs/sec
2026-12-10T10:55:32.7492729Z Received 281658086 of 281658086 (100.0%), 127.6 MBs/sec
2026-12-10T10:55:32.7495446Z Cache Size: ~269 MB (281658086 B)
2026-12-10T10:55:32.7701277Z [command]/usr/bin/tar -xf /home/runner/work/_temp/598a4257-ff4f-40f7-943e-3731b54222e1/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:55:32.9644596Z Cache restored successfully
2026-12-10T10:55:32.9861998Z Restored cache entry with key gradle-transforms-v1-c046f0cdf16e9e8de5afdd08f76c2360 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 2487ms
2026-12-10T10:55:33.0835080Z Cache restored successfully
2026-12-10T10:55:33.0922838Z Restored cache entry with key gradle-dependencies-v1-b45e4c84a83bcae5e48bc6f8fb7bf174 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 2594ms
2026-12-10T10:55:33.0978009Z ##[endgroup]
2026-12-10T10:55:33.4683614Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T10:55:33.4684551Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T10:55:33.4685094Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:55:33.4685942Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:55:33.4686600Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:55:33.4687470Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:55:33.4688378Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:55:33.4689376Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:55:33.4690251Z ##[endgroup]
2026-12-10T10:55:33.4911590Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T10:55:33.4912100Z # The release keystore is never committed. It is stored once as
2026-12-10T10:55:33.4912474Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T10:55:33.4912828Z # secrets keep the old debug-signing fallback so a project
2026-12-10T10:55:33.4913173Z # without a keystore can still produce an installable build.
2026-12-10T10:55:33.4913638Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T10:55:33.4913956Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T10:55:33.4914329Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T10:55:33.4914854Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T10:55:33.4915533Z     exit 1
2026-12-10T10:55:33.4915748Z   fi
2026-12-10T10:55:33.4916025Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T10:55:33.4916335Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T10:55:33.4916594Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T10:55:33.4916938Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T10:55:33.4917261Z       KEYSTORE_TYPE="JKS"
2026-12-10T10:55:33.4917493Z     else
2026-12-10T10:55:33.4917691Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T10:55:33.4917914Z     fi
2026-12-10T10:55:33.4918096Z   fi
2026-12-10T10:55:33.4918291Z   {
2026-12-10T10:55:33.4918621Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T10:55:33.4918950Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T10:55:33.4919265Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T10:55:33.4919568Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T10:55:33.4919873Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T10:55:33.4920156Z   } >> "$GITHUB_ENV"
2026-12-10T10:55:33.4920556Z else
2026-12-10T10:55:33.4921080Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T10:55:33.4921607Z fi
2026-12-10T10:55:33.4921799Z 
2026-12-10T10:55:33.4922057Z # Inject the signing config into every Android application
2026-12-10T10:55:33.4922431Z # module, including Flutter's nested android/app module,
2026-12-10T10:55:33.4922767Z # without editing the project's build.gradle.
2026-12-10T10:55:33.4923085Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T10:55:33.4923397Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T10:55:33.4923754Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T10:55:33.4924084Z allprojects { p ->
2026-12-10T10:55:33.4924322Z     p.afterEvaluate {
2026-12-10T10:55:33.4924644Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T10:55:33.4925013Z         def android = p.extensions.findByName('android')
2026-12-10T10:55:33.4925370Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T10:55:33.4925714Z         if (android == null || release == null) return
2026-12-10T10:55:33.4925980Z 
2026-12-10T10:55:33.4926237Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T10:55:33.4926581Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T10:55:33.4926945Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T10:55:33.4927410Z             if (signing == null) {
2026-12-10T10:55:33.4927729Z                 signing = android.signingConfigs.create('release')
2026-12-10T10:55:33.4928021Z             }
2026-12-10T10:55:33.4928290Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T10:55:33.4928646Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T10:55:33.4928988Z                 signing.storeType = storeType.trim()
2026-12-10T10:55:33.4929310Z             }
2026-12-10T10:55:33.4929569Z             signing.storeFile = new File(storePath)
2026-12-10T10:55:33.4929946Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T10:55:33.4930488Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T10:55:33.4930876Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T10:55:33.4931213Z             release.signingConfig = signing
2026-12-10T10:55:33.4931598Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T10:55:33.4931968Z         } else {
2026-12-10T10:55:33.4932259Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T10:55:33.4932567Z             if (debug != null) {
2026-12-10T10:55:33.4932847Z                 release.signingConfig = debug
2026-12-10T10:55:33.4933303Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T10:55:33.4933688Z             }
2026-12-10T10:55:33.4933892Z         }
2026-12-10T10:55:33.4934086Z     }
2026-12-10T10:55:33.4934275Z }
2026-12-10T10:55:33.4934455Z GRADLE
2026-12-10T10:55:33.4954259Z shell: /usr/bin/bash -e {0}
2026-12-10T10:55:33.4954598Z env:
2026-12-10T10:55:33.4955000Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:33.4955575Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:33.4956057Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:55:33.4956431Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:55:33.4956778Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:55:33.4957137Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:55:33.4957662Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:55:33.4958206Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:55:33.4958683Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:55:33.4958933Z   KEYSTORE_BASE64: 
2026-12-10T10:55:33.4959134Z   KEYSTORE_PASSWORD: 
2026-12-10T10:55:33.4959336Z   KEY_ALIAS: 
2026-12-10T10:55:33.4959519Z   KEY_PASSWORD: 
2026-12-10T10:55:33.4959711Z   KEYSTORE_TYPE: 
2026-12-10T10:55:33.4959908Z ##[endgroup]
2026-12-10T10:55:33.5020279Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T10:55:33.5292126Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:55:33.5292819Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:55:33.5293541Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T10:55:33.5294211Z   exit 1
2026-12-10T10:55:33.5294528Z fi
2026-12-10T10:55:33.5311296Z shell: /usr/bin/bash -e {0}
2026-12-10T10:55:33.5311631Z env:
2026-12-10T10:55:33.5311992Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:33.5312516Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:33.5312974Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:55:33.5313322Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:55:33.5313671Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:55:33.5314108Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:55:33.5314597Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:55:33.5315064Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:55:33.5315427Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:55:33.5315859Z ##[endgroup]
2026-12-10T10:55:33.5536141Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T10:55:33.5536553Z chmod +x gradlew 2>/dev/null || true
2026-12-10T10:55:33.5537075Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T10:55:33.5550254Z shell: /usr/bin/bash -e {0}
2026-12-10T10:55:33.5550778Z env:
2026-12-10T10:55:33.5551176Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:33.5551685Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:55:33.5552156Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:55:33.5552501Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:55:33.5552866Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:55:33.5553208Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:55:33.5553682Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:55:33.5554242Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:55:33.5554608Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:55:33.5554923Z ##[endgroup]
2026-12-10T10:55:35.1420621Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T10:55:40.7416630Z Type-safe project accessors is an incubating feature.
2026-12-10T10:55:44.8416857Z Project version: v0.1.1-internal.1+branch.dev.commit.f0ab3b4.timestamp.20261210105541
2026-12-10T10:55:46.9436908Z 
2026-12-10T10:55:46.9446885Z > Configure project :build-logic:desugaring
2026-12-10T10:55:46.9490051Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:55:46.9493240Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:55:47.3412297Z 
2026-12-10T10:55:47.3432557Z > Configure project :build-logic:plugins
2026-12-10T10:55:47.3433741Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:55:47.3434936Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:55:48.0434076Z 
2026-12-10T10:55:48.0435133Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:55:48.2422557Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T10:55:48.2492162Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T10:55:48.2511701Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T10:55:48.3413420Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T10:55:48.4431380Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:55:48.9436603Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:55:48.9461609Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T10:55:48.9521414Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T10:55:48.9551314Z > Task :build-logic:desugaring:processResources
2026-12-10T10:55:49.0428546Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T10:55:49.0429698Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T10:55:49.0430603Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T10:55:49.0431242Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T10:55:49.0431772Z > Task :build-logic:plugins:processResources
2026-12-10T10:55:55.7422505Z > Task :build-logic:common:compileKotlin
2026-12-10T10:55:55.7512045Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T10:55:56.6415803Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T10:55:57.0421637Z > Task :build-logic:properties-parser:compileJava
2026-12-10T10:55:57.0432143Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T10:55:57.1425409Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T10:55:57.1442833Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T10:55:57.1443717Z > Task :build-logic:common:jar
2026-12-10T10:55:57.1444144Z > Task :build-logic:desugaring:classes
2026-12-10T10:55:57.1444484Z > Task :build-logic:desugaring:jar
2026-12-10T10:56:00.9412592Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T10:56:00.9418753Z > Task :build-logic:properties-parser:classes
2026-12-10T10:56:00.9427767Z > Task :build-logic:properties-parser:jar
2026-12-10T10:56:01.4415942Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T10:56:07.0412793Z > Task :build-logic:plugins:compileKotlin
2026-12-10T10:56:07.5422260Z > Task :build-logic:plugins:compileJava
2026-12-10T10:56:07.5423109Z > Task :build-logic:plugins:classes
2026-12-10T10:56:07.6418607Z > Task :build-logic:plugins:jar
2026-12-10T10:56:10.4411364Z 
2026-12-10T10:56:10.4416215Z > Configure project :core:actions
2026-12-10T10:56:10.4417001Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T10:56:10.4417780Z Simple version name is '0.1.1-internal' (from version v0.1.1-internal.1+branch.dev.commit.f0ab3b4.timestamp.20261210105541)
2026-12-10T10:56:10.4418334Z Version code is '11' (from version 0.1.1-internal).
2026-12-10T10:56:10.4418748Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T10:56:10.4419162Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:12.5414274Z 
2026-12-10T10:56:12.5421042Z > Configure project :build-deps:appintro
2026-12-10T10:56:12.5422531Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T10:56:12.5437973Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:12.6411437Z 
2026-12-10T10:56:12.6418619Z > Configure project :build-deps:google-java-format
2026-12-10T10:56:12.6419522Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:13.1411517Z 
2026-12-10T10:56:13.1420539Z > Task :build-deps:logback-core:compileJava NO-SOURCE
2026-12-10T10:56:13.1421962Z > Task :build-deps:logback-core:processResources NO-SOURCE
2026-12-10T10:56:13.1422870Z > Task :build-deps:logback-core:classes UP-TO-DATE
2026-12-10T10:56:13.1423533Z > Task :build-deps:logback-core:jar
2026-12-10T10:56:13.3411152Z 
2026-12-10T10:56:13.3412457Z > Configure project :core:app
2026-12-10T10:56:13.3414419Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T10:56:13.3416495Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:13.7417776Z 
2026-12-10T10:56:13.7419420Z > Configure project :core:common
2026-12-10T10:56:13.7420458Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:13.8411488Z 
2026-12-10T10:56:13.8425061Z > Configure project :core:indexing-api
2026-12-10T10:56:13.8425974Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:13.9415053Z 
2026-12-10T10:56:13.9423979Z > Configure project :core:indexing-core
2026-12-10T10:56:13.9425125Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:14.0411180Z 
2026-12-10T10:56:14.0412355Z > Configure project :core:lsp-api
2026-12-10T10:56:14.0413573Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:14.1416867Z 
2026-12-10T10:56:14.1419399Z > Configure project :core:lsp-models
2026-12-10T10:56:14.1421013Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:14.2413316Z 
2026-12-10T10:56:14.2417558Z > Configure project :core:projects
2026-12-10T10:56:14.2418604Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:14.2419165Z 
2026-12-10T10:56:14.2419468Z > Configure project :core:resources
2026-12-10T10:56:14.2420055Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:14.4411331Z 
2026-12-10T10:56:14.4418768Z > Configure project :editor:api
2026-12-10T10:56:14.4419502Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:14.6410766Z 
2026-12-10T10:56:14.6411942Z > Configure project :editor:impl
2026-12-10T10:56:14.6412567Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.0411749Z 
2026-12-10T10:56:16.0453059Z > Configure project :editor:treesitter
2026-12-10T10:56:16.0454194Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.2431670Z 
2026-12-10T10:56:16.2439469Z > Configure project :event:eventbus-android
2026-12-10T10:56:16.2441172Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.3411298Z 
2026-12-10T10:56:16.3412610Z > Configure project :event:eventbus-events
2026-12-10T10:56:16.3413560Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.4413636Z 
2026-12-10T10:56:16.4415297Z > Configure project :java:javac-services
2026-12-10T10:56:16.4416248Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.5421198Z 
2026-12-10T10:56:16.5442455Z > Configure project :java:lsp
2026-12-10T10:56:16.5443663Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.5444247Z 
2026-12-10T10:56:16.5444556Z > Configure project :logging:idestats
2026-12-10T10:56:16.5445266Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.9413593Z 
2026-12-10T10:56:16.9416217Z > Configure project :logging:logsender
2026-12-10T10:56:16.9417016Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:16.9418139Z 
2026-12-10T10:56:16.9418678Z > Configure project :logging:logsender-sample
2026-12-10T10:56:16.9421318Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T10:56:16.9424295Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:18.9412216Z 
2026-12-10T10:56:18.9413346Z > Configure project :termux:application
2026-12-10T10:56:18.9414080Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:21.3413610Z Checking the license for package NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/licenses
2026-12-10T10:56:21.3414623Z License for package NDK (Side by side) 26.1.10909125 accepted.
2026-12-10T10:56:21.3428132Z Preparing "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125".
2026-12-10T10:56:32.3412212Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" ready.
2026-12-10T10:56:32.3413364Z Installing NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/ndk/26.1.10909125
2026-12-10T10:56:32.3414103Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" complete.
2026-12-10T10:56:32.5422720Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" finished.
2026-12-10T10:56:32.9435830Z 
2026-12-10T10:56:32.9462329Z > Configure project :termux:emulator
2026-12-10T10:56:32.9491805Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:33.0410476Z 
2026-12-10T10:56:33.0423975Z > Configure project :termux:shared
2026-12-10T10:56:33.0425003Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:33.1410702Z 
2026-12-10T10:56:33.1419488Z > Configure project :termux:view
2026-12-10T10:56:33.1420641Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:33.2412467Z 
2026-12-10T10:56:33.2423047Z > Configure project :testing:androidTest
2026-12-10T10:56:33.2424251Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:33.3409998Z 
2026-12-10T10:56:33.3412749Z > Configure project :testing:benchmarks
2026-12-10T10:56:33.3413917Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:33.3414755Z WARNING: BuildType 'debug' is both debuggable and has 'isMinifyEnabled' set to true.
2026-12-10T10:56:33.3415778Z Debuggable builds are no longer name minified and all code optimizations and obfuscation will be disabled.
2026-12-10T10:56:33.4410905Z 
2026-12-10T10:56:33.4413705Z > Configure project :testing:lspTest
2026-12-10T10:56:33.4414898Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:33.5420175Z 
2026-12-10T10:56:33.5421716Z > Configure project :testing:unitTest
2026-12-10T10:56:33.5422575Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.1419951Z 
2026-12-10T10:56:34.1423482Z > Configure project :utilities:flashbar
2026-12-10T10:56:34.1425163Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.2413432Z 
2026-12-10T10:56:34.2414616Z > Configure project :utilities:preferences
2026-12-10T10:56:34.2415480Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.3427877Z 
2026-12-10T10:56:34.3452263Z > Configure project :utilities:templates-api
2026-12-10T10:56:34.3453363Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.3480606Z 
2026-12-10T10:56:34.3511673Z > Configure project :utilities:templates-impl
2026-12-10T10:56:34.3512433Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.4411461Z 
2026-12-10T10:56:34.4412927Z > Configure project :utilities:treeview
2026-12-10T10:56:34.4413729Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.4414197Z 
2026-12-10T10:56:34.4414589Z > Configure project :utilities:uidesigner
2026-12-10T10:56:34.4415260Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.6414048Z 
2026-12-10T10:56:34.6415273Z > Configure project :utilities:xml-inflater
2026-12-10T10:56:34.6416193Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.6416584Z 
2026-12-10T10:56:34.6416793Z > Configure project :xml:aaptcompiler
2026-12-10T10:56:34.6417336Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:34.7410932Z 
2026-12-10T10:56:34.7412527Z > Configure project :xml:lsp
2026-12-10T10:56:34.7413320Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:35.0410694Z 
2026-12-10T10:56:35.0412138Z > Configure project :xml:resources-api
2026-12-10T10:56:35.0413255Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:35.1413210Z 
2026-12-10T10:56:35.1420971Z > Configure project :xml:utils
2026-12-10T10:56:35.1432713Z Signing key not found. Debug signing will be used.
2026-12-10T10:56:48.2421187Z 
2026-12-10T10:56:48.2422698Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796900138075.json
2026-12-10T10:56:48.2461973Z FAILURE: Build failed with an exception.
2026-12-10T10:56:48.2480915Z 
2026-12-10T10:56:48.2490743Z 
2026-12-10T10:56:48.2541691Z * What went wrong:
2026-12-10T10:56:48.2542625Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T10:56:48.2564069Z Could not determine the dependencies of task ':core:actions:extractDebugAnnotations'.
2026-12-10T10:56:48.2581633Z > Could not resolve all dependencies for configuration ':core:actions:debugCompileClasspath'.
2026-12-10T10:56:48.2582326Z 
2026-12-10T10:56:48.2609802Z    > Could not resolve io.github.Rosemoe.sora-editor:editor:0.23.5.
2026-12-10T10:56:48.2615070Z      Required by:
2026-12-10T10:56:48.2631511Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T10:56:48.2642911Z          project :core:actions
2026-12-10T10:56:48.2643310Z 
2026-12-10T10:56:48.2644122Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T10:56:48.2645028Z 24 actionable tasks: 24 executed
2026-12-10T10:56:48.2671277Z          project :core:actions > project :core:common
2026-12-10T10:56:48.2701421Z       > Could not resolve io.github.Rosemoe.sora-editor:editor:0.23.5.
2026-12-10T10:56:48.2704677Z          > Could not get resource 'https://repo.maven.apache.org/maven2/io/github/Rosemoe/sora-editor/editor/0.23.5/editor-0.23.5.pom'.
2026-12-10T10:56:48.2732182Z             > Could not GET 'https://repo.maven.apache.org/maven2/io/github/Rosemoe/sora-editor/editor/0.23.5/editor-0.23.5.pom'. Received status code 429 from server: Too Many Requests
2026-12-10T10:56:48.2781416Z       > Could not resolve io.github.Rosemoe.sora-editor:editor:0.23.5.
2026-12-10T10:56:48.2782887Z          > Could not get resource 'https://s01.oss.sonatype.org/content/groups/public/io/github/Rosemoe/sora-editor/editor/0.23.5/editor-0.23.5.pom'.
2026-12-10T10:56:48.2806228Z             > Could not GET 'https://repo1.maven.org:443/content/groups/public/io/github/Rosemoe/sora-editor/editor/0.23.5/editor-0.23.5.pom'. Received status code 429 from server: Too Many Requests
2026-12-10T10:56:48.2807513Z 
2026-12-10T10:56:48.2807794Z * Try:
2026-12-10T10:56:48.2808386Z > Run with --info or --debug option to get more log output.
2026-12-10T10:56:48.2809141Z > Run with --scan to get full insights.
2026-12-10T10:56:48.2809739Z > Get more help at https://help.gradle.org.
2026-12-10T10:56:48.2810189Z 
2026-12-10T10:56:48.2810669Z * Exception is:
2026-12-10T10:56:48.2811719Z org.gradle.api.internal.tasks.TaskDependencyResolveException: Could not determine the dependencies of task ':core:actions:extractDebugAnnotations'.
2026-12-10T10:56:48.2813208Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext.getDependencies(CachingTaskDependencyResolveContext.java:70)
2026-12-10T10:56:48.2814573Z 	at org.gradle.execution.plan.TaskDependencyResolver.resolveDependenciesFor(TaskDependencyResolver.java:49)
2026-12-10T10:56:48.2815714Z 	at org.gradle.execution.plan.LocalTaskNode.getDependencies(LocalTaskNode.java:148)
2026-12-10T10:56:48.2816736Z 	at org.gradle.execution.plan.LocalTaskNode.resolveDependencies(LocalTaskNode.java:122)
2026-12-10T10:56:48.2817913Z 	at org.gradle.execution.plan.DefaultExecutionPlan.discoverNodeRelationships(DefaultExecutionPlan.java:182)
2026-12-10T10:56:48.2819163Z 	at org.gradle.execution.plan.DefaultExecutionPlan.doAddEntryNodes(DefaultExecutionPlan.java:154)
2026-12-10T10:56:48.2820263Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:129)
2026-12-10T10:56:48.2821645Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:121)
2026-12-10T10:56:48.2822975Z 	at org.gradle.execution.TaskNameResolvingBuildTaskScheduler.scheduleRequestedTasks(TaskNameResolvingBuildTaskScheduler.java:54)
2026-12-10T10:56:48.2824450Z 	at org.gradle.execution.DefaultTasksBuildTaskScheduler.scheduleRequestedTasks(DefaultTasksBuildTaskScheduler.java:72)
2026-12-10T10:56:48.2825794Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.lambda$scheduleRequestedTasks$0(DefaultTaskExecutionPreparer.java:46)
2026-12-10T10:56:48.2826973Z 	at org.gradle.internal.Factories$1.create(Factories.java:31)
2026-12-10T10:56:48.2827957Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withReplacedLocks(DefaultWorkerLeaseService.java:360)
2026-12-10T10:56:48.2829438Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:240)
2026-12-10T10:56:48.2831370Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:233)
2026-12-10T10:56:48.2832864Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.scheduleRequestedTasks(DefaultTaskExecutionPreparer.java:45)
2026-12-10T10:56:48.2834132Z 	at org.gradle.initialization.VintageBuildModelController.lambda$scheduleRequestedTasks$0(VintageBuildModelController.java:76)
2026-12-10T10:56:48.2835384Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:56:48.2836747Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:56:48.2837767Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:56:48.2838838Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:56:48.2840801Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:56:48.2842170Z 	at org.gradle.initialization.VintageBuildModelController.scheduleRequestedTasks(VintageBuildModelController.java:76)
2026-12-10T10:56:48.2843696Z 	at org.gradle.internal.build.DefaultBuildLifecycleController$DefaultWorkGraphBuilder.addRequestedTasks(DefaultBuildLifecycleController.java:404)
2026-12-10T10:56:48.2845672Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$0(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:56:48.2847163Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$7(DefaultBuildLifecycleController.java:189)
2026-12-10T10:56:48.2848531Z 	at org.gradle.internal.build.DefaultBuildWorkPreparer.populateWorkGraph(DefaultBuildWorkPreparer.java:42)
2026-12-10T10:56:48.2849996Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.populateTaskGraph(BuildOperationFiringBuildWorkPreparer.java:106)
2026-12-10T10:56:48.2851837Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.run(BuildOperationFiringBuildWorkPreparer.java:92)
2026-12-10T10:56:48.2853282Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:56:48.2854519Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:56:48.2855856Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.2857142Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.2858401Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.2859631Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.2861014Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:56:48.2862391Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer.populateWorkGraph(BuildOperationFiringBuildWorkPreparer.java:67)
2026-12-10T10:56:48.2863817Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$8(DefaultBuildLifecycleController.java:189)
2026-12-10T10:56:48.2865221Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:56:48.2866401Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:56:48.2867489Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:56:48.2868534Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:56:48.2869693Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:56:48.2871175Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.populateWorkGraph(DefaultBuildLifecycleController.java:189)
2026-12-10T10:56:48.2872675Z 	at org.gradle.internal.build.DefaultBuildWorkGraphController$DefaultBuildWorkGraph.populateWorkGraph(DefaultBuildWorkGraphController.java:169)
2026-12-10T10:56:48.2874104Z 	at org.gradle.composite.internal.DefaultBuildController.populateWorkGraph(DefaultBuildController.java:76)
2026-12-10T10:56:48.2875520Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraphBuilder.withWorkGraph(DefaultIncludedBuildTaskGraph.java:153)
2026-12-10T10:56:48.2877100Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$1(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:56:48.2878568Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph$1.run(DefaultIncludedBuildTaskGraph.java:209)
2026-12-10T10:56:48.2879933Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:56:48.2881595Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:56:48.2882616Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.2883468Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.2884314Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.2885105Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.2885948Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:56:48.2886895Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph.scheduleWork(DefaultIncludedBuildTaskGraph.java:204)
2026-12-10T10:56:48.2887835Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.scheduleRequestedTasks(DefaultBuildTreeWorkPreparer.java:37)
2026-12-10T10:56:48.2888914Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:36)
2026-12-10T10:56:48.2889903Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:56:48.2891256Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph.withNewWorkGraph(DefaultIncludedBuildTaskGraph.java:112)
2026-12-10T10:56:48.2892579Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController.scheduleAndRunRequestedTasks(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:56:48.2893789Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$scheduleAndRunTasks$1(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:56:48.2894997Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$runBuild$4(DefaultBuildTreeLifecycleController.java:120)
2026-12-10T10:56:48.2895822Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$6(StateTransitionController.java:169)
2026-12-10T10:56:48.2896582Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:56:48.2897278Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$7(StateTransitionController.java:169)
2026-12-10T10:56:48.2897928Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:56:48.2898626Z 	at org.gradle.internal.model.StateTransitionController.transition(StateTransitionController.java:169)
2026-12-10T10:56:48.2899376Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.runBuild(DefaultBuildTreeLifecycleController.java:117)
2026-12-10T10:56:48.2900244Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:56:48.2901806Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:72)
2026-12-10T10:56:48.2902860Z 	at org.gradle.tooling.internal.provider.ExecuteBuildActionRunner.run(ExecuteBuildActionRunner.java:31)
2026-12-10T10:56:48.2903634Z 	at org.gradle.launcher.exec.ChainingBuildActionRunner.run(ChainingBuildActionRunner.java:35)
2026-12-10T10:56:48.2904560Z 	at org.gradle.internal.buildtree.ProblemReportingBuildActionRunner.run(ProblemReportingBuildActionRunner.java:49)
2026-12-10T10:56:48.2905640Z 	at org.gradle.launcher.exec.BuildOutcomeReportingBuildActionRunner.run(BuildOutcomeReportingBuildActionRunner.java:65)
2026-12-10T10:56:48.2906725Z 	at org.gradle.tooling.internal.provider.FileSystemWatchingBuildActionRunner.run(FileSystemWatchingBuildActionRunner.java:140)
2026-12-10T10:56:48.2907749Z 	at org.gradle.launcher.exec.BuildCompletionNotifyingBuildActionRunner.run(BuildCompletionNotifyingBuildActionRunner.java:41)
2026-12-10T10:56:48.2908829Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.lambda$execute$0(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:56:48.2909898Z 	at org.gradle.composite.internal.DefaultRootBuildState.run(DefaultRootBuildState.java:123)
2026-12-10T10:56:48.2911244Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.execute(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:56:48.2912341Z 	at org.gradle.internal.buildtree.InitDeprecationLoggingActionExecutor.execute(InitDeprecationLoggingActionExecutor.java:66)
2026-12-10T10:56:48.2913192Z 	at org.gradle.internal.buildtree.InitProblems.execute(InitProblems.java:36)
2026-12-10T10:56:48.2913795Z 	at org.gradle.internal.buildtree.DefaultBuildTreeContext.execute(DefaultBuildTreeContext.java:40)
2026-12-10T10:56:48.2914560Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.lambda$execute$0(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:56:48.2915219Z 	at org.gradle.internal.buildtree.BuildTreeState.run(BuildTreeState.java:60)
2026-12-10T10:56:48.2915891Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.execute(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:56:48.2916669Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:61)
2026-12-10T10:56:48.2917474Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:56:48.2918260Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T10:56:48.2919133Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T10:56:48.2919920Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.2921100Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.2922106Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.2923177Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.2924216Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T10:56:48.2925302Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor.execute(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:56:48.2926578Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.lambda$execute$0(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:56:48.2927713Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T10:56:48.2928836Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T10:56:48.2929915Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.execute(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:56:48.2931564Z 	at org.gradle.tooling.internal.provider.continuous.ContinuousBuildActionExecutor.execute(ContinuousBuildActionExecutor.java:110)
2026-12-10T10:56:48.2932822Z 	at org.gradle.tooling.internal.provider.SubscribableBuildActionExecutor.execute(SubscribableBuildActionExecutor.java:64)
2026-12-10T10:56:48.2933982Z 	at org.gradle.internal.session.DefaultBuildSessionContext.execute(DefaultBuildSessionContext.java:46)
2026-12-10T10:56:48.2935197Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:92)
2026-12-10T10:56:48.2936800Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:80)
2026-12-10T10:56:48.2937958Z 	at org.gradle.internal.session.BuildSessionState.run(BuildSessionState.java:71)
2026-12-10T10:56:48.2939331Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:62)
2026-12-10T10:56:48.2941172Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:41)
2026-12-10T10:56:48.2942524Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:64)
2026-12-10T10:56:48.2943890Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:32)
2026-12-10T10:56:48.2945241Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:51)
2026-12-10T10:56:48.2946608Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:39)
2026-12-10T10:56:48.2947823Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:47)
2026-12-10T10:56:48.2948999Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:31)
2026-12-10T10:56:48.2949990Z 	at org.gradle.launcher.daemon.server.exec.ExecuteBuild.doBuild(ExecuteBuild.java:65)
2026-12-10T10:56:48.2951154Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:56:48.2952111Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2953216Z 	at org.gradle.launcher.daemon.server.exec.WatchForDisconnection.execute(WatchForDisconnection.java:39)
2026-12-10T10:56:48.2954284Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2955340Z 	at org.gradle.launcher.daemon.server.exec.ResetDeprecationLogger.execute(ResetDeprecationLogger.java:29)
2026-12-10T10:56:48.2956439Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2957592Z 	at org.gradle.launcher.daemon.server.exec.RequestStopIfSingleUsedDaemon.execute(RequestStopIfSingleUsedDaemon.java:35)
2026-12-10T10:56:48.2958754Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2959789Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.lambda$execute$0(ForwardClientInput.java:39)
2026-12-10T10:56:48.2961255Z 	at org.gradle.launcher.daemon.server.clientinput.ClientInputForwarder.forwardInput(ClientInputForwarder.java:88)
2026-12-10T10:56:48.2962312Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.execute(ForwardClientInput.java:36)
2026-12-10T10:56:48.2963363Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2964212Z 	at org.gradle.launcher.daemon.server.exec.LogAndCheckHealth.execute(LogAndCheckHealth.java:64)
2026-12-10T10:56:48.2964930Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2965539Z 	at org.gradle.launcher.daemon.server.exec.LogToClient.doBuild(LogToClient.java:63)
2026-12-10T10:56:48.2966171Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:56:48.2966856Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2967585Z 	at org.gradle.launcher.daemon.server.exec.EstablishBuildEnvironment.doBuild(EstablishBuildEnvironment.java:84)
2026-12-10T10:56:48.2968253Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:56:48.2968916Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.2969740Z 	at org.gradle.launcher.daemon.server.exec.StartBuildOrRespondWithBusy$1.run(StartBuildOrRespondWithBusy.java:52)
2026-12-10T10:56:48.2971409Z 	at org.gradle.launcher.daemon.server.DaemonStateCoordinator$1.run(DaemonStateCoordinator.java:297)
2026-12-10T10:56:48.2972681Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T10:56:48.2973804Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T10:56:48.2975438Z Caused by: org.gradle.api.internal.artifacts.ivyservice.DefaultLenientConfiguration$ArtifactResolveException: Could not resolve all dependencies for configuration ':core:actions:debugCompileClasspath'.
2026-12-10T10:56:48.2977075Z 	at org.gradle.api.internal.artifacts.ResolveExceptionContextualizer.mapFailure(ResolveExceptionContextualizer.java:81)
2026-12-10T10:56:48.2978538Z 	at org.gradle.api.internal.artifacts.ResolveExceptionContextualizer.mapFailures(ResolveExceptionContextualizer.java:60)
2026-12-10T10:56:48.2979684Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$DefaultResolutionHost.mapFailure(DefaultConfiguration.java:2109)
2026-12-10T10:56:48.2980838Z 	at org.gradle.api.internal.artifacts.configurations.ResolutionBackedFileCollection.visitDependencies(ResolutionBackedFileCollection.java:61)
2026-12-10T10:56:48.2981814Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext$TaskGraphImpl.getNodeValues(CachingTaskDependencyResolveContext.java:108)
2026-12-10T10:56:48.2982661Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker$GraphWithEmptyEdges.getNodeValues(CachingDirectedGraphWalker.java:213)
2026-12-10T10:56:48.2983399Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.doSearch(CachingDirectedGraphWalker.java:121)
2026-12-10T10:56:48.2984108Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.findValues(CachingDirectedGraphWalker.java:73)
2026-12-10T10:56:48.2984895Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext.getDependencies(CachingTaskDependencyResolveContext.java:67)
2026-12-10T10:56:48.2985461Z 	... 139 more
2026-12-10T10:56:48.2985986Z Caused by: org.gradle.internal.resolve.ModuleVersionResolveException: Could not resolve io.github.Rosemoe.sora-editor:editor:0.23.5.
2026-12-10T10:56:48.2986565Z Required by:
2026-12-10T10:56:48.2986883Z     project :core:actions
2026-12-10T10:56:48.2987214Z     project :core:actions > project :core:common
2026-12-10T10:56:48.2987802Z Caused by: org.gradle.internal.resolve.ModuleVersionResolveException: Could not resolve io.github.Rosemoe.sora-editor:editor:0.23.5.
2026-12-10T10:56:48.2988740Z Caused by: org.gradle.api.resources.ResourceException: Could not get resource 'https://repo.maven.apache.org/maven2/io/github/Rosemoe/sora-editor/editor/0.23.5/editor-0.23.5.pom'.
2026-12-10T10:56:48.2989547Z 	at org.gradle.internal.resource.ResourceExceptions.failure(ResourceExceptions.java:74)
2026-12-10T10:56:48.2990124Z 	at org.gradle.internal.resource.ResourceExceptions.getFailed(ResourceExceptions.java:57)
2026-12-10T10:56:48.2991193Z 	at org.gradle.api.internal.artifacts.repositories.resolver.DefaultExternalResourceArtifactResolver.downloadByCoords(DefaultExternalResourceArtifactResolver.java:154)
2026-12-10T10:56:48.2992414Z 	at org.gradle.api.internal.artifacts.repositories.resolver.DefaultExternalResourceArtifactResolver.downloadStaticResource(DefaultExternalResourceArtifactResolver.java:94)
2026-12-10T10:56:48.2993571Z 	at org.gradle.api.internal.artifacts.repositories.resolver.DefaultExternalResourceArtifactResolver.resolveArtifact(DefaultExternalResourceArtifactResolver.java:60)
2026-12-10T10:56:48.2994719Z 	at org.gradle.api.internal.artifacts.repositories.metadata.AbstractRepositoryMetadataSource.parseMetaDataFromArtifact(AbstractRepositoryMetadataSource.java:79)
2026-12-10T10:56:48.2995755Z 	at org.gradle.api.internal.artifacts.repositories.metadata.AbstractRepositoryMetadataSource.create(AbstractRepositoryMetadataSource.java:69)
2026-12-10T10:56:48.2996682Z 	at org.gradle.api.internal.artifacts.repositories.metadata.DefaultMavenPomMetadataSource.create(DefaultMavenPomMetadataSource.java:40)
2026-12-10T10:56:48.2997902Z 	at org.gradle.api.internal.artifacts.repositories.metadata.RedirectingGradleMetadataModuleMetadataSource.create(RedirectingGradleMetadataModuleMetadataSource.java:52)
2026-12-10T10:56:48.2998965Z 	at org.gradle.api.internal.artifacts.repositories.resolver.ExternalResourceResolver.resolveStaticDependency(ExternalResourceResolver.java:234)
2026-12-10T10:56:48.2999904Z 	at org.gradle.api.internal.artifacts.repositories.resolver.MavenResolver.doResolveComponentMetaData(MavenResolver.java:113)
2026-12-10T10:56:48.3001131Z 	at org.gradle.api.internal.artifacts.repositories.resolver.ExternalResourceResolver$RemoteRepositoryAccess.resolveComponentMetaData(ExternalResourceResolver.java:415)
2026-12-10T10:56:48.3002317Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.CachingModuleComponentRepository$ResolveAndCacheRepositoryAccess.resolveComponentMetaDataAndCache(CachingModuleComponentRepository.java:396)
2026-12-10T10:56:48.3021020Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.CachingModuleComponentRepository$ResolveAndCacheRepositoryAccess.resolveComponentMetaData(CachingModuleComponentRepository.java:390)
2026-12-10T10:56:48.3023552Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ErrorHandlingModuleComponentRepository$ErrorHandlingModuleComponentRepositoryAccess.lambda$resolveComponentMetaData$5(ErrorHandlingModuleComponentRepository.java:150)
2026-12-10T10:56:48.3025886Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ErrorHandlingModuleComponentRepository$ErrorHandlingModuleComponentRepositoryAccess.lambda$tryResolveAndMaybeDisable$15(ErrorHandlingModuleComponentRepository.java:220)
2026-12-10T10:56:48.3028321Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ErrorHandlingModuleComponentRepository$ErrorHandlingModuleComponentRepositoryAccess.tryResolveAndMaybeDisable(ErrorHandlingModuleComponentRepository.java:236)
2026-12-10T10:56:48.3030937Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ErrorHandlingModuleComponentRepository$ErrorHandlingModuleComponentRepositoryAccess.tryResolveAndMaybeDisable(ErrorHandlingModuleComponentRepository.java:219)
2026-12-10T10:56:48.3033348Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ErrorHandlingModuleComponentRepository$ErrorHandlingModuleComponentRepositoryAccess.performOperationWithRetries(ErrorHandlingModuleComponentRepository.java:203)
2026-12-10T10:56:48.3035765Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ErrorHandlingModuleComponentRepository$ErrorHandlingModuleComponentRepositoryAccess.resolveComponentMetaData(ErrorHandlingModuleComponentRepository.java:149)
2026-12-10T10:56:48.3037657Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ComponentMetaDataResolveState.process(ComponentMetaDataResolveState.java:70)
2026-12-10T10:56:48.3039179Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.ComponentMetaDataResolveState.resolve(ComponentMetaDataResolveState.java:62)
2026-12-10T10:56:48.3162194Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.RepositoryChainComponentMetaDataResolver.findBestMatch(RepositoryChainComponentMetaDataResolver.java:167)
2026-12-10T10:56:48.3163988Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.RepositoryChainComponentMetaDataResolver.findBestMatch(RepositoryChainComponentMetaDataResolver.java:147)
2026-12-10T10:56:48.3165695Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.RepositoryChainComponentMetaDataResolver.resolveModule(RepositoryChainComponentMetaDataResolver.java:117)
2026-12-10T10:56:48.3167355Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.RepositoryChainComponentMetaDataResolver.lambda$createValueContainerFor$1(RepositoryChainComponentMetaDataResolver.java:87)
2026-12-10T10:56:48.3168988Z 	at org.gradle.internal.model.CalculatedValueContainerFactory$SupplierBackedCalculator.calculateValue(CalculatedValueContainerFactory.java:74)
2026-12-10T10:56:48.3170717Z 	at org.gradle.internal.model.CalculatedValueContainer$CalculationState.lambda$attachValue$0(CalculatedValueContainer.java:229)
2026-12-10T10:56:48.3171698Z 	at org.gradle.internal.Try.ofFailable(Try.java:41)
2026-12-10T10:56:48.3172498Z 	at org.gradle.internal.model.CalculatedValueContainer$CalculationState.attachValue(CalculatedValueContainer.java:224)
2026-12-10T10:56:48.3173607Z 	at org.gradle.internal.model.CalculatedValueContainer.finalizeIfNotAlready(CalculatedValueContainer.java:197)
2026-12-10T10:56:48.3174711Z 	at org.gradle.internal.model.CalculatedValueContainer.finalizeIfNotAlready(CalculatedValueContainer.java:188)
2026-12-10T10:56:48.3176103Z 	at org.gradle.api.internal.artifacts.ivyservice.ivyresolve.RepositoryChainComponentMetaDataResolver.resolve(RepositoryChainComponentMetaDataResolver.java:78)
2026-12-10T10:56:48.3177735Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.ComponentResolversChain$ComponentMetaDataResolverChain.resolve(ComponentResolversChain.java:90)
2026-12-10T10:56:48.3179073Z 	at org.gradle.api.internal.artifacts.ivyservice.clientmodule.ClientModuleResolver.resolve(ClientModuleResolver.java:70)
2026-12-10T10:56:48.3180291Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.ComponentState.resolve(ComponentState.java:227)
2026-12-10T10:56:48.3203743Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.ComponentState.getResolveStateOrNull(ComponentState.java:171)
2026-12-10T10:56:48.3205174Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.EdgeState.calculateTargetConfigurations(EdgeState.java:218)
2026-12-10T10:56:48.3206463Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.EdgeState.attachToTargetConfigurations(EdgeState.java:147)
2026-12-10T10:56:48.3207816Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.DependencyGraphBuilder.attachToTargetRevisionsSerially(DependencyGraphBuilder.java:367)
2026-12-10T10:56:48.3209154Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.DependencyGraphBuilder.resolveEdges(DependencyGraphBuilder.java:259)
2026-12-10T10:56:48.3210737Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.DependencyGraphBuilder.traverseGraph(DependencyGraphBuilder.java:194)
2026-12-10T10:56:48.3212090Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.graph.builder.DependencyGraphBuilder.resolve(DependencyGraphBuilder.java:164)
2026-12-10T10:56:48.3213311Z 	at org.gradle.api.internal.artifacts.ivyservice.resolveengine.DependencyGraphResolver.resolve(DependencyGraphResolver.java:121)
2026-12-10T10:56:48.3214496Z 	at org.gradle.api.internal.artifacts.ivyservice.DefaultConfigurationResolver.doResolve(DefaultConfigurationResolver.java:392)
2026-12-10T10:56:48.3215694Z 	at org.gradle.api.internal.artifacts.ivyservice.DefaultConfigurationResolver.resolveGraph(DefaultConfigurationResolver.java:287)
2026-12-10T10:56:48.3217044Z 	at org.gradle.api.internal.artifacts.ivyservice.ShortCircuitEmptyConfigurationResolver.resolveGraph(ShortCircuitEmptyConfigurationResolver.java:91)
2026-12-10T10:56:48.3218276Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$1.call(DefaultConfiguration.java:757)
2026-12-10T10:56:48.3219265Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$1.call(DefaultConfiguration.java:749)
2026-12-10T10:56:48.3220610Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T10:56:48.3221852Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T10:56:48.3222926Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.3223893Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3225104Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.3226156Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3227071Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T10:56:48.3228211Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration.resolveGraphInBuildOperation(DefaultConfiguration.java:749)
2026-12-10T10:56:48.3229559Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration.lambda$resolveExclusivelyIfRequired$7(DefaultConfiguration.java:741)
2026-12-10T10:56:48.3231021Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$CalculatedModelValueImpl.update(DefaultProjectStateRegistry.java:505)
2026-12-10T10:56:48.3232045Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration.resolveExclusivelyIfRequired(DefaultConfiguration.java:736)
2026-12-10T10:56:48.3233249Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration.resolveGraphIfRequired(DefaultConfiguration.java:729)
2026-12-10T10:56:48.3234462Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration.access$500(DefaultConfiguration.java:156)
2026-12-10T10:56:48.3235731Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$ResolverResultsResolutionResultProvider.getValue(DefaultConfiguration.java:703)
2026-12-10T10:56:48.3237253Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$ResolverResultsResolutionResultProvider.getTaskDependencyValue(DefaultConfiguration.java:685)
2026-12-10T10:56:48.3238859Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$ResolverResultsResolutionResultProvider.getTaskDependencyValue(DefaultConfiguration.java:664)
2026-12-10T10:56:48.3240483Z 	at org.gradle.api.internal.artifacts.configurations.ResolutionResultProvider$1.getTaskDependencyValue(ResolutionResultProvider.java:48)
2026-12-10T10:56:48.3241868Z 	at org.gradle.api.internal.artifacts.configurations.ResolutionBackedFileCollection.visitDependencies(ResolutionBackedFileCollection.java:57)
2026-12-10T10:56:48.3243239Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext$TaskGraphImpl.getNodeValues(CachingTaskDependencyResolveContext.java:108)
2026-12-10T10:56:48.3244513Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker$GraphWithEmptyEdges.getNodeValues(CachingDirectedGraphWalker.java:213)
2026-12-10T10:56:48.3245645Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.doSearch(CachingDirectedGraphWalker.java:121)
2026-12-10T10:56:48.3246612Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.findValues(CachingDirectedGraphWalker.java:73)
2026-12-10T10:56:48.3247568Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext.getDependencies(CachingTaskDependencyResolveContext.java:67)
2026-12-10T10:56:48.3248585Z 	at org.gradle.execution.plan.TaskDependencyResolver.resolveDependenciesFor(TaskDependencyResolver.java:49)
2026-12-10T10:56:48.3249513Z 	at org.gradle.execution.plan.LocalTaskNode.getDependencies(LocalTaskNode.java:148)
2026-12-10T10:56:48.3250543Z 	at org.gradle.execution.plan.LocalTaskNode.resolveDependencies(LocalTaskNode.java:122)
2026-12-10T10:56:48.3251541Z 	at org.gradle.execution.plan.DefaultExecutionPlan.discoverNodeRelationships(DefaultExecutionPlan.java:182)
2026-12-10T10:56:48.3252402Z 	at org.gradle.execution.plan.DefaultExecutionPlan.doAddEntryNodes(DefaultExecutionPlan.java:154)
2026-12-10T10:56:48.3253210Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:129)
2026-12-10T10:56:48.3254082Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:121)
2026-12-10T10:56:48.3255235Z 	at org.gradle.execution.TaskNameResolvingBuildTaskScheduler.scheduleRequestedTasks(TaskNameResolvingBuildTaskScheduler.java:54)
2026-12-10T10:56:48.3256588Z 	at org.gradle.execution.DefaultTasksBuildTaskScheduler.scheduleRequestedTasks(DefaultTasksBuildTaskScheduler.java:72)
2026-12-10T10:56:48.3257793Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.lambda$scheduleRequestedTasks$0(DefaultTaskExecutionPreparer.java:46)
2026-12-10T10:56:48.3258623Z 	at org.gradle.internal.Factories$1.create(Factories.java:31)
2026-12-10T10:56:48.3259364Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withReplacedLocks(DefaultWorkerLeaseService.java:360)
2026-12-10T10:56:48.3260795Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:240)
2026-12-10T10:56:48.3262290Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:233)
2026-12-10T10:56:48.3263605Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.scheduleRequestedTasks(DefaultTaskExecutionPreparer.java:45)
2026-12-10T10:56:48.3264752Z 	at org.gradle.initialization.VintageBuildModelController.lambda$scheduleRequestedTasks$0(VintageBuildModelController.java:76)
2026-12-10T10:56:48.3265810Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:56:48.3266719Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:56:48.3267609Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:56:48.3268419Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:56:48.3269356Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:56:48.3270604Z 	at org.gradle.initialization.VintageBuildModelController.scheduleRequestedTasks(VintageBuildModelController.java:76)
2026-12-10T10:56:48.3271663Z 	at org.gradle.internal.build.DefaultBuildLifecycleController$DefaultWorkGraphBuilder.addRequestedTasks(DefaultBuildLifecycleController.java:404)
2026-12-10T10:56:48.3272745Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$0(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:56:48.3273717Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$7(DefaultBuildLifecycleController.java:189)
2026-12-10T10:56:48.3274773Z 	at org.gradle.internal.build.DefaultBuildWorkPreparer.populateWorkGraph(DefaultBuildWorkPreparer.java:42)
2026-12-10T10:56:48.3275876Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.populateTaskGraph(BuildOperationFiringBuildWorkPreparer.java:106)
2026-12-10T10:56:48.3277250Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.run(BuildOperationFiringBuildWorkPreparer.java:92)
2026-12-10T10:56:48.3278384Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:56:48.3279346Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:56:48.3282642Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.3283832Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3284862Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.3285900Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3286891Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:56:48.3288102Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer.populateWorkGraph(BuildOperationFiringBuildWorkPreparer.java:67)
2026-12-10T10:56:48.3289737Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$8(DefaultBuildLifecycleController.java:189)
2026-12-10T10:56:48.3291115Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:56:48.3292121Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:56:48.3293171Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:56:48.3294197Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:56:48.3295201Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:56:48.3296119Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.populateWorkGraph(DefaultBuildLifecycleController.java:189)
2026-12-10T10:56:48.3297266Z 	at org.gradle.internal.build.DefaultBuildWorkGraphController$DefaultBuildWorkGraph.populateWorkGraph(DefaultBuildWorkGraphController.java:169)
2026-12-10T10:56:48.3298445Z 	at org.gradle.composite.internal.DefaultBuildController.populateWorkGraph(DefaultBuildController.java:76)
2026-12-10T10:56:48.3299668Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraphBuilder.withWorkGraph(DefaultIncludedBuildTaskGraph.java:153)
2026-12-10T10:56:48.3304337Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$1(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:56:48.3305641Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph$1.run(DefaultIncludedBuildTaskGraph.java:209)
2026-12-10T10:56:48.3306749Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:56:48.3307751Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:56:48.3308734Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.3309698Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3310914Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.3311909Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3312858Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:56:48.3313833Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph.scheduleWork(DefaultIncludedBuildTaskGraph.java:204)
2026-12-10T10:56:48.3315006Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.scheduleRequestedTasks(DefaultBuildTreeWorkPreparer.java:37)
2026-12-10T10:56:48.3316142Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:36)
2026-12-10T10:56:48.3317196Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:56:48.3335907Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph.withNewWorkGraph(DefaultIncludedBuildTaskGraph.java:112)
2026-12-10T10:56:48.3337179Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController.scheduleAndRunRequestedTasks(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:56:48.3338576Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$scheduleAndRunTasks$1(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:56:48.3339889Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$runBuild$4(DefaultBuildTreeLifecycleController.java:120)
2026-12-10T10:56:48.3341545Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$6(StateTransitionController.java:169)
2026-12-10T10:56:48.3343348Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:56:48.3344344Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$7(StateTransitionController.java:169)
2026-12-10T10:56:48.3345292Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:56:48.3346153Z 	at org.gradle.internal.model.StateTransitionController.transition(StateTransitionController.java:169)
2026-12-10T10:56:48.3347209Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.runBuild(DefaultBuildTreeLifecycleController.java:117)
2026-12-10T10:56:48.3348463Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:56:48.3349711Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:72)
2026-12-10T10:56:48.3351141Z 	at org.gradle.tooling.internal.provider.ExecuteBuildActionRunner.run(ExecuteBuildActionRunner.java:31)
2026-12-10T10:56:48.3352094Z 	at org.gradle.launcher.exec.ChainingBuildActionRunner.run(ChainingBuildActionRunner.java:35)
2026-12-10T10:56:48.3353093Z 	at org.gradle.internal.buildtree.ProblemReportingBuildActionRunner.run(ProblemReportingBuildActionRunner.java:49)
2026-12-10T10:56:48.3354237Z 	at org.gradle.launcher.exec.BuildOutcomeReportingBuildActionRunner.run(BuildOutcomeReportingBuildActionRunner.java:65)
2026-12-10T10:56:48.3355408Z 	at org.gradle.tooling.internal.provider.FileSystemWatchingBuildActionRunner.run(FileSystemWatchingBuildActionRunner.java:140)
2026-12-10T10:56:48.3356668Z 	at org.gradle.launcher.exec.BuildCompletionNotifyingBuildActionRunner.run(BuildCompletionNotifyingBuildActionRunner.java:41)
2026-12-10T10:56:48.3357852Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.lambda$execute$0(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:56:48.3358878Z 	at org.gradle.composite.internal.DefaultRootBuildState.run(DefaultRootBuildState.java:123)
2026-12-10T10:56:48.3359867Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.execute(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:56:48.3361343Z 	at org.gradle.internal.buildtree.InitDeprecationLoggingActionExecutor.execute(InitDeprecationLoggingActionExecutor.java:66)
2026-12-10T10:56:48.3362306Z 	at org.gradle.internal.buildtree.InitProblems.execute(InitProblems.java:36)
2026-12-10T10:56:48.3363102Z 	at org.gradle.internal.buildtree.DefaultBuildTreeContext.execute(DefaultBuildTreeContext.java:40)
2026-12-10T10:56:48.3364189Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.lambda$execute$0(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:56:48.3365141Z 	at org.gradle.internal.buildtree.BuildTreeState.run(BuildTreeState.java:60)
2026-12-10T10:56:48.3366068Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.execute(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:56:48.3367267Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:61)
2026-12-10T10:56:48.3368415Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:56:48.3369615Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T10:56:48.3371065Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T10:56:48.3372199Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.3373194Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3374330Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.3375415Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3376435Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T10:56:48.3377567Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor.execute(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:56:48.3378749Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.lambda$execute$0(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:56:48.3379787Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T10:56:48.3380954Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T10:56:48.3382072Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.execute(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:56:48.3383297Z 	at org.gradle.tooling.internal.provider.continuous.ContinuousBuildActionExecutor.execute(ContinuousBuildActionExecutor.java:110)
2026-12-10T10:56:48.3384514Z 	at org.gradle.tooling.internal.provider.SubscribableBuildActionExecutor.execute(SubscribableBuildActionExecutor.java:64)
2026-12-10T10:56:48.3385570Z 	at org.gradle.internal.session.DefaultBuildSessionContext.execute(DefaultBuildSessionContext.java:46)
2026-12-10T10:56:48.3386742Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:92)
2026-12-10T10:56:48.3388163Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:80)
2026-12-10T10:56:48.3389249Z 	at org.gradle.internal.session.BuildSessionState.run(BuildSessionState.java:71)
2026-12-10T10:56:48.3390494Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:62)
2026-12-10T10:56:48.3391914Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:41)
2026-12-10T10:56:48.3393219Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:64)
2026-12-10T10:56:48.3394420Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:32)
2026-12-10T10:56:48.3395739Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:51)
2026-12-10T10:56:48.3397100Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:39)
2026-12-10T10:56:48.3398367Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:47)
2026-12-10T10:56:48.3399459Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:31)
2026-12-10T10:56:48.3401556Z 	at org.gradle.launcher.daemon.server.exec.ExecuteBuild.doBuild(ExecuteBuild.java:65)
2026-12-10T10:56:48.3402367Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:56:48.3403316Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3404273Z 	at org.gradle.launcher.daemon.server.exec.WatchForDisconnection.execute(WatchForDisconnection.java:39)
2026-12-10T10:56:48.3405242Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3406211Z 	at org.gradle.launcher.daemon.server.exec.ResetDeprecationLogger.execute(ResetDeprecationLogger.java:29)
2026-12-10T10:56:48.3407335Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3408582Z 	at org.gradle.launcher.daemon.server.exec.RequestStopIfSingleUsedDaemon.execute(RequestStopIfSingleUsedDaemon.java:35)
2026-12-10T10:56:48.3409652Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3410837Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.lambda$execute$0(ForwardClientInput.java:39)
2026-12-10T10:56:48.3411869Z 	at org.gradle.launcher.daemon.server.clientinput.ClientInputForwarder.forwardInput(ClientInputForwarder.java:88)
2026-12-10T10:56:48.3412856Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.execute(ForwardClientInput.java:36)
2026-12-10T10:56:48.3413790Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3414719Z 	at org.gradle.launcher.daemon.server.exec.LogAndCheckHealth.execute(LogAndCheckHealth.java:64)
2026-12-10T10:56:48.3415669Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3416545Z 	at org.gradle.launcher.daemon.server.exec.LogToClient.doBuild(LogToClient.java:63)
2026-12-10T10:56:48.3417348Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:56:48.3418257Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3419250Z 	at org.gradle.launcher.daemon.server.exec.EstablishBuildEnvironment.doBuild(EstablishBuildEnvironment.java:84)
2026-12-10T10:56:48.3420217Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:56:48.3421493Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:56:48.3422500Z 	at org.gradle.launcher.daemon.server.exec.StartBuildOrRespondWithBusy$1.run(StartBuildOrRespondWithBusy.java:52)
2026-12-10T10:56:48.3423520Z 	at org.gradle.launcher.daemon.server.DaemonStateCoordinator$1.run(DaemonStateCoordinator.java:297)
2026-12-10T10:56:48.3424456Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T10:56:48.3425381Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T10:56:48.3426962Z Caused by: org.gradle.internal.resource.transport.http.HttpErrorStatusCodeException: Could not GET 'https://repo.maven.apache.org/maven2/io/github/Rosemoe/sora-editor/editor/0.23.5/editor-0.23.5.pom'. Received status code 429 from server: Too Many Requests
2026-12-10T10:56:48.3428556Z 	at org.gradle.internal.resource.transport.http.HttpClientHelper.processResponse(HttpClientHelper.java:249)
2026-12-10T10:56:48.3429597Z 	at org.gradle.internal.resource.transport.http.HttpClientHelper.performGet(HttpClientHelper.java:103)
2026-12-10T10:56:48.3430861Z 	at org.gradle.internal.resource.transport.http.HttpResourceAccessor.openResource(HttpResourceAccessor.java:45)
2026-12-10T10:56:48.3431963Z 	at org.gradle.internal.resource.transport.http.HttpResourceAccessor.openResource(HttpResourceAccessor.java:30)
2026-12-10T10:56:48.3433132Z 	at org.gradle.internal.resource.transfer.AbstractExternalResourceAccessor.withContent(AbstractExternalResourceAccessor.java:32)
2026-12-10T10:56:48.3434395Z 	at org.gradle.internal.resource.transfer.DefaultExternalResourceConnector.withContent(DefaultExternalResourceConnector.java:59)
2026-12-10T10:56:48.3435798Z 	at org.gradle.internal.resource.transfer.ProgressLoggingExternalResourceAccessor$DownloadOperation.call(ProgressLoggingExternalResourceAccessor.java:123)
2026-12-10T10:56:48.3437181Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T10:56:48.3438404Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T10:56:48.3439832Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:56:48.3441117Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3442068Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:56:48.3443135Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:56:48.3444184Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T10:56:48.3445452Z 	at org.gradle.internal.resource.transfer.ProgressLoggingExternalResourceAccessor.withContent(ProgressLoggingExternalResourceAccessor.java:46)
2026-12-10T10:56:48.3446895Z 	at org.gradle.internal.resource.transfer.AccessorBackedExternalResource.withContentIfPresent(AccessorBackedExternalResource.java:103)
2026-12-10T10:56:48.3448350Z 	at org.gradle.internal.resource.transfer.DefaultCacheAwareExternalResourceAccessor.copyToCache(DefaultCacheAwareExternalResourceAccessor.java:188)
2026-12-10T10:56:48.3449883Z 	at org.gradle.internal.resource.transfer.DefaultCacheAwareExternalResourceAccessor.lambda$getResource$1(DefaultCacheAwareExternalResourceAccessor.java:86)
2026-12-10T10:56:48.3451381Z 	at org.gradle.cache.internal.ProducerGuard$AdaptiveProducerGuard.guardByKey(ProducerGuard.java:97)
2026-12-10T10:56:48.3452555Z 	at org.gradle.internal.resource.transfer.DefaultCacheAwareExternalResourceAccessor.getResource(DefaultCacheAwareExternalResourceAccessor.java:80)
2026-12-10T10:56:48.3454164Z 	at org.gradle.api.internal.artifacts.repositories.resolver.DefaultExternalResourceArtifactResolver.downloadByCoords(DefaultExternalResourceArtifactResolver.java:149)
2026-12-10T10:56:48.3455230Z 	... 208 more
2026-12-10T10:56:48.3455395Z 
2026-12-10T10:56:48.3455402Z 
2026-12-10T10:56:48.3455532Z BUILD FAILED in 1m 14s
2026-12-10T10:56:48.7154216Z ##[error]Process completed with exit code 1.
2026-12-10T10:56:48.7311313Z Post job cleanup.
2026-12-10T10:56:48.9150746Z In post-action step
2026-12-10T10:56:48.9158815Z ##[group]Stopping Gradle daemons
2026-12-10T10:56:48.9159498Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T10:56:48.9171406Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T10:56:49.6630086Z Stopping Daemon(s)
2026-12-10T10:56:49.6642486Z 1 Daemon stopped
2026-12-10T10:56:49.6807123Z ##[endgroup]
2026-12-10T10:56:49.6825263Z ##[group]Provision Gradle >= 8.11
2026-12-10T10:56:52.5499965Z Gradle version 9.9.3 is available at /usr/bin/gradle and >= 8.11. Not installing.
2026-12-10T10:56:52.5501303Z ##[endgroup]
2026-12-10T10:56:52.5503130Z ##[group]Executing Gradle to clean up caches
2026-12-10T10:56:52.5503514Z Cleaning up caches last used before 1796900130074
2026-12-10T10:56:52.5505977Z [command]/usr/bin/gradle -g /home/runner/.gradle -I init.gradle --info --no-daemon --no-scan --build-cache -DGITHUB_DEPENDENCY_GRAPH_ENABLED=false -DGRADLE_ACTIONS_SKIP_BUILD_RESULT_CAPTURE=true noop
2026-12-10T10:56:52.8792720Z Initialized native services in: /home/runner/.gradle/native
2026-12-10T10:56:52.8816256Z Initialized jansi services in: /home/runner/.gradle/native
2026-12-10T10:56:53.0133844Z The current JVM process isn't compatible with build requirement. The maximum heap size is insufficient.
2026-12-10T10:56:53.0134293Z 
2026-12-10T10:56:53.1137247Z To honour the JVM settings for this build a single-use Daemon process will be forked. For more on this, please refer to https://docs.gradle.org/9.9.3/userguide/gradle_daemon.html#sec:disabling_the_daemon in the Gradle documentation.
2026-12-10T10:56:53.1143016Z Starting process 'Gradle build daemon'. Working directory: /home/runner/.gradle/daemon/9.9.3 Command: /usr/lib/jvm/temurin-17-jdk-amd64/bin/java --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.prefs/java.util.prefs=ALL-UNNAMED --add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED --add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED --add-opens=java.base/java.nio.charset=ALL-UNNAMED --add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.base/java.util.concurrent.atomic=ALL-UNNAMED --add-opens=java.xml/javax.xml.namespace=ALL-UNNAMED --add-opens=java.base/java.time=ALL-UNNAMED -XX:MaxMetaspaceSize=384m -XX:+HeapDumpOnOutOfMemoryError -Xms256m -Xmx512m -Dfile.encoding=UTF-8 -Duser.country -Duser.language=en -Duser.variant -cp /usr/share/gradle-9.9.3/lib/gradle-daemon-main-9.9.3.jar -javaagent:/usr/share/gradle-9.9.3/lib/agents/gradle-instrumentation-agent-9.9.3.jar org.gradle.launcher.daemon.bootstrap.GradleDaemon 9.9.3
2026-12-10T10:56:53.1147494Z Successfully started process 'Gradle build daemon'
2026-12-10T10:56:55.2141702Z An attempt to start the daemon took 2.118 secs.
2026-12-10T10:56:55.3132564Z The client will now receive all logging from the daemon (pid: 2917). The daemon log file: /home/runner/.gradle/daemon/9.9.3/daemon-2917.out.log
2026-12-10T10:56:55.3133607Z Daemon will be stopped at the end of the build 
2026-12-10T10:56:55.7125339Z Using 4 worker leases.
2026-12-10T10:56:55.8130810Z Operational build model parameters: {cachingModelBuilding=false, configurationCache=false, configurationCacheDisabledReason=null, configurationCacheParallelLoad=false, configurationCacheParallelStore=false, configureOnDemand=false, invalidateCoupledProjects=false, isolatedProjects=false, isolatedProjectsDiagnostics=false, isolatedProjectsDangerouslyIgnoreProblems=false, modelAsProjectDependency=false, modelBuilding=false, parallelModelBuilding=false, parallelProjectConfiguration=false, parallelProjectExecution=false, vintage=true}
2026-12-10T10:56:56.1146212Z Received JVM installation metadata from '/usr/lib/jvm/temurin-17-jdk-amd64': {JAVA_HOME=/usr/lib/jvm/temurin-17-jdk-amd64, JAVA_VERSION=17.0.21.1, JAVA_VENDOR=Eclipse Adoptium, RUNTIME_NAME=OpenJDK Runtime Environment, RUNTIME_VERSION=17.0.21.1+2, VM_NAME=OpenJDK 64-Bit Server VM, VM_VERSION=17.0.21.1+2, VM_VENDOR=Eclipse Adoptium, OS_ARCH=amd64}
2026-12-10T10:56:56.4127852Z Watching the file system is configured to be enabled if available
2026-12-10T10:56:56.4136848Z Now considering [/home/runner/work/_temp/dummy-cleanup-project] as hierarchies to watch
2026-12-10T10:56:56.4139258Z File system watching is active
2026-12-10T10:56:56.8139944Z Caching disabled for Groovy DSL script compilation (cp_init) because:
2026-12-10T10:56:56.8141002Z   Build cache is disabled
2026-12-10T10:56:56.8141475Z   Not worth caching.
2026-12-10T10:56:56.8142046Z Compiling initialization script '/home/runner/work/_temp/dummy-cleanup-project/init.gradle' using SubsetScriptTransformer.
2026-12-10T10:56:57.5132243Z Caching disabled for Groovy DSL script compilation (init) because:
2026-12-10T10:56:57.5151613Z   Build cache is disabled
2026-12-10T10:56:57.5181481Z   Not worth caching.
2026-12-10T10:56:57.5182225Z Compiling initialization script '/home/runner/work/_temp/dummy-cleanup-project/init.gradle' using BuildScriptTransformer.
2026-12-10T10:56:58.0141883Z gradle/actions: Not capturing build results
2026-12-10T10:56:58.1128837Z Starting Build
2026-12-10T10:56:58.2127252Z Settings evaluated using settings file '/home/runner/work/_temp/dummy-cleanup-project/settings.gradle'.
2026-12-10T10:56:58.2128620Z Using local directory build cache for the root build (location = /home/runner/.gradle/caches/build-cache-1, remove unused entries = older than 2026-12-10 10:55:30 UTC).
2026-12-10T10:56:58.3147924Z Projects loaded. Root project using build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle'.
2026-12-10T10:56:58.3149135Z Included projects: [root project 'dummy-cleanup-project']
2026-12-10T10:56:58.5132967Z 
2026-12-10T10:56:58.5142665Z > Configure project :
2026-12-10T10:56:58.5144149Z Evaluating root project 'dummy-cleanup-project' using build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle'.
2026-12-10T10:56:58.5145009Z All projects evaluated.
2026-12-10T10:56:58.5145419Z Task name matched 'noop'
2026-12-10T10:56:58.5145854Z Selected primary task 'noop' from project :
2026-12-10T10:56:58.6125211Z Tasks to be executed: [task ':noop']
2026-12-10T10:56:58.6126149Z Tasks that were excluded: []
2026-12-10T10:56:58.6126619Z Resolve mutations for :noop (Thread[Execution worker,5,main]) started.
2026-12-10T10:56:58.6127094Z :noop (Thread[Execution worker,5,main]) started.
2026-12-10T10:56:58.6127329Z 
2026-12-10T10:56:58.6127445Z > Task :noop UP-TO-DATE
2026-12-10T10:56:58.6127745Z Skipping task ':noop' as it has no actions.
2026-12-10T10:56:58.6128009Z 
2026-12-10T10:56:58.6128130Z BUILD SUCCESSFUL in 6s
2026-12-10T10:56:58.6128664Z Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.9.3/userguide/configuration_cache_enabling.html
2026-12-10T10:56:58.6129405Z Build cache (/home/runner/.gradle/caches/build-cache-1) removing files not accessed on or after Thu Dec 10 10:55:30 UTC 2026.
2026-12-10T10:56:58.6129994Z Build cache (/home/runner/.gradle/caches/build-cache-1) cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6130604Z Build cache (/home/runner/.gradle/caches/build-cache-1) cleaned up in 0.002 secs.
2026-12-10T10:56:58.6954100Z jars (/home/runner/.gradle/caches/jars-9) cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6973027Z jars (/home/runner/.gradle/caches/jars-9) removing files not accessed on or after Thu Dec 10 10:55:30 UTC 2026.
2026-12-10T10:56:58.6973734Z jars (/home/runner/.gradle/caches/jars-9) cleanup deleted 1 files/directories.
2026-12-10T10:56:58.6974227Z jars (/home/runner/.gradle/caches/jars-9) cleaned up in 0.01 secs.
2026-12-10T10:56:58.6974711Z groovy-dsl removing files not accessed on or after Thu Dec 10 10:55:30 UTC 2026.
2026-12-10T10:56:58.6975185Z groovy-dsl cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6975878Z groovy-dsl cleaned up in 0.007 secs.
2026-12-10T10:56:58.6976345Z artifact cache (/home/runner/.gradle/caches/modules-2) cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6977151Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6978068Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] removing files not accessed on or after Thu Dec 10 10:55:30 UTC 2026.
2026-12-10T10:56:58.6978842Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6979534Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6980266Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] removing files not accessed on or after Thu Dec 10 10:55:30 UTC 2026.
2026-12-10T10:56:58.6981226Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6981929Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/metadata-2.107] cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6982518Z artifact cache (/home/runner/.gradle/caches/modules-2) cleanup deleted 0 files/directories.
2026-12-10T10:56:58.6982958Z artifact cache (/home/runner/.gradle/caches/modules-2) cleaned up in 0.037 secs.
2026-12-10T10:56:58.7748349Z ##[endgroup]
2026-12-10T10:56:58.7748836Z ##[group]Caching Gradle state
2026-12-10T10:56:58.9575662Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:56:59.1494586Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:56:59.2699721Z Sent 127077 of 127077 (100.0%), 3.2 MBs/sec
2026-12-10T10:56:59.3104801Z Sent 203973 of 203973 (100.0%), 2.8 MBs/sec
2026-12-10T10:56:59.3704511Z Saved cache entry with key gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80 from /home/runner/.gradle/caches/jars-*/*/ in 425ms
2026-12-10T10:56:59.3731389Z Saved cache entry with key gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516 from /home/runner/.gradle/caches/*/groovy-dsl/*/ in 239ms
2026-12-10T10:56:59.7512291Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:57:02.2175340Z Sent 34108805 of 168326533 (20.3%), 32.5 MBs/sec
2026-12-10T10:57:02.8297845Z Sent 168326533 of 168326533 (100.0%), 99.6 MBs/sec
2026-12-10T10:57:02.8978193Z Saved cache entry with key gradle-transforms-v1-b79606e571b639b0607e379ba69be792 from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 3441ms
2026-12-10T10:57:03.0923840Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:57:03.4909689Z Sent 9733979 of 9733979 (100.0%), 41.6 MBs/sec
2026-12-10T10:57:03.5526755Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-f0ab3b413545263601367dba9d61c39638285418 from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 468ms
2026-12-10T10:57:03.5528285Z ##[endgroup]
2026-12-10T10:57:03.5534090Z Generating Job Summary
2026-12-10T10:57:03.5544813Z Completed post-action step
2026-12-10T10:57:03.5804787Z Post job cleanup.
2026-12-10T10:57:03.6864281Z (node:3005) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:57:03.6865014Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:57:03.6976946Z Post job cleanup.
2026-12-10T10:57:03.7631707Z [command]/usr/bin/git version
2026-12-10T10:57:03.7658894Z git version 2.56.1
2026-12-10T10:57:03.7693001Z Temporarily overriding HOME='/home/runner/work/_temp/352c53b1-0dcb-40c9-be9d-d83275df5080' before making global git config changes
2026-12-10T10:57:03.7694628Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:57:03.7695693Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:57:03.7727382Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:57:03.7762992Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:57:03.8045021Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:57:03.8065617Z http.https://github.com/.extraheader
2026-12-10T10:57:03.8075250Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T10:57:03.8109993Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:57:03.8324088Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:57:03.8350047Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:57:03.8661026Z Cleaning up orphan processes
2026-12-10T10:57:03.8907981Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
