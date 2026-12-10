2026-12-10T10:32:32.4876953Z Current runner version: '2.338.2'
2026-12-10T10:32:32.4899741Z ##[group]Runner Image Provisioner
2026-12-10T10:32:32.4900546Z Hosted Compute Agent
2026-12-10T10:32:32.4901038Z Version: 20261111.635
2026-12-10T10:32:32.4901587Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-10T10:32:32.4902237Z Build Date: 2026-11-11T01:49:01Z
2026-12-10T10:32:32.4902785Z Worker ID: {159df181-59dc-432e-9dd7-13ae11295193}
2026-12-10T10:32:32.4903418Z Region: eastus2
2026-12-10T10:32:32.4903889Z Cloud: Azure
2026-12-10T10:32:32.4904419Z ##[endgroup]
2026-12-10T10:32:32.4905563Z ##[group]Operating System
2026-12-10T10:32:32.4906366Z Ubuntu
2026-12-10T10:32:32.4907250Z 26.04.1
2026-12-10T10:32:32.4907678Z LTS
2026-12-10T10:32:32.4908119Z ##[endgroup]
2026-12-10T10:32:32.4908628Z ##[group]Runner Image
2026-12-10T10:32:32.4909128Z Image: ubuntu-26.04
2026-12-10T10:32:32.4909641Z Version: 20261129.15.1
2026-12-10T10:32:32.4910707Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T10:32:32.4912008Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-10T10:32:32.4912812Z ##[endgroup]
2026-12-10T10:32:32.4913800Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T10:32:32.4916029Z Contents: read
2026-12-10T10:32:32.4916670Z Metadata: read
2026-12-10T10:32:32.4917157Z ##[endgroup]
2026-12-10T10:32:32.4918987Z Secret source: Actions
2026-12-10T10:32:32.4919812Z Cache mode: write
2026-12-10T10:32:32.4920638Z Prepare workflow directory
2026-12-10T10:32:32.5206250Z Prepare all required actions
2026-12-10T10:32:32.5266896Z Getting action download info
2026-12-10T10:32:32.8050733Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T10:32:32.8828829Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T10:32:33.1706096Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T10:32:34.0446379Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T10:32:34.4107923Z Complete job name: android
2026-12-10T10:32:34.5164557Z ##[group]Run actions/checkout@v4
2026-12-10T10:32:34.5166516Z with:
2026-12-10T10:32:34.5167691Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:32:34.5179458Z   token: ***
2026-12-10T10:32:34.5180600Z   ssh-strict: true
2026-12-10T10:32:34.5181721Z   ssh-user: git
2026-12-10T10:32:34.5182873Z   persist-credentials: true
2026-12-10T10:32:34.5184092Z   clean: true
2026-12-10T10:32:34.5185181Z   sparse-checkout-cone-mode: true
2026-12-10T10:32:34.5186671Z   fetch-depth: 1
2026-12-10T10:32:34.5187705Z   fetch-tags: false
2026-12-10T10:32:34.5188722Z   show-progress: true
2026-12-10T10:32:34.5189488Z   lfs: false
2026-12-10T10:32:34.5190201Z   submodules: false
2026-12-10T10:32:34.5190960Z   set-safe-directory: true
2026-12-10T10:32:34.5191846Z   allow-unsafe-pr-checkout: false
2026-12-10T10:32:34.5193055Z ##[endgroup]
2026-12-10T10:32:34.8651746Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T10:32:34.8653438Z ##[group]Getting Git version info
2026-12-10T10:32:34.8653943Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:32:34.8654800Z [command]/usr/bin/git version
2026-12-10T10:32:34.8655197Z git version 2.56.1
2026-12-10T10:32:34.8661848Z ##[endgroup]
2026-12-10T10:32:34.8674554Z Temporarily overriding HOME='/home/runner/work/_temp/3da03560-e6d1-431d-91f9-a9f67650ace4' before making global git config changes
2026-12-10T10:32:34.8675921Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:32:34.8679104Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:32:34.8933529Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T10:32:34.8938313Z ##[group]Initializing the repository
2026-12-10T10:32:34.8944250Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:32:34.9083474Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T10:32:34.9084093Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T10:32:34.9084571Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T10:32:34.9084923Z hint: call:
2026-12-10T10:32:34.9085127Z hint:
2026-12-10T10:32:34.9085428Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T10:32:34.9085934Z hint:
2026-12-10T10:32:34.9086360Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T10:32:34.9087093Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T10:32:34.9087441Z hint:
2026-12-10T10:32:34.9087668Z hint: 	git branch -m <name>
2026-12-10T10:32:34.9087907Z hint:
2026-12-10T10:32:34.9088221Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T10:32:34.9106968Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T10:32:34.9117132Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:32:34.9174109Z ##[endgroup]
2026-12-10T10:32:34.9174586Z ##[group]Disabling automatic garbage collection
2026-12-10T10:32:34.9175040Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T10:32:34.9212594Z ##[endgroup]
2026-12-10T10:32:34.9213247Z ##[group]Setting up auth
2026-12-10T10:32:34.9220032Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:32:34.9268810Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:32:34.9724795Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:32:34.9759752Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:32:35.0012103Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:32:35.0046877Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:32:35.0321364Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T10:32:35.0362414Z ##[endgroup]
2026-12-10T10:32:35.0363089Z ##[group]Fetching the repository
2026-12-10T10:32:35.0369914Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +00b815deb52f4ed3b45feb619016936c6cce9244:refs/remotes/origin/dev
2026-12-10T10:32:36.0603772Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T10:32:36.0604882Z  * [new ref]         00b815deb52f4ed3b45feb619016936c6cce9244 -> origin/dev
2026-12-10T10:32:36.0607851Z ##[endgroup]
2026-12-10T10:32:36.0608208Z ##[group]Determining the checkout info
2026-12-10T10:32:36.0610214Z ##[endgroup]
2026-12-10T10:32:36.0615451Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T10:32:36.0720738Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T10:32:36.0753882Z ##[group]Checking out the ref
2026-12-10T10:32:36.0769458Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T10:32:36.5072732Z Switched to a new branch 'dev'
2026-12-10T10:32:36.5076295Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T10:32:36.5097615Z ##[endgroup]
2026-12-10T10:32:36.5148625Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T10:32:36.5174213Z 00b815deb52f4ed3b45feb619016936c6cce9244
2026-12-10T10:32:36.5380906Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T10:32:36.5381647Z # A project created on the phone can carry the device's ARM64
2026-12-10T10:32:36.5382005Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T10:32:36.5382341Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T10:32:36.5382681Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T10:32:36.5382986Z if [ -f gradle.properties ]; then
2026-12-10T10:32:36.5383388Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T10:32:36.5383764Z fi
2026-12-10T10:32:36.5383958Z if [ -f local.properties ]; then
2026-12-10T10:32:36.5384286Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T10:32:36.5384589Z fi
2026-12-10T10:32:36.5417566Z shell: /usr/bin/bash -e {0}
2026-12-10T10:32:36.5417837Z ##[endgroup]
2026-12-10T10:32:36.5599783Z ##[group]Run actions/setup-java@v4
2026-12-10T10:32:36.5600069Z with:
2026-12-10T10:32:36.5600289Z   distribution: temurin
2026-12-10T10:32:36.5600521Z   java-version: 17
2026-12-10T10:32:36.5600702Z   java-package: jdk
2026-12-10T10:32:36.5600883Z   check-latest: false
2026-12-10T10:32:36.5601061Z   server-id: github
2026-12-10T10:32:36.5601242Z   server-username: GITHUB_ACTOR
2026-12-10T10:32:36.5601453Z   server-password: GITHUB_TOKEN
2026-12-10T10:32:36.5601658Z   overwrite-settings: true
2026-12-10T10:32:36.5601850Z   job-status: success
2026-12-10T10:32:36.5603753Z   token: ***
2026-12-10T10:32:36.5603925Z ##[endgroup]
2026-12-10T10:32:36.7107187Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T10:32:36.7113732Z ##[group]Installed distributions
2026-12-10T10:32:36.7248070Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T10:32:36.7248496Z Setting Java 17.0.21+2 as the default
2026-12-10T10:32:36.7256259Z (node:2195) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:32:36.7256833Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:32:36.7259841Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T10:32:36.7320427Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T10:32:36.7320769Z 
2026-12-10T10:32:36.7320886Z Java configuration:
2026-12-10T10:32:36.7321154Z   Distribution: temurin
2026-12-10T10:32:36.7321436Z   Version: 17.0.21+2
2026-12-10T10:32:36.7321819Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:36.7322167Z 
2026-12-10T10:32:36.7322756Z ##[endgroup]
2026-12-10T10:32:36.7339679Z Creating settings.xml with server-id: github
2026-12-10T10:32:36.7359832Z Writing to /home/runner/.m2/settings.xml
2026-12-10T10:32:36.7707001Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T10:32:36.7707417Z with:
2026-12-10T10:32:36.7707670Z   cache-disabled: false
2026-12-10T10:32:36.7707972Z   cache-read-only: false
2026-12-10T10:32:36.7708260Z   cache-write-only: false
2026-12-10T10:32:36.7708572Z   cache-overwrite-existing: false
2026-12-10T10:32:36.7708896Z   cache-cleanup: on-success
2026-12-10T10:32:36.7709259Z   gradle-home-cache-includes: caches
notifications

2026-12-10T10:32:36.7709649Z   add-job-summary: always
2026-12-10T10:32:36.7709949Z   add-job-summary-as-pr-comment: never
2026-12-10T10:32:36.7710287Z   dependency-graph: disabled
2026-12-10T10:32:36.7710666Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T10:32:36.7711108Z   dependency-graph-continue-on-failure: true
2026-12-10T10:32:36.7711477Z   build-scan-publish: false
2026-12-10T10:32:36.7711776Z   validate-wrappers: true
2026-12-10T10:32:36.7712069Z   allow-snapshot-wrappers: false
2026-12-10T10:32:36.7712441Z   gradle-home-cache-strict-match: false
2026-12-10T10:32:36.7712789Z   workflow-job-context: null
2026-12-10T10:32:36.7716244Z   github-token: ***
2026-12-10T10:32:36.7716502Z env:
2026-12-10T10:32:36.7717059Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:36.7717648Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:36.7718113Z ##[endgroup]
2026-12-10T10:32:38.3254863Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T10:32:38.3256655Z Preparing cache for cleanup.
2026-12-10T10:32:38.3259512Z ##[group]Restore Gradle state from cache
2026-12-10T10:32:38.4128202Z Cache hit for restore-key: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-e4e6fe424916d40845f7239b4395aea364d7288a
2026-12-10T10:32:38.6556986Z Received 8776951 of 8776951 (100.0%), 47.6 MBs/sec
2026-12-10T10:32:38.6557898Z Cache Size: ~8 MB (8776951 B)
2026-12-10T10:32:38.6588087Z [command]/usr/bin/tar -xf /home/runner/work/_temp/8bb17858-b315-4a98-810b-16d0492aca51/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:38.7661198Z Cache restored successfully
2026-12-10T10:32:38.7669547Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-00b815deb52f4ed3b45feb619016936c6cce9244 to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 439ms
2026-12-10T10:32:38.8639671Z Cache hit for: gradle-transforms-v1-8d3422fe800975b20f739cdc13d83d09
2026-12-10T10:32:38.8644799Z Cache hit for: gradle-instrumented-jars-v1-a3e52a7c524719db54ad15b145bc91e4
2026-12-10T10:32:38.8693931Z Cache hit for: gradle-kotlin-dsl-v1-ed6fdc6d70b8b987f9aedf115189faa4
2026-12-10T10:32:38.8719075Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T10:32:38.8744850Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T10:32:38.8784689Z Cache hit for: gradle-groovy-dsl-v1-29ae63d81a7a3710b765cbbf49a2f081
2026-12-10T10:32:38.8930254Z Cache hit for: gradle-dependencies-v1-1c3942df3c3dcd4c63950543d7755214
2026-12-10T10:32:38.9254210Z Received 75710 of 75710 (100.0%), 1.7 MBs/sec
2026-12-10T10:32:38.9254716Z Cache Size: ~0 MB (75710 B)
2026-12-10T10:32:38.9862694Z Received 117444 of 117444 (100.0%), 2.5 MBs/sec
2026-12-10T10:32:38.9863255Z Cache Size: ~0 MB (117444 B)
2026-12-10T10:32:39.2293688Z Received 314027 of 314027 (100.0%), 1.0 MBs/sec
2026-12-10T10:32:39.2294300Z Cache Size: ~0 MB (314027 B)
2026-12-10T10:32:39.2408441Z [command]/usr/bin/tar -xf /home/runner/work/_temp/3c5175a3-f5d4-4393-b792-c033c7300210/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:39.3050105Z Cache restored successfully
2026-12-10T10:32:39.3259237Z Restored cache entry with key gradle-instrumented-jars-v1-a3e52a7c524719db54ad15b145bc91e4 to /home/runner/.gradle/caches/jars-*/*/ in 558ms
2026-12-10T10:32:39.3394752Z Received 40843695 of 40843695 (100.0%), 89.1 MBs/sec
2026-12-10T10:32:39.3395865Z Cache Size: ~39 MB (40843695 B)
2026-12-10T10:32:39.3859273Z [command]/usr/bin/tar -xf /home/runner/work/_temp/af5afbe2-7e9b-4958-b7bf-7d0c7fb30542/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:39.4284720Z Cache restored successfully
2026-12-10T10:32:39.4489881Z Restored cache entry with key gradle-groovy-dsl-v1-29ae63d81a7a3710b765cbbf49a2f081 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 680ms
2026-12-10T10:32:39.5445383Z [command]/usr/bin/tar -xf /home/runner/work/_temp/af43f1d3-e8cf-4a54-a8b5-bf1480a38323/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:39.6646395Z [command]/usr/bin/tar -xf /home/runner/work/_temp/d5083d0f-c0ba-4cff-a739-64b3424d7a34/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:39.7631579Z Cache restored successfully
2026-12-10T10:32:39.8090184Z Restored cache entry with key gradle-kotlin-dsl-v1-ed6fdc6d70b8b987f9aedf115189faa4 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 1040ms
2026-12-10T10:32:39.9398863Z Received 79691776 of 161085171 (49.5%), 75.5 MBs/sec
2026-12-10T10:32:39.9648928Z Received 92274688 of 137363988 (67.2%), 86.4 MBs/sec
2026-12-10T10:32:40.0011943Z Received 79691776 of 273839839 (29.1%), 75.6 MBs/sec
2026-12-10T10:32:40.0327527Z Cache restored successfully
2026-12-10T10:32:40.0458065Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 1278ms
2026-12-10T10:32:40.2545969Z Received 137363988 of 137363988 (100.0%), 99.8 MBs/sec
2026-12-10T10:32:40.2548845Z Cache Size: ~131 MB (137363988 B)
2026-12-10T10:32:40.2882427Z [command]/usr/bin/tar -xf /home/runner/work/_temp/25d383a5-6792-4490-acdd-3c26821afe55/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:40.5507243Z Cache restored successfully
2026-12-10T10:32:40.5604046Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 1793ms
2026-12-10T10:32:40.8491218Z Received 273839839 of 273839839 (100.0%), 140.9 MBs/sec
2026-12-10T10:32:40.8493026Z Cache Size: ~261 MB (273839839 B)
2026-12-10T10:32:40.8628103Z [command]/usr/bin/tar -xf /home/runner/work/_temp/e29b03be-299d-43bc-9308-1cb0b79998ce/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:40.9368774Z Received 161085171 of 161085171 (100.0%), 76.7 MBs/sec
2026-12-10T10:32:40.9369708Z Cache Size: ~154 MB (161085171 B)
2026-12-10T10:32:40.9413939Z [command]/usr/bin/tar -xf /home/runner/work/_temp/3459b3a8-9cf0-4bcb-b28f-11a1699031d1/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T10:32:41.4092919Z Cache restored successfully
2026-12-10T10:32:41.4247893Z Restored cache entry with key gradle-dependencies-v1-1c3942df3c3dcd4c63950543d7755214 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 2657ms
2026-12-10T10:32:42.4429158Z Cache restored successfully
2026-12-10T10:32:42.4497259Z Restored cache entry with key gradle-transforms-v1-8d3422fe800975b20f739cdc13d83d09 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 3681ms
2026-12-10T10:32:42.5160178Z ##[endgroup]
2026-12-10T10:32:42.6295567Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T10:32:42.6296787Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T10:32:42.6297647Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:32:42.6298709Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:32:42.6299703Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:32:42.6300528Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:32:42.6301376Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:32:42.6302263Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T10:32:42.6302997Z ##[endgroup]
2026-12-10T10:32:42.6806347Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T10:32:42.6807164Z # The release keystore is never committed. It is stored once as
2026-12-10T10:32:42.6807787Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T10:32:42.6808404Z # secrets keep the old debug-signing fallback so a project
2026-12-10T10:32:42.6809012Z # without a keystore can still produce an installable build.
2026-12-10T10:32:42.6809807Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T10:32:42.6810149Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T10:32:42.6810574Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T10:32:42.6811185Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T10:32:42.6811712Z     exit 1
2026-12-10T10:32:42.6811931Z   fi
2026-12-10T10:32:42.6812228Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T10:32:42.6812572Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T10:32:42.6812863Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T10:32:42.6813238Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T10:32:42.6813592Z       KEYSTORE_TYPE="JKS"
2026-12-10T10:32:42.6813847Z     else
2026-12-10T10:32:42.6814080Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T10:32:42.6814339Z     fi
2026-12-10T10:32:42.6814542Z   fi
2026-12-10T10:32:42.6814738Z   {
2026-12-10T10:32:42.6814989Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T10:32:42.6815358Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T10:32:42.6815915Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T10:32:42.6816234Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T10:32:42.6816566Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T10:32:42.6816854Z   } >> "$GITHUB_ENV"
2026-12-10T10:32:42.6817105Z else
2026-12-10T10:32:42.6817598Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T10:32:42.6818131Z fi
2026-12-10T10:32:42.6818329Z 
2026-12-10T10:32:42.6818597Z # Inject the signing config into every Android application
2026-12-10T10:32:42.6818979Z # module, including Flutter's nested android/app module,
2026-12-10T10:32:42.6819329Z # without editing the project's build.gradle.
2026-12-10T10:32:42.6819685Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T10:32:42.6820043Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T10:32:42.6820426Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T10:32:42.6820791Z allprojects { p ->
2026-12-10T10:32:42.6821059Z     p.afterEvaluate {
2026-12-10T10:32:42.6821394Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T10:32:42.6821785Z         def android = p.extensions.findByName('android')
2026-12-10T10:32:42.6822164Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T10:32:42.6822538Z         if (android == null || release == null) return
2026-12-10T10:32:42.6822828Z 
2026-12-10T10:32:42.6823091Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T10:32:42.6823465Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T10:32:42.6823874Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T10:32:42.6824410Z             if (signing == null) {
2026-12-10T10:32:42.6824746Z                 signing = android.signingConfigs.create('release')
2026-12-10T10:32:42.6825069Z             }
2026-12-10T10:32:42.6825368Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T10:32:42.6825934Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T10:32:42.6826294Z                 signing.storeType = storeType.trim()
2026-12-10T10:32:42.6826694Z             }
2026-12-10T10:32:42.6826964Z             signing.storeFile = new File(storePath)
2026-12-10T10:32:42.6827471Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T10:32:42.6827951Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T10:32:42.6828358Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T10:32:42.6828728Z             release.signingConfig = signing
2026-12-10T10:32:42.6829152Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T10:32:42.6829553Z         } else {
2026-12-10T10:32:42.6829858Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T10:32:42.6830192Z             if (debug != null) {
2026-12-10T10:32:42.6830488Z                 release.signingConfig = debug
2026-12-10T10:32:42.6830939Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T10:32:42.6831351Z             }
2026-12-10T10:32:42.6831566Z         }
2026-12-10T10:32:42.6831776Z     }
2026-12-10T10:32:42.6831982Z }
2026-12-10T10:32:42.6832181Z GRADLE
2026-12-10T10:32:42.6862661Z shell: /usr/bin/bash -e {0}
2026-12-10T10:32:42.6862941Z env:
2026-12-10T10:32:42.6863269Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:42.6863720Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:42.6864108Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:32:42.6864404Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:32:42.6864685Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:32:42.6864978Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:32:42.6865384Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:32:42.6865989Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:32:42.6866295Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:32:42.6866571Z   KEYSTORE_BASE64: 
2026-12-10T10:32:42.6866788Z   KEYSTORE_PASSWORD: 
2026-12-10T10:32:42.6867025Z   KEY_ALIAS: 
2026-12-10T10:32:42.6867236Z   KEY_PASSWORD: 
2026-12-10T10:32:42.6867450Z   KEYSTORE_TYPE: 
2026-12-10T10:32:42.6867667Z ##[endgroup]
2026-12-10T10:32:42.7336587Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T10:32:42.7997382Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:32:42.7997895Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T10:32:42.7998465Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T10:32:42.7998979Z   exit 1
2026-12-10T10:32:42.7999192Z fi
2026-12-10T10:32:42.8029274Z shell: /usr/bin/bash -e {0}
2026-12-10T10:32:42.8029548Z env:
2026-12-10T10:32:42.8029868Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:42.8030307Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:42.8030694Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:32:42.8030995Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:32:42.8031290Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:32:42.8031648Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:32:42.8032051Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:32:42.8032472Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:32:42.8032810Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:32:42.8033278Z ##[endgroup]
2026-12-10T10:32:42.8218424Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T10:32:42.8232429Z chmod +x gradlew 2>/dev/null || true
2026-12-10T10:32:42.8232994Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T10:32:42.8262786Z shell: /usr/bin/bash -e {0}
2026-12-10T10:32:42.8263053Z env:
2026-12-10T10:32:42.8263354Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:42.8263794Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T10:32:42.8264169Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T10:32:42.8264456Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T10:32:42.8264742Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T10:32:42.8265022Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T10:32:42.8265421Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T10:32:42.8266124Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T10:32:42.8266427Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T10:32:42.8266692Z ##[endgroup]
2026-12-10T10:32:44.4423940Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T10:32:51.1429230Z Type-safe project accessors is an incubating feature.
2026-12-10T10:32:55.6419880Z Project version: v0.1.1-internal.1+branch.dev.commit.00b815d.timestamp.20261210103251
2026-12-10T10:32:58.5433761Z 
2026-12-10T10:32:58.5457161Z > Configure project :build-logic:desugaring
2026-12-10T10:32:58.5457720Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:32:58.5458554Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:32:58.8424642Z 
2026-12-10T10:32:58.8425505Z > Configure project :build-logic:plugins
2026-12-10T10:32:58.8426437Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T10:32:58.8427604Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T10:32:59.6456393Z 
2026-12-10T10:32:59.6457431Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:33:00.0424655Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T10:33:00.0456496Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T10:33:00.0457401Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T10:33:00.0457909Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:33:00.0458580Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T10:33:00.1467377Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T10:33:00.1486899Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T10:33:00.1517432Z > Task :build-logic:desugaring:processResources
2026-12-10T10:33:00.1546693Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T10:33:00.1576962Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T10:33:00.7418516Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T10:33:00.7419517Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T10:33:00.7420807Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T10:33:00.7421488Z > Task :build-logic:plugins:processResources
2026-12-10T10:33:08.4430243Z > Task :build-logic:common:compileKotlin
2026-12-10T10:33:08.4486750Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T10:33:09.7446865Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T10:33:10.1429140Z > Task :build-logic:properties-parser:compileJava
2026-12-10T10:33:10.2418948Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T10:33:10.3433274Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T10:33:10.3456467Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T10:33:10.3486746Z > Task :build-logic:common:jar
2026-12-10T10:33:10.3487175Z > Task :build-logic:desugaring:classes
2026-12-10T10:33:10.3487658Z > Task :build-logic:desugaring:jar
2026-12-10T10:33:14.6431333Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T10:33:14.6445479Z > Task :build-logic:properties-parser:classes
2026-12-10T10:33:14.7418541Z > Task :build-logic:properties-parser:jar
2026-12-10T10:33:15.6437464Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T10:33:21.9437604Z > Task :build-logic:plugins:compileKotlin
2026-12-10T10:33:22.7427620Z > Task :build-logic:plugins:compileJava
2026-12-10T10:33:22.7447111Z > Task :build-logic:plugins:classes
2026-12-10T10:33:22.7477088Z > Task :build-logic:plugins:jar
2026-12-10T10:33:30.0449980Z 
2026-12-10T10:33:30.0450958Z > Configure project :core:actions
2026-12-10T10:33:30.0507434Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T10:33:30.0509019Z Simple version name is '0.1.1-internal' (from version v0.1.1-internal.1+branch.dev.commit.00b815d.timestamp.20261210103251)
2026-12-10T10:33:30.0536787Z Version code is '11' (from version 0.1.1-internal).
2026-12-10T10:33:30.6418016Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T10:33:30.6418624Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:37.4416879Z 
2026-12-10T10:33:37.4417899Z > Configure project :build-deps:appintro
2026-12-10T10:33:37.4418555Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T10:33:37.4419238Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:38.8421988Z 
2026-12-10T10:33:38.8431062Z > Configure project :build-deps:google-java-format
2026-12-10T10:33:38.8431677Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:42.6436826Z 
2026-12-10T10:33:42.6438409Z > Task :build-deps:logback-core:compileJava NO-SOURCE
2026-12-10T10:33:42.6439358Z > Task :build-deps:logback-core:processResources NO-SOURCE
2026-12-10T10:33:42.6440166Z > Task :build-deps:logback-core:classes UP-TO-DATE
2026-12-10T10:33:42.6440790Z > Task :build-deps:logback-core:jar
2026-12-10T10:33:44.4417174Z 
2026-12-10T10:33:44.4417774Z > Configure project :core:app
2026-12-10T10:33:44.4419352Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T10:33:44.4422789Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:45.4426557Z 
2026-12-10T10:33:45.4436884Z > Configure project :core:common
2026-12-10T10:33:45.4437525Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:45.8417190Z 
2026-12-10T10:33:45.8418458Z > Configure project :core:indexing-api
2026-12-10T10:33:45.8423383Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:46.2436335Z 
2026-12-10T10:33:46.2466775Z > Configure project :core:indexing-core
2026-12-10T10:33:46.2496427Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:46.6416999Z 
2026-12-10T10:33:46.6417977Z > Configure project :core:lsp-api
2026-12-10T10:33:46.6418645Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:46.9428767Z 
2026-12-10T10:33:46.9429483Z > Configure project :core:lsp-models
2026-12-10T10:33:46.9430001Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:47.4418710Z 
2026-12-10T10:33:47.4421621Z > Configure project :core:projects
2026-12-10T10:33:47.4422290Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:47.9416959Z 
2026-12-10T10:33:47.9419214Z > Configure project :core:resources
2026-12-10T10:33:47.9419925Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:48.2425124Z 
2026-12-10T10:33:48.2426230Z > Configure project :editor:api
2026-12-10T10:33:48.2426890Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:49.9426252Z 
2026-12-10T10:33:49.9459789Z > Configure project :editor:impl
2026-12-10T10:33:49.9460365Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:52.3418719Z 
2026-12-10T10:33:52.3420509Z > Configure project :editor:treesitter
2026-12-10T10:33:52.3437634Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:52.9421157Z 
2026-12-10T10:33:52.9425160Z > Configure project :event:eventbus-android
2026-12-10T10:33:52.9426739Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:53.2418357Z 
2026-12-10T10:33:53.2428439Z > Configure project :event:eventbus-events
2026-12-10T10:33:53.2429109Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:53.6466375Z 
2026-12-10T10:33:53.6496981Z > Configure project :java:javac-services
2026-12-10T10:33:53.6497607Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:54.2416636Z 
2026-12-10T10:33:54.2421697Z > Configure project :java:lsp
2026-12-10T10:33:54.2422470Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:54.5417753Z 
2026-12-10T10:33:54.5426966Z > Configure project :logging:idestats
2026-12-10T10:33:54.5446729Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:55.5418741Z 
2026-12-10T10:33:55.5442458Z > Configure project :logging:logsender
2026-12-10T10:33:55.5458551Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:56.0417073Z 
2026-12-10T10:33:56.0418036Z > Configure project :logging:logsender-sample
2026-12-10T10:33:56.0420116Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T10:33:56.0421960Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:58.0416709Z 
2026-12-10T10:33:58.0417370Z > Configure project :termux:application
2026-12-10T10:33:58.0422194Z Signing key not found. Debug signing will be used.
2026-12-10T10:33:59.4418128Z Checking the license for package NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/licenses
2026-12-10T10:33:59.5421181Z License for package NDK (Side by side) 26.1.10909125 accepted.
2026-12-10T10:33:59.5422421Z Preparing "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125".
2026-12-10T10:34:17.7417163Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" ready.
2026-12-10T10:34:17.7417691Z Installing NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/ndk/26.1.10909125
2026-12-10T10:34:17.7418305Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" complete.
2026-12-10T10:34:18.0437762Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" finished.
2026-12-10T10:34:18.9424254Z 
2026-12-10T10:34:18.9425721Z > Configure project :termux:emulator
2026-12-10T10:34:18.9426767Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:19.3416189Z 
2026-12-10T10:34:19.3418405Z > Configure project :termux:shared
2026-12-10T10:34:19.3419229Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:19.7417131Z 
2026-12-10T10:34:19.7427081Z > Configure project :termux:view
2026-12-10T10:34:19.7428052Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:20.2416721Z 
2026-12-10T10:34:20.2418861Z > Configure project :testing:androidTest
2026-12-10T10:34:20.2419745Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:20.8416390Z 
2026-12-10T10:34:20.8421607Z > Configure project :testing:benchmarks
2026-12-10T10:34:20.8423222Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:20.8424828Z WARNING: BuildType 'debug' is both debuggable and has 'isMinifyEnabled' set to true.
2026-12-10T10:34:20.8426595Z Debuggable builds are no longer name minified and all code optimizations and obfuscation will be disabled.
2026-12-10T10:34:21.7426536Z 
2026-12-10T10:34:21.7454953Z > Configure project :testing:lspTest
2026-12-10T10:34:21.7476809Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:22.0416727Z 
2026-12-10T10:34:22.0418945Z > Configure project :testing:unitTest
2026-12-10T10:34:22.0419667Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:28.1419363Z 
2026-12-10T10:34:28.1423807Z > Configure project :utilities:flashbar
2026-12-10T10:34:28.1424578Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:28.9418075Z 
2026-12-10T10:34:28.9436904Z > Configure project :utilities:preferences
2026-12-10T10:34:28.9476979Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:29.5417006Z 
2026-12-10T10:34:29.5417870Z > Configure project :utilities:templates-api
2026-12-10T10:34:29.5418588Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:29.8417719Z 
2026-12-10T10:34:29.8437675Z > Configure project :utilities:templates-impl
2026-12-10T10:34:29.8438474Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:30.1446391Z 
2026-12-10T10:34:30.1447430Z > Configure project :utilities:treeview
2026-12-10T10:34:30.1476993Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:30.5416196Z 
2026-12-10T10:34:30.5417306Z > Configure project :utilities:uidesigner
2026-12-10T10:34:30.5417693Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:31.1434655Z 
2026-12-10T10:34:31.1436350Z > Configure project :utilities:xml-inflater
2026-12-10T10:34:31.1437875Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:31.5417646Z 
2026-12-10T10:34:31.5418322Z > Configure project :xml:aaptcompiler
2026-12-10T10:34:31.5418882Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:32.0446479Z 
2026-12-10T10:34:32.0447456Z > Configure project :xml:lsp
2026-12-10T10:34:32.0476810Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:33.0416547Z 
2026-12-10T10:34:33.0419190Z > Configure project :xml:resources-api
2026-12-10T10:34:33.0419970Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:33.3432952Z 
2026-12-10T10:34:33.3456752Z > Configure project :xml:utils
2026-12-10T10:34:33.3486623Z Signing key not found. Debug signing will be used.
2026-12-10T10:34:41.4436270Z 
2026-12-10T10:34:41.4437263Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_4-1796898767929.json
2026-12-10T10:34:41.4455267Z FAILURE: Build failed with an exception.
2026-12-10T10:34:41.4476096Z 
2026-12-10T10:34:41.4480565Z * What went wrong:
2026-12-10T10:34:41.4480793Z 
2026-12-10T10:34:41.4481582Z Could not determine the dependencies of task ':core:actions:extractDebugAnnotations'.
2026-12-10T10:34:41.4482458Z > Could not resolve all dependencies for configuration ':core:actions:debugCompileClasspath'.
2026-12-10T10:34:41.4483297Z    > Could not find io.github.Rosemoe.sora-editor:editor:0.23.4-ce8de8e-SNAPSHOT.
2026-12-10T10:34:41.4483901Z      Required by:
2026-12-10T10:34:41.4484306Z          project :core:actions
2026-12-10T10:34:41.4484795Z          project :core:actions > project :core:common
2026-12-10T10:34:41.4485184Z 
2026-12-10T10:34:41.4485411Z * Try:
2026-12-10T10:34:41.4486108Z > Run with --info or --debug option to get more log output.
2026-12-10T10:34:41.4486671Z > Run with --scan to get full insights.
2026-12-10T10:34:41.4487198Z > Get more help at https://help.gradle.org.
2026-12-10T10:34:41.4487611Z 
2026-12-10T10:34:41.4487861Z * Exception is:
2026-12-10T10:34:41.4488855Z org.gradle.api.internal.tasks.TaskDependencyResolveException: Could not determine the dependencies of task ':core:actions:extractDebugAnnotations'.
2026-12-10T10:34:41.4490381Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext.getDependencies(CachingTaskDependencyResolveContext.java:70)
2026-12-10T10:34:41.4491710Z 	at org.gradle.execution.plan.TaskDependencyResolver.resolveDependenciesFor(TaskDependencyResolver.java:49)
2026-12-10T10:34:41.4492743Z 	at org.gradle.execution.plan.LocalTaskNode.getDependencies(LocalTaskNode.java:148)
2026-12-10T10:34:41.4493648Z 	at org.gradle.execution.plan.LocalTaskNode.resolveDependencies(LocalTaskNode.java:122)
2026-12-10T10:34:41.4494720Z 	at org.gradle.execution.plan.DefaultExecutionPlan.discoverNodeRelationships(DefaultExecutionPlan.java:182)
2026-12-10T10:34:41.4496066Z 	at org.gradle.execution.plan.DefaultExecutionPlan.doAddEntryNodes(DefaultExecutionPlan.java:154)
2026-12-10T10:34:41.4497505Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:129)
2026-12-10T10:34:41.4498766Z 	at org.gradle.execution.plan.DefaultExecutionPlan.addEntryTasks(DefaultExecutionPlan.java:121)
2026-12-10T10:34:41.4500011Z 	at org.gradle.execution.TaskNameResolvingBuildTaskScheduler.scheduleRequestedTasks(TaskNameResolvingBuildTaskScheduler.java:54)
2026-12-10T10:34:41.4501402Z 	at org.gradle.execution.DefaultTasksBuildTaskScheduler.scheduleRequestedTasks(DefaultTasksBuildTaskScheduler.java:72)
2026-12-10T10:34:41.4502778Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.lambda$scheduleRequestedTasks$0(DefaultTaskExecutionPreparer.java:46)
2026-12-10T10:34:41.4503792Z 	at org.gradle.internal.Factories$1.create(Factories.java:31)
2026-12-10T10:34:41.4504596Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withReplacedLocks(DefaultWorkerLeaseService.java:360)
2026-12-10T10:34:41.4506065Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:240)
2026-12-10T10:34:41.4507656Z 	at org.gradle.api.internal.project.DefaultProjectStateRegistry$DefaultBuildProjectRegistry.withMutableStateOfAllProjects(DefaultProjectStateRegistry.java:233)
2026-12-10T10:34:41.4509078Z 	at org.gradle.initialization.DefaultTaskExecutionPreparer.scheduleRequestedTasks(DefaultTaskExecutionPreparer.java:45)
2026-12-10T10:34:41.4509871Z 	at org.gradle.initialization.VintageBuildModelController.lambda$scheduleRequestedTasks$0(VintageBuildModelController.java:76)
2026-12-10T10:34:41.4510581Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:34:41.4511218Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:34:41.4511806Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:34:41.4512386Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:34:41.4513001Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:34:41.4513679Z 	at org.gradle.initialization.VintageBuildModelController.scheduleRequestedTasks(VintageBuildModelController.java:76)
2026-12-10T10:34:41.4514519Z 	at org.gradle.internal.build.DefaultBuildLifecycleController$DefaultWorkGraphBuilder.addRequestedTasks(DefaultBuildLifecycleController.java:404)
2026-12-10T10:34:41.4515370Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$0(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:34:41.4516761Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$7(DefaultBuildLifecycleController.java:189)
2026-12-10T10:34:41.4517831Z 	at org.gradle.internal.build.DefaultBuildWorkPreparer.populateWorkGraph(DefaultBuildWorkPreparer.java:42)
2026-12-10T10:34:41.4519006Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.populateTaskGraph(BuildOperationFiringBuildWorkPreparer.java:106)
2026-12-10T10:34:41.4520141Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer$PopulateWorkGraph.run(BuildOperationFiringBuildWorkPreparer.java:92)
2026-12-10T10:34:41.4520900Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:34:41.4521563Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:34:41.4522218Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:34:41.4522872Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:34:41.4523546Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:34:41.4524458Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:34:41.4525255Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:34:41.4526398Z 	at org.gradle.internal.build.BuildOperationFiringBuildWorkPreparer.populateWorkGraph(BuildOperationFiringBuildWorkPreparer.java:67)
2026-12-10T10:34:41.4527261Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.lambda$populateWorkGraph$8(DefaultBuildLifecycleController.java:189)
2026-12-10T10:34:41.4527996Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$1(StateTransitionController.java:99)
2026-12-10T10:34:41.4528626Z 	at org.gradle.internal.model.StateTransitionController.lambda$inState$2(StateTransitionController.java:114)
2026-12-10T10:34:41.4529210Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:34:41.4529804Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:110)
2026-12-10T10:34:41.4530415Z 	at org.gradle.internal.model.StateTransitionController.inState(StateTransitionController.java:98)
2026-12-10T10:34:41.4531105Z 	at org.gradle.internal.build.DefaultBuildLifecycleController.populateWorkGraph(DefaultBuildLifecycleController.java:189)
2026-12-10T10:34:41.4531927Z 	at org.gradle.internal.build.DefaultBuildWorkGraphController$DefaultBuildWorkGraph.populateWorkGraph(DefaultBuildWorkGraphController.java:169)
2026-12-10T10:34:41.4532730Z 	at org.gradle.composite.internal.DefaultBuildController.populateWorkGraph(DefaultBuildController.java:76)
2026-12-10T10:34:41.4533526Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraphBuilder.withWorkGraph(DefaultIncludedBuildTaskGraph.java:153)
2026-12-10T10:34:41.4534397Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.lambda$scheduleRequestedTasks$1(DefaultBuildTreeWorkPreparer.java:41)
2026-12-10T10:34:41.4535210Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph$1.run(DefaultIncludedBuildTaskGraph.java:209)
2026-12-10T10:34:41.4536183Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T10:34:41.4537201Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T10:34:41.4538243Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:34:41.4539228Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:34:41.4540258Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:34:41.4541321Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:34:41.4542408Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T10:34:41.4543613Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph$DefaultBuildTreeWorkGraph.scheduleWork(DefaultIncludedBuildTaskGraph.java:204)
2026-12-10T10:34:41.4545036Z 	at org.gradle.internal.buildtree.DefaultBuildTreeWorkPreparer.scheduleRequestedTasks(DefaultBuildTreeWorkPreparer.java:37)
2026-12-10T10:34:41.4547291Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:36)
2026-12-10T10:34:41.4548747Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController$scheduleAndRunRequestedTasks$1.apply(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:34:41.4550119Z 	at org.gradle.composite.internal.DefaultIncludedBuildTaskGraph.withNewWorkGraph(DefaultIncludedBuildTaskGraph.java:112)
2026-12-10T10:34:41.4551536Z 	at org.gradle.configurationcache.VintageBuildTreeWorkController.scheduleAndRunRequestedTasks(VintageBuildTreeWorkController.kt:35)
2026-12-10T10:34:41.4554570Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$scheduleAndRunTasks$1(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:34:41.4556176Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.lambda$runBuild$4(DefaultBuildTreeLifecycleController.java:120)
2026-12-10T10:34:41.4557113Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$6(StateTransitionController.java:169)
2026-12-10T10:34:41.4557790Z 	at org.gradle.internal.model.StateTransitionController.doTransition(StateTransitionController.java:266)
2026-12-10T10:34:41.4558455Z 	at org.gradle.internal.model.StateTransitionController.lambda$transition$7(StateTransitionController.java:169)
2026-12-10T10:34:41.4559053Z 	at org.gradle.internal.work.DefaultSynchronizer.withLock(DefaultSynchronizer.java:44)
2026-12-10T10:34:41.4559639Z 	at org.gradle.internal.model.StateTransitionController.transition(StateTransitionController.java:169)
2026-12-10T10:34:41.4560595Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.runBuild(DefaultBuildTreeLifecycleController.java:117)
2026-12-10T10:34:41.4561876Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:77)
2026-12-10T10:34:41.4563147Z 	at org.gradle.internal.buildtree.DefaultBuildTreeLifecycleController.scheduleAndRunTasks(DefaultBuildTreeLifecycleController.java:72)
2026-12-10T10:34:41.4564255Z 	at org.gradle.tooling.internal.provider.ExecuteBuildActionRunner.run(ExecuteBuildActionRunner.java:31)
2026-12-10T10:34:41.4565129Z 	at org.gradle.launcher.exec.ChainingBuildActionRunner.run(ChainingBuildActionRunner.java:35)
2026-12-10T10:34:41.4566193Z 	at org.gradle.internal.buildtree.ProblemReportingBuildActionRunner.run(ProblemReportingBuildActionRunner.java:49)
2026-12-10T10:34:41.4567258Z 	at org.gradle.launcher.exec.BuildOutcomeReportingBuildActionRunner.run(BuildOutcomeReportingBuildActionRunner.java:65)
2026-12-10T10:34:41.4568417Z 	at org.gradle.tooling.internal.provider.FileSystemWatchingBuildActionRunner.run(FileSystemWatchingBuildActionRunner.java:140)
2026-12-10T10:34:41.4569584Z 	at org.gradle.launcher.exec.BuildCompletionNotifyingBuildActionRunner.run(BuildCompletionNotifyingBuildActionRunner.java:41)
2026-12-10T10:34:41.4570754Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.lambda$execute$0(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:34:41.4571742Z 	at org.gradle.composite.internal.DefaultRootBuildState.run(DefaultRootBuildState.java:123)
2026-12-10T10:34:41.4572699Z 	at org.gradle.launcher.exec.RootBuildLifecycleBuildActionExecutor.execute(RootBuildLifecycleBuildActionExecutor.java:40)
2026-12-10T10:34:41.4573836Z 	at org.gradle.internal.buildtree.InitDeprecationLoggingActionExecutor.execute(InitDeprecationLoggingActionExecutor.java:66)
2026-12-10T10:34:41.4574763Z 	at org.gradle.internal.buildtree.InitProblems.execute(InitProblems.java:36)
2026-12-10T10:34:41.4575775Z 	at org.gradle.internal.buildtree.DefaultBuildTreeContext.execute(DefaultBuildTreeContext.java:40)
2026-12-10T10:34:41.4576902Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.lambda$execute$0(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:34:41.4578003Z 	at org.gradle.internal.buildtree.BuildTreeState.run(BuildTreeState.java:60)
2026-12-10T10:34:41.4578943Z 	at org.gradle.launcher.exec.BuildTreeLifecycleBuildActionExecutor.execute(BuildTreeLifecycleBuildActionExecutor.java:71)
2026-12-10T10:34:41.4580053Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:61)
2026-12-10T10:34:41.4581162Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor$3.call(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:34:41.4582325Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T10:34:41.4583771Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T10:34:41.4585182Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T10:34:41.4586324Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:34:41.4587292Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T10:34:41.4588279Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T10:34:41.4589248Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T10:34:41.4590320Z 	at org.gradle.launcher.exec.RunAsBuildOperationBuildActionExecutor.execute(RunAsBuildOperationBuildActionExecutor.java:57)
2026-12-10T10:34:41.4591452Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.lambda$execute$0(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:34:41.4592524Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T10:34:41.4593467Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T10:34:41.4594504Z 	at org.gradle.launcher.exec.RunAsWorkerThreadBuildActionExecutor.execute(RunAsWorkerThreadBuildActionExecutor.java:36)
2026-12-10T10:34:41.4596016Z 	at org.gradle.tooling.internal.provider.continuous.ContinuousBuildActionExecutor.execute(ContinuousBuildActionExecutor.java:110)
2026-12-10T10:34:41.4597185Z 	at org.gradle.tooling.internal.provider.SubscribableBuildActionExecutor.execute(SubscribableBuildActionExecutor.java:64)
2026-12-10T10:34:41.4598203Z 	at org.gradle.internal.session.DefaultBuildSessionContext.execute(DefaultBuildSessionContext.java:46)
2026-12-10T10:34:41.4599354Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:92)
2026-12-10T10:34:41.4600722Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter$ActionImpl.apply(BuildSessionLifecycleBuildActionExecuter.java:80)
2026-12-10T10:34:41.4601763Z 	at org.gradle.internal.session.BuildSessionState.run(BuildSessionState.java:71)
2026-12-10T10:34:41.4602772Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:62)
2026-12-10T10:34:41.4604089Z 	at org.gradle.tooling.internal.provider.BuildSessionLifecycleBuildActionExecuter.execute(BuildSessionLifecycleBuildActionExecuter.java:41)
2026-12-10T10:34:41.4605362Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:64)
2026-12-10T10:34:41.4606721Z 	at org.gradle.tooling.internal.provider.StartParamsValidatingActionExecuter.execute(StartParamsValidatingActionExecuter.java:32)
2026-12-10T10:34:41.4608044Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:51)
2026-12-10T10:34:41.4609373Z 	at org.gradle.tooling.internal.provider.SessionFailureReportingActionExecuter.execute(SessionFailureReportingActionExecuter.java:39)
2026-12-10T10:34:41.4610548Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:47)
2026-12-10T10:34:41.4611721Z 	at org.gradle.tooling.internal.provider.SetupLoggingActionExecuter.execute(SetupLoggingActionExecuter.java:31)
2026-12-10T10:34:41.4612734Z 	at org.gradle.launcher.daemon.server.exec.ExecuteBuild.doBuild(ExecuteBuild.java:65)
2026-12-10T10:34:41.4613523Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:34:41.4614430Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4615729Z 	at org.gradle.launcher.daemon.server.exec.WatchForDisconnection.execute(WatchForDisconnection.java:39)
2026-12-10T10:34:41.4616892Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4617830Z 	at org.gradle.launcher.daemon.server.exec.ResetDeprecationLogger.execute(ResetDeprecationLogger.java:29)
2026-12-10T10:34:41.4618755Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4619780Z 	at org.gradle.launcher.daemon.server.exec.RequestStopIfSingleUsedDaemon.execute(RequestStopIfSingleUsedDaemon.java:35)
2026-12-10T10:34:41.4620812Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4621730Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.lambda$execute$0(ForwardClientInput.java:39)
2026-12-10T10:34:41.4622724Z 	at org.gradle.launcher.daemon.server.clientinput.ClientInputForwarder.forwardInput(ClientInputForwarder.java:88)
2026-12-10T10:34:41.4623680Z 	at org.gradle.launcher.daemon.server.exec.ForwardClientInput.execute(ForwardClientInput.java:36)
2026-12-10T10:34:41.4624583Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4625469Z 	at org.gradle.launcher.daemon.server.exec.LogAndCheckHealth.execute(LogAndCheckHealth.java:64)
2026-12-10T10:34:41.4626532Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4627375Z 	at org.gradle.launcher.daemon.server.exec.LogToClient.doBuild(LogToClient.java:63)
2026-12-10T10:34:41.4628133Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:34:41.4628996Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4629959Z 	at org.gradle.launcher.daemon.server.exec.EstablishBuildEnvironment.doBuild(EstablishBuildEnvironment.java:84)
2026-12-10T10:34:41.4630866Z 	at org.gradle.launcher.daemon.server.exec.BuildCommandOnly.execute(BuildCommandOnly.java:37)
2026-12-10T10:34:41.4631737Z 	at org.gradle.launcher.daemon.server.api.DaemonCommandExecution.proceed(DaemonCommandExecution.java:104)
2026-12-10T10:34:41.4632702Z 	at org.gradle.launcher.daemon.server.exec.StartBuildOrRespondWithBusy$1.run(StartBuildOrRespondWithBusy.java:52)
2026-12-10T10:34:41.4633633Z 	at org.gradle.launcher.daemon.server.DaemonStateCoordinator$1.run(DaemonStateCoordinator.java:297)
2026-12-10T10:34:41.4634508Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T10:34:41.4635366Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T10:34:41.4636801Z Caused by: org.gradle.api.internal.artifacts.ivyservice.DefaultLenientConfiguration$ArtifactResolveException: Could not resolve all dependencies for configuration ':core:actions:debugCompileClasspath'.
2026-12-10T10:34:41.4638389Z 	at org.gradle.api.internal.artifacts.ResolveExceptionContextualizer.mapFailure(ResolveExceptionContextualizer.java:81)
2026-12-10T10:34:41.4639482Z 	at org.gradle.api.internal.artifacts.ResolveExceptionContextualizer.mapFailures(ResolveExceptionContextualizer.java:60)
2026-12-10T10:34:41.4640641Z 	at org.gradle.api.internal.artifacts.configurations.DefaultConfiguration$DefaultResolutionHost.mapFailure(DefaultConfiguration.java:2109)
2026-12-10T10:34:41.4641916Z 	at org.gradle.api.internal.artifacts.configurations.ResolutionBackedFileCollection.visitDependencies(ResolutionBackedFileCollection.java:61)
2026-12-10T10:34:41.4643311Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext$TaskGraphImpl.getNodeValues(CachingTaskDependencyResolveContext.java:108)
2026-12-10T10:34:41.4644521Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker$GraphWithEmptyEdges.getNodeValues(CachingDirectedGraphWalker.java:213)
2026-12-10T10:34:41.4648951Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.doSearch(CachingDirectedGraphWalker.java:121)
2026-12-10T10:34:41.4649907Z 	at org.gradle.internal.graph.CachingDirectedGraphWalker.findValues(CachingDirectedGraphWalker.java:73)
2026-12-10T10:34:41.4650995Z 	at org.gradle.api.internal.tasks.CachingTaskDependencyResolveContext.getDependencies(CachingTaskDependencyResolveContext.java:67)
2026-12-10T10:34:41.4651768Z 	... 139 more
2026-12-10T10:34:41.4652475Z Caused by: org.gradle.internal.resolve.ModuleVersionNotFoundException: Could not find io.github.Rosemoe.sora-editor:editor:0.23.4-ce8de8e-SNAPSHOT.
2026-12-10T10:34:41.4653268Z Required by:
2026-12-10T10:34:41.4653570Z     project :core:actions
2026-12-10T10:34:41.4653917Z     project :core:actions > project :core:common
2026-12-10T10:34:41.4654191Z 
2026-12-10T10:34:41.4654196Z 
2026-12-10T10:34:41.4654325Z BUILD FAILED in 1m 58s
2026-12-10T10:34:41.4654847Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T10:34:41.4655262Z 
2026-12-10T10:34:41.4657277Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T10:34:41.4657880Z 
2026-12-10T10:34:41.4658513Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T10:34:41.4659286Z 24 actionable tasks: 24 executed
2026-12-10T10:34:41.9182146Z ##[error]Process completed with exit code 1.
2026-12-10T10:34:41.9374451Z Post job cleanup.
2026-12-10T10:34:42.1347900Z In post-action step
2026-12-10T10:34:42.1358145Z ##[group]Stopping Gradle daemons
2026-12-10T10:34:42.1358960Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T10:34:42.1372975Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T10:34:42.9501326Z Stopping Daemon(s)
2026-12-10T10:34:42.9691149Z 1 Daemon stopped
2026-12-10T10:34:42.9850556Z ##[endgroup]
2026-12-10T10:34:42.9879855Z ##[group]Provision Gradle >= 8.11
2026-12-10T10:34:46.1828578Z Gradle version 9.9.3 is available at /usr/bin/gradle and >= 8.11. Not installing.
2026-12-10T10:34:46.1829623Z ##[endgroup]
2026-12-10T10:34:46.1832358Z ##[group]Executing Gradle to clean up caches
2026-12-10T10:34:46.1832814Z Cleaning up caches last used before 1796898758325
2026-12-10T10:34:46.1836194Z [command]/usr/bin/gradle -g /home/runner/.gradle -I init.gradle --info --no-daemon --no-scan --build-cache -DGITHUB_DEPENDENCY_GRAPH_ENABLED=false -DGRADLE_ACTIONS_SKIP_BUILD_RESULT_CAPTURE=true noop
2026-12-10T10:34:46.5546414Z Initialized native services in: /home/runner/.gradle/native
2026-12-10T10:34:46.5576831Z Initialized jansi services in: /home/runner/.gradle/native
2026-12-10T10:34:46.6875860Z The current JVM process isn't compatible with build requirement. The maximum heap size is insufficient.
2026-12-10T10:34:46.6876528Z 
2026-12-10T10:34:46.8871649Z To honour the JVM settings for this build a single-use Daemon process will be forked. For more on this, please refer to https://docs.gradle.org/9.9.3/userguide/gradle_daemon.html#sec:disabling_the_daemon in the Gradle documentation.
2026-12-10T10:34:46.9879134Z Starting process 'Gradle build daemon'. Working directory: /home/runner/.gradle/daemon/9.9.3 Command: /usr/lib/jvm/temurin-17-jdk-amd64/bin/java --add-opens=java.base/java.lang=ALL-UNNAMED --add-opens=java.base/java.lang.invoke=ALL-UNNAMED --add-opens=java.base/java.util=ALL-UNNAMED --add-opens=java.prefs/java.util.prefs=ALL-UNNAMED --add-exports=jdk.compiler/com.sun.tools.javac.api=ALL-UNNAMED --add-exports=jdk.compiler/com.sun.tools.javac.util=ALL-UNNAMED --add-opens=java.base/java.nio.charset=ALL-UNNAMED --add-opens=java.base/java.net=ALL-UNNAMED --add-opens=java.base/java.util.concurrent=ALL-UNNAMED --add-opens=java.base/java.util.concurrent.atomic=ALL-UNNAMED --add-opens=java.xml/javax.xml.namespace=ALL-UNNAMED --add-opens=java.base/java.time=ALL-UNNAMED -XX:MaxMetaspaceSize=384m -XX:+HeapDumpOnOutOfMemoryError -Xms256m -Xmx512m -Dfile.encoding=UTF-8 -Duser.country -Duser.language=en -Duser.variant -cp /usr/share/gradle-9.9.3/lib/gradle-daemon-main-9.9.3.jar -javaagent:/usr/share/gradle-9.9.3/lib/agents/gradle-instrumentation-agent-9.9.3.jar org.gradle.launcher.daemon.bootstrap.GradleDaemon 9.9.3
2026-12-10T10:34:46.9883857Z Successfully started process 'Gradle build daemon'
2026-12-10T10:34:49.9866933Z An attempt to start the daemon took 3.065 secs.
2026-12-10T10:34:50.0867061Z The client will now receive all logging from the daemon (pid: 2765). The daemon log file: /home/runner/.gradle/daemon/9.9.3/daemon-2765.out.log
2026-12-10T10:34:50.0867912Z Daemon will be stopped at the end of the build 
2026-12-10T10:34:51.0867147Z Using 4 worker leases.
2026-12-10T10:34:51.4869725Z Operational build model parameters: {cachingModelBuilding=false, configurationCache=false, configurationCacheDisabledReason=null, configurationCacheParallelLoad=false, configurationCacheParallelStore=false, configureOnDemand=false, invalidateCoupledProjects=false, isolatedProjects=false, isolatedProjectsDiagnostics=false, isolatedProjectsDangerouslyIgnoreProblems=false, modelAsProjectDependency=false, modelBuilding=false, parallelModelBuilding=false, parallelProjectConfiguration=false, parallelProjectExecution=false, vintage=true}
2026-12-10T10:34:52.2868248Z Received JVM installation metadata from '/usr/lib/jvm/temurin-17-jdk-amd64': {JAVA_HOME=/usr/lib/jvm/temurin-17-jdk-amd64, JAVA_VERSION=17.0.21.1, JAVA_VENDOR=Eclipse Adoptium, RUNTIME_NAME=OpenJDK Runtime Environment, RUNTIME_VERSION=17.0.21.1+2, VM_NAME=OpenJDK 64-Bit Server VM, VM_VERSION=17.0.21.1+2, VM_VENDOR=Eclipse Adoptium, OS_ARCH=amd64}
2026-12-10T10:34:52.6877145Z Watching the file system is configured to be enabled if available
2026-12-10T10:34:52.6902704Z Now considering [/home/runner/work/_temp/dummy-cleanup-project] as hierarchies to watch
2026-12-10T10:34:52.6903694Z File system watching is active
2026-12-10T10:34:53.2866964Z Caching disabled for Groovy DSL script compilation (cp_init) because:
2026-12-10T10:34:53.2867499Z   Build cache is disabled
2026-12-10T10:34:53.2867743Z   Not worth caching.
2026-12-10T10:34:53.3866624Z Compiling initialization script '/home/runner/work/_temp/dummy-cleanup-project/init.gradle' using SubsetScriptTransformer.
2026-12-10T10:34:54.6866837Z Caching disabled for Groovy DSL script compilation (init) because:
2026-12-10T10:34:54.6867356Z   Build cache is disabled
2026-12-10T10:34:54.6867631Z   Not worth caching.
2026-12-10T10:34:54.6868109Z Compiling initialization script '/home/runner/work/_temp/dummy-cleanup-project/init.gradle' using BuildScriptTransformer.
2026-12-10T10:34:55.6871875Z Caching disabled for Groovy DSL script compilation (cp_init) because:
2026-12-10T10:34:55.6872840Z   Build cache is disabled
2026-12-10T10:34:55.6873520Z   Not worth caching.
2026-12-10T10:34:55.6874624Z Compiling initialization script '/home/runner/.gradle/init.d/gradle-actions.build-result-capture.init.gradle' using SubsetScriptTransformer.
2026-12-10T10:34:56.3877266Z Caching disabled for Groovy DSL script compilation (init) because:
2026-12-10T10:34:56.3885521Z   Build cache is disabled
2026-12-10T10:34:56.3886356Z   Not worth caching.
2026-12-10T10:34:56.3887402Z Compiling initialization script '/home/runner/.gradle/init.d/gradle-actions.build-result-capture.init.gradle' using BuildScriptTransformer.
2026-12-10T10:34:56.6876287Z gradle/actions: Not capturing build results
2026-12-10T10:34:56.7876006Z Caching disabled for Groovy DSL script compilation (cp_init) because:
2026-12-10T10:34:56.7879658Z   Build cache is disabled
2026-12-10T10:34:56.7880316Z   Not worth caching.
2026-12-10T10:34:56.7881349Z Compiling initialization script '/home/runner/.gradle/init.d/gradle-actions.github-dependency-graph.init.gradle' using SubsetScriptTransformer.
2026-12-10T10:34:56.7882604Z Caching disabled for Groovy DSL script compilation (init) because:
2026-12-10T10:34:56.7883655Z   Build cache is disabled
2026-12-10T10:34:56.7884164Z   Not worth caching.
2026-12-10T10:34:56.7885184Z Compiling initialization script '/home/runner/.gradle/init.d/gradle-actions.github-dependency-graph.init.gradle' using BuildScriptTransformer.
2026-12-10T10:34:56.8872094Z Caching disabled for Groovy DSL script compilation (cp_init) because:
2026-12-10T10:34:56.8896542Z   Build cache is disabled
2026-12-10T10:34:56.8926393Z   Not worth caching.
2026-12-10T10:34:56.8927336Z Compiling initialization script '/home/runner/.gradle/init.d/gradle-actions.inject-develocity.init.gradle' using SubsetScriptTransformer.
2026-12-10T10:34:57.5874420Z Caching disabled for Groovy DSL script compilation (init) because:
2026-12-10T10:34:57.5875203Z   Build cache is disabled
2026-12-10T10:34:57.5875930Z   Not worth caching.
2026-12-10T10:34:57.5876936Z Compiling initialization script '/home/runner/.gradle/init.d/gradle-actions.inject-develocity.init.gradle' using BuildScriptTransformer.
2026-12-10T10:34:57.7868821Z Caching disabled for Groovy DSL script compilation (cp_init) because:
2026-12-10T10:34:57.7897408Z   Build cache is disabled
2026-12-10T10:34:57.7926706Z   Not worth caching.
2026-12-10T10:34:57.7947968Z Compiling initialization script '/home/runner/.gradle/init.d/phoneide-ci-signing.gradle' using SubsetScriptTransformer.
2026-12-10T10:34:57.7966906Z Caching disabled for Groovy DSL script compilation (init) because:
2026-12-10T10:34:57.7967609Z   Build cache is disabled
2026-12-10T10:34:57.7971281Z   Not worth caching.
2026-12-10T10:34:57.7972662Z Compiling initialization script '/home/runner/.gradle/init.d/phoneide-ci-signing.gradle' using BuildScriptTransformer.
2026-12-10T10:34:57.8899831Z Starting Build
2026-12-10T10:34:57.8966951Z Caching disabled for Groovy DSL script compilation (cp_settings) because:
2026-12-10T10:34:57.8976665Z   Build cache is disabled
2026-12-10T10:34:57.8977365Z   Not worth caching.
2026-12-10T10:34:57.8986499Z Compiling settings file '/home/runner/work/_temp/dummy-cleanup-project/settings.gradle' using SubsetScriptTransformer.
2026-12-10T10:34:57.8987571Z Caching disabled for Groovy DSL script compilation (settings) because:
2026-12-10T10:34:57.8988246Z   Build cache is disabled
2026-12-10T10:34:57.8988651Z   Not worth caching.
2026-12-10T10:34:57.8989439Z Compiling settings file '/home/runner/work/_temp/dummy-cleanup-project/settings.gradle' using BuildScriptTransformer.
2026-12-10T10:34:57.9868830Z Settings evaluated using settings file '/home/runner/work/_temp/dummy-cleanup-project/settings.gradle'.
2026-12-10T10:34:57.9870840Z Using local directory build cache for the root build (location = /home/runner/.gradle/caches/build-cache-1, remove unused entries = older than 2026-12-10 10:32:38 UTC).
2026-12-10T10:34:58.0877170Z Projects loaded. Root project using build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle'.
2026-12-10T10:34:58.0883690Z Included projects: [root project 'dummy-cleanup-project']
2026-12-10T10:34:58.4876343Z 
2026-12-10T10:34:58.4896869Z > Configure project :
2026-12-10T10:34:58.4907127Z Evaluating root project 'dummy-cleanup-project' using build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle'.
2026-12-10T10:34:58.4912565Z Caching disabled for Groovy DSL script compilation (cp_proj) because:
2026-12-10T10:34:58.4913384Z   Not worth caching.
2026-12-10T10:34:58.4914322Z Compiling build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle' using SubsetScriptTransformer.
2026-12-10T10:34:58.4915580Z Caching disabled for Groovy DSL script compilation (proj) because:
2026-12-10T10:34:58.4916417Z   Not worth caching.
2026-12-10T10:34:58.4917230Z Compiling build file '/home/runner/work/_temp/dummy-cleanup-project/build.gradle' using BuildScriptTransformer.
2026-12-10T10:34:58.4918168Z All projects evaluated.
2026-12-10T10:34:58.4918697Z Task name matched 'noop'
2026-12-10T10:34:58.4919244Z Selected primary task 'noop' from project :
2026-12-10T10:34:58.4919830Z Tasks to be executed: [task ':noop']
2026-12-10T10:34:58.4920881Z Tasks that were excluded: []
2026-12-10T10:34:58.5877451Z Resolve mutations for :noop (Thread[Execution worker,5,main]) started.
2026-12-10T10:34:58.5878381Z :noop (Thread[Execution worker,5,main]) started.
2026-12-10T10:34:58.5878964Z 
2026-12-10T10:34:58.5879305Z > Task :noop UP-TO-DATE
2026-12-10T10:34:58.5879954Z Skipping task ':noop' as it has no actions.
2026-12-10T10:34:58.6869402Z 
2026-12-10T10:34:58.6883624Z BUILD SUCCESSFUL in 12s
2026-12-10T10:34:58.6939272Z Consider enabling configuration cache to speed up this build: https://docs.gradle.org/9.9.3/userguide/configuration_cache_enabling.html
2026-12-10T10:34:58.6977738Z jars (/home/runner/.gradle/caches/jars-9) cleanup deleted 0 files/directories.
2026-12-10T10:34:58.6997006Z jars (/home/runner/.gradle/caches/jars-9) removing files not accessed on or after Thu Dec 10 10:32:38 UTC 2026.
2026-12-10T10:34:58.6997892Z jars (/home/runner/.gradle/caches/jars-9) cleanup deleted 0 files/directories.
2026-12-10T10:34:58.6998583Z jars (/home/runner/.gradle/caches/jars-9) cleaned up in 0.008 secs.
2026-12-10T10:34:58.7016665Z artifact cache (/home/runner/.gradle/caches/modules-2) cleanup deleted 0 files/directories.
2026-12-10T10:34:58.7017992Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:34:58.7020008Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] removing files not accessed on or after Thu Dec 10 10:32:38 UTC 2026.
2026-12-10T10:34:58.7021533Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/resources-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:34:58.7024703Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] cleanup deleted 0 files/directories.
2026-12-10T10:34:58.7027405Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] removing files not accessed on or after Thu Dec 10 10:32:38 UTC 2026.
2026-12-10T10:34:58.9367780Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/files-2.1] cleanup deleted 394 files/directories.
2026-12-10T10:34:58.9386137Z artifact cache (/home/runner/.gradle/caches/modules-2) [subdir: /home/runner/.gradle/caches/modules-2/metadata-2.107] cleanup deleted 0 files/directories.
2026-12-10T10:34:58.9390133Z artifact cache (/home/runner/.gradle/caches/modules-2) cleanup deleted 0 files/directories.
2026-12-10T10:34:58.9392551Z artifact cache (/home/runner/.gradle/caches/modules-2) cleaned up in 0.253 secs.
2026-12-10T10:34:59.0311562Z ##[endgroup]
2026-12-10T10:34:59.0311982Z ##[group]Caching Gradle state
2026-12-10T10:34:59.3482340Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:34:59.4616794Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:34:59.4739331Z Sent 128155 of 128155 (100.0%), 3.2 MBs/sec
2026-12-10T10:34:59.5193580Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:34:59.5989162Z Saved cache entry with key gradle-instrumented-jars-v1-b916ac64e3111fe504357f81794c9283 from /home/runner/.gradle/caches/jars-*/*/ in 266ms
2026-12-10T10:34:59.6306032Z Sent 202392 of 202392 (100.0%), 2.3 MBs/sec
2026-12-10T10:34:59.7179370Z Saved cache entry with key gradle-groovy-dsl-v1-f7d670fe775267f4057ac100b88a9234 from /home/runner/.gradle/caches/*/groovy-dsl/*/ in 299ms
2026-12-10T10:34:59.7902443Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:35:00.5045529Z Sent 1970995 of 1970995 (100.0%), 15.8 MBs/sec
2026-12-10T10:35:00.6157850Z Saved cache entry with key gradle-kotlin-dsl-v1-4233950c7eaca64b89556fca2ec6d4e1 from /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 1212ms
2026-12-10T10:35:02.8738609Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:35:03.8447549Z Sent 13848142 of 282283598 (4.9%), 13.2 MBs/sec
2026-12-10T10:35:04.3207652Z Sent 282283598 of 282283598 (100.0%), 182.5 MBs/sec
2026-12-10T10:35:04.4338691Z Saved cache entry with key gradle-dependencies-v1-82894570ed0eea3c8d8633444decf801 from /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 5116ms
2026-12-10T10:35:05.7346108Z Sent 33742263 of 167959991 (20.1%), 32.2 MBs/sec
2026-12-10T10:35:06.1835055Z Sent 167959991 of 167959991 (100.0%), 110.5 MBs/sec
2026-12-10T10:35:06.2703988Z Saved cache entry with key gradle-transforms-v1-e0c529a31e2b5a9d6c787f99b7a26b57 from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 6150ms
2026-12-10T10:35:07.5276112Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T10:35:08.0784986Z Sent 9464095 of 9464095 (100.0%), 35.5 MBs/sec
2026-12-10T10:35:08.1734072Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-00b815deb52f4ed3b45feb619016936c6cce9244 from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 658ms
2026-12-10T10:35:08.1735910Z ##[endgroup]
2026-12-10T10:35:08.1741222Z Generating Job Summary
2026-12-10T10:35:08.1752449Z Completed post-action step
2026-12-10T10:35:08.1990589Z Post job cleanup.
2026-12-10T10:35:08.3154895Z (node:2873) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T10:35:08.3155811Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T10:35:08.3303255Z Post job cleanup.
2026-12-10T10:35:08.4196314Z [command]/usr/bin/git version
2026-12-10T10:35:08.4244981Z git version 2.56.1
2026-12-10T10:35:08.4280236Z Temporarily overriding HOME='/home/runner/work/_temp/9a3634ca-b7c9-446e-a3e6-16832826ff89' before making global git config changes
2026-12-10T10:35:08.4281470Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T10:35:08.4285589Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T10:35:08.4338158Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T10:35:08.4381912Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T10:35:08.4733794Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T10:35:08.4766704Z http.https://github.com/.extraheader
2026-12-10T10:35:08.4779033Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T10:35:08.4817172Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T10:35:08.5118848Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T10:35:08.5156810Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T10:35:08.5603784Z Cleaning up orphan processes
2026-12-10T10:35:08.5944755Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
