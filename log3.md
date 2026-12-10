2026-12-10T10:47:52.4100473Z Current runner version: '2.338.2'
2026-12-10T10:47:52.4119511Z ##[group]Runner Image Provisioner
2026-12-10T10:47:52.4120106Z Hosted Compute Agent
2026-12-10T10:47:52.4120528Z Version: 20261111.635
2026-12-10T10:47:52.4120914Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-10T10:47:52.4121340Z Build Date: 2026-11-11T01:49:01Z
2026-12-10T10:47:52.4121793Z Worker ID: {4eb3a2b1-80d5-4014-9e9d-07e264b4d955}
2026-12-10T10:47:52.4122245Z Region: centralus
2026-12-10T10:47:52.4122606Z Cloud: Azure
2026-12-10T10:47:52.4122946Z ##[endgroup]
2026-12-10T10:47:52.4123753Z ##[group]Operating System
2026-12-10T10:47:52.4124166Z Ubuntu
2026-12-10T10:47:52.4124515Z 26.04.1
2026-12-10T10:47:52.4125299Z LTS
2026-12-10T10:47:52.4125624Z ##[endgroup]
2026-12-10T10:47:52.4125955Z ##[group]Runner Image
2026-12-10T10:47:52.4126361Z Image: ubuntu-26.04
2026-12-10T10:47:52.4126740Z Version: 20261129.15.1
2026-12-10T10:47:52.4127539Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T10:47:52.4128401Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-10T10:47:52.4128990Z ##[endgroup]
2026-12-10T10:47:52.4129697Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T10:47:52.4131080Z Contents: read
2026-12-10T10:47:52.4131431Z Metadata: read
2026-12-10T10:47:52.4131835Z ##[endgroup]
2026-12-10T10:47:52.4133300Z Secret source: Actions
2026-12-10T10:47:52.4133818Z Cache mode: write
2026-12-10T10:47:52.4134447Z Prepare workflow directory
2026-12-10T10:47:52.4356881Z Prepare all required actions
2026-12-10T10:47:52.4404014Z Getting action download info
2026-12-10T10:47:52.8681156Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T10:47:52.9542617Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T10:47:53.4267083Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T10:47:54.4941283Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T10:47:54.7597179Z Complete job name: android
2026-12-10T10:47:54.8183334Z ##[group]Run actions/checkout@v4
2026-12-10T10:47:54.8183681Z with:
2026-12-10T10:47:54.8183864Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:47:54.8185856Z   token: ***
2026-12-10T10:47:54.8186019Z   ssh-strict: true
2026-12-10T10:47:54.8186181Z   ssh-user: git
2026-12-10T10:47:54.8186343Z   persist-credentials: true
2026-12-10T10:47:54.8186518Z   clean: true
2026-12-10T10:47:54.8186687Z   sparse-checkout-cone-mode: true
2026-12-10T10:47:54.8186875Z   fetch-depth: 1
2026-12-10T10:47:54.8187035Z   fetch-tags: false
2026-12-10T10:47:54.8187197Z   show-progress: true
2026-12-10T10:47:54.8187354Z   lfs: false
2026-12-10T10:47:54.8187500Z   submodules: false
2026-12-10T10:47:54.8187662Z   set-safe-directory: true
2026-12-10T10:47:54.8187845Z   allow-unsafe-pr-checkout: false
2026-12-10T10:47:54.8188166Z ##[endgroup]
2026-12-10T10:47:55.0442155Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:47:55.0443762Z ##[group]Getting Git version info
2026-12-10T10:47:55.0444342Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:47:55.0445332Z [command]/usr/bin/git version
2026-12-10T10:47:55.0445628Z git version 2.56.1
2026-12-10T10:47:55.0456567Z ##[endgroup]
2026-12-10T10:47:55.0468013Z Temporarily overriding HOME='/home/runner/work/_temp/db8cdd85-e02e-4798-8c37-28b396dc4e58' before making global git config changes
2026-12-10T10:47:55.0469285Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:47:55.0471879Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:47:55.0534936Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:47:55.0537526Z ##[group]Initializing the repository
2026-12-10T10:47:55.0540346Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:47:55.0629708Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T10:47:55.0630504Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T10:47:55.0631195Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T10:47:55.0631757Z hint: call:
2026-12-10T10:47:55.0639483Z hint:
2026-12-10T10:47:55.0640012Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T10:47:55.0640483Z hint:
2026-12-10T10:47:55.0640949Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T10:47:55.0641659Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T10:47:55.0642216Z hint:
2026-12-10T10:47:55.0642626Z hint: 	git branch -m <name>
2026-12-10T10:47:55.0643014Z hint:
2026-12-10T10:47:55.0643547Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T10:47:55.0650911Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T10:47:55.0663122Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:47:55.0718626Z ##[endgroup]
2026-12-10T10:47:55.0719114Z ##[group]Disabling automatic garbage collection
2026-12-10T10:47:55.0721595Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T10:47:55.0753007Z ##[endgroup]
2026-12-10T10:47:55.0753598Z ##[group]Setting up auth
2026-12-10T10:47:55.0762001Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:47:55.0793832Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:47:55.1212588Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:47:55.1242026Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:47:55.1469840Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:47:55.1500814Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:47:55.1727217Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T10:47:55.1763663Z ##[endgroup]
2026-12-10T10:47:55.1764160Z ##[group]Fetching the repository
2026-12-10T10:47:55.1770363Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +c3a3011f6a74b107b49a988ea45a731951561d64:refs/remotes/origin/dev
2026-12-10T10:47:56.2061859Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:47:56.2062857Z  * [new ref]         c3a3011f6a74b107b49a988ea45a731951561d64 -> origin/dev
2026-12-10T10:47:56.2065265Z ##[endgroup]
2026-12-10T10:47:56.2071432Z ##[group]Determining the checkout info
2026-12-10T10:47:56.2071856Z ##[endgroup]
2026-12-10T10:47:56.2072123Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T10:47:56.2125771Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T10:47:56.2156228Z ##[group]Checking out the ref
2026-12-10T10:47:56.2160556Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T10:47:56.5708895Z Switched to a new branch 'dev'
2026-12-10T10:47:56.5712175Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T10:47:56.5733257Z ##[endgroup]
2026-12-10T10:47:56.5775751Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T10:47:56.5796559Z c3a3011f6a74b107b49a988ea45a731951561d64
2026-12-10T10:47:56.5973287Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T10:47:56.5973809Z # A project created on the phone can carry the device's ARM64
2026-12-10T10:47:56.5974051Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T10:47:56.5974285Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T10:47:56.5974521Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T10:47:56.5974969Z if [ -f gradle.properties ]; then
2026-12-10T10:47:56.5975236Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T10:47:56.5975482Z fi
2026-12-10T10:47:56.5975608Z if [ -f local.properties ]; then
2026-12-10T10:47:56.5975830Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T10:47:56.5976038Z fi
2026-12-10T10:47:56.6003871Z shell: /usr/bin/bash -e {0}
2026-12-10T10:47:56.6004028Z ##[endgroup]
2026-12-10T10:47:56.6162288Z ##[group]Run actions/setup-java@v4
2026-12-10T10:47:56.6162473Z with:
2026-12-10T10:47:56.6162604Z   distribution: temurin
2026-12-10T10:47:56.6162776Z   java-version: 17
2026-12-10T10:47:56.6162893Z   java-package: jdk
2026-12-10T10:47:56.6163013Z   check-latest: false
2026-12-10T10:47:56.6163136Z   server-id: github
2026-12-10T10:47:56.6163258Z   server-username: GITHUB_ACTOR
2026-12-10T10:47:56.6163404Z   server-password: GITHUB_TOKEN
2026-12-10T10:47:56.6163550Z   overwrite-settings: true
2026-12-10T10:47:56.6163682Z   job-status: success
2026-12-10T10:47:56.6165243Z   token: ***
2026-12-10T10:47:56.6165360Z ##[endgroup]
2026-12-10T10:47:56.7298795Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T10:47:56.7303605Z ##[group]Installed distributions
2026-12-10T10:47:56.7442200Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T10:47:56.7442511Z Setting Java 17.0.21+2 as the default
2026-12-10T10:47:56.7449556Z (node:2204) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:47:56.7450069Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:47:56.7451795Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T10:47:56.7496648Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T10:47:56.7497334Z 
2026-12-10T10:47:56.7497496Z Java configuration:
2026-12-10T10:47:56.7497736Z   Distribution: temurin
2026-12-10T10:47:56.7497956Z   Version: 17.0.21+2
2026-12-10T10:47:56.7498244Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:47:56.7498495Z 
2026-12-10T10:47:56.7498829Z ##[endgroup]
2026-12-10T10:47:56.7514495Z Creating settings.xml with server-id: github
2026-12-10T10:47:56.7533591Z Writing to /home/runner/.m2/settings.xml
2026-12-10T10:47:56.7801031Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T10:47:56.7801233Z with:
2026-12-10T10:47:56.7801359Z   cache-disabled: false
2026-12-10T10:47:56.7801512Z   cache-read-only: false
2026-12-10T10:47:56.7801652Z   cache-write-only: false
2026-12-10T10:47:56.7801795Z   cache-overwrite-existing: false
2026-12-10T10:47:56.7801947Z   cache-cleanup: on-success
2026-12-10T10:47:56.7802122Z   gradle-home-cache-includes: caches
notifications

2026-12-10T10:47:56.7802312Z   add-job-summary: always
2026-12-10T10:47:56.7802464Z   add-job-summary-as-pr-comment: never
2026-12-10T10:47:56.7802722Z   dependency-graph: disabled
2026-12-10T10:47:56.7802904Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T10:47:56.7803113Z   dependency-graph-continue-on-failure: true
2026-12-10T10:47:56.7803287Z   build-scan-publish: false
2026-12-10T10:47:56.7803428Z   validate-wrappers: true
2026-12-10T10:47:56.7803573Z   allow-snapshot-wrappers: false
2026-12-10T10:47:56.7803777Z   gradle-home-cache-strict-match: false
2026-12-10T10:47:56.7803939Z   workflow-job-context: null
2026-12-10T10:47:56.7805593Z   github-token: ***
2026-12-10T10:47:56.7805720Z env:
2026-12-10T10:47:56.7806116Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:47:56.7806563Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:47:56.7806913Z ##[endgroup]
2026-12-10T10:47:58.1825835Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T10:47:58.1826690Z Preparing cache for cleanup.
2026-12-10T10:47:58.1829095Z ##[group]Restore Gradle state from cache
2026-12-10T10:47:58.3258957Z Cache hit for restore-key: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-00b815deb52f4ed3b45feb619016936c6cce9244
2026-12-10T10:47:58.9302842Z Received 9464095 of 9464095 (100.0%), 20.4 MBs/sec
2026-12-10T10:47:58.9303932Z Cache Size: ~9 MB (9464095 B)
2026-12-10T10:47:58.9323292Z [command]/usr/bin/tar -xf /home/runner/work/_temp/265ae42e-1ea1-478c-af0b-ca2331897be7/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:47:59.0656028Z Cache restored successfully
2026-12-10T10:47:59.0664119Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-c3a3011f6a74b107b49a988ea45a731951561d64 to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 883ms
2026-12-10T10:47:59.1998783Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T10:47:59.2019170Z Cache hit for: gradle-transforms-v1-e0c529a31e2b5a9d6c787f99b7a26b57
2026-12-10T10:47:59.2343043Z Cache hit for: gradle-dependencies-v1-82894570ed0eea3c8d8633444decf801
2026-12-10T10:47:59.2364272Z Cache hit for: gradle-groovy-dsl-v1-f7d670fe775267f4057ac100b88a9234
2026-12-10T10:47:59.2404525Z Cache hit for: gradle-kotlin-dsl-v1-4233950c7eaca64b89556fca2ec6d4e1
2026-12-10T10:47:59.2418202Z Cache hit for: gradle-instrumented-jars-v1-b916ac64e3111fe504357f81794c9283
2026-12-10T10:47:59.2431344Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T10:47:59.3066314Z Received 202392 of 202392 (100.0%), 5.7 MBs/sec
2026-12-10T10:47:59.3066752Z Cache Size: ~0 MB (202392 B)
2026-12-10T10:47:59.3078302Z [command]/usr/bin/tar -xf /home/runner/work/_temp/bd8947e0-c6a6-4fde-8985-371da1341339/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:47:59.3257504Z Cache restored successfully
2026-12-10T10:47:59.3259440Z Restored cache entry with key gradle-groovy-dsl-v1-f7d670fe775267f4057ac100b88a9234 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 258ms
2026-12-10T10:47:59.3611292Z Received 1970995 of 1970995 (100.0%), 20.4 MBs/sec
2026-12-10T10:47:59.3663261Z Cache Size: ~2 MB (1970995 B)
2026-12-10T10:47:59.3664284Z [command]/usr/bin/tar -xf /home/runner/work/_temp/88b4624e-7593-4169-b7b0-87e147ce0cc8/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:47:59.7208188Z Received 128155 of 128155 (100.0%), 0.4 MBs/sec
2026-12-10T10:47:59.7208997Z Cache Size: ~0 MB (128155 B)
2026-12-10T10:47:59.7240542Z [command]/usr/bin/tar -xf /home/runner/work/_temp/93ef4b9f-16ef-4806-8f35-b97944365cef/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:47:59.7586126Z Cache restored successfully
2026-12-10T10:47:59.7615912Z Restored cache entry with key gradle-instrumented-jars-v1-b916ac64e3111fe504357f81794c9283 to /home/runner/.gradle/caches/jars-*/*/ in 685ms
2026-12-10T10:47:59.8971221Z Cache restored successfully
2026-12-10T10:47:59.9125038Z Restored cache entry with key gradle-kotlin-dsl-v1-4233950c7eaca64b89556fca2ec6d4e1 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 845ms
2026-12-10T10:48:00.3360353Z Received 40843695 of 40843695 (100.0%), 39.6 MBs/sec
2026-12-10T10:48:00.3360813Z Cache Size: ~39 MB (40843695 B)
2026-12-10T10:48:00.3388548Z Received 88080384 of 167959991 (52.4%), 83.7 MBs/sec
2026-12-10T10:48:00.3772582Z Received 96468992 of 137363988 (70.2%), 91.4 MBs/sec
2026-12-10T10:48:00.4045462Z Received 109051904 of 282283598 (38.6%), 103.1 MBs/sec
2026-12-10T10:48:00.4878904Z [command]/usr/bin/tar -xf /home/runner/work/_temp/483634bd-13c5-40a7-aedb-6bd7ddefeef7/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:48:00.7211262Z Cache restored successfully
2026-12-10T10:48:00.7232153Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 1657ms
2026-12-10T10:48:00.8461623Z Received 167959991 of 167959991 (100.0%), 106.0 MBs/sec
2026-12-10T10:48:00.8464134Z Cache Size: ~160 MB (167959991 B)
2026-12-10T10:48:00.8481171Z [command]/usr/bin/tar -xf /home/runner/work/_temp/c803d99d-4a95-4eb1-9e49-76641911292d/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:48:01.3013212Z Received 137363988 of 137363988 (100.0%), 67.8 MBs/sec
2026-12-10T10:48:01.3013845Z Cache Size: ~131 MB (137363988 B)
2026-12-10T10:48:01.3040471Z [command]/usr/bin/tar -xf /home/runner/work/_temp/27f0a470-b890-4e17-bb1e-ecd85023dcd1/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:48:01.4047876Z Received 278089294 of 282283598 (98.5%), 132.0 MBs/sec
2026-12-10T10:48:01.4449000Z Received 282283598 of 282283598 (100.0%), 131.4 MBs/sec
2026-12-10T10:48:01.4449587Z Cache Size: ~269 MB (282283598 B)
2026-12-10T10:48:01.4483207Z [command]/usr/bin/tar -xf /home/runner/work/_temp/dd703aef-113c-4f91-8fae-af64db55de1c/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:48:01.7016258Z Cache restored successfully
2026-12-10T10:48:01.7081359Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 2640ms
2026-12-10T10:48:02.1955945Z Cache restored successfully
2026-12-10T10:48:02.2109698Z Restored cache entry with key gradle-dependencies-v1-82894570ed0eea3c8d8633444decf801 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 3143ms
2026-12-10T10:48:02.5395016Z Cache restored successfully
2026-12-10T10:48:02.5464437Z Restored cache entry with key gradle-transforms-v1-e0c529a31e2b5a9d6c787f99b7a26b57 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 3479ms
2026-12-10T10:48:02.5591097Z ##[endgroup]
2026-12-10T10:48:02.7026040Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T10:48:02.7026889Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T10:48:02.7027289Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:48:02.7028093Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:48:02.7028561Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:48:02.7029098Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:48:02.7029684Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:48:02.7030295Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:48:02.7030789Z ##[endgroup]
2026-12-10T10:48:02.7348424Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T10:48:02.7348807Z # The release keystore is never committed. It is stored once as
2026-12-10T10:48:02.7349092Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T10:48:02.7349370Z # secrets keep the old debug-signing fallback so a project
2026-12-10T10:48:02.7349782Z # without a keystore can still produce an installable build.
2026-12-10T10:48:02.7350040Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T10:48:02.7350279Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T10:48:02.7350568Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T10:48:02.7350976Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T10:48:02.7351325Z     exit 1
2026-12-10T10:48:02.7351472Z   fi
2026-12-10T10:48:02.7351675Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T10:48:02.7351918Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T10:48:02.7352121Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T10:48:02.7352377Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T10:48:02.7352627Z       KEYSTORE_TYPE="JKS"
2026-12-10T10:48:02.7352801Z     else
2026-12-10T10:48:02.7352959Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T10:48:02.7353132Z     fi
2026-12-10T10:48:02.7353267Z   fi
2026-12-10T10:48:02.7353401Z   {
2026-12-10T10:48:02.7353580Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T10:48:02.7353828Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T10:48:02.7354060Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T10:48:02.7354283Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T10:48:02.7354517Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T10:48:02.7354904Z   } >> "$GITHUB_ENV"
2026-12-10T10:48:02.7355079Z else
2026-12-10T10:48:02.7355420Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T10:48:02.7355788Z fi
2026-12-10T10:48:02.7355919Z 
2026-12-10T10:48:02.7356103Z # Inject the signing config into every Android application
2026-12-10T10:48:02.7356371Z # module, including Flutter's nested android/app module,
2026-12-10T10:48:02.7356617Z # without editing the project's build.gradle.
2026-12-10T10:48:02.7356865Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T10:48:02.7357099Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T10:48:02.7357367Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T10:48:02.7357613Z allprojects { p ->
2026-12-10T10:48:02.7357793Z     p.afterEvaluate {
2026-12-10T10:48:02.7358029Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T10:48:02.7358302Z         def android = p.extensions.findByName('android')
2026-12-10T10:48:02.7358572Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T10:48:02.7358831Z         if (android == null || release == null) return
2026-12-10T10:48:02.7359027Z 
2026-12-10T10:48:02.7359208Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T10:48:02.7359468Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T10:48:02.7359753Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T10:48:02.7360139Z             if (signing == null) {
2026-12-10T10:48:02.7360372Z                 signing = android.signingConfigs.create('release')
2026-12-10T10:48:02.7360593Z             }
2026-12-10T10:48:02.7360800Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T10:48:02.7361069Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T10:48:02.7361416Z                 signing.storeType = storeType.trim()
2026-12-10T10:48:02.7361690Z             }
2026-12-10T10:48:02.7361910Z             signing.storeFile = new File(storePath)
2026-12-10T10:48:02.7362188Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T10:48:02.7362492Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T10:48:02.7362771Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T10:48:02.7363028Z             release.signingConfig = signing
2026-12-10T10:48:02.7363319Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T10:48:02.7363592Z         } else {
2026-12-10T10:48:02.7363806Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T10:48:02.7364037Z             if (debug != null) {
2026-12-10T10:48:02.7364244Z                 release.signingConfig = debug
2026-12-10T10:48:02.7364559Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T10:48:02.7365212Z             }
2026-12-10T10:48:02.7365438Z         }
2026-12-10T10:48:02.7365607Z     }
2026-12-10T10:48:02.7365760Z }
2026-12-10T10:48:02.7365894Z GRADLE
2026-12-10T10:48:02.7393480Z shell: /usr/bin/bash -e {0}
2026-12-10T10:48:02.7393658Z env:
2026-12-10T10:48:02.7393871Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:48:02.7394175Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:48:02.7394437Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:48:02.7394765Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:48:02.7394961Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:48:02.7395170Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:48:02.7395447Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:48:02.7396076Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:48:02.7396289Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:48:02.7396471Z   KEYSTORE_BASE64: 
2026-12-10T10:48:02.7396620Z   KEYSTORE_PASSWORD: 
2026-12-10T10:48:02.7396771Z   KEY_ALIAS: 
2026-12-10T10:48:02.7396908Z   KEY_PASSWORD: 
2026-12-10T10:48:02.7397051Z   KEYSTORE_TYPE: 
2026-12-10T10:48:02.7397197Z ##[endgroup]
2026-12-10T10:48:02.7459118Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T10:48:02.7568133Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:48:02.7568515Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:48:02.7568995Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T10:48:02.7569329Z   exit 1
2026-12-10T10:48:02.7569473Z fi
2026-12-10T10:48:02.7598016Z shell: /usr/bin/bash -e {0}
2026-12-10T10:48:02.7598289Z env:
2026-12-10T10:48:02.7598609Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:48:02.7599254Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:48:02.7599701Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:48:02.7600032Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:48:02.7600343Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:48:02.7600687Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:48:02.7601124Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:48:02.7601587Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:48:02.7602104Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:48:02.7602389Z ##[endgroup]
2026-12-10T10:48:02.7696368Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T10:48:02.7696763Z chmod +x gradlew 2>/dev/null || true
2026-12-10T10:48:02.7697249Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T10:48:02.7722308Z shell: /usr/bin/bash -e {0}
2026-12-10T10:48:02.7722556Z env:
2026-12-10T10:48:02.7722943Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:48:02.7723389Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:48:02.7723756Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:48:02.7736340Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:48:02.7736701Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:48:02.7737016Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:48:02.7737514Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:48:02.7737899Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:48:02.7738110Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:48:02.7738291Z ##[endgroup]
2026-12-10T10:48:04.2520290Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T10:48:14.3516112Z Type-safe project accessors is an incubating feature.
2026-12-10T10:48:18.4526090Z Project version: v0.1.1-internal.1+branch.dev.commit.c3a3011.timestamp.20261210104814
2026-12-10T10:48:20.1543711Z 
2026-12-10T10:48:20.1575881Z > Configure project :build-logic:desugaring
2026-12-10T10:48:20.1589790Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:48:20.1615766Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:48:20.3516582Z 
2026-12-10T10:48:20.3546077Z > Configure project :build-logic:plugins
2026-12-10T10:48:20.3546808Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:48:20.3547693Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:48:20.9519174Z 
2026-12-10T10:48:20.9526821Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:48:21.2556208Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T10:48:21.2575211Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T10:48:21.2605132Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T10:48:21.3532134Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:48:21.3539124Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T10:48:21.7578482Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:48:21.7615606Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T10:48:21.8516331Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T10:48:21.8552695Z > Task :build-logic:desugaring:processResources
2026-12-10T10:48:21.8575440Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T10:48:21.8605475Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T10:48:21.8606209Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T10:48:21.8637028Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T10:48:21.8665397Z > Task :build-logic:plugins:processResources
2026-12-10T10:48:27.7518541Z > Task :build-logic:common:compileKotlin
2026-12-10T10:48:27.7545501Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T10:48:29.0517513Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T10:48:29.1517573Z > Task :build-logic:properties-parser:compileJava
2026-12-10T10:48:29.1546130Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T10:48:29.1556164Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T10:48:29.1575450Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T10:48:29.2519914Z > Task :build-logic:common:jar
2026-12-10T10:48:29.2520848Z > Task :build-logic:desugaring:classes
2026-12-10T10:48:29.2521411Z > Task :build-logic:desugaring:jar
2026-12-10T10:48:30.1516207Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T10:48:30.1524204Z > Task :build-logic:properties-parser:classes
2026-12-10T10:48:30.1524885Z > Task :build-logic:properties-parser:jar
2026-12-10T10:48:30.5518925Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T10:48:34.9517140Z > Task :build-logic:plugins:compileKotlin
2026-12-10T10:48:35.5527872Z > Task :build-logic:plugins:compileJava
2026-12-10T10:48:35.5546969Z > Task :build-logic:plugins:classes
2026-12-10T10:48:35.5549488Z > Task :build-logic:plugins:jar
2026-12-10T10:48:38.3546329Z 
2026-12-10T10:48:38.3548650Z > Configure project :core:actions
2026-12-10T10:48:38.3549234Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T10:48:38.3550047Z Simple version name is '0.1.1-internal' (from version v0.1.1-internal.1+branch.dev.commit.c3a3011.timestamp.20261210104814)
2026-12-10T10:48:38.3550663Z Version code is '11' (from version 0.1.1-internal).
2026-12-10T10:48:38.3551089Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T10:48:38.3551511Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:40.3515364Z 
2026-12-10T10:48:40.3516310Z > Configure project :build-deps:appintro
2026-12-10T10:48:40.3517218Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T10:48:40.3517798Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:40.4534826Z 
2026-12-10T10:48:40.4547905Z > Configure project :build-deps:google-java-format
2026-12-10T10:48:40.4548611Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:41.0567900Z 
2026-12-10T10:48:41.0576214Z > Task :build-deps:logback-core:compileJava NO-SOURCE
2026-12-10T10:48:41.0592892Z > Task :build-deps:logback-core:processResources NO-SOURCE
2026-12-10T10:48:41.0593581Z > Task :build-deps:logback-core:classes UP-TO-DATE
2026-12-10T10:48:41.0605681Z > Task :build-deps:logback-core:jar
2026-12-10T10:48:41.3535001Z 
2026-12-10T10:48:41.3557144Z > Configure project :core:app
2026-12-10T10:48:41.3568159Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T10:48:41.3587851Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:41.7515316Z 
2026-12-10T10:48:41.7535592Z > Configure project :core:common
2026-12-10T10:48:41.7536543Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:41.8512651Z 
2026-12-10T10:48:41.8526051Z > Configure project :core:indexing-api
2026-12-10T10:48:41.8526616Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:41.9512793Z 
2026-12-10T10:48:41.9513688Z > Configure project :core:indexing-core
2026-12-10T10:48:41.9521193Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:42.0512623Z 
2026-12-10T10:48:42.0513551Z > Configure project :core:lsp-api
2026-12-10T10:48:42.0514201Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:42.1535607Z 
2026-12-10T10:48:42.1566268Z > Configure project :core:lsp-models
2026-12-10T10:48:42.1575995Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:42.2535216Z 
2026-12-10T10:48:42.3536481Z > Configure project :core:projects
2026-12-10T10:48:42.3536882Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:42.3537112Z 
2026-12-10T10:48:42.3537445Z > Configure project :core:resources
2026-12-10T10:48:42.3537945Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:42.4511873Z 
2026-12-10T10:48:42.4515672Z > Configure project :editor:api
2026-12-10T10:48:42.4516272Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:42.6513399Z 
2026-12-10T10:48:42.6545936Z > Configure project :editor:impl
2026-12-10T10:48:42.6547138Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:44.1513701Z 
2026-12-10T10:48:44.1520657Z > Configure project :editor:treesitter
2026-12-10T10:48:44.1521356Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:44.2524439Z 
2026-12-10T10:48:44.2525519Z > Configure project :event:eventbus-android
2026-12-10T10:48:44.2526310Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:44.3513690Z 
2026-12-10T10:48:44.3547685Z > Configure project :event:eventbus-events
2026-12-10T10:48:44.3555324Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:44.4512161Z 
2026-12-10T10:48:44.4513105Z > Configure project :java:javac-services
2026-12-10T10:48:44.4513710Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:44.5512385Z 
2026-12-10T10:48:44.5513299Z > Configure project :java:lsp
2026-12-10T10:48:44.5513861Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:44.5514209Z 
2026-12-10T10:48:44.5514492Z > Configure project :logging:idestats
2026-12-10T10:48:44.5515080Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:44.9515422Z 
2026-12-10T10:48:44.9535664Z > Configure project :logging:logsender
2026-12-10T10:48:44.9555569Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:45.0512889Z 
2026-12-10T10:48:45.0514005Z > Configure project :logging:logsender-sample
2026-12-10T10:48:45.0515718Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T10:48:45.0517198Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:47.0513487Z 
2026-12-10T10:48:47.0535722Z > Configure project :termux:application
2026-12-10T10:48:47.0536224Z Signing key not found. Debug signing will be used.
2026-12-10T10:48:49.2516773Z Checking the license for package NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/licenses
2026-12-10T10:48:49.2525492Z License for package NDK (Side by side) 26.1.10909125 accepted.
2026-12-10T10:48:49.2526198Z Preparing "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125".
2026-12-10T10:49:06.5512539Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" ready.
2026-12-10T10:49:06.5512963Z Installing NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/ndk/26.1.10909125
2026-12-10T10:49:06.5513279Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" complete.
2026-12-10T10:49:06.9548260Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" finished.
2026-12-10T10:49:07.2514887Z 
2026-12-10T10:49:07.2515966Z > Configure project :termux:emulator
2026-12-10T10:49:07.2516776Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:07.3535466Z 
2026-12-10T10:49:07.3536148Z > Configure project :termux:shared
2026-12-10T10:49:07.3536593Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:07.3536823Z 
2026-12-10T10:49:07.3536938Z > Configure project :termux:view
2026-12-10T10:49:07.3537248Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:07.4520137Z 
2026-12-10T10:49:07.4547798Z > Configure project :testing:androidTest
2026-12-10T10:49:07.4575796Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:07.5525095Z 
2026-12-10T10:49:07.5535611Z > Configure project :testing:benchmarks
2026-12-10T10:49:07.5565382Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:07.5585408Z WARNING: BuildType 'debug' is both debuggable and has 'isMinifyEnabled' set to true.
2026-12-10T10:49:07.5615275Z Debuggable builds are no longer name minified and all code optimizations and obfuscation will be disabled.
2026-12-10T10:49:07.7555357Z 
2026-12-10T10:49:07.7582009Z > Configure project :testing:lspTest
2026-12-10T10:49:07.7595425Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:07.7595831Z 
2026-12-10T10:49:07.7599641Z > Configure project :testing:unitTest
2026-12-10T10:49:07.7600183Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:08.5513379Z 
2026-12-10T10:49:08.5525041Z > Configure project :utilities:flashbar
2026-12-10T10:49:08.5525795Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:08.7512659Z 
2026-12-10T10:49:08.7513644Z > Configure project :utilities:preferences
2026-12-10T10:49:08.7514855Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:08.7515998Z 
2026-12-10T10:49:08.7516616Z > Configure project :utilities:templates-api
2026-12-10T10:49:08.7525148Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:08.8512280Z 
2026-12-10T10:49:08.8515204Z > Configure project :utilities:templates-impl
2026-12-10T10:49:08.8515900Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:08.8516289Z 
2026-12-10T10:49:08.8516582Z > Configure project :utilities:treeview
2026-12-10T10:49:08.8517096Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:08.9512583Z 
2026-12-10T10:49:08.9513244Z > Configure project :utilities:uidesigner
2026-12-10T10:49:08.9513599Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:09.0512281Z 
2026-12-10T10:49:09.0513215Z > Configure project :utilities:xml-inflater
2026-12-10T10:49:09.0521296Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:09.1513651Z 
2026-12-10T10:49:09.1532587Z > Configure project :xml:aaptcompiler
2026-12-10T10:49:09.1533349Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:09.2513725Z 
2026-12-10T10:49:09.2545681Z > Configure project :xml:lsp
2026-12-10T10:49:09.2575360Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:09.6535419Z 
2026-12-10T10:49:09.6537296Z > Configure project :xml:resources-api
2026-12-10T10:49:09.6545310Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:09.7515585Z 
2026-12-10T10:49:09.7545745Z > Configure project :xml:utils
2026-12-10T10:49:09.7575898Z Signing key not found. Debug signing will be used.
2026-12-10T10:49:11.8530297Z 
2026-12-10T10:49:11.8531436Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796899687511.json
2026-12-10T10:49:11.8545801Z FAILURE: Build failed with an exception.
2026-12-10T10:49:11.8625311Z 
2026-12-10T10:49:11.8625339Z 
2026-12-10T10:49:11.8632988Z * What went wrong:
2026-12-10T10:49:11.8646861Z Could not determine the dependencies of task ':core:actions:extractDebugAnnotations'.
2026-12-10T10:49:11.8674892Z > Could not resolve all dependencies for configuration ':core:actions:debugCompileClasspath'.
2026-12-10T10:49:11.8675539Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T10:49:11.8695467Z    > Could not find io.github.Rosemoe.sora-editor:editor:0.23.4-ce8de8e-SNAPSHOT.
2026-12-10T10:49:11.8695854Z 
2026-12-10T10:49:11.8696735Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T10:49:11.8697707Z 
2026-12-10T10:49:11.8698525Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T10:49:11.8700849Z 24 actionable tasks: 24 executed
2026-12-10T10:49:11.8716087Z      Required by:
2026-12-10T10:49:11.8716537Z          project :core:actions
2026-12-10T10:49:11.8717120Z          project :core:actions > project :core:common
2026-12-10T10:49:11.8717517Z 
2026-12-10T10:49:11.8717740Z * Try:
2026-12-10T10:49:11.8718219Z > Run with --info or --debug option to get more log output.
2026-12-10T10:49:11.8718756Z > Run with --scan to get full insights.
2026-12-10T10:49:11.8719384Z > Get more help at https://help.gradle.org.
2026-12-10T10:49:11.8719747Z 
2026-12-10T10:49:11.8720080Z * Exception is:
2026-12-10T10:49:11.8721247Z org.gradle.api.internal.tasks.TaskDependencyResolveException: Could not determine the dependencies of task ':core:actions:extractDebugAnnotations'.
2026-12-10T10:49:11.8722601Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext.getDependencies(CachingTaskDependencyResolveContext.java:70)
2026-12-10T10:49:11.8725045Z 	at org.gradle.execution.plan.TaskDependencyResolver.resolveDependenciesFor(TaskDependencyResolver.java:49)
2026-12-10T10:49:11.8726073Z 	at org.gradle.execution.plan.LocalTaskNode.getDependencies(LocalTaskNode.java:148)
2026-12-10T10:49:11.8726917Z 	at org.gradle.execution.plan.LocalTaskNode.resolveDependencies(LocalTaskNode.java:122)
2026-12-10T10:49:11.8727812Z 	at org.gradle.execution.plan.DefaultExecutionPlan.discoverNodeRelationships(DefaultExecutionPlan.java:182)
2026-12-10T10:49:11.8728796Z 	at org.gradle.execution.plan.DefaultExecutionPlan.doAddEntryNodes(DefaultExecutionPlan.java:154)
2026-12-10T10:49:11.8729716Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:129)
2026-12-10T10:49:11.8730709Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:121)
2026-12-10T10:49:11.8731921Z 	at org.gradle.execution.TaskNameResolvingBuildTaskScheduler.scheduleRequestedTasks(TaskNameResolvingBuildTaskScheduler.java:54)
2026-12-10T10:49:11.8733113Z 	at org.gradle.execution.DefaultTasksBuildTaskScheduler.scheduleRequestedTasks(DefaultTasksBuildTaskScheduler.java:72)
2026-12-10T10:49:11.8734290Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.lambda$scheduleRequestedTasks$0(DefaultTaskExecutionPreparer.java:46)
2026-12-10T10:49:11.8735339Z 	at org.gradle.internal.Factories$1.create(Factories.java:31)
2026-12-10T10:49:11.8736134Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withReplacedLocks(DefaultWorkerLeaseService.java:360)
2026-12-10T10:49:11.8737953Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:240)
2026-12-10T10:49:11.8739598Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:233)
2026-12-10T10:49:11.8740996Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.scheduleRequestedTasks(DefaultTaskExecutionPreparer.java:45)
2026-12-10T10:49:11.8742239Z 	at org.gradle.initialization.VintageBuildModelController.lambda$scheduleRequestedTasks$0(VintageBuildModelController.java:76)
2026-12-10T10:49:11.8743471Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:49:11.8744441Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:49:11.8745706Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:49:11.8746709Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:49:11.8747598Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:49:11.8748971Z 	at org.gradle.initialization.VintageBuildModelController.scheduleRequestedTasks(VintageBuildModelController.java:76)
2026-12-10T10:49:11.8750279Z 	at org.gradle.internal.build.DefaultBuildLifecycleController$DefaultWorkGraphBuilder.addRequestedTasks(DefaultBuildLifecycleController.java:404)
2026-12-10T10:49:11.8751484Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$0(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:49:11.8752680Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$7(DefaultBuildLifecycleController.java:189)
2026-12-10T10:49:11.8754036Z 	at org.gradle.internal.build.DefaultBuildWorkPreparer.populateWorkGraph(DefaultBuildWorkPreparer.java:42)
2026-12-10T10:49:11.8756058Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.populateTaskGraph(BuildOperationFiringBuildWorkPreparer.java:106)
2026-12-10T10:49:11.8757318Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.run(BuildOperationFiringBuildWorkPreparer.java:92)
2026-12-10T10:49:11.8758597Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:49:11.8760322Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:49:11.8761527Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:49:11.8762424Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:49:11.8763869Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:49:11.8764868Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:49:11.8766339Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:49:11.8767574Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer.populateWorkGraph(BuildOperationFiringBuildWorkPreparer.java:67)
2026-12-10T10:49:11.8768954Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$8(DefaultBuildLifecycleController.java:189)
2026-12-10T10:49:11.8770047Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:49:11.8771057Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:49:11.8772645Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:49:11.8773447Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:49:11.8775251Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:49:11.8776287Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.populateWorkGraph(DefaultBuildLifecycleController.java:189)
2026-12-10T10:49:11.8777442Z 	at org.gradle.internal.build.DefaultBuildWorkGraphController$DefaultBuildWorkGraph.populateWorkGraph(DefaultBuildWorkGraphController.java:169)
2026-12-10T10:49:11.8779970Z 	at org.gradle.composite.internal.DefaultBuildController.populateWorkGraph(DefaultBuildController.java:76)
2026-12-10T10:49:11.8784108Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraphBuilder.withWorkGraph(DefaultIncludedBuildTaskGraph.java:153)
2026-12-10T10:49:11.8787094Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$1(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:49:11.8791374Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph$1.run(DefaultIncludedBuildTaskGraph.java:209)
2026-12-10T10:49:11.8796733Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:49:11.8797744Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:49:11.8798724Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:49:11.8801352Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:49:11.8803318Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:49:11.8805274Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:49:11.8806418Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:49:11.8807885Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph.scheduleWork(DefaultIncludedBuildTaskGraph.java:204)
2026-12-10T10:49:11.8810271Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.scheduleRequestedTasks(DefaultBuildTreeWorkPreparer.java:37)
2026-12-10T10:49:11.8813670Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:36)
2026-12-10T10:49:11.8816192Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:49:11.8817315Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph.withNewWorkGraph(DefaultIncludedBuildTaskGraph.java:112)
2026-12-10T10:49:11.8819261Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController.scheduleAndRunRequestedTasks(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:49:11.8821184Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$scheduleAndRunTasks$1(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:49:11.8822968Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$runBuild$4(DefaultBuildTreeLifecycleController.java:120)
2026-12-10T10:49:11.8824256Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$6(StateTransitionController.java:169)
2026-12-10T10:49:11.8826236Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:49:11.8827852Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$7(StateTransitionController.java:169)
2026-12-10T10:49:11.8828773Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:49:11.8829858Z 	at org.gradle.internal.model.StateTransitionController.transition(StateTransitionController.java:169)
2026-12-10T10:49:11.8831543Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.runBuild(DefaultBuildTreeLifecycleController.java:117)
2026-12-10T10:49:11.8835219Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:49:11.8838062Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:72)
2026-12-10T10:49:11.8840459Z 	at org.gradle.tooling.internal.provider.ExecuteBuildActionRunner.run(ExecuteBuildActionRunner.java:31)
2026-12-10T10:49:11.8842617Z 	at org.gradle.launcher.exec.ChainingBuildActionRunner.run(ChainingBuildActionRunner.java:35)
2026-12-10T10:49:11.8844878Z 	at org.gradle.internal.buildtree.ProblemReportingBuildActionRunner.run(ProblemReportingBuildActionRunner.java:49)
2026-12-10T10:49:11.8847319Z 	at org.gradle.launcher.exec.BuildOutcomeReportingBuildActionRunner.run(BuildOutcomeReportingBuildActionRunner.java:65)
2026-12-10T10:49:11.8849308Z 	at org.gradle.tooling.internal.provider.FileSystemWatchingBuildActionRunner.run(FileSystemWatchingBuildActionRunner.java:140)
2026-12-10T10:49:11.8850429Z 	at org.gradle.launcher.exec.BuildCompletionNotifyingBuildActionRunner.run(BuildCompletionNotifyingBuildActionRunner.java:41)
2026-12-10T10:49:11.8852162Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.lambda$execute$0(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:49:11.8853994Z 	at org.gradle.composite.internal.DefaultRootBuildState.run(DefaultRootBuildState.java:123)
2026-12-10T10:49:11.8855121Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.execute(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:49:11.8857321Z 	at org.gradle.internal.buildtree.InitDeprecationLoggingActionExecutor.execute(InitDeprecationLoggingActionExecutor.java:66)
2026-12-10T10:49:11.8858208Z 	at org.gradle.internal.buildtree.InitProblems.execute(InitProblems.java:36)
2026-12-10T10:49:11.8859946Z 	at org.gradle.internal.buildtree.DefaultBuildTreeContext.execute(DefaultBuildTreeContext.java:40)
2026-12-10T10:49:11.8861567Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.lambda$execute$0(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:49:11.8862654Z 	at org.gradle.internal.buildtree.BuildTreeState.run(BuildTreeState.java:60)
2026-12-10T10:49:11.8865291Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.execute(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:49:11.8867234Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:61)
2026-12-10T10:49:11.8869112Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:49:11.8870695Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T10:49:11.8871997Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T10:49:11.8873645Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:49:11.8874548Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:49:11.8876556Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:49:11.8877458Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:49:11.8879580Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T10:49:11.8881020Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor.execute(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:49:11.8882456Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.lambda$execute$0(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:49:11.8884882Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T10:49:11.8887163Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T10:49:11.8889488Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.execute(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:49:11.8891639Z 	at org.gradle.tooling.internal.provider.continuous.ContinuousBuildActionExecutor.execute(ContinuousBuildActionExecutor.java:110)
2026-12-10T10:49:11.8893223Z 	at org.gradle.tooling.internal.provider.SubscribableBuildActionExecutor.execute(SubscribableBuildActionExecutor.java:64)
2026-12-10T10:49:11.8894928Z 	at org.gradle.internal.session.DefaultBuildSessionContext.execute(DefaultBuildSessionContext.java:46)
2026-12-10T10:49:11.8896979Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:92)
2026-12-10T10:49:11.8899947Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:80)
2026-12-10T10:49:11.8901276Z 	at org.gradle.internal.session.BuildSessionState.run(BuildSessionState.java:71)
2026-12-10T10:49:11.8902595Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:62)
2026-12-10T10:49:11.8904581Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:41)
2026-12-10T10:49:11.8906539Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:64)
2026-12-10T10:49:11.8908300Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:32)
2026-12-10T10:49:11.8909461Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:51)
2026-12-10T10:49:11.8911454Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:39)
2026-12-10T10:49:11.8914013Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:47)
2026-12-10T10:49:11.8915855Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:31)
2026-12-10T10:49:11.8916860Z 	at org.gradle.launcher.daemon.server.exec.ExecuteBuild.doBuild(ExecuteBuild.java:65)
2026-12-10T10:49:11.8918748Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:49:11.8919611Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8921292Z 	at org.gradle.launcher.daemon.server.exec.WatchForDisconnection.execute(WatchForDisconnection.java:39)
2026-12-10T10:49:11.8923211Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8925241Z 	at org.gradle.launcher.daemon.server.exec.ResetDeprecationLogger.execute(ResetDeprecationLogger.java:29)
2026-12-10T10:49:11.8927269Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8928193Z 	at org.gradle.launcher.daemon.server.exec.RequestStopIfSingleUsedDaemon.execute(RequestStopIfSingleUsedDaemon.java:35)
2026-12-10T10:49:11.8930146Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8930978Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.lambda$execute$0(ForwardClientInput.java:39)
2026-12-10T10:49:11.8933037Z 	at org.gradle.launcher.daemon.server.clientinput.ClientInputForwarder.forwardInput(ClientInputForwarder.java:88)
2026-12-10T10:49:11.8933898Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.execute(ForwardClientInput.java:36)
2026-12-10T10:49:11.8935917Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8937169Z 	at org.gradle.launcher.daemon.server.exec.LogAndCheckHealth.execute(LogAndCheckHealth.java:64)
2026-12-10T10:49:11.8938255Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8939078Z 	at org.gradle.launcher.daemon.server.exec.LogToClient.doBuild(LogToClient.java:63)
2026-12-10T10:49:11.8941111Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:49:11.8941969Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8944028Z 	at org.gradle.launcher.daemon.server.exec.EstablishBuildEnvironment.doBuild(EstablishBuildEnvironment.java:84)
2026-12-10T10:49:11.8946201Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:49:11.8947771Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:49:11.8949702Z 	at org.gradle.launcher.daemon.server.exec.StartBuildOrRespondWithBusy$1.run(StartBuildOrRespondWithBusy.java:52)
2026-12-10T10:49:11.8950899Z 	at org.gradle.launcher.daemon.server.DaemonStateCoordinator$1.run(DaemonStateCoordinator.java:297)
2026-12-10T10:49:11.8951970Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T10:49:11.8952881Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T10:49:11.8954070Z Caused by: org.gradle.api.internal.artifacts.ivyservice.DefaultLenientConfiguration$ArtifactResolveException: Could not resolve all dependencies for configuration ':core:actions:debugCompileClasspath'.
2026-12-10T10:49:11.8956728Z 	at org.gradle.api.internal.artifacts.ResolveExceptionContextualizer.mapFailure(ResolveExceptionContextualizer.java:81)
2026-12-10T10:49:11.8958374Z 	at org.gradle.api.internal.artifacts.ResolveExceptionContextualizer.mapFailures(ResolveExceptionContextualizer.java:60)
2026-12-10T10:49:11.8960476Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$DefaultResolutionHost.mapFailure(DefaultConfiguration.java:2109)
2026-12-10T10:49:11.8962157Z 	at org.gradle.api.internal.artifacts.configurations.ResolutionBackedFileCollection.visitDependencies(ResolutionBackedFileCollection.java:61)
2026-12-10T10:49:11.8964041Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext$TaskGraphImpl.getNodeValues(CachingTaskDependencyResolveContext.java:108)
2026-12-10T10:49:11.8965494Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker$GraphWithEmptyEdges.getNodeValues(CachingDirectedGraphWalker.java:213)
2026-12-10T10:49:11.8966976Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.doSearch(CachingDirectedGraphWalker.java:121)
2026-12-10T10:49:11.8968267Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.findValues(CachingDirectedGraphWalker.java:73)
2026-12-10T10:49:11.8969620Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext.getDependencies(CachingTaskDependencyResolveContext.java:67)
2026-12-10T10:49:11.8971086Z 	... 139 more
2026-12-10T10:49:11.8971797Z Caused by: org.gradle.internal.resolve.ModuleVersionNotFoundException: Could not find io.github.Rosemoe.sora-editor:editor:0.23.4-ce8de8e-SNAPSHOT.
2026-12-10T10:49:11.8973634Z Required by:
2026-12-10T10:49:11.8974346Z     project :core:actions
2026-12-10T10:49:11.8974854Z     project :core:actions > project :core:common
2026-12-10T10:49:11.8975820Z 
2026-12-10T10:49:11.8975939Z 
2026-12-10T10:49:11.8976246Z BUILD FAILED in 1m 9s
2026-12-10T10:49:12.3646256Z ##[error]Process completed with exit code 1.
2026-12-10T10:49:12.3786716Z Post job cleanup.
2026-12-10T10:49:12.5398171Z In post-action step
2026-12-10T10:49:12.5406503Z ##[group]Stopping Gradle daemons
2026-12-10T10:49:12.5407071Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T10:49:12.5416698Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T10:49:13.2356236Z Stopping Daemon(s)
2026-12-10T10:49:13.2365376Z 1 Daemon stopped
2026-12-10T10:49:13.2510438Z ##[endgroup]
2026-12-10T10:49:13.2527390Z ##[group]Provision Gradle >= 8.11
2026-12-10T10:49:16.2309382Z Gradle version 9.9.3 is available at /usr/bin/gradle and >= 8.11. Not installing.
2026-12-10T10:49:16.2309930Z ##[endgroup]
2026-12-10T10:49:16.2311506Z ##[group]Executing Gradle to clean up caches
2026-12-10T10:49:16.2311839Z Cleaning up caches last used before 1796899678182
2026-12-10T10:49:16.2313960Z [command]/usr/bin/gradle -g /home/runner/.gradle -I init.gradle --info --no-daemon --no-scan --build-cache -DGITHUB_DEPENDENCY_GRAPH_ENABLED=false -DGRADLE_ACTIONS_SKIP_BUILD_RESULT_CAPTURE=true noop
2026-12-10T10:49:16.4948508Z Initialized native services in: /home/runner/.gradle/native
2026-12-10T10:49:16.4957527Z Initialized jansi services in: /home/runner/.gradle/native
2026-12-10T10:49:16.6180401Z The current JVM process isn't compatible with build requirement. The maximum heap size is insufficient.
2026-12-10T10:49:16.6180690Z 
2026-12-10T10:49:16.8176283Z To honour the JVM settings for this build a single-use Daemon process will be forked. For more on this, please refer to https://docs.gradle.org/9.9.3/userguide/gradle_daemon.html#sec:disabling_the_daemon in the Gradle documentation.
2026-12-10T10:49:17.0183546Z Starting process 'Gradle build daemon'. Working directory: /home/runner/.gradle/daemon/9.9.3 Command: /usr/lib/jvm/temurin-17-jdk-amd64/bin/java --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.prefs/java.util.prefs=ALL-UNNAMED --add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED --add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED --add-opens=java.base/java.nio.charset=ALL-UNNAMED --add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.base/java.util.concurrent.atomic=ALL-UNNAMED --add-opens=java.xml/javax.xml.namespace=ALL-UNNAMED --add-opens=java.base/java.time=ALL-UNNAMED -XX:MaxMetaspaceSize=384m -XX:+HeapDumpOnOutOfMemoryError -Xms256m -Xmx512m -Dfile.encoding=UTF-8 -Duser.country -Duser.language=en -Duser.variant -cp /usr/share/gradle-9.9.3/lib/gradle-daemon-main-9.9.3.jar -javaagent:/usr/share/gradle-9.9.3/lib/agents/gradle-instrumentation-agent-9.9.3.jar org.gradle.launcher.daemon.bootstrap.GradleDaemon 9.9.3
2026-12-10T10:49:17.0187298Z Successfully started process 'Gradle build daemon'
2026-12-10T10:49:22.1172815Z An attempt to start the daemon took 5.264 secs.
2026-12-10T10:49:22.2173927Z The client will now receive all logging from the daemon (pid: 2755). The daemon log file: /home/runner/.gradle/daemon/9.9.3/daemon-2755.out.log
2026-12-10T10:49:22.2176872Z Daemon will be stopped at the end of the build 
2026-12-10T10:49:23.5173590Z Using 4 worker leases.
2026-12-10T10:49:23.7175356Z Operational build model parameters: {cachingModelBuilding=false, configurationCache=false, configurationCacheDisabledReason=null, configurationCacheParallelLoad=false, configurationCacheParallelStore=false, configureOnDemand=false, invalidateCoupledProjects=false, isolatedProjects=false, isolatedProjectsDiagnostics=false, isolatedProjectsDangerouslyIgnoreProblems=false, modelAsProjectDependency=false, modelBuilding=false, parallelModelBuilding=false, parallelProjectConfiguration=false, parallelProjectExecution=false, vintage=true}
2026-12-10T10:49:24.7174390Z Received JVM installation metadata from '/usr/lib/jvm/temurin-17-jdk-amd64': {JAVA_HOME=/usr/lib/jvm/temurin-17-jdk-amd64, JAVA_VERSION=17.0.21.1, JAVA_VENDOR=Eclipse Adoptium, RUNTIME_NAME=OpenJDK Runtime Environment, RUNTIME_VERSION=17.0.21.1+2, VM_NAME=OpenJDK 64-Bit Server VM, VM_VERSION=17.0.21.1+2, VM_VENDOR=Eclipse Adoptium, OS_ARCH=amd64}
2026-12-10T10:49:25.2182661Z Watching the file system is configured to be enabled if available
2026-12-10T10:49:25.2183350Z Now considering [/home/runner/work/_temp/dummy-cleanup-project] as hierarchies to watch
2026-12-10T10:49:25.2183868Z File system watching is active
2026-12-10T10:49:25.8173678Z Caching disabled for Groovy DSL script compilation (cp_init) because:
2026-12-10T10:49:25.8173997Z   Build cache is disabled
2026-12-10T10:49:25.8174178Z   Not worth caching.
2026-12-10T10:49:25.9173527Z Compiling initialization script '/home/runner/work/_temp/dummy-cleanup-project/init.gradle' using SubsetScriptTransformer.
2026-12-10T10:49:26.8186201Z Caching disabled for Groovy DSL script compilation (init) because:
2026-12-10T10:49:26.8186709Z   Build cache is disabled
2026-12-10T10:49:26.8187020Z   Not worth caching.
2026-12-10T10:49:26.8187629Z Compiling initialization script '/home/runner/work/_temp/dummy-cleanup-project/init.gradle' using BuildScriptTransformer.
2026-12-10T10:49:27.4182793Z gradle/actions: Not capturing build results
2026-12-10T10:49:27.6181703Z Starting Build
2026-12-10T10:49:27.7174481Z Settings evaluated using settings file '/home/runner/work/_temp/dummy-cleanup-project/settings.gradle'.
2026-12-10T10:49:27.7175379Z Using local directory build cache for the root build (location = /home/runner/.gradle/caches/build-cache-1, remove unused entries = older than 2026-12-10 10:47:58 UTC).
2026-12-10T10:49:27.8178591Z Projects loaded. Root project using build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle'.
2026-12-10T10:49:27.8179175Z Included projects: [root project 'dummy-cleanup-project']
2026-12-10T10:49:28.1186715Z 
2026-12-10T10:49:28.1190828Z > Configure project :
2026-12-10T10:49:28.1191838Z Evaluating root project 'dummy-cleanup-project' using build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle'.
2026-12-10T10:49:28.1192608Z All projects evaluated.
2026-12-10T10:49:28.1193031Z Task name matched 'noop'
2026-12-10T10:49:28.1193522Z Selected primary task 'noop' from project :
2026-12-10T10:49:28.1193996Z Tasks to be executed: [task ':noop']
2026-12-10T10:49:28.1194468Z Tasks that were excluded: []
2026-12-10T10:49:28.1195481Z Resolve mutations for :noop (Thread[Execution worker,5,main]) started.
2026-12-10T10:49:28.1196029Z :noop (Thread[Execution worker,5,main]) started.
2026-12-10T10:49:28.2179908Z 
2026-12-10T10:49:28.2184759Z > Task :noop UP-TO-DATE
2026-12-10T10:49:28.2185307Z Skipping task ':noop' as it has no actions.
2026-12-10T10:49:28.3173011Z 
2026-12-10T10:49:28.3175966Z BUILD SUCCESSFUL in 11s
2026-12-10T10:49:28.3178869Z Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.9.3/userguide/configuration_cache_enabling.html
2026-12-10T10:49:28.3179694Z Build cache (/home/runner/.gradle/caches/build-cache-1) removing files not accessed on or after Thu Dec 10 10:47:58 UTC 2026.
2026-12-10T10:49:28.3180344Z Build cache (/home/runner/.gradle/caches/build-cache-1) cleanup deleted 0 files/directories.
2026-12-10T10:49:28.3180878Z Build cache (/home/runner/.gradle/caches/build-cache-1) cleaned up in 0.001 secs.
2026-12-10T10:49:28.3181420Z jars (/home/runner/.gradle/caches/jars-9) cleanup deleted 0 files/directories.
2026-12-10T10:49:28.3181977Z jars (/home/runner/.gradle/caches/jars-9) removing files not accessed on or after Thu Dec 10 10:47:58 UTC 2026.
2026-12-10T10:49:28.3182537Z jars (/home/runner/.gradle/caches/jars-9) cleanup deleted 1 files/directories.
2026-12-10T10:49:28.3182982Z jars (/home/runner/.gradle/caches/jars-9) cleaned up in 0.009 secs.
2026-12-10T10:49:28.3183441Z groovy-dsl removing files not accessed on or after Thu Dec 10 10:47:58 UTC 2026.
2026-12-10T10:49:28.3183858Z groovy-dsl cleanup deleted 0 files/directories.
2026-12-10T10:49:28.3184457Z groovy-dsl cleaned up in 0.004 secs.
2026-12-10T10:49:28.3185045Z artifact cache (/home/runner/.gradle/caches/modules-2) cleanup deleted 0 files/directories.
2026-12-10T10:49:28.3185796Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:49:28.3186805Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] removing files not accessed on or after Thu Dec 10 10:47:58 UTC 2026.
2026-12-10T10:49:28.3187840Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] cleanup deleted 9 files/directories.
2026-12-10T10:49:28.3188590Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:49:28.3189524Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] removing files not accessed on or after Thu Dec 10 10:47:58 UTC 2026.
2026-12-10T10:49:28.4516890Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] cleanup deleted 758 files/directories.
2026-12-10T10:49:28.4519564Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/metadata-2.107] cleanup deleted 0 files/directories.
2026-12-10T10:49:28.4521890Z artifact cache (/home/runner/.gradle/caches/modules-2) cleanup deleted 0 files/directories.
2026-12-10T10:49:28.4523140Z artifact cache (/home/runner/.gradle/caches/modules-2) cleaned up in 0.183 secs.
2026-12-10T10:49:28.5448648Z ##[endgroup]
2026-12-10T10:49:28.5448953Z ##[group]Caching Gradle state
2026-12-10T10:49:28.7229590Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:49:28.7973529Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:49:28.8311706Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:49:28.8708460Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:49:29.0919010Z Sent 127675 of 127675 (100.0%), 0.6 MBs/sec
2026-12-10T10:49:29.1889510Z Sent 202337 of 202337 (100.0%), 0.8 MBs/sec
2026-12-10T10:49:29.2945991Z Saved cache entry with key gradle-instrumented-jars-v1-d9bb434d49460d99632c5d91bb8fd125 from /home/runner/.gradle/caches/jars-*/*/ in 573ms
2026-12-10T10:49:29.3765967Z Saved cache entry with key gradle-groovy-dsl-v1-faaaf7da483868383f16f966bd9edd06 from /home/runner/.gradle/caches/*/groovy-dsl/*/ in 601ms
2026-12-10T10:49:29.7780324Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:49:30.1144219Z Sent 1919056 of 1919056 (100.0%), 3.9 MBs/sec
2026-12-10T10:49:30.2766276Z Saved cache entry with key gradle-kotlin-dsl-v1-e14163e555e30655d0919307ba137406 from /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 1517ms
2026-12-10T10:49:32.6376077Z Sent 13222630 of 281658086 (4.7%), 4.3 MBs/sec
2026-12-10T10:49:33.6354185Z Sent 80331494 of 281658086 (28.5%), 19.3 MBs/sec
2026-12-10T10:49:33.7849981Z Sent 33887286 of 168105014 (20.2%), 32.3 MBs/sec
2026-12-10T10:49:33.9973226Z Sent 281658086 of 281658086 (100.0%), 62.1 MBs/sec
2026-12-10T10:49:34.1792273Z Saved cache entry with key gradle-dependencies-v1-b45e4c84a83bcae5e48bc6f8fb7bf174 from /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 5477ms
2026-12-10T10:49:34.5187891Z Sent 168105014 of 168105014 (100.0%), 92.5 MBs/sec
2026-12-10T10:49:34.7153004Z Saved cache entry with key gradle-transforms-v1-c046f0cdf16e9e8de5afdd08f76c2360 from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 5440ms
2026-12-10T10:49:35.9945473Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:49:36.9562294Z Sent 9706822 of 9706822 (100.0%), 13.2 MBs/sec
2026-12-10T10:49:37.1036231Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-c3a3011f6a74b107b49a988ea45a731951561d64 from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 1119ms
2026-12-10T10:49:37.1037175Z ##[endgroup]
2026-12-10T10:49:37.1042489Z Generating Job Summary
2026-12-10T10:49:37.1051965Z Completed post-action step
2026-12-10T10:49:37.1265766Z Post job cleanup.
2026-12-10T10:49:37.2267698Z (node:2866) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:49:37.2268485Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:49:37.2444373Z Post job cleanup.
2026-12-10T10:49:37.3056808Z [command]/usr/bin/git version
2026-12-10T10:49:37.3087700Z git version 2.56.1
2026-12-10T10:49:37.3113724Z Temporarily overriding HOME='/home/runner/work/_temp/f2a50acf-a319-49fe-9e97-6eadbf09a6cb' before making global git config changes
2026-12-10T10:49:37.3114572Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:49:37.3117663Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:49:37.3157425Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:49:37.3190540Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:49:37.3494466Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:49:37.3524561Z http.https://github.com/.extraheader
2026-12-10T10:49:37.3536202Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T10:49:37.3565091Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:49:37.3821502Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:49:37.3851717Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:49:37.4250535Z Cleaning up orphan processes
2026-12-10T10:49:37.4497698Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
