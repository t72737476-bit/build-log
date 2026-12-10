2026-12-10T11:23:03.4497335Z Current runner version: '2.338.2'
2026-12-10T11:23:03.4522438Z ##[group]Runner Image Provisioner
2026-12-10T11:23:03.4523317Z Hosted Compute Agent
2026-12-10T11:23:03.4523937Z Version: 20261111.635
2026-12-10T11:23:03.4524611Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-10T11:23:03.4525319Z Build Date: 2026-11-11T01:49:01Z
2026-12-10T11:23:03.4526232Z Worker ID: {af5340e0-c82d-47f3-80fa-0e078ac077f3}
2026-12-10T11:23:03.4526939Z Region: southcentralus
2026-12-10T11:23:03.4527981Z Cloud: Azure
2026-12-10T11:23:03.4528588Z ##[endgroup]
2026-12-10T11:23:03.4530268Z ##[group]Operating System
2026-12-10T11:23:03.4530923Z Ubuntu
2026-12-10T11:23:03.4531430Z 26.04.1
2026-12-10T11:23:03.4531917Z LTS
2026-12-10T11:23:03.4532482Z ##[endgroup]
2026-12-10T11:23:03.4533013Z ##[group]Runner Image
2026-12-10T11:23:03.4533708Z Image: ubuntu-26.04
2026-12-10T11:23:03.4534318Z Version: 20261129.15.1
2026-12-10T11:23:03.4535725Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T11:23:03.4537248Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-10T11:23:03.4538179Z ##[endgroup]
2026-12-10T11:23:03.4539293Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T11:23:03.4541741Z Contents: read
2026-12-10T11:23:03.4542316Z Metadata: read
2026-12-10T11:23:03.4542834Z ##[endgroup]
2026-12-10T11:23:03.4545050Z Secret source: Actions
2026-12-10T11:23:03.4546157Z Cache mode: write
2026-12-10T11:23:03.4547264Z Prepare workflow directory
2026-12-10T11:23:03.4877933Z Prepare all required actions
2026-12-10T11:23:03.4948811Z Getting action download info
2026-12-10T11:23:03.8864040Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T11:23:03.9752049Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T11:23:04.4870905Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T11:23:05.6769590Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T11:23:05.9201290Z Complete job name: android
2026-12-10T11:23:06.0220276Z ##[group]Run actions/checkout@v4
2026-12-10T11:23:06.0221590Z with:
2026-12-10T11:23:06.0222429Z   submodules: recursive
2026-12-10T11:23:06.0223508Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:23:06.0231751Z   token: ***
2026-12-10T11:23:06.0232640Z   ssh-strict: true
2026-12-10T11:23:06.0233520Z   ssh-user: git
2026-12-10T11:23:06.0234431Z   persist-credentials: true
2026-12-10T11:23:06.0235551Z   clean: true
2026-12-10T11:23:06.0236463Z   sparse-checkout-cone-mode: true
2026-12-10T11:23:06.0237562Z   fetch-depth: 1
2026-12-10T11:23:06.0238422Z   fetch-tags: false
2026-12-10T11:23:06.0239316Z   show-progress: true
2026-12-10T11:23:06.0240255Z   lfs: false
2026-12-10T11:23:06.0241105Z   set-safe-directory: true
2026-12-10T11:23:06.0242125Z   allow-unsafe-pr-checkout: false
2026-12-10T11:23:06.0243440Z ##[endgroup]
2026-12-10T11:23:06.3159041Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:23:06.3163342Z ##[group]Getting Git version info
2026-12-10T11:23:06.3165975Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:23:06.3169238Z [command]/usr/bin/git version
2026-12-10T11:23:06.3170819Z git version 2.56.1
2026-12-10T11:23:06.3193206Z ##[endgroup]
2026-12-10T11:23:06.3209383Z Temporarily overriding HOME='/home/runner/work/_temp/d78850c8-f35b-4e2e-96bb-ff9372750149' before making global git config changes
2026-12-10T11:23:06.3214289Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:23:06.3219505Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:23:06.3295007Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:23:06.3299006Z ##[group]Initializing the repository
2026-12-10T11:23:06.3306377Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:23:06.3418793Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T11:23:06.3420760Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T11:23:06.3422870Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T11:23:06.3424363Z hint: call:
2026-12-10T11:23:06.3425239Z hint:
2026-12-10T11:23:06.3426623Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T11:23:06.3427815Z hint:
2026-12-10T11:23:06.3428945Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T11:23:06.3430789Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T11:23:06.3432259Z hint:
2026-12-10T11:23:06.3433116Z hint: 	git branch -m <name>
2026-12-10T11:23:06.3434114Z hint:
2026-12-10T11:23:06.3435642Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T11:23:06.3449924Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T11:23:06.3459905Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:23:06.3542954Z ##[endgroup]
2026-12-10T11:23:06.3545534Z ##[group]Disabling automatic garbage collection
2026-12-10T11:23:06.3554003Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T11:23:06.3597646Z ##[endgroup]
2026-12-10T11:23:06.3599560Z ##[group]Setting up auth
2026-12-10T11:23:06.3606024Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:23:06.3659259Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:23:06.4158334Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:23:06.4231059Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:23:06.4434375Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:23:06.4469492Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:23:06.4704976Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T11:23:06.4748519Z ##[endgroup]
2026-12-10T11:23:06.4750823Z ##[group]Fetching the repository
2026-12-10T11:23:06.4759389Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +6c967a3e3f30c6751b30e735dab4e61c1ac152ee:refs/remotes/origin/dev
2026-12-10T11:23:07.8996337Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:23:07.8997159Z  * [new ref]         6c967a3e3f30c6751b30e735dab4e61c1ac152ee -> origin/dev
2026-12-10T11:23:07.9000392Z ##[endgroup]
2026-12-10T11:23:07.9001148Z ##[group]Determining the checkout info
2026-12-10T11:23:07.9003726Z ##[endgroup]
2026-12-10T11:23:07.9010336Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T11:23:07.9072316Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T11:23:07.9105158Z ##[group]Checking out the ref
2026-12-10T11:23:07.9110142Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T11:23:08.4223976Z Switched to a new branch 'dev'
2026-12-10T11:23:08.4522839Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T11:23:08.4546023Z ##[endgroup]
2026-12-10T11:23:08.4546641Z ##[group]Setting up auth for fetching submodules
2026-12-10T11:23:08.4547336Z [command]/usr/bin/git config --global http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T11:23:08.5221205Z [command]/usr/bin/git config --global --unset-all url.https://github.com/.insteadOf
2026-12-10T11:23:08.5253561Z [command]/usr/bin/git config --global --add url.https://github.com/.insteadOf git@github.com:
2026-12-10T11:23:08.5434379Z [command]/usr/bin/git config --global --add url.https://github.com/.insteadOf org-327914282@github.com:
2026-12-10T11:23:08.5830238Z ##[endgroup]
2026-12-10T11:23:08.5831035Z ##[group]Fetching submodules
2026-12-10T11:23:08.5834284Z [command]/usr/bin/git submodule sync --recursive
2026-12-10T11:23:08.6336035Z [command]/usr/bin/git -c protocol.version=2 submodule update --init --force --depth=1 --recursive
2026-12-10T11:23:08.7248962Z Submodule 'composite-builds/external/logback-android' (https://github.com/AndroidIDEOfficial/logback-android) registered for path 'composite-builds/external/logback-android'
2026-12-10T11:23:08.7282736Z Cloning into '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android'...
2026-12-10T11:23:09.6942693Z Submodule path 'composite-builds/external/logback-android': checked out 'd108db548b51a5c36694247cd31c3a8ff1cfca47'
2026-12-10T11:23:09.6980784Z [command]/usr/bin/git submodule foreach --recursive git config --local gc.auto 0
2026-12-10T11:23:09.7221993Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:23:09.7271377Z ##[endgroup]
2026-12-10T11:23:09.7271999Z ##[group]Persisting credentials for submodules
2026-12-10T11:23:09.7281109Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'url\.https\:\/\/github\.com\/\.insteadOf' && git config --local --unset-all 'url.https://github.com/.insteadOf' || :"
2026-12-10T11:23:09.7520793Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:23:09.7577894Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local 'http.https://github.com/.extraheader' 'AUTHORIZATION: basic ***' && git config --local --show-origin --name-only --get-regexp remote.origin.url"
2026-12-10T11:23:09.7807148Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:23:09.7849399Z file:/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config	remote.origin.url
2026-12-10T11:23:09.7891092Z [command]/usr/bin/git submodule foreach --recursive git config --local --add 'url.https://github.com/.insteadOf' 'git@github.com:'
2026-12-10T11:23:09.8121819Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:23:09.8176005Z [command]/usr/bin/git submodule foreach --recursive git config --local --add 'url.https://github.com/.insteadOf' 'org-327914282@github.com:'
2026-12-10T11:23:09.8408067Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:23:09.8463578Z ##[endgroup]
2026-12-10T11:23:09.8523915Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T11:23:09.8547321Z 6c967a3e3f30c6751b30e735dab4e61c1ac152ee
2026-12-10T11:23:09.8759658Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T11:23:09.8760379Z # A project created on the phone can carry the device's ARM64
2026-12-10T11:23:09.8760863Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T11:23:09.8761312Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T11:23:09.8761809Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T11:23:09.8762231Z if [ -f gradle.properties ]; then
2026-12-10T11:23:09.8762749Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T11:23:09.8763228Z fi
2026-12-10T11:23:09.8763473Z if [ -f local.properties ]; then
2026-12-10T11:23:09.8763916Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T11:23:09.8764312Z fi
2026-12-10T11:23:09.8790735Z shell: /usr/bin/bash -e {0}
2026-12-10T11:23:09.8791055Z ##[endgroup]
2026-12-10T11:23:09.8911377Z ##[group]Run # AGP's on-the-fly debug keystore generation fails here: an older
2026-12-10T11:23:09.8912088Z # AGP's on-the-fly debug keystore generation fails here: an older
2026-12-10T11:23:09.8912583Z # BouncyCastle pulled onto the build classpath (nyx plugin) breaks
2026-12-10T11:23:09.8913071Z # its certificate builder with NoSuchFieldError: xmss_SHAKE128_512ph.
2026-12-10T11:23:09.8913552Z # Pre-create the standard debug keystore so validateSigningDebug
2026-12-10T11:23:09.8913991Z # finds an existing one and skips generation entirely.
2026-12-10T11:23:09.8914345Z mkdir -p ~/.android
2026-12-10T11:23:09.8914645Z if [ ! -f ~/.android/debug.keystore ]; then
2026-12-10T11:23:09.8914983Z   keytool -genkeypair -v \
2026-12-10T11:23:09.8915504Z     -keystore ~/.android/debug.keystore \
2026-12-10T11:23:09.8916007Z     -storetype PKCS12 -storepass android -keypass android \
2026-12-10T11:23:09.8916526Z     -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 \
2026-12-10T11:23:09.8916963Z     -dname "CN=Android Debug,O=Android,C=US"
2026-12-10T11:23:09.8917265Z fi
2026-12-10T11:23:09.8937917Z shell: /usr/bin/bash -e {0}
2026-12-10T11:23:09.8938205Z ##[endgroup]
2026-12-10T11:23:10.6897378Z Generating 2048-bit RSA key pair and self-signed certificate (SHA384withRSA) with a validity of 10,000 days
2026-12-10T11:23:10.6966743Z 	for: CN=Android Debug, O=Android, C=US
2026-12-10T11:23:10.8086462Z [Storing /home/runner/.android/debug.keystore]
2026-12-10T11:23:10.9183547Z ##[group]Run actions/setup-java@v4
2026-12-10T11:23:10.9183885Z with:
2026-12-10T11:23:10.9184109Z   distribution: temurin
2026-12-10T11:23:10.9184355Z   java-version: 17
2026-12-10T11:23:10.9184582Z   java-package: jdk
2026-12-10T11:23:10.9184810Z   check-latest: false
2026-12-10T11:23:10.9185044Z   server-id: github
2026-12-10T11:23:10.9185284Z   server-username: GITHUB_ACTOR
2026-12-10T11:23:10.9185818Z   server-password: GITHUB_TOKEN
2026-12-10T11:23:10.9186105Z   overwrite-settings: true
2026-12-10T11:23:10.9186377Z   job-status: success
2026-12-10T11:23:10.9188691Z   token: ***
2026-12-10T11:23:10.9188951Z ##[endgroup]
2026-12-10T11:23:11.0969185Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T11:23:11.0980285Z ##[group]Installed distributions
2026-12-10T11:23:11.1012986Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T11:23:11.1013480Z Setting Java 17.0.21+2 as the default
2026-12-10T11:23:11.1022705Z (node:2637) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:23:11.1023402Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:23:11.1025924Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T11:23:11.1097262Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T11:23:11.1097899Z 
2026-12-10T11:23:11.1098162Z Java configuration:
2026-12-10T11:23:11.1098535Z   Distribution: temurin
2026-12-10T11:23:11.1098829Z   Version: 17.0.21+2
2026-12-10T11:23:11.1099297Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:11.1099627Z 
2026-12-10T11:23:11.1100038Z ##[endgroup]
2026-12-10T11:23:11.1118608Z Creating settings.xml with server-id: github
2026-12-10T11:23:11.1151476Z Writing to /home/runner/.m2/settings.xml
2026-12-10T11:23:11.1486753Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T11:23:11.1487233Z with:
2026-12-10T11:23:11.1487547Z   cache-disabled: false
2026-12-10T11:23:11.1487905Z   cache-read-only: false
2026-12-10T11:23:11.1488286Z   cache-write-only: false
2026-12-10T11:23:11.1488668Z   cache-overwrite-existing: false
2026-12-10T11:23:11.1489079Z   cache-cleanup: on-success
2026-12-10T11:23:11.1489520Z   gradle-home-cache-includes: caches
notifications

2026-12-10T11:23:11.1490025Z   add-job-summary: always
2026-12-10T11:23:11.1490418Z   add-job-summary-as-pr-comment: never
2026-12-10T11:23:11.1491050Z   dependency-graph: disabled
2026-12-10T11:23:11.1491533Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T11:23:11.1492090Z   dependency-graph-continue-on-failure: true
2026-12-10T11:23:11.1492550Z   build-scan-publish: false
2026-12-10T11:23:11.1492923Z   validate-wrappers: true
2026-12-10T11:23:11.1493295Z   allow-snapshot-wrappers: false
2026-12-10T11:23:11.1493768Z   gradle-home-cache-strict-match: false
2026-12-10T11:23:11.1494188Z   workflow-job-context: null
2026-12-10T11:23:11.1498095Z   github-token: ***
2026-12-10T11:23:11.1498348Z env:
2026-12-10T11:23:11.1498664Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:11.1499299Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:11.1499678Z ##[endgroup]
2026-12-10T11:23:11.6434596Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T11:23:11.6438658Z Preparing cache for cleanup.
2026-12-10T11:23:11.6443010Z ##[group]Restore Gradle state from cache
2026-12-10T11:23:11.8279813Z Cache hit for restore-key: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-99f6934fab9a5c444d4f1d8528c2ca0914d43b2e
2026-12-10T11:23:12.4567403Z Received 14064800 of 14064800 (100.0%), 28.2 MBs/sec
2026-12-10T11:23:12.4569005Z Cache Size: ~13 MB (14064800 B)
2026-12-10T11:23:12.4594633Z [command]/usr/bin/tar -xf /home/runner/work/_temp/bc39ad40-94df-4fef-a23e-b585b11ce81d/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:12.6176391Z Cache restored successfully
2026-12-10T11:23:12.6186176Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-6c967a3e3f30c6751b30e735dab4e61c1ac152ee to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 972ms
2026-12-10T11:23:12.7773789Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T11:23:12.7789515Z Cache hit for: gradle-dependencies-v1-b5ced112aefa3add75fae1a8667fbdb7
2026-12-10T11:23:12.7824891Z Cache hit for: gradle-transforms-v1-732c61a2548e01e33c4703d1578603a8
2026-12-10T11:23:12.7831465Z Cache hit for: gradle-kotlin-dsl-v1-0eb8e09a979b009dbab154a20918ff15
2026-12-10T11:23:12.7878517Z Cache hit for: gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516
2026-12-10T11:23:12.7946079Z Cache hit for: gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80
2026-12-10T11:23:12.8045958Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T11:23:13.2266823Z Received 127077 of 127077 (100.0%), 0.5 MBs/sec
2026-12-10T11:23:13.2267469Z Cache Size: ~0 MB (127077 B)
2026-12-10T11:23:13.2290767Z [command]/usr/bin/tar -xf /home/runner/work/_temp/35a277d2-0ba0-4283-b667-738a0f43fb9e/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:13.2331170Z Received 203973 of 203973 (100.0%), 0.7 MBs/sec
2026-12-10T11:23:13.2332138Z Cache Size: ~0 MB (203973 B)
2026-12-10T11:23:13.2377787Z [command]/usr/bin/tar -xf /home/runner/work/_temp/333f3b0f-5d81-453b-886a-4d3ea2facd30/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:13.2433479Z Cache restored successfully
2026-12-10T11:23:13.2438994Z Restored cache entry with key gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80 to /home/runner/.gradle/caches/jars-*/*/ in 624ms
2026-12-10T11:23:13.2552425Z Cache restored successfully
2026-12-10T11:23:13.2558874Z Restored cache entry with key gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 635ms
2026-12-10T11:23:13.5673706Z Received 40843695 of 40843695 (100.0%), 59.5 MBs/sec
2026-12-10T11:23:13.5676225Z Cache Size: ~39 MB (40843695 B)
2026-12-10T11:23:13.5720093Z Received 2038021 of 2038021 (100.0%), 3.1 MBs/sec
2026-12-10T11:23:13.5720797Z Cache Size: ~2 MB (2038021 B)
2026-12-10T11:23:13.6523438Z [command]/usr/bin/tar -xf /home/runner/work/_temp/0e80c1df-adab-4009-989a-5b825a5941d9/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:13.6718251Z [command]/usr/bin/tar -xf /home/runner/work/_temp/a92c0498-49cd-4852-b4b6-1d0f9402a6c7/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:13.9384727Z Received 71303168 of 264816905 (26.9%), 67.5 MBs/sec
2026-12-10T11:23:13.9447221Z Received 50331648 of 454332790 (11.1%), 47.9 MBs/sec
2026-12-10T11:23:13.9844956Z Received 46137344 of 137363988 (33.6%), 43.2 MBs/sec
2026-12-10T11:23:14.1803538Z Cache restored successfully
2026-12-10T11:23:14.2358859Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 1616ms
2026-12-10T11:23:14.2533191Z Cache restored successfully
2026-12-10T11:23:14.2682648Z Restored cache entry with key gradle-kotlin-dsl-v1-0eb8e09a979b009dbab154a20918ff15 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 1648ms
2026-12-10T11:23:14.8297478Z Received 137363988 of 137363988 (100.0%), 70.3 MBs/sec
2026-12-10T11:23:14.8327188Z Cache Size: ~131 MB (137363988 B)
2026-12-10T11:23:14.9069471Z [command]/usr/bin/tar -xf /home/runner/work/_temp/1e326ab2-3b31-41e3-824c-1988666cefb4/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:14.9519227Z Received 213909504 of 264816905 (80.8%), 100.9 MBs/sec
2026-12-10T11:23:14.9521816Z Received 197132288 of 454332790 (43.4%), 93.3 MBs/sec
2026-12-10T11:23:15.1479736Z Cache restored successfully
2026-12-10T11:23:15.1564800Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 2537ms
2026-12-10T11:23:15.2493370Z Received 264816905 of 264816905 (100.0%), 108.9 MBs/sec
2026-12-10T11:23:15.2494036Z Cache Size: ~253 MB (264816905 B)
2026-12-10T11:23:15.2904891Z [command]/usr/bin/tar -xf /home/runner/work/_temp/33ace5d9-dfa8-47b9-8942-9fc424372264/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:15.9907008Z Received 402653184 of 454332790 (88.6%), 125.9 MBs/sec
2026-12-10T11:23:16.2806773Z Received 454332790 of 454332790 (100.0%), 129.6 MBs/sec
2026-12-10T11:23:16.2813058Z Cache Size: ~433 MB (454332790 B)
2026-12-10T11:23:16.2977019Z [command]/usr/bin/tar -xf /home/runner/work/_temp/1fc6fa7e-c984-48c1-b0f2-710956905fc0/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:23:17.6693303Z Cache restored successfully
2026-12-10T11:23:17.6895083Z Restored cache entry with key gradle-dependencies-v1-b5ced112aefa3add75fae1a8667fbdb7 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 5069ms
2026-12-10T11:23:18.7424162Z Cache restored successfully
2026-12-10T11:23:18.8350813Z Restored cache entry with key gradle-transforms-v1-732c61a2548e01e33c4703d1578603a8 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 6214ms
2026-12-10T11:23:19.1190781Z ##[endgroup]
2026-12-10T11:23:19.2502261Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T11:23:19.2503213Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T11:23:19.2504264Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:23:19.2505100Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:23:19.2506110Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:23:19.2507028Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:23:19.2508240Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:23:19.2509296Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:23:19.2510168Z ##[endgroup]
2026-12-10T11:23:19.2961496Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T11:23:19.2962171Z # The release keystore is never committed. It is stored once as
2026-12-10T11:23:19.2962708Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T11:23:19.2963222Z # secrets keep the old debug-signing fallback so a project
2026-12-10T11:23:19.2963726Z # without a keystore can still produce an installable build.
2026-12-10T11:23:19.2964225Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T11:23:19.2964657Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T11:23:19.2965209Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T11:23:19.2966178Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T11:23:19.2966822Z     exit 1
2026-12-10T11:23:19.2967104Z   fi
2026-12-10T11:23:19.2967491Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T11:23:19.2967941Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T11:23:19.2968305Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T11:23:19.2968789Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T11:23:19.2969256Z       KEYSTORE_TYPE="JKS"
2026-12-10T11:23:19.2969578Z     else
2026-12-10T11:23:19.2969868Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T11:23:19.2970193Z     fi
2026-12-10T11:23:19.2970463Z   fi
2026-12-10T11:23:19.2970721Z   {
2026-12-10T11:23:19.2971041Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T11:23:19.2971494Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T11:23:19.2971931Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T11:23:19.2972337Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T11:23:19.2972761Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T11:23:19.2973133Z   } >> "$GITHUB_ENV"
2026-12-10T11:23:19.2973436Z else
2026-12-10T11:23:19.2974048Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T11:23:19.2974719Z fi
2026-12-10T11:23:19.2974970Z 
2026-12-10T11:23:19.2975308Z # Inject the signing config into every Android application
2026-12-10T11:23:19.2975948Z # module, including Flutter's nested android/app module,
2026-12-10T11:23:19.2976406Z # without editing the project's build.gradle.
2026-12-10T11:23:19.2976851Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T11:23:19.2977316Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T11:23:19.2977802Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T11:23:19.2978270Z allprojects { p ->
2026-12-10T11:23:19.2978598Z     p.afterEvaluate {
2026-12-10T11:23:19.2979433Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T11:23:19.2979939Z         def android = p.extensions.findByName('android')
2026-12-10T11:23:19.2980416Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T11:23:19.2980896Z         if (android == null || release == null) return
2026-12-10T11:23:19.2981494Z 
2026-12-10T11:23:19.2981839Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T11:23:19.2982331Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T11:23:19.2982838Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T11:23:19.2983420Z             if (signing == null) {
2026-12-10T11:23:19.2983857Z                 signing = android.signingConfigs.create('release')
2026-12-10T11:23:19.2984260Z             }
2026-12-10T11:23:19.2984636Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T11:23:19.2985136Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T11:23:19.2985853Z                 signing.storeType = storeType.trim()
2026-12-10T11:23:19.2986234Z             }
2026-12-10T11:23:19.2986611Z             signing.storeFile = new File(storePath)
2026-12-10T11:23:19.2987241Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T11:23:19.2987835Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T11:23:19.2988366Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T11:23:19.2988839Z             release.signingConfig = signing
2026-12-10T11:23:19.2989386Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T11:23:19.2989898Z         } else {
2026-12-10T11:23:19.2990300Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T11:23:19.2990743Z             if (debug != null) {
2026-12-10T11:23:19.2991129Z                 release.signingConfig = debug
2026-12-10T11:23:19.2991699Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T11:23:19.2992247Z             }
2026-12-10T11:23:19.2992527Z         }
2026-12-10T11:23:19.2992801Z     }
2026-12-10T11:23:19.2993064Z }
2026-12-10T11:23:19.2993317Z GRADLE
2026-12-10T11:23:19.3014941Z shell: /usr/bin/bash -e {0}
2026-12-10T11:23:19.3015324Z env:
2026-12-10T11:23:19.3016063Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:19.3016661Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:19.3017159Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:23:19.3017533Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:23:19.3017907Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:23:19.3018271Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:23:19.3018770Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:23:19.3019305Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:23:19.3019697Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:23:19.3020034Z   KEYSTORE_BASE64: 
2026-12-10T11:23:19.3020317Z   KEYSTORE_PASSWORD: 
2026-12-10T11:23:19.3020598Z   KEY_ALIAS: 
2026-12-10T11:23:19.3020859Z   KEY_PASSWORD: 
2026-12-10T11:23:19.3021128Z   KEYSTORE_TYPE: 
2026-12-10T11:23:19.3021408Z ##[endgroup]
2026-12-10T11:23:19.4782926Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T11:23:19.6858880Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:23:19.6859750Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:23:19.6860668Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T11:23:19.6861386Z   exit 1
2026-12-10T11:23:19.6861822Z fi
2026-12-10T11:23:19.6884543Z shell: /usr/bin/bash -e {0}
2026-12-10T11:23:19.6885136Z env:
2026-12-10T11:23:19.6885784Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:19.6886517Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:19.6887124Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:23:19.6887679Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:23:19.6888166Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:23:19.6888821Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:23:19.6889444Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:23:19.6890286Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:23:19.6890888Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:23:19.6891343Z ##[endgroup]
2026-12-10T11:23:19.7154844Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T11:23:19.7155585Z chmod +x gradlew 2>/dev/null || true
2026-12-10T11:23:19.7156471Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T11:23:19.7178194Z shell: /usr/bin/bash -e {0}
2026-12-10T11:23:19.7178709Z env:
2026-12-10T11:23:19.7179620Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:19.7180323Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:23:19.7180964Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:23:19.7181502Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:23:19.7181971Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:23:19.7182539Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:23:19.7183174Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:23:19.7184002Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:23:19.7184532Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:23:19.7184991Z ##[endgroup]
2026-12-10T11:23:20.8114802Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T11:23:28.2119335Z Type-safe project accessors is an incubating feature.
2026-12-10T11:23:33.2131318Z Project version: v0.1.1-internal.1+branch.dev.commit.6c967a3.timestamp.20261210112329
2026-12-10T11:23:35.7137978Z 
2026-12-10T11:23:35.7139714Z > Configure project :build-logic:desugaring
2026-12-10T11:23:35.7141123Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:23:35.7142753Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:23:36.0132634Z 
2026-12-10T11:23:36.0142063Z > Configure project :build-logic:plugins
2026-12-10T11:23:36.0185069Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:23:36.0187456Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:23:36.9119115Z 
2026-12-10T11:23:36.9147303Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:23:37.3167265Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T11:23:37.3168833Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T11:23:37.3169873Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T11:23:37.4127579Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:23:37.4129339Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T11:23:38.0115025Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:23:38.1144388Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T11:23:38.1167077Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T11:23:38.1168375Z > Task :build-logic:desugaring:processResources
2026-12-10T11:23:38.1197030Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T11:23:38.1227041Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T11:23:38.2150154Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T11:23:38.2188115Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T11:23:38.2201402Z > Task :build-logic:plugins:processResources
2026-12-10T11:23:46.6157144Z > Task :build-logic:common:compileKotlin
2026-12-10T11:23:46.6187156Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T11:23:48.5129005Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T11:23:48.8140545Z > Task :build-logic:properties-parser:compileJava
2026-12-10T11:23:48.8167299Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T11:23:48.9123179Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T11:23:48.9137586Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T11:23:48.9139679Z > Task :build-logic:common:jar
2026-12-10T11:23:48.9140815Z > Task :build-logic:desugaring:classes
2026-12-10T11:23:48.9141643Z > Task :build-logic:desugaring:jar
2026-12-10T11:23:53.6110108Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T11:23:53.6124449Z > Task :build-logic:properties-parser:classes
2026-12-10T11:23:53.6125786Z > Task :build-logic:properties-parser:jar
2026-12-10T11:23:54.2126346Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T11:24:01.7110235Z > Task :build-logic:plugins:compileKotlin
2026-12-10T11:24:02.5112353Z > Task :build-logic:plugins:compileJava
2026-12-10T11:24:02.5115307Z > Task :build-logic:plugins:classes
2026-12-10T11:24:02.5116695Z > Task :build-logic:plugins:jar
2026-12-10T11:24:05.7108841Z 
2026-12-10T11:24:05.7109948Z > Configure project :core:actions
2026-12-10T11:24:05.7110709Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T11:24:05.9120151Z Simple version name is '0.1.1-internal' (from version v0.1.1-internal.1+branch.dev.commit.6c967a3.timestamp.20261210112329)
2026-12-10T11:24:05.9122493Z Version code is '11' (from version 0.1.1-internal).
2026-12-10T11:24:06.2119759Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:24:06.2121384Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:09.5111556Z 
2026-12-10T11:24:09.5115244Z > Configure project :build-deps:appintro
2026-12-10T11:24:09.5116755Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:24:09.5120588Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:09.7110007Z 
2026-12-10T11:24:09.7137676Z > Configure project :build-deps:google-java-format
2026-12-10T11:24:09.7138762Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:12.2108839Z 
2026-12-10T11:24:12.2111109Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/CoreConstants.java:224: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:24:12.2113026Z > Task :build-deps:logback-core:compileJava
2026-12-10T11:24:12.2114217Z     public static final int UNBOUND_HISTORY = UNBOUNDED_HISTORY;
2026-12-10T11:24:12.2115228Z                             ^
2026-12-10T11:24:12.2116964Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/OptionHelper.java:262: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:24:12.2137193Z     public static boolean isEmpty(String str) {
2026-12-10T11:24:12.2167848Z                           ^
2026-12-10T11:24:12.2197886Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/StatusPrinter.java:29: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:24:12.2199724Z public class StatusPrinter {
2026-12-10T11:24:12.2226524Z        ^
2026-12-10T11:24:12.2262215Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:48: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:12.2304549Z                     AccessController.checkPermission(new RuntimePermission("getClassLoader"));
2026-12-10T11:24:12.2308843Z                     ^
2026-12-10T11:24:12.2315105Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:12.2317744Z         HAS_GET_CLASS_LOADER_PERMISSION = AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:24:12.2319104Z                                           ^
2026-12-10T11:24:12.2321641Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:159: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:12.2323733Z             return AccessController.doPrivileged(new PrivilegedAction<ClassLoader>() {
2026-12-10T11:24:12.2324632Z                    ^
2026-12-10T11:24:12.2356025Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/ExecutorServiceUtil.java:70: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:24:12.2358321Z     static public ExecutorService newExecutorService() {
2026-12-10T11:24:12.2359132Z                                   ^
2026-12-10T11:24:12.2360979Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/pattern/PatternLayoutBase.java:108: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:24:12.2362980Z     protected void setContextForConverters(Converter<E> head) {
2026-12-10T11:24:12.2363888Z                    ^
2026-12-10T11:24:12.2365821Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/pattern/PatternLayoutEncoderBase.java:55: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:24:12.2368136Z     public void setOutputPatternAsPresentationHeader(boolean outputPatternAsHeader) {
2026-12-10T11:24:12.2369083Z                 ^
2026-12-10T11:24:12.2370800Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/status/OnPrintStreamStatusListenerBase.java uses or overrides a deprecated API.
2026-12-10T11:24:12.2372556Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:24:12.2374440Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/joran/sanity/SanityChecker.java uses unchecked or unsafe operations.
2026-12-10T11:24:12.2376618Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:24:12.2377320Z 9 warnings
2026-12-10T11:24:12.3166787Z 
2026-12-10T11:24:12.3187118Z > Task :build-deps:logback-core:processResources NO-SOURCE
2026-12-10T11:24:12.3216704Z > Task :build-deps:logback-core:classes
2026-12-10T11:24:12.4115096Z > Task :build-deps:logback-core:jar
2026-12-10T11:24:12.9108417Z 
2026-12-10T11:24:12.9145574Z > Configure project :core:app
2026-12-10T11:24:12.9148611Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:24:12.9163653Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:13.4107977Z 
2026-12-10T11:24:13.4113172Z > Configure project :core:common
2026-12-10T11:24:13.4114750Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:13.5111034Z 
2026-12-10T11:24:13.5127540Z > Configure project :core:indexing-api
2026-12-10T11:24:13.5129607Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:13.7109660Z 
2026-12-10T11:24:13.7121639Z > Configure project :core:indexing-core
2026-12-10T11:24:13.7122840Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:13.8115017Z 
2026-12-10T11:24:13.8116874Z > Configure project :core:lsp-api
2026-12-10T11:24:13.8118278Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:14.0108840Z 
2026-12-10T11:24:14.0114130Z > Configure project :core:lsp-models
2026-12-10T11:24:14.0115285Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:14.1108565Z 
2026-12-10T11:24:14.1111708Z > Configure project :core:projects
2026-12-10T11:24:14.1112821Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:14.2107923Z 
2026-12-10T11:24:14.2110824Z > Configure project :core:resources
2026-12-10T11:24:14.2112343Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:14.3117637Z 
2026-12-10T11:24:14.3143560Z > Configure project :editor:api
2026-12-10T11:24:14.3149845Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:14.6108292Z 
2026-12-10T11:24:14.6109539Z > Configure project :editor:impl
2026-12-10T11:24:14.6110910Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:16.9112365Z 
2026-12-10T11:24:16.9114023Z > Configure project :editor:treesitter
2026-12-10T11:24:16.9115214Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:17.0108080Z 
2026-12-10T11:24:17.0133416Z > Configure project :event:eventbus-android
2026-12-10T11:24:17.0134963Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:17.1153538Z 
2026-12-10T11:24:17.1160426Z > Configure project :event:eventbus-events
2026-12-10T11:24:17.1162024Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:17.2107869Z 
2026-12-10T11:24:17.2116381Z > Configure project :java:javac-services
2026-12-10T11:24:17.2122380Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:17.4114698Z 
2026-12-10T11:24:17.4146883Z > Configure project :java:lsp
2026-12-10T11:24:17.4147986Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:17.5110247Z 
2026-12-10T11:24:17.5111653Z > Configure project :logging:idestats
2026-12-10T11:24:17.5116622Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:17.8108059Z 
2026-12-10T11:24:17.8109542Z > Configure project :logging:logsender
2026-12-10T11:24:17.8110550Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:17.9107998Z 
2026-12-10T11:24:17.9139654Z > Configure project :logging:logsender-sample
2026-12-10T11:24:17.9168704Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:24:17.9196821Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:20.5126271Z 
2026-12-10T11:24:20.5127629Z > Configure project :termux:application
2026-12-10T11:24:20.5128860Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:22.1110026Z Checking the license for package NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/licenses
2026-12-10T11:24:22.1111710Z License for package NDK (Side by side) 26.1.10909125 accepted.
2026-12-10T11:24:22.1113192Z Preparing "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125".
2026-12-10T11:24:44.4109644Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" ready.
2026-12-10T11:24:44.4110414Z Installing NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/ndk/26.1.10909125
2026-12-10T11:24:44.4111178Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" complete.
2026-12-10T11:24:44.7109779Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" finished.
2026-12-10T11:24:45.2108840Z 
2026-12-10T11:24:45.2110425Z > Configure project :termux:emulator
2026-12-10T11:24:45.2111679Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:45.3120919Z 
2026-12-10T11:24:45.3122206Z > Configure project :termux:shared
2026-12-10T11:24:45.3122916Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:45.4116538Z 
2026-12-10T11:24:45.4147671Z > Configure project :termux:view
2026-12-10T11:24:45.4160257Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:45.5126185Z 
2026-12-10T11:24:45.5131196Z > Configure project :testing:androidTest
2026-12-10T11:24:45.5156720Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:45.6108376Z 
2026-12-10T11:24:45.6109850Z > Configure project :testing:benchmarks
2026-12-10T11:24:45.6111253Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:45.6112502Z WARNING: BuildType 'debug' is both debuggable and has 'isMinifyEnabled' set to true.
2026-12-10T11:24:45.6113953Z Debuggable builds are no longer name minified and all code optimizations and obfuscation will be disabled.
2026-12-10T11:24:45.8116036Z 
2026-12-10T11:24:45.8127915Z > Configure project :testing:lspTest
2026-12-10T11:24:45.8138233Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:45.9110185Z 
2026-12-10T11:24:45.9124749Z > Configure project :testing:unitTest
2026-12-10T11:24:45.9144347Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:46.9108224Z 
2026-12-10T11:24:46.9111020Z > Configure project :utilities:flashbar
2026-12-10T11:24:46.9112126Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.1122731Z 
2026-12-10T11:24:47.1129889Z > Configure project :utilities:preferences
2026-12-10T11:24:47.1156878Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.2107845Z 
2026-12-10T11:24:47.2110527Z > Configure project :utilities:templates-api
2026-12-10T11:24:47.2111952Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.3107801Z 
2026-12-10T11:24:47.3110879Z > Configure project :utilities:templates-impl
2026-12-10T11:24:47.3112350Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.3112934Z 
2026-12-10T11:24:47.3113449Z > Configure project :utilities:treeview
2026-12-10T11:24:47.3114243Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.4108153Z 
2026-12-10T11:24:47.4111556Z > Configure project :utilities:uidesigner
2026-12-10T11:24:47.4112762Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.6108597Z 
2026-12-10T11:24:47.6140348Z > Configure project :utilities:xml-inflater
2026-12-10T11:24:47.6153005Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.7142947Z 
2026-12-10T11:24:47.7167711Z > Configure project :xml:aaptcompiler
2026-12-10T11:24:47.7169366Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:47.8109779Z 
2026-12-10T11:24:47.8112239Z > Configure project :xml:lsp
2026-12-10T11:24:47.8113527Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:48.2135896Z 
2026-12-10T11:24:48.2137584Z > Configure project :xml:resources-api
2026-12-10T11:24:48.2167025Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:48.4116431Z 
2026-12-10T11:24:48.4147318Z > Configure project :xml:utils
2026-12-10T11:24:48.4157031Z Signing key not found. Debug signing will be used.
2026-12-10T11:24:55.7136171Z 
2026-12-10T11:24:55.7153911Z > Task :core:actions:preBuild UP-TO-DATE
2026-12-10T11:24:55.7166607Z > Task :core:actions:preDebugBuild UP-TO-DATE
2026-12-10T11:24:56.1117426Z > Task :core:actions:mergeDebugJniLibFolders
2026-12-10T11:24:56.2131227Z > Task :core:actions:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:24:56.2157483Z > Task :core:actions:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:24:56.3166035Z > Task :utilities:build-info:generateBuildInfo
2026-12-10T11:24:56.3196971Z > Task :utilities:build-info:compileJava
2026-12-10T11:24:56.3216043Z > Task :utilities:framework-stubs:compileJava NO-SOURCE
2026-12-10T11:24:56.3247451Z > Task :utilities:shared:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:24:56.3268158Z > Task :utilities:shared:processResources NO-SOURCE
2026-12-10T11:24:56.3298323Z > Task :editor:lexers:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:24:56.3306499Z > Task :editor:lexers:compileKotlin NO-SOURCE
2026-12-10T11:24:57.6138255Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:53: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.6139858Z 
2026-12-10T11:24:57.6153726Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:24:57.6155207Z import java.security.AccessController;
2026-12-10T11:24:57.6206669Z                     ^
2026-12-10T11:24:57.6259822Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.6347008Z import java.security.AccessController;
2026-12-10T11:24:57.6380365Z                     ^
2026-12-10T11:24:57.7143429Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7207171Z import java.security.AccessController;
2026-12-10T11:24:57.7227204Z                     ^
2026-12-10T11:24:57.7258203Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7297032Z import java.security.AccessControlContext;
2026-12-10T11:24:57.7326877Z                     ^
2026-12-10T11:24:57.7333420Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7366824Z import java.security.AccessController;
2026-12-10T11:24:57.7386651Z                     ^
2026-12-10T11:24:57.7409539Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7426439Z import java.security.AccessController;
2026-12-10T11:24:57.7456461Z                     ^
2026-12-10T11:24:57.7477673Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:48: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7506498Z import java.security.AccessController;
2026-12-10T11:24:57.7536485Z                     ^
2026-12-10T11:24:57.7538405Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7557020Z import java.security.AccessControlContext;
2026-12-10T11:24:57.7558011Z                     ^
2026-12-10T11:24:57.7559595Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7561553Z import java.security.AccessController;
2026-12-10T11:24:57.7562816Z                     ^
2026-12-10T11:24:57.7565311Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:57.7567684Z import java.security.AccessController;
2026-12-10T11:24:57.7568292Z                     ^
2026-12-10T11:24:58.0112818Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serialize/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:58.0137374Z import java.security.AccessController;
2026-12-10T11:24:58.0166779Z                     ^
2026-12-10T11:24:58.0177849Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/CharInfo.java:54: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:58.0216255Z import java.security.AccessController;
2026-12-10T11:24:58.0246310Z                     ^
2026-12-10T11:24:58.0288628Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/OutputPropertiesFactory.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:58.0326462Z import java.security.AccessController;
2026-12-10T11:24:58.0356211Z                     ^
2026-12-10T11:24:58.3149039Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/bcel/internal/util/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:58.3536034Z import java.security.AccessController;
2026-12-10T11:24:58.3537559Z                     ^
2026-12-10T11:24:58.6123779Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/xsltc/trax/TemplatesImpl.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:58.6179828Z import java.security.AccessController;
2026-12-10T11:24:58.6216467Z                     ^
2026-12-10T11:24:58.7138166Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/utils/SecuritySupport.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:24:58.7162374Z import java.security.AccessController;
2026-12-10T11:24:58.7196293Z                     ^
2026-12-10T11:24:58.8109448Z 
2026-12-10T11:24:58.8145800Z > Task :core:actions:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:25:00.6156752Z > Task :editor:lexers:compileJava
2026-12-10T11:25:00.6196712Z > Task :editor:lexers:processResources NO-SOURCE
2026-12-10T11:25:00.6216314Z > Task :editor:lexers:classes
2026-12-10T11:25:00.7118475Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/xinclude/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7120049Z 
2026-12-10T11:25:00.7146762Z import java.security.AccessController;
2026-12-10T11:25:00.7147649Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:25:00.7148290Z                     ^
2026-12-10T11:25:00.7177819Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/utils/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7191547Z import java.security.AccessController;
2026-12-10T11:25:00.7216402Z                     ^
2026-12-10T11:25:00.7247317Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:43: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7276289Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7306093Z                 ^
2026-12-10T11:25:00.7307795Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:60: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7336323Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7357807Z             ^
2026-12-10T11:25:00.7360069Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:72: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7371230Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7372054Z                 ^
2026-12-10T11:25:00.7373906Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:86: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7375813Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7376482Z             ^
2026-12-10T11:25:00.7378010Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:103: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7406271Z                     return new Boolean(f.exists());
2026-12-10T11:25:00.7436335Z                            ^
2026-12-10T11:25:00.7447290Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7476270Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7498309Z             ^
2026-12-10T11:25:00.7500084Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/NewInstance.java:72: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7501873Z         if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7502533Z                   ^
2026-12-10T11:25:00.7557191Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:175: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7564996Z                 if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7596226Z                           ^
2026-12-10T11:25:00.7627294Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:363: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7629175Z               AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7655892Z               ^
2026-12-10T11:25:00.7670729Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:387: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7672734Z             : (String) AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7693910Z                        ^
2026-12-10T11:25:00.7695936Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:415: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7697968Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7698695Z                 ^
2026-12-10T11:25:00.7700169Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:130: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7702382Z             String valueUseCompatibleSerialVersionUID = (String) AccessController.doPrivileged(
2026-12-10T11:25:00.7703352Z                                                                  ^
2026-12-10T11:25:00.7705063Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7706998Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7707681Z                 ^
2026-12-10T11:25:00.7709547Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:75: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7711299Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7711955Z             ^
2026-12-10T11:25:00.7713420Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:87: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7715311Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7716282Z                 ^
2026-12-10T11:25:00.7717742Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7719588Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7720284Z             ^
2026-12-10T11:25:00.7721778Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:118: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7723301Z                     return new Boolean(f.exists());
2026-12-10T11:25:00.7723955Z                            ^
2026-12-10T11:25:00.7725751Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:116: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7727473Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7728184Z             ^
2026-12-10T11:25:00.7729755Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7731321Z         if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7731978Z                   ^
2026-12-10T11:25:00.7733504Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:309: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7735228Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:25:00.7736182Z                    ^
2026-12-10T11:25:00.7737799Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:63: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7739541Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7740272Z                 ^
2026-12-10T11:25:00.7741885Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:76: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7744104Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7744983Z             ^
2026-12-10T11:25:00.7746681Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:88: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7748382Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7749098Z                 ^
2026-12-10T11:25:00.7750851Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7752550Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7753269Z                 ^
2026-12-10T11:25:00.7754717Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:117: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7756511Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7757164Z             ^
2026-12-10T11:25:00.7758788Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:135: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7760627Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7761331Z             ^
2026-12-10T11:25:00.7762716Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:155: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7764374Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7765008Z             ^
2026-12-10T11:25:00.7766524Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:172: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7768072Z                     return new Boolean(f.exists());
2026-12-10T11:25:00.7768661Z                            ^
2026-12-10T11:25:00.7770148Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:170: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7771798Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7772445Z             ^
2026-12-10T11:25:00.7773813Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:259: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7775528Z         if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7776298Z                   ^
2026-12-10T11:25:00.7777752Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:350: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7779545Z         if (System.getSecurityManager() == null) {
2026-12-10T11:25:00.7780203Z                   ^
2026-12-10T11:25:00.7781818Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:390: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7783821Z             AccessControlContext acc) {
2026-12-10T11:25:00.7784458Z             ^
2026-12-10T11:25:00.7786117Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:391: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7787920Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:25:00.7788710Z                ^
2026-12-10T11:25:00.7790308Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7792395Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:25:00.7793158Z               ^
2026-12-10T11:25:00.7794671Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7796586Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:25:00.7797353Z                                          ^
2026-12-10T11:25:00.7798968Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7800840Z             return AccessController.doPrivileged(new PrivilegedAction<XPathFactory>() {
2026-12-10T11:25:00.7801666Z                    ^
2026-12-10T11:25:00.7803552Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7805451Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7806039Z                 ^
2026-12-10T11:25:00.7807477Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7809141Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7809780Z             ^
2026-12-10T11:25:00.7811239Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7813013Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7813773Z                 ^
2026-12-10T11:25:00.7815497Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7817126Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7817890Z             ^
2026-12-10T11:25:00.7819413Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7821089Z                     return new Boolean(f.exists());
2026-12-10T11:25:00.7821743Z                            ^
2026-12-10T11:25:00.7823318Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7825578Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7826281Z             ^
2026-12-10T11:25:00.7827619Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:198: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7828970Z         if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7829526Z                   ^
2026-12-10T11:25:00.7830798Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:358: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7832562Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:25:00.7833244Z                    ^
2026-12-10T11:25:00.7834658Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7836490Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7837136Z         ^
2026-12-10T11:25:00.7838426Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:77: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7840111Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7840770Z             ^
2026-12-10T11:25:00.7842235Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:89: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7843971Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7844954Z                 ^
2026-12-10T11:25:00.7846669Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7848456Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7849456Z             ^
2026-12-10T11:25:00.7851311Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:120: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7852985Z                     return new Boolean(f.exists());
2026-12-10T11:25:00.7853632Z                            ^
2026-12-10T11:25:00.7855607Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:118: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7857328Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7857966Z             ^
2026-12-10T11:25:00.7859342Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:178: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7861025Z         if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7861617Z                   ^
2026-12-10T11:25:00.7863092Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:219: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7865041Z         if (System.getSecurityManager() == null) {
2026-12-10T11:25:00.7865779Z                   ^
2026-12-10T11:25:00.7867245Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:340: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7868824Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:25:00.7869544Z                    ^
2026-12-10T11:25:00.7871143Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:64: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7873055Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7873758Z         ^
2026-12-10T11:25:00.7875288Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7877160Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7877849Z             ^
2026-12-10T11:25:00.7879285Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7881022Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7881768Z                 ^
2026-12-10T11:25:00.7883113Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:106: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7884854Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7885724Z                 ^
2026-12-10T11:25:00.7887193Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7888867Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7889540Z             ^
2026-12-10T11:25:00.7890949Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:138: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7892704Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7893409Z             ^
2026-12-10T11:25:00.7894879Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:158: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7896755Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7897472Z             ^
2026-12-10T11:25:00.7899040Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:175: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7900744Z                     return new Boolean(f.exists());
2026-12-10T11:25:00.7901385Z                            ^
2026-12-10T11:25:00.7902926Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:173: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7904842Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7905911Z             ^
2026-12-10T11:25:00.7907280Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:264: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7908895Z         if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7909494Z                   ^
2026-12-10T11:25:00.7910892Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:355: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7912488Z         if (System.getSecurityManager() == null) {
2026-12-10T11:25:00.7913339Z                   ^
2026-12-10T11:25:00.7914962Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:394: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7916875Z             AccessControlContext acc) {
2026-12-10T11:25:00.7917461Z             ^
2026-12-10T11:25:00.7919000Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:395: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7920760Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:25:00.7921546Z                ^
2026-12-10T11:25:00.7923095Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7924821Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:25:00.7925741Z               ^
2026-12-10T11:25:00.7927180Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7928983Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:25:00.7929686Z                                          ^
2026-12-10T11:25:00.7931272Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:416: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7933377Z             return AccessController.doPrivileged(new PrivilegedAction<SchemaFactory>() {
2026-12-10T11:25:00.7934293Z                    ^
2026-12-10T11:25:00.7935984Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7937737Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7938412Z                 ^
2026-12-10T11:25:00.7939886Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7941580Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7942219Z             ^
2026-12-10T11:25:00.7943656Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7945785Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:25:00.7946599Z                 ^
2026-12-10T11:25:00.7947985Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7949603Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7950234Z             ^
2026-12-10T11:25:00.7951687Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7953123Z                     return new Boolean(f.exists());
2026-12-10T11:25:00.7953882Z                            ^
2026-12-10T11:25:00.7955555Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7959010Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:25:00.7959692Z             ^
2026-12-10T11:25:00.7961291Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:25:00.7962912Z         if (System.getSecurityManager() != null) {
2026-12-10T11:25:00.7963505Z                   ^
2026-12-10T11:25:00.7964913Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:306: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:00.7966773Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:25:00.7967520Z                    ^
2026-12-10T11:25:00.7969126Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:137: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7971143Z         supportedProps.put(Constants.SAX_FEATURE_PREFIX + Constants.STRING_INTERNING_FEATURE , new Boolean(true));
2026-12-10T11:25:00.7972219Z                                                                                                ^
2026-12-10T11:25:00.7974037Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:139: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7976295Z         supportedProps.put(Constants.XERCES_FEATURE_PREFIX + Constants.ALLOW_JAVA_ENCODINGS_FEATURE,  new Boolean(true)) ;
2026-12-10T11:25:00.7977347Z                                                                                                       ^
2026-12-10T11:25:00.7978921Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:142: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7980667Z         supportedProps.put(Constants.READER_IN_DEFINED_STATE, new Boolean(true));
2026-12-10T11:25:00.7981433Z                                                               ^
2026-12-10T11:25:00.7983038Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:143: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7984767Z         supportedProps.put(Constants.REUSE_INSTANCE, new Boolean(true));
2026-12-10T11:25:00.7986016Z                                                      ^
2026-12-10T11:25:00.7987639Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:144: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:25:00.7989623Z         supportedProps.put(Constants.ZEPHYR_PROPERTY_PREFIX + Constants.STAX_REPORT_CDATA_EVENT , new Boolean(false));
2026-12-10T11:25:00.7990674Z                                                                                                   ^
2026-12-10T11:25:00.8115938Z 
2026-12-10T11:25:00.8121498Z > Task :editor:lexers:jar
2026-12-10T11:25:00.8122423Z > Task :logging:logger:processResources NO-SOURCE
2026-12-10T11:25:00.8123500Z > Task :utilities:build-info:processResources NO-SOURCE
2026-12-10T11:25:00.8124245Z > Task :utilities:build-info:classes
2026-12-10T11:25:00.9108885Z > Task :utilities:build-info:jar
2026-12-10T11:25:00.9150163Z > Task :event:eventbus:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:00.9156417Z > Task :event:eventbus:compileKotlin NO-SOURCE
2026-12-10T11:25:01.4109062Z 
2026-12-10T11:25:01.4117439Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses or overrides a deprecated API.
2026-12-10T11:25:01.4120740Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:25:01.4122019Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses unchecked or unsafe operations.
2026-12-10T11:25:01.4123191Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:25:01.4136432Z > Task :event:eventbus:compileJava
2026-12-10T11:25:01.4146089Z 
2026-12-10T11:25:01.4146985Z > Task :event:eventbus:processResources NO-SOURCE
2026-12-10T11:25:01.4147752Z > Task :event:eventbus:classes
2026-12-10T11:25:01.4148239Z > Task :event:eventbus:jar
2026-12-10T11:25:01.4148819Z > Task :core:actions:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:03.6109044Z > Task :core:actions:generateDebugResValues
2026-12-10T11:25:03.6116703Z > Task :core:actions:generateDebugResources
2026-12-10T11:25:03.8129824Z > Task :core:actions:packageDebugResources
2026-12-10T11:25:03.8135053Z > Task :core:common:preBuild UP-TO-DATE
2026-12-10T11:25:03.8135938Z > Task :core:common:preDebugBuild UP-TO-DATE
2026-12-10T11:25:03.8136900Z > Task :core:actions:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:03.8137709Z > Task :core:common:generateDebugResValues
2026-12-10T11:25:03.9119890Z > Task :core:common:generateDebugResources
2026-12-10T11:25:04.6120629Z > Task :core:common:packageDebugResources
2026-12-10T11:25:04.6140985Z > Task :core:resources:preBuild UP-TO-DATE
2026-12-10T11:25:04.6187752Z > Task :core:resources:preDebugBuild UP-TO-DATE
2026-12-10T11:25:04.8137741Z > Task :core:common:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:04.9114771Z > Task :core:resources:generateDebugResValues
2026-12-10T11:25:05.1125304Z > Task :core:resources:generateDebugResources
2026-12-10T11:25:06.0109644Z > Task :core:resources:packageDebugResources
2026-12-10T11:25:06.0136857Z > Task :event:eventbus-android:preBuild UP-TO-DATE
2026-12-10T11:25:06.0156592Z > Task :event:eventbus-android:preDebugBuild UP-TO-DATE
2026-12-10T11:25:06.0167579Z > Task :core:resources:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:06.1126889Z > Task :event:eventbus-android:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:06.4137270Z > Task :core:resources:dataBindingGenBaseClassesDebug
2026-12-10T11:25:06.4146804Z > Task :event:eventbus-android:generateDebugResValues
2026-12-10T11:25:06.4176685Z > Task :event:eventbus-android:generateDebugResources
2026-12-10T11:25:06.4185974Z > Task :event:eventbus-android:packageDebugResources
2026-12-10T11:25:06.5156896Z > Task :event:eventbus-android:dataBindingGenBaseClassesDebug
2026-12-10T11:25:06.5218515Z > Task :event:eventbus-events:preBuild UP-TO-DATE
2026-12-10T11:25:06.5301257Z > Task :event:eventbus-events:preDebugBuild UP-TO-DATE
2026-12-10T11:25:06.5326493Z > Task :event:eventbus-events:generateDebugResValues
2026-12-10T11:25:06.5356252Z > Task :event:eventbus-events:generateDebugResources
2026-12-10T11:25:06.5366330Z > Task :event:eventbus-events:packageDebugResources
2026-12-10T11:25:06.5386210Z > Task :utilities:flashbar:preBuild UP-TO-DATE
2026-12-10T11:25:06.5416328Z > Task :utilities:flashbar:preDebugBuild UP-TO-DATE
2026-12-10T11:25:06.5432946Z > Task :event:eventbus-events:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:06.6124965Z > Task :event:eventbus-events:dataBindingGenBaseClassesDebug
2026-12-10T11:25:06.6156376Z > Task :utilities:flashbar:generateDebugResValues
2026-12-10T11:25:06.6188908Z > Task :utilities:flashbar:generateDebugResources
2026-12-10T11:25:06.7136767Z > Task :utilities:flashbar:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:06.7137636Z > Task :utilities:flashbar:packageDebugResources
2026-12-10T11:25:06.8136704Z > Task :utilities:flashbar:dataBindingGenBaseClassesDebug
2026-12-10T11:25:06.9116657Z > Task :core:common:dataBindingGenBaseClassesDebug
2026-12-10T11:25:07.0116913Z > Task :core:actions:dataBindingGenBaseClassesDebug
2026-12-10T11:25:07.0136543Z > Task :core:actions:generateDebugBuildConfig
2026-12-10T11:25:07.2112888Z > Task :core:actions:parseDebugLocalResources
2026-12-10T11:25:07.3111063Z > Task :core:common:parseDebugLocalResources
2026-12-10T11:25:07.3153933Z > Task :event:eventbus-events:parseDebugLocalResources
2026-12-10T11:25:07.3196702Z > Task :event:eventbus-android:parseDebugLocalResources
2026-12-10T11:25:07.4117074Z > Task :event:eventbus-android:generateDebugRFile
2026-12-10T11:25:07.4139338Z > Task :core:resources:parseDebugLocalResources
2026-12-10T11:25:07.4166353Z > Task :event:eventbus-events:generateDebugRFile
2026-12-10T11:25:07.4197093Z > Task :utilities:flashbar:parseDebugLocalResources
2026-12-10T11:25:07.5117178Z > Task :core:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:07.5136427Z > Task :core:common:generateDebugBuildConfig
2026-12-10T11:25:07.5166508Z > Task :core:resources:generateDebugBuildConfig
2026-12-10T11:25:07.6126952Z > Task :event:eventbus-android:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:07.6127860Z > Task :event:eventbus-android:generateDebugBuildConfig
2026-12-10T11:25:07.6157908Z > Task :event:eventbus-android:compileDebugKotlin NO-SOURCE
2026-12-10T11:25:07.6194285Z > Task :event:eventbus-android:javaPreCompileDebug
2026-12-10T11:25:07.7116892Z > Task :core:resources:javaPreCompileDebug
2026-12-10T11:25:08.0116840Z > Task :core:resources:generateDebugRFile
2026-12-10T11:25:08.3127002Z > Task :event:eventbus-android:compileDebugJavaWithJavac
2026-12-10T11:25:08.7137199Z > Task :utilities:flashbar:generateDebugRFile
2026-12-10T11:25:09.1109160Z > Task :core:resources:compileDebugJavaWithJavac
2026-12-10T11:25:09.3127481Z > Task :event:eventbus-android:bundleLibCompileToJarDebug
2026-12-10T11:25:09.3186642Z > Task :event:eventbus-events:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:09.4157084Z > Task :event:eventbus-events:generateDebugBuildConfig
2026-12-10T11:25:09.4169639Z > Task :core:resources:bundleLibCompileToJarDebug
2026-12-10T11:25:09.4223301Z > Task :utilities:flashbar:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:09.4235737Z > Task :utilities:flashbar:generateDebugBuildConfig
2026-12-10T11:25:09.4260469Z > Task :event:eventbus-events:javaPreCompileDebug
2026-12-10T11:25:09.4306406Z > Task :core:common:generateDebugRFile
2026-12-10T11:25:10.2177011Z > Task :core:actions:generateDebugRFile
2026-12-10T11:25:10.2268219Z > Task :utilities:flashbar:javaPreCompileDebug
2026-12-10T11:25:10.2305261Z > Task :core:actions:extractDeepLinksForAarDebug
2026-12-10T11:25:10.2328126Z > Task :core:common:javaPreCompileDebug
2026-12-10T11:25:10.3116930Z > Task :core:actions:mergeDebugShaders
2026-12-10T11:25:10.3176648Z > Task :core:actions:compileDebugShaders NO-SOURCE
2026-12-10T11:25:10.3226666Z > Task :core:actions:generateDebugAssets UP-TO-DATE
2026-12-10T11:25:10.3266302Z > Task :core:actions:javaPreCompileDebug
2026-12-10T11:25:10.3266891Z > Task :core:actions:packageDebugAssets
2026-12-10T11:25:10.4186611Z > Task :core:actions:prepareDebugArtProfile
2026-12-10T11:25:10.7117073Z > Task :core:actions:prepareLintJarForPublish
2026-12-10T11:25:10.8136672Z > Task :core:actions:processDebugManifest
2026-12-10T11:25:10.8166415Z > Task :core:app:preBuild UP-TO-DATE
2026-12-10T11:25:10.8226453Z > Task :core:app:preDebugBuild UP-TO-DATE
2026-12-10T11:25:10.8286450Z > Task :core:app:mergeDebugNativeDebugMetadata NO-SOURCE
2026-12-10T11:25:10.8376701Z > Task :tooling:api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:10.8407141Z > Task :tooling:builder-model-impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:11.3116940Z > Task :core:actions:writeDebugAarMetadata
2026-12-10T11:25:11.3176795Z > Task :tooling:events:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:11.9116900Z Note: Some input files use or override a deprecated API.
2026-12-10T11:25:11.9135738Z 
2026-12-10T11:25:11.9136544Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:25:11.9196443Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:25:11.9286750Z Note: Some input files additionally use or override a deprecated API that is marked for removal.
2026-12-10T11:25:11.9316427Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:25:11.9406460Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:25:11.9466288Z 100 warnings
2026-12-10T11:25:11.9556726Z only showing the first 100 warnings, of 102 total; use -Xmaxwarns if you would like to see more
2026-12-10T11:25:15.6135935Z 
2026-12-10T11:25:15.6166771Z > Task :build-deps:jaxp:processResources
2026-12-10T11:25:15.6216962Z > Task :build-deps:jaxp:classes
2026-12-10T11:25:16.6125689Z > Task :tooling:model:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:16.6136506Z > Task :xml:dom:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:16.6166364Z > Task :tooling:impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:16.6216367Z > Task :tooling:impl:processResources NO-SOURCE
2026-12-10T11:25:16.6226258Z > Task :tooling:impl:deleteExistingJarFiles UP-TO-DATE
2026-12-10T11:25:16.6246856Z > Task :tooling:api:processResources NO-SOURCE
2026-12-10T11:25:16.6276466Z > Task :tooling:builder-model-impl:processResources NO-SOURCE
2026-12-10T11:25:16.7136959Z > Task :tooling:events:processResources NO-SOURCE
2026-12-10T11:25:16.7166834Z > Task :tooling:model:processResources NO-SOURCE
2026-12-10T11:25:16.7216433Z > Task :xml:dom:processResources NO-SOURCE
2026-12-10T11:25:16.8118664Z > Task :tooling:plugin-config:compileJava
2026-12-10T11:25:16.8150942Z > Task :tooling:plugin-config:processResources NO-SOURCE
2026-12-10T11:25:16.8203634Z > Task :tooling:plugin-config:classes
2026-12-10T11:25:16.8252038Z > Task :tooling:plugin-config:jar
2026-12-10T11:25:16.8286625Z > Task :utilities:lookup:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:16.8319653Z > Task :utilities:lookup:processResources NO-SOURCE
2026-12-10T11:25:16.8346468Z > Task :core:app:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:17.5146616Z > Task :build-deps:jaxp:jar
2026-12-10T11:25:19.1163893Z > Task :tooling:builder-model-impl:compileKotlin
2026-12-10T11:25:19.5197756Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.5199307Z 
2026-12-10T11:25:19.5256705Z import java.security.AccessController;
2026-12-10T11:25:19.5257415Z > Task :build-deps:java-compiler:compileJava
2026-12-10T11:25:19.5356469Z                     ^
2026-12-10T11:25:19.5421760Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jimage/BasicImageReader.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.5466528Z import java.security.AccessController;
2026-12-10T11:25:19.5526273Z                     ^
2026-12-10T11:25:19.5557303Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/JrtFileSystemProvider.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.5646378Z import java.security.AccessController;
2026-12-10T11:25:19.5736289Z                     ^
2026-12-10T11:25:19.5767918Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/SystemImage.java:34: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.5846388Z import java.security.AccessController;
2026-12-10T11:25:19.5876311Z                     ^
2026-12-10T11:25:19.5967436Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:93: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.6016466Z     private static final boolean isWindows = AccessController.doPrivileged(
2026-12-10T11:25:19.6031472Z                                              ^
2026-12-10T11:25:19.6087460Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:122: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.6137147Z         boolean writeable = AccessController.doPrivileged(
2026-12-10T11:25:19.6174641Z                             ^
2026-12-10T11:25:19.6224961Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:291: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.6253881Z             AccessController.doPrivileged((PrivilegedExceptionAction<Void>) () -> {
2026-12-10T11:25:19.6296208Z             ^
2026-12-10T11:25:19.6357452Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:326: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:19.6397304Z                     AccessController.doPrivileged(
2026-12-10T11:25:19.6424321Z                     ^
2026-12-10T11:25:20.4114078Z 
2026-12-10T11:25:20.4133248Z > Task :tooling:events:compileKotlin
2026-12-10T11:25:20.8126708Z > Task :tooling:builder-model-impl:compileJava NO-SOURCE
2026-12-10T11:25:20.8166598Z > Task :tooling:events:compileJava NO-SOURCE
2026-12-10T11:25:20.8238690Z > Task :tooling:builder-model-impl:classes UP-TO-DATE
2026-12-10T11:25:20.9109139Z > Task :tooling:builder-model-impl:jar
2026-12-10T11:25:20.9138727Z > Task :tooling:events:classes UP-TO-DATE
2026-12-10T11:25:20.9166787Z > Task :tooling:events:jar
2026-12-10T11:25:20.9196383Z > Task :core:actions:extractDebugSupportedLocales
2026-12-10T11:25:21.0140025Z > Task :core:app:generateDebugResValues
2026-12-10T11:25:21.0156994Z > Task :core:app:extractDebugSupportedLocales
2026-12-10T11:25:21.0163713Z > Task :core:common:extractDebugSupportedLocales
2026-12-10T11:25:21.0218723Z > Task :core:indexing-api:preBuild UP-TO-DATE
2026-12-10T11:25:21.0257820Z > Task :core:indexing-api:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.0288297Z > Task :core:indexing-api:generateDebugResValues
2026-12-10T11:25:21.1117216Z > Task :core:indexing-api:extractDebugSupportedLocales
2026-12-10T11:25:21.1166549Z > Task :core:indexing-core:preBuild UP-TO-DATE
2026-12-10T11:25:21.1217343Z > Task :core:indexing-core:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.1267725Z > Task :core:indexing-core:generateDebugResValues
2026-12-10T11:25:21.1293150Z > Task :core:indexing-core:extractDebugSupportedLocales
2026-12-10T11:25:21.1354284Z > Task :core:lsp-api:preBuild UP-TO-DATE
2026-12-10T11:25:21.1386604Z > Task :core:lsp-api:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.1447240Z > Task :core:lsp-api:generateDebugResValues
2026-12-10T11:25:21.2136653Z > Task :core:lsp-api:extractDebugSupportedLocales
2026-12-10T11:25:21.2167494Z > Task :core:lsp-models:preBuild UP-TO-DATE
2026-12-10T11:25:21.2187485Z > Task :core:lsp-models:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.2236602Z > Task :core:lsp-models:generateDebugResValues
2026-12-10T11:25:21.2302870Z > Task :core:lsp-models:extractDebugSupportedLocales
2026-12-10T11:25:21.2366797Z > Task :core:projects:preBuild UP-TO-DATE
2026-12-10T11:25:21.2424255Z > Task :core:projects:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.2446327Z > Task :core:projects:generateDebugResValues
2026-12-10T11:25:21.2518414Z > Task :core:projects:extractDebugSupportedLocales
2026-12-10T11:25:21.3136596Z > Task :core:resources:extractDebugSupportedLocales
2026-12-10T11:25:21.3193160Z > Task :editor:api:preBuild UP-TO-DATE
2026-12-10T11:25:21.3246738Z > Task :editor:api:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.3286997Z > Task :editor:api:generateDebugResValues
2026-12-10T11:25:21.3337675Z > Task :editor:api:extractDebugSupportedLocales
2026-12-10T11:25:21.3386498Z > Task :editor:impl:preBuild UP-TO-DATE
2026-12-10T11:25:21.3437411Z > Task :editor:impl:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.3527417Z > Task :editor:impl:generateDebugResValues
2026-12-10T11:25:21.4177201Z > Task :editor:impl:extractDebugSupportedLocales
2026-12-10T11:25:21.4269219Z > Task :editor:treesitter:preBuild UP-TO-DATE
2026-12-10T11:25:21.4377738Z > Task :editor:treesitter:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.4439745Z > Task :editor:treesitter:generateDebugResValues
2026-12-10T11:25:21.4458138Z > Task :editor:treesitter:extractDebugSupportedLocales
2026-12-10T11:25:21.4516959Z > Task :event:eventbus-android:extractDebugSupportedLocales
2026-12-10T11:25:21.4615169Z > Task :event:eventbus-events:extractDebugSupportedLocales
2026-12-10T11:25:21.4647063Z > Task :java:javac-services:preBuild UP-TO-DATE
2026-12-10T11:25:21.4735916Z > Task :java:javac-services:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.5187440Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:25:21.5188120Z > Task :java:javac-services:generateDebugResValues
2026-12-10T11:25:21.5216570Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:25:21.5217308Z > Task :java:javac-services:extractDebugSupportedLocales
2026-12-10T11:25:21.5274076Z 8 warnings
2026-12-10T11:25:21.5306194Z > Task :java:lsp:preBuild UP-TO-DATE
2026-12-10T11:25:21.5366301Z > Task :java:lsp:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.5450948Z > Task :java:lsp:generateDebugResValues
2026-12-10T11:25:21.5496492Z > Task :java:lsp:extractDebugSupportedLocales
2026-12-10T11:25:21.5528127Z > Task :logging:idestats:preBuild UP-TO-DATE
2026-12-10T11:25:21.5618843Z > Task :logging:idestats:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.5716932Z > Task :logging:idestats:generateDebugResValues
2026-12-10T11:25:21.5776532Z > Task :logging:idestats:extractDebugSupportedLocales
2026-12-10T11:25:21.5806300Z > Task :logging:logsender:preBuild UP-TO-DATE
2026-12-10T11:25:21.5883893Z > Task :logging:logsender:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.5930479Z > Task :logging:logsender:generateDebugResValues
2026-12-10T11:25:21.6007756Z 
2026-12-10T11:25:21.6056683Z > Task :build-deps:java-compiler:compileJava
2026-12-10T11:25:21.6128154Z 
2026-12-10T11:25:21.6149434Z > Task :logging:logsender:extractDebugSupportedLocales
2026-12-10T11:25:21.6206296Z > Task :termux:application:preBuild UP-TO-DATE
2026-12-10T11:25:21.6277215Z > Task :termux:application:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.6333385Z > Task :termux:application:generateDebugResValues
2026-12-10T11:25:21.6396429Z > Task :termux:application:extractDebugSupportedLocales
2026-12-10T11:25:21.6417476Z > Task :termux:emulator:preBuild UP-TO-DATE
2026-12-10T11:25:21.6546469Z > Task :termux:emulator:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.7109041Z > Task :termux:emulator:generateDebugResValues
2026-12-10T11:25:21.7121015Z > Task :termux:emulator:extractDebugSupportedLocales
2026-12-10T11:25:21.7186592Z > Task :termux:shared:preBuild UP-TO-DATE
2026-12-10T11:25:21.7226668Z > Task :termux:shared:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.7291445Z > Task :termux:shared:generateDebugResValues
2026-12-10T11:25:21.7326593Z > Task :build-deps:javapoet:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:21.7376376Z > Task :termux:shared:extractDebugSupportedLocales
2026-12-10T11:25:21.7406378Z > Task :termux:view:preBuild UP-TO-DATE
2026-12-10T11:25:21.8117234Z > Task :build-deps:javapoet:compileKotlin NO-SOURCE
2026-12-10T11:25:21.8132877Z > Task :termux:view:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.8189676Z > Task :termux:view:generateDebugResValues
2026-12-10T11:25:21.8246620Z > Task :termux:view:extractDebugSupportedLocales
2026-12-10T11:25:21.8274114Z > Task :utilities:flashbar:extractDebugSupportedLocales
2026-12-10T11:25:21.8340266Z > Task :utilities:preferences:preBuild UP-TO-DATE
2026-12-10T11:25:21.8408141Z > Task :utilities:preferences:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.9120305Z > Task :utilities:preferences:generateDebugResValues
2026-12-10T11:25:21.9126871Z > Task :utilities:preferences:extractDebugSupportedLocales
2026-12-10T11:25:21.9166454Z > Task :utilities:templates-api:preBuild UP-TO-DATE
2026-12-10T11:25:21.9186515Z > Task :utilities:templates-api:preDebugBuild UP-TO-DATE
2026-12-10T11:25:21.9203278Z > Task :utilities:templates-api:generateDebugResValues
2026-12-10T11:25:22.0126765Z > Task :utilities:templates-api:extractDebugSupportedLocales
2026-12-10T11:25:22.0146896Z > Task :utilities:templates-impl:preBuild UP-TO-DATE
2026-12-10T11:25:22.0176566Z > Task :utilities:templates-impl:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.0206319Z > Task :utilities:templates-impl:generateDebugResValues
2026-12-10T11:25:22.0306526Z > Task :utilities:templates-impl:extractDebugSupportedLocales
2026-12-10T11:25:22.0356559Z > Task :utilities:treeview:preBuild UP-TO-DATE
2026-12-10T11:25:22.0388861Z > Task :utilities:treeview:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.2136685Z > Task :utilities:treeview:generateDebugResValues
2026-12-10T11:25:22.2206465Z > Task :utilities:treeview:extractDebugSupportedLocales
2026-12-10T11:25:22.2316626Z > Task :utilities:uidesigner:preBuild UP-TO-DATE
2026-12-10T11:25:22.2406663Z > Task :utilities:uidesigner:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.3116632Z > Task :utilities:uidesigner:generateDebugResValues
2026-12-10T11:25:22.3146443Z > Task :utilities:uidesigner:extractDebugSupportedLocales
2026-12-10T11:25:22.3236529Z > Task :utilities:xml-inflater:preBuild UP-TO-DATE
2026-12-10T11:25:22.3296468Z > Task :utilities:xml-inflater:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.3316326Z > Task :utilities:xml-inflater:generateDebugResValues
2026-12-10T11:25:22.3386597Z > Task :utilities:xml-inflater:extractDebugSupportedLocales
2026-12-10T11:25:22.3446264Z > Task :xml:aaptcompiler:preBuild UP-TO-DATE
2026-12-10T11:25:22.3506205Z > Task :xml:aaptcompiler:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.3506949Z > Task :xml:aaptcompiler:generateDebugResValues
2026-12-10T11:25:22.4176924Z > Task :xml:aaptcompiler:extractDebugSupportedLocales
2026-12-10T11:25:22.4226529Z > Task :xml:lsp:preBuild UP-TO-DATE
2026-12-10T11:25:22.4319525Z > Task :xml:lsp:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.4366658Z > Task :xml:lsp:generateDebugResValues
2026-12-10T11:25:22.4456411Z > Task :xml:lsp:extractDebugSupportedLocales
2026-12-10T11:25:22.4546533Z > Task :xml:resources-api:preBuild UP-TO-DATE
2026-12-10T11:25:22.4616558Z > Task :xml:resources-api:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.4646380Z > Task :xml:resources-api:generateDebugResValues
2026-12-10T11:25:22.5126741Z > Task :xml:resources-api:extractDebugSupportedLocales
2026-12-10T11:25:22.5227185Z > Task :xml:utils:preBuild UP-TO-DATE
2026-12-10T11:25:22.5275918Z > Task :xml:utils:preDebugBuild UP-TO-DATE
2026-12-10T11:25:22.5320832Z > Task :xml:utils:generateDebugResValues
2026-12-10T11:25:22.5396736Z > Task :xml:utils:extractDebugSupportedLocales
2026-12-10T11:25:22.5456610Z > Task :core:app:generateDebugResources
2026-12-10T11:25:22.5556648Z > Task :core:indexing-api:generateDebugResources
2026-12-10T11:25:22.6136655Z > Task :core:indexing-api:packageDebugResources
2026-12-10T11:25:22.6206905Z > Task :core:indexing-core:generateDebugResources
2026-12-10T11:25:22.6258681Z > Task :core:indexing-core:packageDebugResources
2026-12-10T11:25:22.7108550Z > Task :core:lsp-api:generateDebugResources
2026-12-10T11:25:22.7136472Z > Task :core:lsp-api:packageDebugResources
2026-12-10T11:25:22.7146766Z > Task :core:lsp-models:generateDebugResources
2026-12-10T11:25:22.8156871Z > Task :core:lsp-models:packageDebugResources
2026-12-10T11:25:22.8216572Z > Task :core:projects:generateDebugResources
2026-12-10T11:25:22.8263583Z > Task :build-deps:javapoet:compileJava
2026-12-10T11:25:22.8302884Z > Task :build-deps:javapoet:processResources NO-SOURCE
2026-12-10T11:25:22.8356317Z > Task :build-deps:javapoet:classes
2026-12-10T11:25:22.8386081Z > Task :core:projects:packageDebugResources
2026-12-10T11:25:22.9147040Z > Task :editor:api:generateDebugResources
2026-12-10T11:25:22.9216891Z > Task :build-deps:javapoet:jar
2026-12-10T11:25:22.9226624Z > Task :build-deps:layoutlib-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:25:22.9276509Z > Task :build-deps:layoutlib-api:compileKotlin NO-SOURCE
2026-12-10T11:25:22.9310024Z > Task :editor:api:packageDebugResources
2026-12-10T11:25:23.0109292Z > Task :editor:impl:generateDebugResources
2026-12-10T11:25:23.2151489Z > Task :editor:impl:packageDebugResources
2026-12-10T11:25:23.2186476Z > Task :editor:treesitter:generateDebugResources
2026-12-10T11:25:23.2213838Z > Task :editor:treesitter:packageDebugResources
2026-12-10T11:25:23.3128594Z > Task :java:javac-services:generateDebugResources
2026-12-10T11:25:23.3175650Z > Task :java:javac-services:packageDebugResources
2026-12-10T11:25:23.3235130Z > Task :java:lsp:generateDebugResources
2026-12-10T11:25:23.3316442Z > Task :java:lsp:packageDebugResources
2026-12-10T11:25:23.3336281Z > Task :logging:idestats:generateDebugResources
2026-12-10T11:25:23.3396394Z > Task :core:app:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:23.3459566Z > Task :logging:idestats:packageDebugResources
2026-12-10T11:25:23.3509245Z > Task :logging:logsender:generateDebugResources
2026-12-10T11:25:23.3528078Z 
2026-12-10T11:25:23.3588317Z > Task :utilities:flashbar:compileDebugKotlin
2026-12-10T11:25:23.3647203Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:91:19 'getRealSize(Point!): Unit' is deprecated. Deprecated in Java
2026-12-10T11:25:23.3668849Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:97:38 'getter for defaultDisplay: Display!' is deprecated. Deprecated in Java
2026-12-10T11:25:23.3728596Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:99:18 'getSize(Point!): Unit' is deprecated. Deprecated in Java
2026-12-10T11:25:23.4126177Z 
2026-12-10T11:25:23.4166804Z > Task :logging:logsender:packageDebugResources
2026-12-10T11:25:23.4167867Z > Task :termux:application:generateDebugResources
2026-12-10T11:25:23.5146550Z > Task :termux:application:packageDebugResources
2026-12-10T11:25:24.3136910Z > Task :logging:logger:compileJava
2026-12-10T11:25:24.4157200Z > Task :build-deps:layoutlib-api:compileJava
2026-12-10T11:25:24.4189397Z > Task :build-deps:layoutlib-api:processResources NO-SOURCE
2026-12-10T11:25:24.4198103Z > Task :build-deps:layoutlib-api:classes
2026-12-10T11:25:24.4226291Z > Task :build-deps:layoutlib-api:jar
2026-12-10T11:25:24.7146496Z > Task :logging:logger:classes
2026-12-10T11:25:24.7176857Z > Task :logging:logger:jar
2026-12-10T11:25:24.8126912Z > Task :build-deps:jdk-compiler:compileProperties
2026-12-10T11:25:28.2117898Z 
2026-12-10T11:25:28.2150990Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:35: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:28.2206638Z import java.security.AccessControlContext;
2026-12-10T11:25:28.2207299Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:25:28.2293734Z                     ^
2026-12-10T11:25:28.2307892Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:36: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:28.2396629Z import java.security.AccessController;
2026-12-10T11:25:28.2486446Z                     ^
2026-12-10T11:25:30.6114863Z 
2026-12-10T11:25:30.6148973Z > Task :utilities:flashbar:compileDebugJavaWithJavac
2026-12-10T11:25:30.7139105Z > Task :termux:emulator:generateDebugResources
2026-12-10T11:25:30.8108733Z > Task :termux:emulator:packageDebugResources
2026-12-10T11:25:30.8136751Z > Task :termux:shared:generateDebugResources
2026-12-10T11:25:30.9137381Z > Task :termux:shared:packageDebugResources
2026-12-10T11:25:31.0141247Z > Task :termux:view:generateDebugResources
2026-12-10T11:25:31.0176618Z > Task :termux:view:packageDebugResources
2026-12-10T11:25:31.0187956Z > Task :utilities:preferences:generateDebugResources
2026-12-10T11:25:31.1116405Z > Task :utilities:preferences:packageDebugResources
2026-12-10T11:25:31.1140141Z > Task :utilities:templates-api:generateDebugResources
2026-12-10T11:25:31.2128592Z > Task :utilities:templates-api:packageDebugResources
2026-12-10T11:25:31.2167365Z > Task :utilities:templates-impl:generateDebugResources
2026-12-10T11:25:31.3128311Z > Task :utilities:templates-impl:packageDebugResources
2026-12-10T11:25:31.4126720Z > Task :utilities:treeview:generateDebugResources
2026-12-10T11:25:31.4156636Z > Task :utilities:treeview:packageDebugResources
2026-12-10T11:25:31.4216208Z > Task :utilities:uidesigner:generateDebugResources
2026-12-10T11:25:31.7128425Z > Task :utilities:uidesigner:packageDebugResources
2026-12-10T11:25:31.7156692Z > Task :utilities:xml-inflater:generateDebugResources
2026-12-10T11:25:31.7216477Z > Task :utilities:xml-inflater:packageDebugResources
2026-12-10T11:25:31.7276406Z > Task :xml:aaptcompiler:generateDebugResources
2026-12-10T11:25:31.8109867Z > Task :xml:aaptcompiler:packageDebugResources
2026-12-10T11:25:31.8110844Z > Task :xml:lsp:generateDebugResources
2026-12-10T11:25:31.9137233Z > Task :xml:lsp:packageDebugResources
2026-12-10T11:25:31.9167661Z > Task :xml:resources-api:generateDebugResources
2026-12-10T11:25:31.9206613Z > Task :xml:resources-api:packageDebugResources
2026-12-10T11:25:31.9269674Z > Task :xml:utils:generateDebugResources
2026-12-10T11:25:32.0129094Z > Task :xml:utils:packageDebugResources
2026-12-10T11:25:32.0136476Z > Task :utilities:flashbar:bundleLibCompileToJarDebug
2026-12-10T11:25:32.0196924Z > Task :core:indexing-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.1109960Z > Task :core:projects:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.1153077Z > Task :xml:resources-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.1176638Z > Task :xml:resources-api:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.1206555Z > Task :java:javac-services:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.3126904Z > Task :java:javac-services:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.3167063Z > Task :xml:aaptcompiler:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.3206759Z > Task :xml:aaptcompiler:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.3266546Z > Task :xml:utils:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.4136659Z > Task :xml:utils:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.4166485Z > Task :core:projects:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.4196391Z > Task :core:indexing-api:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.5137005Z > Task :core:lsp-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.5186750Z > Task :core:indexing-core:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.5241587Z > Task :core:indexing-core:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.5253643Z > Task :core:lsp-models:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.5280703Z > Task :core:lsp-models:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.6142636Z > Task :utilities:preferences:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.6156856Z > Task :utilities:preferences:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.6186898Z > Task :core:lsp-api:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.7112020Z > Task :editor:impl:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.7126739Z > Task :editor:api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.7156579Z > Task :editor:treesitter:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.7186492Z > Task :editor:api:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.7187465Z > Task :editor:treesitter:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.8137083Z > Task :java:lsp:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.8158530Z > Task :xml:lsp:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:32.8176760Z > Task :java:lsp:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.9116599Z > Task :xml:lsp:dataBindingGenBaseClassesDebug
2026-12-10T11:25:32.9171115Z > Task :editor:impl:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.0167263Z > Task :termux:application:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.0187936Z > Task :logging:idestats:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.0247733Z > Task :termux:emulator:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.0287814Z > Task :logging:idestats:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.1140128Z > Task :termux:emulator:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.1141704Z > Task :termux:shared:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.1167214Z > Task :utilities:templates-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.2166690Z > Task :utilities:templates-api:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.2200849Z > Task :termux:view:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.2276606Z > Task :termux:view:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.2326498Z > Task :utilities:templates-impl:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.3166847Z > Task :termux:shared:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.4116842Z > Task :termux:application:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.4181370Z > Task :utilities:templates-impl:dataBindingGenBaseClassesDebug
2026-12-10T11:25:33.7126862Z > Task :utilities:uidesigner:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.7186659Z > Task :utilities:shared:compileKotlin
2026-12-10T11:25:33.7229002Z > Task :utilities:treeview:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:33.7276652Z > Task :utilities:xml-inflater:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:25:34.3110059Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/shared/src/main/java/com/itsaky/androidide/utils/Cache.java uses or overrides a deprecated API.
2026-12-10T11:25:34.3111111Z 
2026-12-10T11:25:34.3136723Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:25:34.3137334Z > Task :utilities:shared:compileJava
2026-12-10T11:25:34.3159614Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/shared/src/main/java/com/itsaky/androidide/utils/ServiceLoader.java uses unchecked or unsafe operations.
2026-12-10T11:25:34.3161037Z 
2026-12-10T11:25:34.3176526Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:25:34.3177194Z > Task :utilities:shared:classes
2026-12-10T11:25:34.3206205Z > Task :utilities:shared:jar
2026-12-10T11:25:37.2108034Z > Task :event:eventbus-events:compileDebugKotlin
2026-12-10T11:25:38.2127468Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus-events/src/main/java/com/itsaky/androidide/eventbus/events/Event.java uses unchecked or unsafe operations.
2026-12-10T11:25:38.2128549Z 
2026-12-10T11:25:38.2180848Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:25:38.2181541Z > Task :event:eventbus-events:compileDebugJavaWithJavac
2026-12-10T11:25:38.3108625Z 
2026-12-10T11:25:38.3136688Z > Task :xml:dom:compileKotlin
2026-12-10T11:25:39.2156896Z > Task :event:eventbus-events:bundleLibCompileToJarDebug
2026-12-10T11:25:39.4117867Z > Task :utilities:lookup:kaptGenerateStubsKotlin
2026-12-10T11:25:39.8110331Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:145: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:39.8111884Z 
2026-12-10T11:25:39.8126401Z         final AccessControlContext acc;
2026-12-10T11:25:39.8127401Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:25:39.8156449Z               ^
2026-12-10T11:25:39.8158509Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:150: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:39.8186691Z                 AccessControlContext acc) {
2026-12-10T11:25:39.8211635Z                 ^
2026-12-10T11:25:39.8237617Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:161: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:25:39.8266040Z                 AccessControlContext acc) {
2026-12-10T11:25:39.8296289Z                 ^
2026-12-10T11:25:39.8297950Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:202: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:39.8326290Z                     result = AccessController.doPrivileged(pa, acc);
2026-12-10T11:25:39.8356089Z                              ^
2026-12-10T11:25:39.8387397Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:248: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:25:39.8389216Z                     p = AccessController.doPrivileged(pa, acc);
2026-12-10T11:25:39.8416140Z                         ^
2026-12-10T11:25:40.9116084Z 
2026-12-10T11:25:40.9134099Z > Task :xml:dom:compileJava
2026-12-10T11:25:41.5126936Z > Task :xml:dom:classes
2026-12-10T11:25:41.6126946Z > Task :xml:dom:jar
2026-12-10T11:25:41.8126709Z Note: Some input files use or override a deprecated API.
2026-12-10T11:25:41.8127181Z 
2026-12-10T11:25:41.8156445Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:25:41.8157040Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:25:41.8216511Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:25:41.8246385Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:25:41.8306251Z 7 warnings
2026-12-10T11:25:42.1116172Z 
2026-12-10T11:25:42.1166812Z > Task :build-deps:javac:compileJava NO-SOURCE
2026-12-10T11:25:42.1196534Z > Task :build-deps:javac:processResources NO-SOURCE
2026-12-10T11:25:42.1286573Z > Task :build-deps:javac:classes UP-TO-DATE
2026-12-10T11:25:42.1346467Z > Task :build-deps:javac:jar
2026-12-10T11:25:42.1400230Z > Task :build-deps:jdk-compiler:processResources
2026-12-10T11:25:42.1466412Z > Task :build-deps:jdk-compiler:classes
2026-12-10T11:25:43.2166660Z > Task :build-deps:jdk-compiler:jar
2026-12-10T11:25:43.2277013Z > Task :build-deps:java-compiler:processResources NO-SOURCE
2026-12-10T11:25:43.2286465Z > Task :build-deps:java-compiler:classes
2026-12-10T11:25:43.5126485Z > Task :build-deps:java-compiler:jar
2026-12-10T11:25:43.5179189Z > Task :build-deps:google-java-format:preBuild UP-TO-DATE
2026-12-10T11:25:43.5226566Z > Task :build-deps:google-java-format:preDebugBuild UP-TO-DATE
2026-12-10T11:25:43.6116791Z > Task :build-deps:google-java-format:generateDebugResValues
2026-12-10T11:25:43.6176543Z > Task :build-deps:google-java-format:extractDebugSupportedLocales
2026-12-10T11:25:43.6177344Z > Task :build-deps:appintro:preBuild UP-TO-DATE
2026-12-10T11:25:43.6206682Z > Task :build-deps:appintro:preDebugBuild UP-TO-DATE
2026-12-10T11:25:43.6286721Z > Task :build-deps:appintro:generateDebugResValues
2026-12-10T11:25:43.7157030Z > Task :build-deps:appintro:extractDebugSupportedLocales
2026-12-10T11:25:43.7196829Z > Task :build-deps:google-java-format:generateDebugResources
2026-12-10T11:25:43.8116991Z > Task :build-deps:google-java-format:packageDebugResources
2026-12-10T11:25:43.8176709Z > Task :build-deps:appintro:generateDebugResources
2026-12-10T11:25:44.3156974Z > Task :build-deps:appintro:packageDebugResources
2026-12-10T11:25:45.4145755Z > Task :build-deps:google-java-format:writeDebugAarMetadata
2026-12-10T11:25:45.4176497Z > Task :build-deps:appintro:writeDebugAarMetadata
2026-12-10T11:25:45.4206336Z > Task :build-deps:google-java-format:extractDeepLinksDebug
2026-12-10T11:25:45.4207010Z 
2026-12-10T11:25:45.4283843Z > Task :tooling:model:compileKotlin
2026-12-10T11:25:45.4327810Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:120:7 'androidTestSourceProvider: DefaultSourceProvider?' is deprecated. Contained in deviceTestSourceProviders
2026-12-10T11:25:45.4386017Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:120:50 'androidTestSourceProvider: SourceProvider?' is deprecated. Contained in deviceTestSourceProviders
2026-12-10T11:25:45.4412919Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:123:7 'unitTestSourceProvider: DefaultSourceProvider?' is deprecated. Contained in hostTestSourceProviders
2026-12-10T11:25:45.4488066Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:123:47 'unitTestSourceProvider: SourceProvider?' is deprecated. Contained in hostTestSourceProviders
2026-12-10T11:25:45.5107239Z 
2026-12-10T11:25:45.5153853Z > Task :build-deps:appintro:extractDeepLinksDebug
2026-12-10T11:25:45.6128320Z > Task :tooling:model:compileJava NO-SOURCE
2026-12-10T11:25:45.7126606Z > Task :utilities:lookup:kaptKotlin
2026-12-10T11:25:45.8116917Z > Task :build-deps:google-java-format:processDebugManifest
2026-12-10T11:25:47.0136620Z > Task :tooling:model:classes UP-TO-DATE
2026-12-10T11:25:47.0188036Z > Task :tooling:model:jar
2026-12-10T11:25:47.0246844Z > Task :tooling:model:copyToTestDir NO-SOURCE
2026-12-10T11:25:48.0128465Z > Task :utilities:lookup:compileKotlin
2026-12-10T11:25:48.1127678Z > Task :utilities:lookup:compileJava
2026-12-10T11:25:48.1136184Z > Task :utilities:lookup:classes
2026-12-10T11:25:48.1138345Z > Task :utilities:lookup:jar
2026-12-10T11:25:48.2133397Z > Task :build-deps:appintro:processDebugManifest
2026-12-10T11:25:48.2166671Z > Task :core:app:generateDebugLocaleConfig
2026-12-10T11:25:48.7126683Z > Task :tooling:api:compileKotlin
2026-12-10T11:25:54.9146081Z 
2026-12-10T11:25:54.9236625Z > Task :core:common:compileDebugKotlin
2026-12-10T11:25:54.9315607Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/core/common/src/main/java/com/itsaky/androidide/tasks/TaskExecutor.kt:19:20 'ProgressDialog' is deprecated. Deprecated in Java
2026-12-10T11:25:56.8116170Z 
2026-12-10T11:25:56.8149191Z > Task :build-deps:google-java-format:parseDebugLocalResources
2026-12-10T11:25:56.9110953Z > Task :core:common:compileDebugJavaWithJavac
2026-12-10T11:25:56.9147755Z > Task :core:app:mergeDebugResources
2026-12-10T11:25:57.0146993Z > Task :build-deps:google-java-format:generateDebugRFile
2026-12-10T11:25:57.0206658Z > Task :core:common:bundleLibCompileToJarDebug
2026-12-10T11:25:57.2123508Z > Task :tooling:api:compileJava
2026-12-10T11:25:57.2136396Z > Task :build-deps:appintro:parseDebugLocalResources
2026-12-10T11:25:57.4146671Z > Task :build-deps:appintro:generateDebugRFile
2026-12-10T11:25:59.2108947Z > Task :build-deps:google-java-format:compileDebugLibraryResources
2026-12-10T11:25:59.2136562Z > Task :core:actions:kaptGenerateStubsDebugKotlin
2026-12-10T11:26:00.1108468Z > Task :build-deps:jdt:compileJava
2026-12-10T11:26:00.1136791Z > Task :build-deps:jdt:processResources NO-SOURCE
2026-12-10T11:26:00.1137839Z > Task :build-deps:jdt:classes
2026-12-10T11:26:00.2113266Z > Task :build-deps:jdt:jar
2026-12-10T11:26:01.1117192Z > Task :build-deps:appintro:compileDebugLibraryResources
2026-12-10T11:26:01.2127702Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/fuzzysearch/src/main/java/com/itsaky/androidide/fuzzysearch/algorithms/Utils.java uses unchecked or unsafe operations.
2026-12-10T11:26:01.2129016Z 
2026-12-10T11:26:01.2186571Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:26:01.2187252Z > Task :build-deps:fuzzysearch:compileJava
2026-12-10T11:26:01.2215962Z 
2026-12-10T11:26:01.2246723Z > Task :build-deps:fuzzysearch:processResources NO-SOURCE
2026-12-10T11:26:01.2306370Z > Task :build-deps:fuzzysearch:classes
2026-12-10T11:26:01.3126805Z > Task :build-deps:fuzzysearch:jar
2026-12-10T11:26:01.3186498Z > Task :build-deps:jdk-jdeps:compileProperties
2026-12-10T11:26:01.6116783Z > Task :core:actions:kaptDebugKotlin
2026-12-10T11:26:04.0108046Z > Task :tooling:impl:kaptGenerateStubsKotlin
2026-12-10T11:26:05.4111084Z > Task :tooling:api:classes
2026-12-10T11:26:05.5166845Z > Task :tooling:api:jar
2026-12-10T11:26:05.5226740Z > Task :tooling:impl:kaptKotlin
2026-12-10T11:26:06.0121521Z > Task :utilities:treeview:dataBindingGenBaseClassesDebug
2026-12-10T11:26:07.5147113Z > Task :utilities:xml-inflater:dataBindingGenBaseClassesDebug
2026-12-10T11:26:07.6116734Z > Task :utilities:uidesigner:dataBindingGenBaseClassesDebug
2026-12-10T11:26:07.7117881Z > Task :core:actions:compileDebugKotlin
2026-12-10T11:26:08.3128424Z > Task :build-deps:jdk-jdeps:compileJava
2026-12-10T11:26:08.3149090Z > Task :core:app:dataBindingGenBaseClassesDebug
2026-12-10T11:26:08.4123800Z > Task :build-deps:jdk-jdeps:processResources
2026-12-10T11:26:08.4136440Z > Task :build-deps:jdk-jdeps:classes
2026-12-10T11:26:08.5157003Z > Task :core:actions:extractDebugAnnotations
2026-12-10T11:26:08.6136830Z > Task :build-deps:jdk-jdeps:jar
2026-12-10T11:26:08.8137062Z > Task :build-deps:google-java-format:javaPreCompileDebug
2026-12-10T11:26:10.8129120Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2337: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier
2026-12-10T11:26:10.8131659Z 
2026-12-10T11:26:10.8156297Z > Task :build-deps:google-java-format:compileDebugJavaWithJavac
2026-12-10T11:26:10.8186619Z   abstract static class AnnotationOrModifier implements Comparable<AnnotationOrModifier> {
2026-12-10T11:26:10.8216004Z                   ^
2026-12-10T11:26:10.8279018Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2393: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations
2026-12-10T11:26:10.8306323Z   abstract static class DeclarationModifiersAndTypeAnnotations {
2026-12-10T11:26:10.8330682Z                   ^
2026-12-10T11:26:12.3126082Z 
2026-12-10T11:26:12.3156568Z > Task :core:actions:compileDebugJavaWithJavac
2026-12-10T11:26:12.3186603Z > Task :core:actions:mergeDebugGeneratedProguardFiles
2026-12-10T11:26:12.3246881Z > Task :core:actions:mergeDebugConsumerProguardFiles
2026-12-10T11:26:12.3306261Z > Task :core:actions:processDebugJavaRes
2026-12-10T11:26:12.3355952Z 
2026-12-10T11:26:12.3386508Z > Task :tooling:impl:compileKotlin
2026-12-10T11:26:12.3388047Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/internal/ProjectImpl.kt:81:30 Elvis operator (?:) always returns the left operand of non-nullable type DefaultProjectSyncIssues
2026-12-10T11:26:12.3390203Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/util/LogbackStatusListener.kt:22:33 'StatusPrinter' is deprecated. Deprecated in Java
2026-12-10T11:26:12.3392027Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/util/LogbackStatusListener.kt:47:5 'StatusPrinter' is deprecated. Deprecated in Java
2026-12-10T11:26:12.7128330Z 
2026-12-10T11:26:12.7154995Z > Task :core:actions:mergeDebugJavaResource
2026-12-10T11:26:12.7179888Z > Task :tooling:impl:compileJava
2026-12-10T11:26:12.7206294Z > Task :core:actions:syncDebugLibJars
2026-12-10T11:26:12.8108562Z > Task :core:actions:bundleDebugAar
2026-12-10T11:26:12.8126423Z > Task :core:actions:assembleDebug
2026-12-10T11:26:12.8127334Z > Task :tooling:impl:classes
2026-12-10T11:26:12.8156529Z > Task :tooling:impl:jar
2026-12-10T11:26:12.9119029Z Note: Some input files use or override a deprecated API.
2026-12-10T11:26:12.9119704Z 
2026-12-10T11:26:12.9126689Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:26:12.9206680Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:26:12.9207533Z > Task :build-deps:google-java-format:compileDebugJavaWithJavac
2026-12-10T11:26:12.9208881Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:26:12.9236397Z 2 warnings
2026-12-10T11:26:13.3116155Z 
2026-12-10T11:26:13.3136928Z > Task :build-deps:appintro:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:13.7137259Z > Task :build-deps:google-java-format:bundleLibCompileToJarDebug
2026-12-10T11:26:14.0109076Z > Task :build-deps:appintro:javaPreCompileDebug
2026-12-10T11:26:14.0126945Z > Task :build-deps:google-java-format:mergeDebugShaders
2026-12-10T11:26:14.0127804Z > Task :build-deps:google-java-format:compileDebugShaders NO-SOURCE
2026-12-10T11:26:14.0128568Z > Task :build-deps:google-java-format:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:14.1117559Z > Task :build-deps:google-java-format:packageDebugAssets
2026-12-10T11:26:14.1136654Z > Task :build-deps:appintro:mergeDebugShaders
2026-12-10T11:26:14.1156297Z > Task :build-deps:appintro:compileDebugShaders NO-SOURCE
2026-12-10T11:26:14.1186430Z > Task :build-deps:appintro:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:14.1199768Z > Task :build-deps:appintro:packageDebugAssets
2026-12-10T11:26:14.1216272Z > Task :build-deps:google-java-format:processDebugJavaRes
2026-12-10T11:26:14.2146890Z > Task :build-deps:google-java-format:mergeDebugJniLibFolders
2026-12-10T11:26:14.2205770Z > Task :build-deps:google-java-format:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:14.2236569Z > Task :build-deps:google-java-format:bundleLibRuntimeToJarDebug
2026-12-10T11:26:14.2269631Z > Task :build-deps:appintro:mergeDebugJniLibFolders
2026-12-10T11:26:14.3156923Z > Task :build-deps:appintro:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:14.3186773Z > Task :build-deps:google-java-format:copyDebugJniLibsProjectOnly
2026-12-10T11:26:15.8139775Z > Task :build-deps:appintro:copyDebugJniLibsProjectOnly
2026-12-10T11:26:21.1116757Z > Task :tooling:impl:shadowJar
2026-12-10T11:26:21.1146261Z > Task :tooling:impl:copyJar
2026-12-10T11:26:21.1229929Z > Task :core:actions:bundleLibCompileToJarDebug
2026-12-10T11:26:21.1316246Z > Task :core:app:generateDebugBuildConfig
2026-12-10T11:26:21.1396357Z > Task :core:app:generateSafeArgsDebug
2026-12-10T11:26:21.1447024Z > Task :annotation:annotations:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:21.2127168Z > Task :annotation:annotations:processResources NO-SOURCE
2026-12-10T11:26:21.2186605Z > Task :annotation:processors:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:21.2276487Z > Task :annotation:processors:processResources NO-SOURCE
2026-12-10T11:26:21.2331052Z > Task :core:actions:compileDebugLibraryResources
2026-12-10T11:26:21.2356325Z > Task :core:common:writeDebugAarMetadata
2026-12-10T11:26:21.2416528Z > Task :core:indexing-api:writeDebugAarMetadata
2026-12-10T11:26:21.3146727Z > Task :core:indexing-core:writeDebugAarMetadata
2026-12-10T11:26:21.3176449Z > Task :core:lsp-api:writeDebugAarMetadata
2026-12-10T11:26:21.3236525Z > Task :core:lsp-models:writeDebugAarMetadata
2026-12-10T11:26:21.3326519Z > Task :core:projects:writeDebugAarMetadata
2026-12-10T11:26:21.3416726Z > Task :core:resources:writeDebugAarMetadata
2026-12-10T11:26:21.4136658Z > Task :editor:api:writeDebugAarMetadata
2026-12-10T11:26:21.4196529Z > Task :editor:impl:writeDebugAarMetadata
2026-12-10T11:26:21.4246418Z > Task :editor:treesitter:writeDebugAarMetadata
2026-12-10T11:26:21.4327030Z > Task :event:eventbus-android:writeDebugAarMetadata
2026-12-10T11:26:21.4356561Z > Task :event:eventbus-events:writeDebugAarMetadata
2026-12-10T11:26:21.4446463Z > Task :java:javac-services:writeDebugAarMetadata
2026-12-10T11:26:21.4504978Z > Task :java:lsp:writeDebugAarMetadata
2026-12-10T11:26:21.4558775Z > Task :logging:idestats:writeDebugAarMetadata
2026-12-10T11:26:21.5127301Z > Task :logging:logsender:writeDebugAarMetadata
2026-12-10T11:26:21.5176982Z > Task :termux:application:writeDebugAarMetadata
2026-12-10T11:26:21.5256551Z > Task :termux:emulator:writeDebugAarMetadata
2026-12-10T11:26:21.5316467Z > Task :termux:shared:writeDebugAarMetadata
2026-12-10T11:26:21.5374461Z > Task :termux:view:writeDebugAarMetadata
2026-12-10T11:26:21.5456573Z > Task :utilities:flashbar:writeDebugAarMetadata
2026-12-10T11:26:21.5546625Z > Task :utilities:preferences:writeDebugAarMetadata
2026-12-10T11:26:21.5672636Z > Task :utilities:templates-api:writeDebugAarMetadata
2026-12-10T11:26:21.5746800Z > Task :utilities:templates-impl:writeDebugAarMetadata
2026-12-10T11:26:21.6170569Z > Task :utilities:treeview:writeDebugAarMetadata
2026-12-10T11:26:21.6196747Z > Task :utilities:uidesigner:writeDebugAarMetadata
2026-12-10T11:26:21.6256583Z > Task :utilities:xml-inflater:writeDebugAarMetadata
2026-12-10T11:26:21.6286462Z > Task :xml:aaptcompiler:writeDebugAarMetadata
2026-12-10T11:26:21.6316472Z > Task :xml:lsp:writeDebugAarMetadata
2026-12-10T11:26:21.6360639Z > Task :xml:resources-api:writeDebugAarMetadata
2026-12-10T11:26:21.6416540Z > Task :xml:utils:writeDebugAarMetadata
2026-12-10T11:26:21.6456300Z > Task :core:app:mapDebugSourceSetPaths
2026-12-10T11:26:21.8140019Z > Task :core:app:createDebugCompatibleScreenManifests
2026-12-10T11:26:21.9130694Z > Task :core:app:checkDebugAarMetadata
2026-12-10T11:26:21.9158550Z > Task :core:actions:extractDeepLinksDebug
2026-12-10T11:26:21.9176363Z > Task :core:app:extractDeepLinksDebug
2026-12-10T11:26:21.9206130Z > Task :annotation:annotations:compileKotlin
2026-12-10T11:26:21.9226559Z > Task :core:common:extractDeepLinksDebug
2026-12-10T11:26:21.9246444Z > Task :annotation:annotations:compileJava NO-SOURCE
2026-12-10T11:26:21.9261057Z > Task :annotation:annotations:classes UP-TO-DATE
2026-12-10T11:26:21.9336720Z > Task :annotation:annotations:jar
2026-12-10T11:26:22.0113869Z > Task :annotation:processors:compileKotlin NO-SOURCE
2026-12-10T11:26:22.3126850Z > Task :annotation:processors:compileJava
2026-12-10T11:26:22.3156717Z > Task :annotation:processors:classes
2026-12-10T11:26:22.3157730Z > Task :annotation:processors:jar
2026-12-10T11:26:22.3186526Z > Task :core:indexing-api:extractDeepLinksDebug
2026-12-10T11:26:22.4114017Z > Task :core:common:processDebugManifest
2026-12-10T11:26:22.4126552Z > Task :core:indexing-core:extractDeepLinksDebug
2026-12-10T11:26:22.4136676Z > Task :core:indexing-api:processDebugManifest
2026-12-10T11:26:22.4137608Z > Task :core:lsp-api:extractDeepLinksDebug
2026-12-10T11:26:22.4139104Z > Task :core:indexing-core:processDebugManifest
2026-12-10T11:26:22.4139857Z > Task :core:lsp-models:extractDeepLinksDebug
2026-12-10T11:26:22.4140551Z > Task :core:lsp-api:processDebugManifest
2026-12-10T11:26:22.4141245Z > Task :core:projects:extractDeepLinksDebug
2026-12-10T11:26:22.4141819Z > Task :core:lsp-models:processDebugManifest
2026-12-10T11:26:22.4142361Z > Task :core:resources:extractDeepLinksDebug
2026-12-10T11:26:22.5125540Z > Task :core:projects:processDebugManifest
2026-12-10T11:26:22.5126310Z > Task :core:resources:processDebugManifest
2026-12-10T11:26:22.5154028Z > Task :editor:api:extractDeepLinksDebug
2026-12-10T11:26:22.5216666Z > Task :editor:api:processDebugManifest
2026-12-10T11:26:22.5301236Z > Task :editor:impl:extractDeepLinksDebug
2026-12-10T11:26:22.5338577Z > Task :editor:treesitter:extractDeepLinksDebug
2026-12-10T11:26:22.5360874Z > Task :editor:impl:processDebugManifest
2026-12-10T11:26:22.5376192Z > Task :event:eventbus-android:extractDeepLinksDebug
2026-12-10T11:26:22.5483207Z > Task :editor:treesitter:processDebugManifest
2026-12-10T11:26:22.5516422Z > Task :build-deps:appintro:compileDebugKotlin
2026-12-10T11:26:22.5601019Z > Task :event:eventbus-events:extractDeepLinksDebug
2026-12-10T11:26:22.5666263Z > Task :build-deps:appintro:compileDebugJavaWithJavac NO-SOURCE
2026-12-10T11:26:22.5710120Z > Task :event:eventbus-android:processDebugManifest
2026-12-10T11:26:22.5713474Z > Task :java:javac-services:extractDeepLinksDebug
2026-12-10T11:26:22.5746292Z > Task :build-deps:appintro:bundleLibCompileToJarDebug
2026-12-10T11:26:22.5747218Z > Task :event:eventbus-events:processDebugManifest
2026-12-10T11:26:22.5747901Z > Task :build-deps:appintro:processDebugJavaRes
2026-12-10T11:26:22.6108275Z > Task :java:lsp:extractDeepLinksDebug
2026-12-10T11:26:22.6109349Z > Task :java:javac-services:processDebugManifest
2026-12-10T11:26:22.6110112Z > Task :build-deps:appintro:bundleLibRuntimeToJarDebug
2026-12-10T11:26:22.6110926Z > Task :logging:idestats:extractDeepLinksDebug
2026-12-10T11:26:22.6111693Z > Task :java:lsp:processDebugManifest
2026-12-10T11:26:22.6112401Z > Task :logging:logsender:extractDeepLinksDebug
2026-12-10T11:26:22.6113219Z > Task :logging:idestats:processDebugManifest
2026-12-10T11:26:22.6113956Z > Task :termux:application:extractDeepLinksDebug
2026-12-10T11:26:22.6114656Z > Task :termux:emulator:extractDeepLinksDebug
2026-12-10T11:26:22.6115517Z > Task :logging:logsender:processDebugManifest
2026-12-10T11:26:22.6116491Z > Task :termux:shared:extractDeepLinksDebug
2026-12-10T11:26:22.6117176Z > Task :termux:emulator:processDebugManifest
2026-12-10T11:26:22.6117914Z > Task :termux:application:processDebugManifest
2026-12-10T11:26:22.6118643Z > Task :termux:shared:processDebugManifest
2026-12-10T11:26:22.6119380Z > Task :termux:view:extractDeepLinksDebug
2026-12-10T11:26:22.7129541Z > Task :termux:view:processDebugManifest
2026-12-10T11:26:22.7146713Z > Task :utilities:flashbar:extractDeepLinksDebug
2026-12-10T11:26:22.7156424Z > Task :utilities:preferences:extractDeepLinksDebug
2026-12-10T11:26:22.7186587Z > Task :utilities:flashbar:processDebugManifest
2026-12-10T11:26:22.7206668Z > Task :utilities:templates-api:extractDeepLinksDebug
2026-12-10T11:26:22.7246363Z > Task :utilities:preferences:processDebugManifest
2026-12-10T11:26:22.7247283Z > Task :utilities:templates-impl:extractDeepLinksDebug
2026-12-10T11:26:22.8150418Z > Task :utilities:templates-api:processDebugManifest
2026-12-10T11:26:22.8176995Z > Task :utilities:treeview:extractDeepLinksDebug
2026-12-10T11:26:22.8202307Z > Task :utilities:templates-impl:processDebugManifest
2026-12-10T11:26:22.8203323Z > Task :utilities:treeview:processDebugManifest
2026-12-10T11:26:22.8204106Z > Task :utilities:uidesigner:extractDeepLinksDebug
2026-12-10T11:26:22.8204849Z > Task :utilities:uidesigner:processDebugManifest
2026-12-10T11:26:22.8205828Z > Task :utilities:xml-inflater:extractDeepLinksDebug
2026-12-10T11:26:22.8206576Z > Task :xml:aaptcompiler:extractDeepLinksDebug
2026-12-10T11:26:22.8207689Z > Task :utilities:xml-inflater:processDebugManifest
2026-12-10T11:26:22.8208537Z > Task :xml:lsp:extractDeepLinksDebug
2026-12-10T11:26:22.8209253Z > Task :xml:aaptcompiler:processDebugManifest
2026-12-10T11:26:22.8210302Z > Task :xml:lsp:processDebugManifest
2026-12-10T11:26:22.8211103Z > Task :xml:resources-api:extractDeepLinksDebug
2026-12-10T11:26:22.9137540Z > Task :xml:utils:extractDeepLinksDebug
2026-12-10T11:26:22.9156775Z > Task :xml:resources-api:processDebugManifest
2026-12-10T11:26:22.9176941Z > Task :core:indexing-api:compileDebugLibraryResources
2026-12-10T11:26:22.9206707Z > Task :xml:utils:processDebugManifest
2026-12-10T11:26:22.9236373Z > Task :core:indexing-api:parseDebugLocalResources
2026-12-10T11:26:22.9266719Z > Task :core:common:compileDebugLibraryResources
2026-12-10T11:26:22.9267876Z > Task :core:projects:parseDebugLocalResources
2026-12-10T11:26:23.2108017Z 
2026-12-10T11:26:23.2111440Z > Task :core:app:processDebugMainManifest
2026-12-10T11:26:23.2137243Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/core/app/src/main/AndroidManifest.xml:32:5-37 Warning:
2026-12-10T11:26:23.2157401Z 	android:extractNativeLibs should not be specified in this source AndroidManifest.xml file. See https://d.android.com/guide/topics/manifest/application-element#extractNativeLibs for more information.
2026-12-10T11:26:23.2164431Z The AGP Upgrade Assistant can remove the attribute from the AndroidManifest.xml file and update the build file accordingly. See https://d.android.com/studio/build/agp-upgrade-assistant for more information.
2026-12-10T11:26:23.3116196Z 
2026-12-10T11:26:23.3133477Z > Task :core:app:processDebugManifest
2026-12-10T11:26:23.4126987Z > Task :java:javac-services:parseDebugLocalResources
2026-12-10T11:26:23.4128309Z > Task :core:app:processDebugManifestForPackage
2026-12-10T11:26:23.4156325Z > Task :xml:resources-api:parseDebugLocalResources
2026-12-10T11:26:23.4216357Z > Task :xml:resources-api:generateDebugRFile
2026-12-10T11:26:23.4224525Z > Task :xml:aaptcompiler:parseDebugLocalResources
2026-12-10T11:26:23.4286915Z > Task :xml:utils:parseDebugLocalResources
2026-12-10T11:26:23.4338717Z > Task :core:indexing-core:compileDebugLibraryResources
2026-12-10T11:26:23.4396254Z > Task :core:indexing-core:parseDebugLocalResources
2026-12-10T11:26:23.4406563Z > Task :xml:aaptcompiler:generateDebugRFile
2026-12-10T11:26:23.4469649Z > Task :core:lsp-api:compileDebugLibraryResources
2026-12-10T11:26:23.4516251Z > Task :core:lsp-api:parseDebugLocalResources
2026-12-10T11:26:23.5126705Z > Task :core:lsp-models:parseDebugLocalResources
2026-12-10T11:26:23.5166550Z > Task :utilities:preferences:parseDebugLocalResources
2026-12-10T11:26:23.5226528Z > Task :java:javac-services:generateDebugRFile
2026-12-10T11:26:23.5256515Z > Task :core:lsp-models:compileDebugLibraryResources
2026-12-10T11:26:23.5316429Z > Task :core:projects:compileDebugLibraryResources
2026-12-10T11:26:23.6108887Z > Task :xml:utils:generateDebugRFile
2026-12-10T11:26:23.6136879Z > Task :utilities:preferences:generateDebugRFile
2026-12-10T11:26:23.6138530Z > Task :editor:api:compileDebugLibraryResources
2026-12-10T11:26:23.6139236Z > Task :editor:api:parseDebugLocalResources
2026-12-10T11:26:23.6139875Z > Task :editor:impl:compileDebugLibraryResources
2026-12-10T11:26:23.7109574Z > Task :editor:impl:parseDebugLocalResources
2026-12-10T11:26:23.7126909Z > Task :editor:treesitter:parseDebugLocalResources
2026-12-10T11:26:23.7161067Z > Task :core:projects:generateDebugRFile
2026-12-10T11:26:23.7202026Z > Task :java:lsp:parseDebugLocalResources
2026-12-10T11:26:23.7223000Z > Task :core:resources:compileDebugLibraryResources
2026-12-10T11:26:23.7239204Z > Task :core:lsp-models:generateDebugRFile
2026-12-10T11:26:23.7257479Z > Task :editor:treesitter:compileDebugLibraryResources
2026-12-10T11:26:23.8118321Z > Task :event:eventbus-android:compileDebugLibraryResources
2026-12-10T11:26:23.8136497Z > Task :xml:lsp:parseDebugLocalResources
2026-12-10T11:26:23.8146738Z > Task :event:eventbus-events:compileDebugLibraryResources
2026-12-10T11:26:23.8157190Z > Task :java:javac-services:compileDebugLibraryResources
2026-12-10T11:26:23.8158064Z > Task :java:lsp:compileDebugLibraryResources
2026-12-10T11:26:23.8158839Z > Task :logging:idestats:compileDebugLibraryResources
2026-12-10T11:26:23.8159649Z > Task :logging:logsender:compileDebugLibraryResources
2026-12-10T11:26:23.8160358Z > Task :logging:idestats:parseDebugLocalResources
2026-12-10T11:26:23.8161068Z > Task :logging:logsender:parseDebugLocalResources
2026-12-10T11:26:23.8161749Z > Task :logging:logsender:generateDebugRFile
2026-12-10T11:26:23.8162428Z > Task :termux:application:compileDebugLibraryResources
2026-12-10T11:26:23.9116031Z > Task :termux:application:parseDebugLocalResources
2026-12-10T11:26:23.9137534Z > Task :termux:emulator:parseDebugLocalResources
2026-12-10T11:26:23.9167387Z > Task :termux:emulator:generateDebugRFile
2026-12-10T11:26:23.9176602Z > Task :core:indexing-api:generateDebugRFile
2026-12-10T11:26:23.9177555Z > Task :termux:shared:parseDebugLocalResources
2026-12-10T11:26:23.9179076Z > Task :termux:view:parseDebugLocalResources
2026-12-10T11:26:23.9179969Z > Task :core:lsp-api:generateDebugRFile
2026-12-10T11:26:24.0108699Z > Task :logging:idestats:generateDebugRFile
2026-12-10T11:26:24.1108420Z > Task :core:indexing-core:generateDebugRFile
2026-12-10T11:26:24.1126670Z > Task :termux:view:generateDebugRFile
2026-12-10T11:26:24.1161414Z > Task :termux:emulator:compileDebugLibraryResources
2026-12-10T11:26:24.1170209Z > Task :editor:api:generateDebugRFile
2026-12-10T11:26:24.2111671Z > Task :termux:shared:compileDebugLibraryResources
2026-12-10T11:26:24.2126786Z > Task :xml:lsp:generateDebugRFile
2026-12-10T11:26:24.2156932Z > Task :termux:view:compileDebugLibraryResources
2026-12-10T11:26:24.3111738Z > Task :utilities:flashbar:compileDebugLibraryResources
2026-12-10T11:26:24.3136519Z > Task :utilities:preferences:compileDebugLibraryResources
2026-12-10T11:26:24.3147381Z > Task :utilities:templates-api:compileDebugLibraryResources
2026-12-10T11:26:24.3176329Z > Task :editor:treesitter:generateDebugRFile
2026-12-10T11:26:24.3237424Z > Task :utilities:templates-impl:compileDebugLibraryResources
2026-12-10T11:26:24.3287675Z > Task :utilities:templates-api:parseDebugLocalResources
2026-12-10T11:26:24.3306360Z > Task :utilities:templates-impl:parseDebugLocalResources
2026-12-10T11:26:24.3326403Z > Task :termux:shared:generateDebugRFile
2026-12-10T11:26:24.3352400Z > Task :utilities:treeview:compileDebugLibraryResources
2026-12-10T11:26:24.4108000Z > Task :java:lsp:generateDebugRFile
2026-12-10T11:26:24.4156832Z > Task :utilities:templates-api:generateDebugRFile
2026-12-10T11:26:24.4216700Z > Task :utilities:treeview:parseDebugLocalResources
2026-12-10T11:26:24.5108695Z > Task :termux:application:generateDebugRFile
2026-12-10T11:26:24.5136639Z > Task :utilities:treeview:generateDebugRFile
2026-12-10T11:26:24.5159480Z > Task :utilities:uidesigner:compileDebugLibraryResources
2026-12-10T11:26:24.5186330Z > Task :utilities:uidesigner:parseDebugLocalResources
2026-12-10T11:26:24.5187101Z > Task :utilities:xml-inflater:parseDebugLocalResources
2026-12-10T11:26:24.5229319Z > Task :utilities:xml-inflater:compileDebugLibraryResources
2026-12-10T11:26:24.5256480Z > Task :xml:aaptcompiler:compileDebugLibraryResources
2026-12-10T11:26:24.5289396Z > Task :utilities:templates-impl:generateDebugRFile
2026-12-10T11:26:24.5310382Z > Task :xml:lsp:compileDebugLibraryResources
2026-12-10T11:26:24.5346098Z > Task :xml:resources-api:compileDebugLibraryResources
2026-12-10T11:26:24.5347093Z > Task :core:indexing-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:24.5376147Z > Task :xml:utils:compileDebugLibraryResources
2026-12-10T11:26:24.6116773Z > Task :core:indexing-api:generateDebugBuildConfig
2026-12-10T11:26:24.6136270Z > Task :core:projects:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:24.6167093Z > Task :core:projects:generateDebugBuildConfig
2026-12-10T11:26:24.6186347Z > Task :java:javac-services:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:24.6196183Z > Task :java:javac-services:generateDebugBuildConfig
2026-12-10T11:26:24.6226558Z > Task :utilities:xml-inflater:generateDebugRFile
2026-12-10T11:26:24.6256161Z > Task :editor:impl:generateDebugRFile
2026-12-10T11:26:25.1131211Z > Task :xml:resources-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:25.1132376Z > Task :java:javac-services:javaPreCompileDebug
2026-12-10T11:26:25.1156616Z > Task :xml:resources-api:generateDebugBuildConfig
2026-12-10T11:26:25.1186207Z > Task :xml:resources-api:extractDebugProto
2026-12-10T11:26:25.3126708Z > Task :utilities:uidesigner:generateDebugRFile
2026-12-10T11:26:25.3146816Z > Task :xml:resources-api:extractIncludeDebugProto
2026-12-10T11:26:25.8126905Z > Task :xml:resources-api:extractProto
2026-12-10T11:26:26.0126703Z > Task :xml:resources-api:generateDebugProto
2026-12-10T11:26:27.3116753Z > Task :xml:resources-api:javaPreCompileDebug
2026-12-10T11:26:27.3206998Z > Task :xml:aaptcompiler:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:27.3219875Z > Task :xml:aaptcompiler:generateDebugBuildConfig
2026-12-10T11:26:27.3282587Z > Task :xml:aaptcompiler:javaPreCompileDebug
2026-12-10T11:26:27.4206965Z > Task :xml:utils:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:27.4232806Z > Task :xml:utils:generateDebugBuildConfig
2026-12-10T11:26:27.4281717Z > Task :xml:utils:javaPreCompileDebug
2026-12-10T11:26:27.4296367Z > Task :core:projects:javaPreCompileDebug
2026-12-10T11:26:27.4346477Z > Task :core:indexing-api:javaPreCompileDebug
2026-12-10T11:26:27.4407120Z > Task :core:indexing-core:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:27.4451103Z > Task :core:indexing-core:generateDebugBuildConfig
2026-12-10T11:26:27.4486271Z > Task :core:indexing-core:javaPreCompileDebug
2026-12-10T11:26:27.4546340Z > Task :core:lsp-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:27.5136518Z > Task :core:lsp-api:generateDebugBuildConfig
2026-12-10T11:26:27.5166484Z > Task :core:lsp-models:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:27.5201528Z > Task :core:lsp-models:generateDebugBuildConfig
2026-12-10T11:26:31.3108307Z > Task :java:javac-services:compileDebugKotlin
2026-12-10T11:26:32.2136868Z > Task :core:lsp-models:compileDebugKotlin
2026-12-10T11:26:32.2146453Z > Task :core:app:processDebugResources
2026-12-10T11:26:32.3137025Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:26:32.3137541Z 
2026-12-10T11:26:32.3138626Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:26:32.3156445Z > Task :java:javac-services:compileDebugJavaWithJavac
2026-12-10T11:26:32.3165853Z 
2026-12-10T11:26:32.3196594Z > Task :utilities:preferences:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:32.3206198Z > Task :core:lsp-models:javaPreCompileDebug
2026-12-10T11:26:32.3206819Z > Task :java:javac-services:bundleLibCompileToJarDebug
2026-12-10T11:26:32.3207449Z > Task :utilities:preferences:generateDebugBuildConfig
2026-12-10T11:26:32.7126904Z > Task :core:lsp-models:compileDebugJavaWithJavac
2026-12-10T11:26:32.7157057Z > Task :core:lsp-models:bundleLibCompileToJarDebug
2026-12-10T11:26:32.8126960Z > Task :utilities:preferences:javaPreCompileDebug
2026-12-10T11:26:32.8168385Z > Task :core:lsp-api:javaPreCompileDebug
2026-12-10T11:26:32.8186792Z > Task :editor:api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:32.8256342Z > Task :editor:api:generateDebugBuildConfig
2026-12-10T11:26:32.8286249Z > Task :editor:impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:32.9121820Z > Task :editor:api:javaPreCompileDebug
2026-12-10T11:26:32.9186705Z > Task :editor:impl:generateDebugBuildConfig
2026-12-10T11:26:32.9230503Z > Task :annotation:processors-ksp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:33.0109447Z > Task :annotation:processors-ksp:processResources NO-SOURCE
2026-12-10T11:26:33.0158870Z > Task :editor:treesitter:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:33.0206511Z > Task :editor:treesitter:generateDebugBuildConfig
2026-12-10T11:26:33.0256365Z > Task :editor:treesitter:javaPreCompileDebug
2026-12-10T11:26:33.0316904Z > Task :java:lsp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:33.0346609Z > Task :java:lsp:generateDebugBuildConfig
2026-12-10T11:26:33.0360705Z > Task :java:lsp:javaPreCompileDebug
2026-12-10T11:26:33.0386560Z > Task :xml:lsp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:33.0387239Z > Task :xml:lsp:generateDebugBuildConfig
2026-12-10T11:26:33.1126601Z > Task :xml:lsp:javaPreCompileDebug
2026-12-10T11:26:33.1186689Z > Task :logging:idestats:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:33.1206568Z > Task :logging:idestats:generateDebugBuildConfig
2026-12-10T11:26:33.1216079Z > Task :logging:idestats:javaPreCompileDebug
2026-12-10T11:26:33.8119246Z > Task :logging:logsender:compileDebugAidl
2026-12-10T11:26:33.8158282Z > Task :logging:logsender:generateDebugBuildConfig
2026-12-10T11:26:33.9136889Z > Task :annotation:processors-ksp:kaptGenerateStubsKotlin
2026-12-10T11:26:33.9166815Z > Task :logging:logsender:javaPreCompileDebug
2026-12-10T11:26:34.2126803Z > Task :annotation:processors-ksp:kaptKotlin
2026-12-10T11:26:34.3132719Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logsender/src/main/java/com/itsaky/androidide/logsender/LogSenderService.java uses or overrides a deprecated API.
2026-12-10T11:26:34.3133801Z 
2026-12-10T11:26:34.3142292Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:26:34.3189596Z > Task :logging:logsender:compileDebugJavaWithJavac
2026-12-10T11:26:34.3226169Z 
2026-12-10T11:26:34.3276365Z > Task :logging:logsender:bundleLibCompileToJarDebug
2026-12-10T11:26:34.3290140Z > Task :termux:application:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:34.4147213Z > Task :termux:application:generateDebugBuildConfig
2026-12-10T11:26:34.4214196Z > Task :termux:emulator:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:34.4276653Z > Task :termux:emulator:generateDebugBuildConfig
2026-12-10T11:26:34.4366693Z > Task :termux:emulator:compileDebugKotlin NO-SOURCE
2026-12-10T11:26:34.4406179Z > Task :termux:emulator:javaPreCompileDebug
2026-12-10T11:26:35.1117465Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/emulator/src/main/java/com/termux/terminal/TerminalSession.java uses or overrides a deprecated API.
2026-12-10T11:26:35.1118519Z 
2026-12-10T11:26:35.1176530Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:26:35.1177242Z > Task :termux:emulator:compileDebugJavaWithJavac
2026-12-10T11:26:35.1265828Z 
2026-12-10T11:26:35.1326344Z > Task :termux:emulator:bundleLibCompileToJarDebug
2026-12-10T11:26:35.1386528Z > Task :termux:shared:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:35.1416443Z > Task :termux:shared:generateDebugBuildConfig
2026-12-10T11:26:35.1536548Z > Task :termux:view:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:35.1626429Z > Task :termux:view:generateDebugBuildConfig
2026-12-10T11:26:35.1716397Z > Task :termux:view:compileDebugKotlin NO-SOURCE
2026-12-10T11:26:35.1776327Z > Task :termux:view:javaPreCompileDebug
2026-12-10T11:26:35.7117439Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/view/src/main/java/com/termux/view/TerminalView.java uses or overrides a deprecated API.
2026-12-10T11:26:35.7118715Z 
2026-12-10T11:26:35.7170272Z > Task :termux:view:compileDebugJavaWithJavac
2026-12-10T11:26:35.7237159Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:26:35.8149679Z 
2026-12-10T11:26:35.8196802Z > Task :termux:view:bundleLibCompileToJarDebug
2026-12-10T11:26:35.8261165Z > Task :termux:shared:javaPreCompileDebug
2026-12-10T11:26:35.8286609Z > Task :termux:application:javaPreCompileDebug
2026-12-10T11:26:35.8347116Z > Task :utilities:templates-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:35.8421931Z > Task :utilities:templates-api:generateDebugBuildConfig
2026-12-10T11:26:35.8478457Z > Task :utilities:templates-api:javaPreCompileDebug
2026-12-10T11:26:35.8526539Z > Task :utilities:templates-impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:35.9117234Z > Task :utilities:templates-impl:generateDebugBuildConfig
2026-12-10T11:26:35.9146485Z > Task :utilities:templates-impl:javaPreCompileDebug
2026-12-10T11:26:35.9202344Z > Task :utilities:treeview:generateDebugBuildConfig
2026-12-10T11:26:35.9245057Z > Task :utilities:treeview:javaPreCompileDebug
2026-12-10T11:26:36.5109839Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/treeview/src/main/java/com/unnamed/b/atv/model/TreeNode.java uses unchecked or unsafe operations.
2026-12-10T11:26:36.5110889Z 
2026-12-10T11:26:36.5138435Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:26:36.5139137Z > Task :utilities:treeview:compileDebugJavaWithJavac
2026-12-10T11:26:36.5146056Z 
2026-12-10T11:26:36.5176576Z > Task :utilities:treeview:bundleLibCompileToJarDebug
2026-12-10T11:26:36.5207896Z > Task :utilities:uidesigner:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:36.5236969Z > Task :utilities:uidesigner:generateDebugBuildConfig
2026-12-10T11:26:36.5259859Z > Task :utilities:xml-inflater:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:26:36.5288733Z > Task :utilities:xml-inflater:generateDebugBuildConfig
2026-12-10T11:26:36.5320100Z > Task :utilities:uidesigner:javaPreCompileDebug
2026-12-10T11:26:36.5357288Z > Task :core:app:javaPreCompileDebug
2026-12-10T11:26:36.6108308Z > Task :utilities:preferences:compileDebugKotlin
2026-12-10T11:26:36.6177007Z > Task :core:app:addAndroidJarToAssets
2026-12-10T11:26:37.2146959Z > Task :annotation:processors-ksp:compileKotlin
2026-12-10T11:26:37.2156669Z > Task :utilities:preferences:compileDebugJavaWithJavac
2026-12-10T11:26:37.2216770Z > Task :annotation:processors-ksp:compileJava NO-SOURCE
2026-12-10T11:26:37.2238291Z > Task :annotation:processors-ksp:classes UP-TO-DATE
2026-12-10T11:26:37.2239318Z > Task :utilities:preferences:bundleLibCompileToJarDebug
2026-12-10T11:26:37.3146833Z > Task :annotation:processors-ksp:jar
2026-12-10T11:26:37.3183923Z > Task :editor:impl:javaPreCompileDebug
2026-12-10T11:26:37.3232648Z > Task :termux:shared:compileDebugKotlin NO-SOURCE
2026-12-10T11:26:38.6136855Z > Task :logging:idestats:compileDebugKotlin
2026-12-10T11:26:39.7107810Z 
2026-12-10T11:26:39.7126777Z Note: Some input files use or override a deprecated API.
2026-12-10T11:26:39.7127537Z > Task :termux:shared:compileDebugJavaWithJavac
2026-12-10T11:26:39.7156565Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:26:40.2116193Z 
2026-12-10T11:26:40.2136760Z > Task :logging:idestats:compileDebugJavaWithJavac
2026-12-10T11:26:40.2166302Z > Task :logging:idestats:bundleLibCompileToJarDebug
2026-12-10T11:26:40.3116558Z > Task :utilities:xml-inflater:javaPreCompileDebug
2026-12-10T11:26:40.3176486Z > Task :core:app:mergeDebugShaders
2026-12-10T11:26:40.3236343Z > Task :termux:shared:bundleLibCompileToJarDebug
2026-12-10T11:26:40.3237075Z > Task :core:app:compileDebugShaders NO-SOURCE
2026-12-10T11:26:40.4121892Z > Task :core:app:copyDebugToolingApiJar
2026-12-10T11:26:40.4154701Z > Task :core:app:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:40.4178722Z > Task :core:app:generateDebugInitScript
2026-12-10T11:26:42.0126992Z > Task :core:app:generateGradleWrapper
2026-12-10T11:26:42.0156624Z > Task :core:common:mergeDebugShaders
2026-12-10T11:26:42.0181493Z > Task :core:common:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.0203783Z > Task :core:common:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.1116897Z > Task :core:common:packageDebugAssets
2026-12-10T11:26:42.1168585Z > Task :core:indexing-api:mergeDebugShaders
2026-12-10T11:26:42.1216430Z > Task :core:indexing-api:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.1240099Z > Task :core:indexing-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.1298002Z > Task :core:indexing-api:packageDebugAssets
2026-12-10T11:26:42.1366514Z > Task :core:indexing-core:mergeDebugShaders
2026-12-10T11:26:42.2147128Z > Task :core:indexing-core:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.2166691Z > Task :core:indexing-core:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.2212667Z > Task :core:indexing-core:packageDebugAssets
2026-12-10T11:26:42.2277101Z > Task :core:lsp-api:mergeDebugShaders
2026-12-10T11:26:42.2326608Z > Task :core:lsp-api:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.2386306Z > Task :core:lsp-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.2386857Z > Task :core:lsp-api:packageDebugAssets
2026-12-10T11:26:42.2387312Z > Task :core:lsp-models:mergeDebugShaders
2026-12-10T11:26:42.2387902Z > Task :core:lsp-models:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.2388525Z > Task :core:lsp-models:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.2389079Z > Task :core:lsp-models:packageDebugAssets
2026-12-10T11:26:42.3116543Z > Task :core:projects:mergeDebugShaders
2026-12-10T11:26:42.3146486Z > Task :core:projects:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.3206357Z > Task :core:projects:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.3236155Z > Task :core:projects:packageDebugAssets
2026-12-10T11:26:42.3296154Z > Task :core:resources:mergeDebugShaders
2026-12-10T11:26:42.3376298Z > Task :core:resources:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.3420731Z > Task :core:resources:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.3456848Z > Task :core:resources:packageDebugAssets
2026-12-10T11:26:42.3519359Z > Task :editor:api:mergeDebugShaders
2026-12-10T11:26:42.3596347Z > Task :editor:api:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.3646352Z > Task :editor:api:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.3706218Z > Task :editor:api:packageDebugAssets
2026-12-10T11:26:42.3751159Z > Task :editor:impl:mergeDebugShaders
2026-12-10T11:26:42.3790070Z > Task :editor:impl:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.3806524Z > Task :editor:impl:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.4128575Z > Task :editor:impl:packageDebugAssets
2026-12-10T11:26:42.4186709Z > Task :editor:treesitter:mergeDebugShaders
2026-12-10T11:26:42.4237076Z > Task :editor:treesitter:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.4276531Z > Task :editor:treesitter:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.5123047Z > Task :editor:treesitter:packageDebugAssets
2026-12-10T11:26:42.5156565Z > Task :event:eventbus-android:mergeDebugShaders
2026-12-10T11:26:42.5206433Z > Task :event:eventbus-android:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.5256570Z > Task :event:eventbus-android:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.5276543Z > Task :event:eventbus-android:packageDebugAssets
2026-12-10T11:26:42.5336138Z > Task :event:eventbus-events:mergeDebugShaders
2026-12-10T11:26:42.5356241Z > Task :event:eventbus-events:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.5386200Z > Task :event:eventbus-events:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.5415879Z > Task :event:eventbus-events:packageDebugAssets
2026-12-10T11:26:42.5449575Z > Task :java:javac-services:mergeDebugShaders
2026-12-10T11:26:42.5479638Z > Task :java:javac-services:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.5507861Z > Task :java:javac-services:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.5520033Z > Task :java:javac-services:packageDebugAssets
2026-12-10T11:26:42.5539128Z > Task :java:lsp:mergeDebugShaders
2026-12-10T11:26:42.5576124Z > Task :java:lsp:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.5600654Z > Task :java:lsp:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.5620142Z > Task :java:lsp:packageDebugAssets
2026-12-10T11:26:42.5646408Z > Task :logging:idestats:mergeDebugShaders
2026-12-10T11:26:42.5706352Z > Task :logging:idestats:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.5724815Z > Task :logging:idestats:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.5746074Z > Task :logging:idestats:packageDebugAssets
2026-12-10T11:26:42.5806125Z > Task :logging:logsender:mergeDebugShaders
2026-12-10T11:26:42.5836251Z > Task :logging:logsender:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.5857868Z > Task :logging:logsender:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.5877450Z > Task :logging:logsender:packageDebugAssets
2026-12-10T11:26:42.5916449Z > Task :termux:application:mergeDebugShaders
2026-12-10T11:26:42.5946142Z > Task :termux:application:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.5986413Z > Task :termux:application:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.6126619Z > Task :termux:application:packageDebugAssets
2026-12-10T11:26:42.6168617Z > Task :termux:emulator:mergeDebugShaders
2026-12-10T11:26:42.6186316Z > Task :termux:emulator:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.6216280Z > Task :termux:emulator:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.6226361Z > Task :termux:emulator:packageDebugAssets
2026-12-10T11:26:42.6256629Z > Task :termux:shared:mergeDebugShaders
2026-12-10T11:26:42.6296451Z > Task :termux:shared:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.6316308Z > Task :termux:shared:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.6396163Z > Task :termux:shared:packageDebugAssets
2026-12-10T11:26:42.6426062Z > Task :termux:view:mergeDebugShaders
2026-12-10T11:26:42.6447642Z > Task :termux:view:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.6496106Z > Task :termux:view:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.6527353Z > Task :termux:view:packageDebugAssets
2026-12-10T11:26:42.7116982Z > Task :utilities:flashbar:mergeDebugShaders
2026-12-10T11:26:42.7146784Z > Task :utilities:flashbar:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.7185984Z > Task :utilities:flashbar:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.7216822Z > Task :utilities:flashbar:packageDebugAssets
2026-12-10T11:26:42.7246213Z > Task :utilities:preferences:mergeDebugShaders
2026-12-10T11:26:42.7284374Z > Task :utilities:preferences:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.7316704Z > Task :utilities:preferences:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.7336502Z > Task :utilities:preferences:packageDebugAssets
2026-12-10T11:26:42.8118603Z > Task :utilities:templates-api:mergeDebugShaders
2026-12-10T11:26:42.8139263Z > Task :utilities:templates-api:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.8166875Z > Task :utilities:templates-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.9126711Z > Task :utilities:templates-api:packageDebugAssets
2026-12-10T11:26:42.9127769Z > Task :utilities:templates-impl:mergeDebugShaders
2026-12-10T11:26:42.9156675Z > Task :utilities:templates-impl:compileDebugShaders NO-SOURCE
2026-12-10T11:26:42.9186413Z > Task :utilities:templates-impl:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:42.9215715Z 
2026-12-10T11:26:42.9216363Z > Task :termux:application:compileDebugKotlin
2026-12-10T11:26:42.9247544Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/application/src/main/java/com/itsaky/androidide/activities/TerminalActivity.kt:78:36 The corresponding parameter in the supertype 'TermuxActivity' is named 'outState'. This may cause problems when calling this function with named arguments.
2026-12-10T11:26:43.1108152Z 
2026-12-10T11:26:43.1166764Z > Task :utilities:templates-impl:packageDebugAssets
2026-12-10T11:26:43.1206675Z > Task :utilities:treeview:mergeDebugShaders
2026-12-10T11:26:43.1216615Z > Task :utilities:treeview:compileDebugShaders NO-SOURCE
2026-12-10T11:26:43.8126620Z Note: Some input files use or override a deprecated API.
2026-12-10T11:26:43.8127418Z 
2026-12-10T11:26:43.8146829Z > Task :termux:application:compileDebugJavaWithJavac
2026-12-10T11:26:43.8147690Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:26:43.8148336Z 
2026-12-10T11:26:43.8169511Z > Task :utilities:treeview:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:43.8193398Z > Task :utilities:treeview:packageDebugAssets
2026-12-10T11:26:43.8194266Z > Task :termux:application:bundleLibCompileToJarDebug
2026-12-10T11:26:43.9126841Z > Task :utilities:uidesigner:mergeDebugShaders
2026-12-10T11:26:43.9156840Z > Task :utilities:uidesigner:compileDebugShaders NO-SOURCE
2026-12-10T11:26:43.9157915Z > Task :utilities:uidesigner:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:43.9186647Z > Task :utilities:uidesigner:packageDebugAssets
2026-12-10T11:26:43.9217007Z > Task :utilities:xml-inflater:mergeDebugShaders
2026-12-10T11:26:43.9236589Z > Task :utilities:xml-inflater:compileDebugShaders NO-SOURCE
2026-12-10T11:26:43.9246997Z > Task :utilities:xml-inflater:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:43.9276415Z > Task :utilities:xml-inflater:packageDebugAssets
2026-12-10T11:26:43.9306290Z > Task :xml:aaptcompiler:mergeDebugShaders
2026-12-10T11:26:43.9306973Z > Task :xml:aaptcompiler:compileDebugShaders NO-SOURCE
2026-12-10T11:26:43.9336356Z > Task :xml:aaptcompiler:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:43.9366213Z > Task :xml:aaptcompiler:packageDebugAssets
2026-12-10T11:26:43.9376213Z > Task :xml:lsp:mergeDebugShaders
2026-12-10T11:26:43.9396340Z > Task :xml:lsp:compileDebugShaders NO-SOURCE
2026-12-10T11:26:43.9408506Z > Task :xml:lsp:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:43.9409240Z > Task :xml:lsp:packageDebugAssets
2026-12-10T11:26:43.9410318Z > Task :xml:resources-api:mergeDebugShaders
2026-12-10T11:26:43.9411127Z > Task :xml:resources-api:compileDebugShaders NO-SOURCE
2026-12-10T11:26:43.9411913Z > Task :xml:resources-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:43.9412659Z > Task :xml:resources-api:packageDebugAssets
2026-12-10T11:26:43.9413296Z > Task :xml:utils:mergeDebugShaders
2026-12-10T11:26:43.9413933Z > Task :xml:utils:compileDebugShaders NO-SOURCE
2026-12-10T11:26:43.9414582Z > Task :xml:utils:generateDebugAssets UP-TO-DATE
2026-12-10T11:26:43.9415214Z > Task :xml:utils:packageDebugAssets
2026-12-10T11:26:44.1161805Z > Task :core:app:mergeDebugAssets
2026-12-10T11:26:45.2141548Z > Task :core:common:processDebugJavaRes
2026-12-10T11:26:45.2179714Z > Task :core:lsp-models:processDebugJavaRes
2026-12-10T11:26:45.2226376Z > Task :core:resources:processDebugJavaRes NO-SOURCE
2026-12-10T11:26:45.2230224Z > Task :event:eventbus-android:processDebugJavaRes NO-SOURCE
2026-12-10T11:26:45.3127597Z > Task :event:eventbus-events:processDebugJavaRes
2026-12-10T11:26:45.3136702Z > Task :java:javac-services:processDebugJavaRes
2026-12-10T11:26:45.3166255Z > Task :logging:idestats:processDebugJavaRes
2026-12-10T11:26:45.3167383Z > Task :logging:logsender:processDebugJavaRes NO-SOURCE
2026-12-10T11:26:45.3206413Z > Task :termux:application:processDebugJavaRes
2026-12-10T11:26:45.4176457Z > Task :termux:emulator:processDebugJavaRes NO-SOURCE
2026-12-10T11:26:45.4192670Z > Task :termux:shared:processDebugJavaRes NO-SOURCE
2026-12-10T11:26:45.4226580Z > Task :termux:view:processDebugJavaRes NO-SOURCE
2026-12-10T11:26:45.4237577Z > Task :utilities:flashbar:processDebugJavaRes
2026-12-10T11:26:45.4257364Z > Task :utilities:preferences:processDebugJavaRes
2026-12-10T11:26:45.4286248Z > Task :utilities:treeview:processDebugJavaRes NO-SOURCE
2026-12-10T11:26:45.5117802Z > Task :core:app:compressDebugAssets
2026-12-10T11:26:45.5146648Z > Task :core:app:l8DexDesugarLibDebug
2026-12-10T11:26:45.6125760Z > Task :core:app:desugarDebugFileDependencies
2026-12-10T11:26:45.7116846Z > Task :core:app:mergeDebugStartupProfile
2026-12-10T11:26:45.7146474Z > Task :core:actions:bundleLibRuntimeToJarDebug
2026-12-10T11:26:45.7176361Z > Task :core:app:checkDebugDuplicateClasses
2026-12-10T11:26:45.7194633Z > Task :core:lsp-models:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.2127057Z > Task :core:common:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.2177802Z > Task :core:resources:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.2186157Z > Task :event:eventbus-android:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.2186893Z > Task :event:eventbus-events:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.2187555Z > Task :java:javac-services:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.2188188Z > Task :utilities:flashbar:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.3108430Z > Task :utilities:preferences:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.6137224Z > Task :logging:idestats:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.8129916Z > Task :termux:application:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.8176738Z > Task :termux:emulator:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.8178167Z > Task :termux:shared:bundleLibRuntimeToJarDebug
2026-12-10T11:26:46.8206470Z > Task :termux:view:bundleLibRuntimeToJarDebug
2026-12-10T11:26:51.5122579Z > Task :utilities:treeview:bundleLibRuntimeToJarDebug
2026-12-10T11:26:51.8136577Z > Task :logging:logsender:bundleLibRuntimeToJarDebug
2026-12-10T11:26:52.0136549Z > Task :core:actions:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.0196492Z > Task :core:app:setupAapt2
2026-12-10T11:26:53.1116802Z > Task :core:app:mergeDebugJniLibFolders
2026-12-10T11:26:53.1136553Z > Task :core:common:mergeDebugJniLibFolders
2026-12-10T11:26:53.1146272Z > Task :core:common:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.1166656Z > Task :core:common:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.1196453Z > Task :core:indexing-api:mergeDebugJniLibFolders
2026-12-10T11:26:53.1206200Z > Task :core:indexing-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.1226328Z > Task :core:indexing-api:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.1254292Z > Task :core:indexing-core:mergeDebugJniLibFolders
2026-12-10T11:26:53.1286262Z > Task :core:indexing-core:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.1302890Z > Task :core:indexing-core:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.1316361Z > Task :core:lsp-api:mergeDebugJniLibFolders
2026-12-10T11:26:53.2136788Z > Task :core:lsp-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.2156662Z > Task :core:lsp-api:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.2196510Z > Task :core:lsp-models:mergeDebugJniLibFolders
2026-12-10T11:26:53.2226205Z > Task :core:lsp-models:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.2256200Z > Task :core:lsp-models:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.2306312Z > Task :core:projects:mergeDebugJniLibFolders
2026-12-10T11:26:53.2376250Z > Task :core:projects:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.2406116Z > Task :core:projects:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.2422680Z > Task :core:resources:mergeDebugJniLibFolders
2026-12-10T11:26:53.2423472Z > Task :core:resources:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.2476340Z > Task :core:resources:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.2477158Z > Task :editor:api:mergeDebugJniLibFolders
2026-12-10T11:26:53.2516456Z > Task :editor:api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.2546119Z > Task :editor:api:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.3114214Z > Task :editor:impl:mergeDebugJniLibFolders
2026-12-10T11:26:53.3146351Z > Task :editor:impl:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.3156659Z > Task :editor:impl:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.3176228Z > Task :editor:treesitter:mergeDebugJniLibFolders
2026-12-10T11:26:53.3176936Z > Task :editor:treesitter:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.3177614Z > Task :editor:treesitter:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.3178270Z > Task :event:eventbus-android:mergeDebugJniLibFolders
2026-12-10T11:26:53.3179006Z > Task :event:eventbus-android:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.3179734Z > Task :event:eventbus-android:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.3180417Z > Task :event:eventbus-events:mergeDebugJniLibFolders
2026-12-10T11:26:53.3181468Z > Task :event:eventbus-events:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.3182232Z > Task :event:eventbus-events:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.3206266Z > Task :java:javac-services:mergeDebugJniLibFolders
2026-12-10T11:26:53.3234581Z > Task :java:javac-services:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.4126615Z > Task :java:javac-services:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.4176600Z > Task :java:lsp:mergeDebugJniLibFolders
2026-12-10T11:26:53.4206591Z > Task :java:lsp:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.4246419Z > Task :java:lsp:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.4284179Z > Task :logging:idestats:mergeDebugJniLibFolders
2026-12-10T11:26:53.4316244Z > Task :logging:idestats:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.4346578Z > Task :logging:idestats:copyDebugJniLibsProjectOnly
2026-12-10T11:26:53.4366286Z > Task :logging:logsender:mergeDebugJniLibFolders
2026-12-10T11:26:53.4367020Z > Task :logging:logsender:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:26:53.4367654Z > Task :logging:logsender:copyDebugJniLibsProjectOnly
2026-12-10T11:26:54.0116698Z > Task :termux:application:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:26:54.7147094Z > Task :termux:application:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:26:55.0117029Z > Task :termux:application:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:26:55.8126934Z > Task :termux:application:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:26:56.0108729Z > Task :termux:application:configureNdkBuildDebug[x86_64]
2026-12-10T11:26:56.0154489Z > Task :xml:resources-api:compileDebugKotlin
2026-12-10T11:26:56.7126959Z > Task :termux:application:buildNdkBuildDebug[x86_64]
2026-12-10T11:26:56.8117447Z > Task :termux:application:mergeDebugJniLibFolders
2026-12-10T11:26:57.1147030Z > Task :termux:emulator:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:26:57.2126984Z > Task :termux:application:mergeDebugNativeLibs
2026-12-10T11:26:57.4127052Z > Task :core:app:mergeExtDexDebug
2026-12-10T11:26:57.5116565Z > Task :termux:emulator:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:26:57.7108703Z > Task :termux:application:copyDebugJniLibsProjectOnly
2026-12-10T11:26:57.7110164Z > Task :termux:emulator:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:26:57.8109022Z > Task :termux:emulator:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:26:57.9137555Z > Task :termux:emulator:configureNdkBuildDebug[x86_64]
2026-12-10T11:26:58.1123696Z > Task :termux:emulator:buildNdkBuildDebug[x86_64]
2026-12-10T11:26:58.1147021Z > Task :termux:emulator:mergeDebugJniLibFolders
2026-12-10T11:26:58.2117219Z > Task :termux:emulator:mergeDebugNativeLibs
2026-12-10T11:26:58.3117601Z > Task :termux:shared:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:26:58.3136784Z > Task :termux:emulator:copyDebugJniLibsProjectOnly
2026-12-10T11:26:59.0108493Z > Task :termux:shared:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:26:59.1108696Z > Task :termux:shared:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:26:59.8127053Z > Task :termux:shared:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:26:59.8137642Z > Task :termux:shared:configureNdkBuildDebug[x86_64]
2026-12-10T11:27:00.4121190Z > Task :termux:shared:buildNdkBuildDebug[x86_64]
2026-12-10T11:27:00.4171485Z > Task :termux:shared:mergeDebugJniLibFolders
2026-12-10T11:27:00.4177944Z > Task :termux:view:mergeDebugJniLibFolders
2026-12-10T11:27:00.4238811Z > Task :termux:view:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5139549Z > Task :termux:view:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5166524Z > Task :termux:shared:mergeDebugNativeLibs
2026-12-10T11:27:00.5196495Z > Task :utilities:flashbar:mergeDebugJniLibFolders
2026-12-10T11:27:00.5216795Z > Task :utilities:flashbar:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5231172Z > Task :utilities:flashbar:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5266613Z > Task :utilities:preferences:mergeDebugJniLibFolders
2026-12-10T11:27:00.5297008Z > Task :utilities:preferences:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5317533Z > Task :utilities:preferences:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5326379Z > Task :termux:shared:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5356583Z > Task :utilities:templates-api:mergeDebugJniLibFolders
2026-12-10T11:27:00.5396398Z > Task :utilities:templates-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5418213Z > Task :utilities:templates-api:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5436866Z > Task :utilities:templates-impl:mergeDebugJniLibFolders
2026-12-10T11:27:00.5438294Z > Task :utilities:templates-impl:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5439391Z > Task :utilities:templates-impl:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5440539Z > Task :utilities:treeview:mergeDebugJniLibFolders
2026-12-10T11:27:00.5441942Z > Task :utilities:treeview:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5442952Z > Task :utilities:treeview:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5443910Z > Task :utilities:uidesigner:mergeDebugJniLibFolders
2026-12-10T11:27:00.5444941Z > Task :utilities:uidesigner:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5446236Z > Task :utilities:uidesigner:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5447195Z > Task :utilities:xml-inflater:mergeDebugJniLibFolders
2026-12-10T11:27:00.5448223Z > Task :utilities:xml-inflater:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5449257Z > Task :utilities:xml-inflater:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5450325Z > Task :xml:aaptcompiler:mergeDebugJniLibFolders
2026-12-10T11:27:00.5451265Z > Task :xml:aaptcompiler:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5452313Z > Task :xml:aaptcompiler:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5453261Z > Task :xml:lsp:mergeDebugJniLibFolders
2026-12-10T11:27:00.5454144Z > Task :xml:lsp:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.5454992Z > Task :xml:lsp:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.5456359Z > Task :xml:resources-api:mergeDebugJniLibFolders
2026-12-10T11:27:00.6117760Z > Task :xml:resources-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.6119437Z > Task :xml:resources-api:copyDebugJniLibsProjectOnly
2026-12-10T11:27:00.6137012Z > Task :xml:utils:mergeDebugJniLibFolders
2026-12-10T11:27:00.6166386Z > Task :xml:utils:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:27:00.6196339Z > Task :xml:utils:copyDebugJniLibsProjectOnly
2026-12-10T11:27:01.3117055Z > Task :core:app:validateSigningDebug FAILED
2026-12-10T11:27:09.9117120Z 
2026-12-10T11:27:09.9148189Z > Task :xml:resources-api:compileDebugKotlin
2026-12-10T11:27:09.9170998Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/ConfigDescription.kt:217:3 Unreachable code
2026-12-10T11:27:09.9187501Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/ResourceValues.kt:105:13 Unnecessary safe call on a non-null receiver of type ResourceName
2026-12-10T11:27:09.9226827Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/StringPool.kt:197:54 Parameter 'logger' is never used
2026-12-10T11:27:09.9257679Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/StringPool.kt:352:39 'toShort(): Short' is deprecated. Conversion of Char to Number is deprecated. Use Char.code property instead.
2026-12-10T11:27:10.1109497Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_5-1796901804897.json
2026-12-10T11:27:10.1120954Z 
2026-12-10T11:27:10.1120976Z 
2026-12-10T11:27:10.1122064Z FAILURE: Build failed with an exception.
2026-12-10T11:27:10.1123839Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T11:27:10.1124671Z 
2026-12-10T11:27:10.1127663Z * What went wrong:
2026-12-10T11:27:10.1128011Z 
2026-12-10T11:27:10.1128979Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T11:27:10.1131332Z Execution failed for task ':core:app:validateSigningDebug'.
2026-12-10T11:27:10.1131970Z 
2026-12-10T11:27:10.1132327Z > xmss_SHAKE128_512ph
2026-12-10T11:27:10.1133728Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T11:27:10.1134864Z 
2026-12-10T11:27:10.1135275Z 889 actionable tasks: 889 executed
2026-12-10T11:27:10.1136395Z * Try:
2026-12-10T11:27:10.1137282Z > Run with --info or --debug option to get more log output.
2026-12-10T11:27:10.1138178Z > Run with --scan to get full insights.
2026-12-10T11:27:10.1139049Z > Get more help at https://help.gradle.org.
2026-12-10T11:27:10.1139672Z 
2026-12-10T11:27:10.1140102Z * Exception is:
2026-12-10T11:27:10.1141455Z org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':core:app:validateSigningDebug'.
2026-12-10T11:27:10.1143340Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.lambda$executeIfValid$1(ExecuteActionsTaskExecuter.java:130)
2026-12-10T11:27:10.1145001Z 	at org.gradle.internal.Try$Failure.ifSuccessfulOrElse(Try.java:282)
2026-12-10T11:27:10.1146754Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:128)
2026-12-10T11:27:10.1148732Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:27:10.1150729Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:27:10.1152718Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:27:10.1154773Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:27:10.1156898Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:27:10.1159260Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:27:10.1161089Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:27:10.1162873Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:27:10.1164554Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:27:10.1166646Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:27:10.1168765Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:27:10.1170657Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:27:10.1172275Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1173992Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:27:10.1175891Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1177622Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:27:10.1179483Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:27:10.1181312Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:27:10.1183029Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:27:10.1185089Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:27:10.1187344Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:27:10.1189229Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:27:10.1191543Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:27:10.1193797Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:27:10.1196039Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:27:10.1197772Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:27:10.1199274Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:27:10.1200794Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:27:10.1202114Z Caused by: java.lang.NoSuchFieldError: xmss_SHAKE128_512ph
2026-12-10T11:27:10.1203464Z 	at org.bouncycastle.operator.DefaultSignatureAlgorithmIdentifierFinder.<clinit>(Unknown Source)
2026-12-10T11:27:10.1204852Z 	at org.bouncycastle.operator.jcajce.JcaContentSignerBuilder.build(Unknown Source)
2026-12-10T11:27:10.1206544Z 	at com.android.ide.common.signing.KeystoreHelper.generateKeyAndCertificate(KeystoreHelper.java:304)
2026-12-10T11:27:10.1208072Z 	at com.android.ide.common.signing.KeystoreHelper.createNewStore(KeystoreHelper.java:184)
2026-12-10T11:27:10.1209443Z 	at com.android.ide.common.signing.KeystoreHelper.createNewStore(KeystoreHelper.java:128)
2026-12-10T11:27:10.1210817Z 	at com.android.ide.common.signing.KeystoreHelper.createDebugStore(KeystoreHelper.java:102)
2026-12-10T11:27:10.1212422Z 	at com.android.build.gradle.internal.packaging.GradleKeystoreHelper.createDefaultDebugStore(GradleKeystoreHelper.kt:58)
2026-12-10T11:27:10.1214232Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask$createDefaultDebugKeystoreIfNeeded$1.accept(ValidateSigningTask.kt:124)
2026-12-10T11:27:10.1216666Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask$createDefaultDebugKeystoreIfNeeded$1.accept(ValidateSigningTask.kt:124)
2026-12-10T11:27:10.1218436Z 	at com.android.builder.utils.SynchronizedFile.lambda$createIfAbsent$0(SynchronizedFile.java:340)
2026-12-10T11:27:10.1220053Z 	at com.android.builder.utils.SynchronizedFile.doActionWithMultiProcessLocking(SynchronizedFile.java:273)
2026-12-10T11:27:10.1221592Z 	at com.android.builder.utils.SynchronizedFile.write(SynchronizedFile.java:253)
2026-12-10T11:27:10.1222894Z 	at com.android.builder.utils.SynchronizedFile.createIfAbsent(SynchronizedFile.java:334)
2026-12-10T11:27:10.1224577Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask.createDefaultDebugKeystoreIfNeeded(ValidateSigningTask.kt:124)
2026-12-10T11:27:10.1226601Z 	at com.android.build.gradle.internal.tasks.ValidateSigningTask.doTaskAction(ValidateSigningTask.kt:89)
2026-12-10T11:27:10.1228329Z 	at com.android.build.gradle.internal.tasks.NonIncrementalTask$taskAction$$inlined$recordTaskAction$1.invoke(BaseTask.kt:66)
2026-12-10T11:27:10.1229809Z 	at com.android.build.gradle.internal.tasks.Blocks.recordSpan(Blocks.java:51)
2026-12-10T11:27:10.1231214Z 	at com.android.build.gradle.internal.tasks.NonIncrementalTask.taskAction(NonIncrementalTask.kt:97)
2026-12-10T11:27:10.1232565Z 	at jdk.internal.reflect.GeneratedMethodAccessor533.invoke(Unknown Source)
2026-12-10T11:27:10.1233947Z 	at java.base/jdk.internal.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
2026-12-10T11:27:10.1235868Z 	at org.gradle.internal.reflect.JavaMethod.invoke(JavaMethod.java:125)
2026-12-10T11:27:10.1237373Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.doExecute(StandardTaskAction.java:58)
2026-12-10T11:27:10.1239085Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.execute(StandardTaskAction.java:51)
2026-12-10T11:27:10.1240743Z 	at org.gradle.api.internal.project.taskfactory.StandardTaskAction.execute(StandardTaskAction.java:29)
2026-12-10T11:27:10.1242475Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$3.run(TaskExecution.java:244)
2026-12-10T11:27:10.1244095Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T11:27:10.1246738Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T11:27:10.1248601Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:27:10.1250418Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1252281Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:27:10.1254250Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1256441Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T11:27:10.1258019Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeAction(TaskExecution.java:229)
2026-12-10T11:27:10.1260220Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeActions(TaskExecution.java:212)
2026-12-10T11:27:10.1261849Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeWithPreviousOutputFiles(TaskExecution.java:195)
2026-12-10T11:27:10.1263614Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.execute(TaskExecution.java:162)
2026-12-10T11:27:10.1265123Z 	at org.gradle.internal.execution.steps.ExecuteStep.executeInternal(ExecuteStep.java:105)
2026-12-10T11:27:10.1266824Z 	at org.gradle.internal.execution.steps.ExecuteStep.access$000(ExecuteStep.java:44)
2026-12-10T11:27:10.1268102Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:59)
2026-12-10T11:27:10.1269507Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:56)
2026-12-10T11:27:10.1271126Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:27:10.1273412Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:27:10.1275499Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:27:10.1277240Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1278959Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:27:10.1280826Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1282847Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:27:10.1284355Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:56)
2026-12-10T11:27:10.1285842Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:44)
2026-12-10T11:27:10.1287099Z 	at org.gradle.internal.execution.steps.CancelExecutionStep.execute(CancelExecutionStep.java:41)
2026-12-10T11:27:10.1288115Z 	at org.gradle.internal.execution.steps.TimeoutStep.executeWithoutTimeout(TimeoutStep.java:74)
2026-12-10T11:27:10.1289106Z 	at org.gradle.internal.execution.steps.TimeoutStep.execute(TimeoutStep.java:55)
2026-12-10T11:27:10.1290361Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:50)
2026-12-10T11:27:10.1291492Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:28)
2026-12-10T11:27:10.1292581Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:67)
2026-12-10T11:27:10.1293722Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:37)
2026-12-10T11:27:10.1294821Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:61)
2026-12-10T11:27:10.1296546Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:26)
2026-12-10T11:27:10.1298074Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:67)
2026-12-10T11:27:10.1299488Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:45)
2026-12-10T11:27:10.1300860Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:40)
2026-12-10T11:27:10.1302201Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:29)
2026-12-10T11:27:10.1303411Z 	at org.gradle.internal.execution.steps.BuildCacheStep.executeWithoutCache(BuildCacheStep.java:189)
2026-12-10T11:27:10.1304654Z 	at org.gradle.internal.execution.steps.BuildCacheStep.lambda$execute$1(BuildCacheStep.java:75)
2026-12-10T11:27:10.1305834Z 	at org.gradle.internal.Either$Right.fold(Either.java:175)
2026-12-10T11:27:10.1306745Z 	at org.gradle.internal.execution.caching.CachingState.fold(CachingState.java:62)
2026-12-10T11:27:10.1307899Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:73)
2026-12-10T11:27:10.1309030Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:48)
2026-12-10T11:27:10.1310265Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:46)
2026-12-10T11:27:10.1311583Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:35)
2026-12-10T11:27:10.1312931Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.executeBecause(SkipUpToDateStep.java:76)
2026-12-10T11:27:10.1314217Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.lambda$execute$2(SkipUpToDateStep.java:54)
2026-12-10T11:27:10.1315562Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:54)
2026-12-10T11:27:10.1316834Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:36)
2026-12-10T11:27:10.1318338Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:37)
2026-12-10T11:27:10.1320057Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:27)
2026-12-10T11:27:10.1321775Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:49)
2026-12-10T11:27:10.1323565Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:27)
2026-12-10T11:27:10.1325223Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:71)
2026-12-10T11:27:10.1326943Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:39)
2026-12-10T11:27:10.1332524Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:65)
2026-12-10T11:27:10.1333950Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:36)
2026-12-10T11:27:10.1335669Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:106)
2026-12-10T11:27:10.1336751Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:55)
2026-12-10T11:27:10.1338268Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:64)
2026-12-10T11:27:10.1340039Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:43)
2026-12-10T11:27:10.1341840Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.executeWithNonEmptySources(AbstractSkipEmptyWorkStep.java:125)
2026-12-10T11:27:10.1343428Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:56)
2026-12-10T11:27:10.1344996Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:36)
2026-12-10T11:27:10.1346766Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsStartedStep.execute(MarkSnapshottingInputsStartedStep.java:38)
2026-12-10T11:27:10.1348395Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:36)
2026-12-10T11:27:10.1350008Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:23)
2026-12-10T11:27:10.1351271Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:75)
2026-12-10T11:27:10.1352646Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:41)
2026-12-10T11:27:10.1354149Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.lambda$execute$0(AssignMutableWorkspaceStep.java:35)
2026-12-10T11:27:10.1355663Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$4.withWorkspace(TaskExecution.java:289)
2026-12-10T11:27:10.1357013Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:31)
2026-12-10T11:27:10.1358464Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:22)
2026-12-10T11:27:10.1359797Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:40)
2026-12-10T11:27:10.1360980Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:23)
2026-12-10T11:27:10.1362460Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.lambda$execute$2(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:27:10.1364219Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:27:10.1366007Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:39)
2026-12-10T11:27:10.1367492Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:46)
2026-12-10T11:27:10.1368791Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:34)
2026-12-10T11:27:10.1369934Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:48)
2026-12-10T11:27:10.1370922Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:35)
2026-12-10T11:27:10.1372133Z 	at org.gradle.internal.execution.impl.DefaultExecutionEngine$1.execute(DefaultExecutionEngine.java:61)
2026-12-10T11:27:10.1373629Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:127)
2026-12-10T11:27:10.1375143Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:27:10.1376951Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:27:10.1378834Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:27:10.1380619Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:27:10.1382164Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:27:10.1383673Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:27:10.1385172Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:27:10.1386833Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:27:10.1388532Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:27:10.1390287Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:27:10.1392042Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:27:10.1393670Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:27:10.1395118Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1396678Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:27:10.1398085Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:27:10.1399433Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:27:10.1400893Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:27:10.1401921Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:27:10.1403147Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:27:10.1404430Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:27:10.1405994Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:27:10.1407667Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:27:10.1409425Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:27:10.1411405Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:27:10.1413101Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:27:10.1414502Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:27:10.1416085Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:27:10.1417580Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:27:10.1418348Z 
2026-12-10T11:27:10.1418358Z 
2026-12-10T11:27:10.1418596Z BUILD FAILED in 3m 50s
2026-12-10T11:27:10.6661681Z ##[error]Process completed with exit code 1.
2026-12-10T11:27:10.6911011Z Post job cleanup.
2026-12-10T11:27:10.9395758Z In post-action step
2026-12-10T11:27:10.9407783Z ##[group]Stopping Gradle daemons
2026-12-10T11:27:10.9410111Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T11:27:10.9425090Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T11:27:11.9820487Z Stopping Daemon(s)
2026-12-10T11:27:11.9825810Z 1 Daemon stopped
2026-12-10T11:27:12.0037780Z ##[endgroup]
2026-12-10T11:27:12.0038741Z Not performing cache-cleanup due to build failure
2026-12-10T11:27:12.0056351Z ##[group]Caching Gradle state
2026-12-10T11:27:17.0206195Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:27:20.7725776Z Sent 0 of 267224174 (0.0%), 0.0 MBs/sec
2026-12-10T11:27:21.7228352Z Sent 267224174 of 267224174 (100.0%), 130.6 MBs/sec
2026-12-10T11:27:21.9363826Z Saved cache entry with key gradle-transforms-v1-ed153c033463f3f3d7ef5de8be4a1984 from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 5813ms
2026-12-10T11:27:24.6920980Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:27:25.6226271Z Sent 14443067 of 14443067 (100.0%), 26.6 MBs/sec
2026-12-10T11:27:25.7872841Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-6c967a3e3f30c6751b30e735dab4e61c1ac152ee from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 1110ms
2026-12-10T11:27:25.7874324Z ##[endgroup]
2026-12-10T11:27:25.7881086Z Generating Job Summary
2026-12-10T11:27:25.7893657Z Completed post-action step
2026-12-10T11:27:25.8110557Z Post job cleanup.
2026-12-10T11:27:25.9498056Z (node:3613) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:27:25.9499215Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:27:25.9657228Z Post job cleanup.
2026-12-10T11:27:26.0581933Z [command]/usr/bin/git version
2026-12-10T11:27:26.0630547Z git version 2.56.1
2026-12-10T11:27:26.0674030Z Temporarily overriding HOME='/home/runner/work/_temp/7d959dbf-1734-4a75-9f2f-a7b5098bf069' before making global git config changes
2026-12-10T11:27:26.0674974Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:27:26.0680833Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:27:26.0725122Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:27:26.0761759Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:27:26.1012377Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:27:26.1076593Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:27:26.1102943Z http.https://github.com/.extraheader
2026-12-10T11:27:26.1114033Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T11:27:26.1157777Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:27:26.1454595Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:27:26.1494620Z http.https://github.com/.extraheader
2026-12-10T11:27:26.1551445Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:27:26.1585943Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:27:26.1832454Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:27:26.1850174Z file:/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config	remote.origin.url
2026-12-10T11:27:26.1883860Z [command]/usr/bin/git config --file /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:27:26.2048804Z Cleaning up orphan processes
2026-12-10T11:27:26.2357593Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
