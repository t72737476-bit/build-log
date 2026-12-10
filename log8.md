2026-12-10T11:35:48.4415137Z Current runner version: '2.338.2'
2026-12-10T11:35:48.4441759Z ##[group]Runner Image Provisioner
2026-12-10T11:35:48.4442704Z Hosted Compute Agent
2026-12-10T11:35:48.4443301Z Version: 20261111.635
2026-12-10T11:35:48.4443985Z Commit: b8a594ea514ff44cadb5342986c68b1eac6e22ed
2026-12-10T11:35:48.4445182Z Build Date: 2026-11-11T01:49:01Z
2026-12-10T11:35:48.4445886Z Worker ID: {6363ba2a-378e-4d87-9a42-c1357fba09e1}
2026-12-10T11:35:48.4447077Z Region: eastus
2026-12-10T11:35:48.4447641Z Cloud: Azure
2026-12-10T11:35:48.4448203Z ##[endgroup]
2026-12-10T11:35:48.4449769Z ##[group]Operating System
2026-12-10T11:35:48.4450417Z Ubuntu
2026-12-10T11:35:48.4451072Z 26.04.1
2026-12-10T11:35:48.4451616Z LTS
2026-12-10T11:35:48.4452107Z ##[endgroup]
2026-12-10T11:35:48.4452755Z ##[group]Runner Image
2026-12-10T11:35:48.4453374Z Image: ubuntu-26.04
2026-12-10T11:35:48.4454010Z Version: 20261129.15.1
2026-12-10T11:35:48.4455606Z Included Software: https://github.com/actions/runner-images/blob/ubuntu26/20261129.15/images/ubuntu/Ubuntu2604-Readme.md
2026-12-10T11:35:48.4457367Z Image Release: https://github.com/actions/runner-images/releases/tag/ubuntu26%2F20261129.15
2026-12-10T11:35:48.4458327Z ##[endgroup]
2026-12-10T11:35:48.4459483Z ##[group]GITHUB_TOKEN Permissions
2026-12-10T11:35:48.4461658Z Contents: read
2026-12-10T11:35:48.4462385Z Metadata: read
2026-12-10T11:35:48.4462951Z ##[endgroup]
2026-12-10T11:35:48.4465384Z Secret source: Actions
2026-12-10T11:35:48.4466447Z Cache mode: write
2026-12-10T11:35:48.4467441Z Prepare workflow directory
2026-12-10T11:35:48.4802347Z Prepare all required actions
2026-12-10T11:35:48.4872139Z Getting action download info
2026-12-10T11:35:48.7913091Z Download action repository 'actions/checkout@v4' (SHA:11d5960a326750d5838078e36cf38b85af677262)
2026-12-10T11:35:48.8820617Z Download action repository 'actions/setup-java@v4' (SHA:cf277c60eb25467037889841efdb72551f06f6c3)
2026-12-10T11:35:49.0779006Z Download action repository 'gradle/actions@v4' (SHA:ed408507eac070d1f99cc633dbcf757c94c7933a)
2026-12-10T11:35:49.5345042Z Download action repository 'actions/upload-artifact@v4' (SHA:ea165f8d65b6e75b540449e92b4886f43607fa02)
2026-12-10T11:35:49.7947956Z Complete job name: android
2026-12-10T11:35:49.9151507Z ##[group]Run actions/checkout@v4
2026-12-10T11:35:49.9152987Z with:
2026-12-10T11:35:49.9153884Z   submodules: recursive
2026-12-10T11:35:49.9155172Z   repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:35:49.9164975Z   token: ***
2026-12-10T11:35:49.9165848Z   ssh-strict: true
2026-12-10T11:35:49.9166734Z   ssh-user: git
2026-12-10T11:35:49.9167629Z   persist-credentials: true
2026-12-10T11:35:49.9168610Z   clean: true
2026-12-10T11:35:49.9169497Z   sparse-checkout-cone-mode: true
2026-12-10T11:35:49.9170554Z   fetch-depth: 1
2026-12-10T11:35:49.9171418Z   fetch-tags: false
2026-12-10T11:35:49.9172319Z   show-progress: true
2026-12-10T11:35:49.9173229Z   lfs: false
2026-12-10T11:35:49.9174091Z   set-safe-directory: true
2026-12-10T11:35:49.9175219Z   allow-unsafe-pr-checkout: false
2026-12-10T11:35:49.9176612Z ##[endgroup]
2026-12-10T11:35:50.2008297Z Syncing repository: t72737476-bit/AndroidIDE-Dev
2026-12-10T11:35:50.2010784Z ##[group]Getting Git version info
2026-12-10T11:35:50.2012113Z Working directory is '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:35:50.2013710Z [command]/usr/bin/git version
2026-12-10T11:35:50.2021672Z git version 2.56.1
2026-12-10T11:35:50.2045339Z ##[endgroup]
2026-12-10T11:35:50.2062328Z Temporarily overriding HOME='/home/runner/work/_temp/09c6afbd-0c91-4745-b925-5df222e0a08e' before making global git config changes
2026-12-10T11:35:50.2064695Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:35:50.2069731Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:35:50.2140636Z Deleting the contents of '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev'
2026-12-10T11:35:50.2145114Z ##[group]Initializing the repository
2026-12-10T11:35:50.2150401Z [command]/usr/bin/git init /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:35:50.2263772Z hint: Using 'master' as the name for the initial branch. This default branch name
2026-12-10T11:35:50.2265353Z hint: will change to "main" in Git 3.0. To configure the initial branch name
2026-12-10T11:35:50.2266392Z hint: to use in all of your new repositories, which will suppress this warning,
2026-12-10T11:35:50.2267341Z hint: call:
2026-12-10T11:35:50.2268161Z hint:
2026-12-10T11:35:50.2268885Z hint: 	git config --global init.defaultBranch <name>
2026-12-10T11:35:50.2269650Z hint:
2026-12-10T11:35:50.2270601Z hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
2026-12-10T11:35:50.2271632Z hint: 'development'. The just-created branch can be renamed via this command:
2026-12-10T11:35:50.2273075Z hint:
2026-12-10T11:35:50.2274160Z hint: 	git branch -m <name>
2026-12-10T11:35:50.2275475Z hint:
2026-12-10T11:35:50.2277087Z hint: Disable this message with "git config set advice.defaultBranchName false"
2026-12-10T11:35:50.2279121Z Initialized empty Git repository in /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/
2026-12-10T11:35:50.2290116Z [command]/usr/bin/git remote add origin https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:35:50.2348726Z ##[endgroup]
2026-12-10T11:35:50.2350050Z ##[group]Disabling automatic garbage collection
2026-12-10T11:35:50.2353117Z [command]/usr/bin/git config --local gc.auto 0
2026-12-10T11:35:50.2416195Z ##[endgroup]
2026-12-10T11:35:50.2417482Z ##[group]Setting up auth
2026-12-10T11:35:50.2418457Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:35:50.2458842Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:35:50.2938793Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:35:50.3000143Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:35:50.3286425Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:35:50.3325371Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:35:50.3603167Z [command]/usr/bin/git config --local http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T11:35:50.3644080Z ##[endgroup]
2026-12-10T11:35:50.3645362Z ##[group]Fetching the repository
2026-12-10T11:35:50.3653654Z [command]/usr/bin/git -c protocol.version=2 fetch --no-tags --prune --no-recurse-submodules --depth=1 origin +ddd4a28e5f3f83ebd75404cecb39f4b4e5a58e86:refs/remotes/origin/dev
2026-12-10T11:35:51.2536660Z From https://github.com/t72737476-bit/AndroidIDE-Dev
2026-12-10T11:35:51.2538613Z  * [new ref]         ddd4a28e5f3f83ebd75404cecb39f4b4e5a58e86 -> origin/dev
2026-12-10T11:35:51.2542163Z ##[endgroup]
2026-12-10T11:35:51.2543116Z ##[group]Determining the checkout info
2026-12-10T11:35:51.2544062Z ##[endgroup]
2026-12-10T11:35:51.2544954Z [command]/usr/bin/git sparse-checkout disable
2026-12-10T11:35:51.2601294Z [command]/usr/bin/git config --local --unset-all extensions.worktreeConfig
2026-12-10T11:35:51.2635193Z ##[group]Checking out the ref
2026-12-10T11:35:51.2639675Z [command]/usr/bin/git checkout --progress --force -B dev refs/remotes/origin/dev
2026-12-10T11:35:51.7954195Z Switched to a new branch 'dev'
2026-12-10T11:35:51.7957998Z branch 'dev' set up to track 'origin/dev'.
2026-12-10T11:35:51.7991108Z ##[endgroup]
2026-12-10T11:35:51.7991896Z ##[group]Setting up auth for fetching submodules
2026-12-10T11:35:51.7998664Z [command]/usr/bin/git config --global http.https://github.com/.extraheader AUTHORIZATION: basic ***
2026-12-10T11:35:51.8045831Z [command]/usr/bin/git config --global --unset-all url.https://github.com/.insteadOf
2026-12-10T11:35:51.8080072Z [command]/usr/bin/git config --global --add url.https://github.com/.insteadOf git@github.com:
2026-12-10T11:35:51.8115520Z [command]/usr/bin/git config --global --add url.https://github.com/.insteadOf org-327914282@github.com:
2026-12-10T11:35:51.8147035Z ##[endgroup]
2026-12-10T11:35:51.8148046Z ##[group]Fetching submodules
2026-12-10T11:35:51.8150379Z [command]/usr/bin/git submodule sync --recursive
2026-12-10T11:35:51.8475638Z [command]/usr/bin/git -c protocol.version=2 submodule update --init --force --depth=1 --recursive
2026-12-10T11:35:51.8739441Z Submodule 'composite-builds/external/logback-android' (https://github.com/AndroidIDEOfficial/logback-android) registered for path 'composite-builds/external/logback-android'
2026-12-10T11:35:51.8770457Z Cloning into '/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android'...
2026-12-10T11:35:52.5041149Z Submodule path 'composite-builds/external/logback-android': checked out 'd108db548b51a5c36694247cd31c3a8ff1cfca47'
2026-12-10T11:35:52.5081274Z [command]/usr/bin/git submodule foreach --recursive git config --local gc.auto 0
2026-12-10T11:35:52.5363258Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:35:52.5418923Z ##[endgroup]
2026-12-10T11:35:52.5419414Z ##[group]Persisting credentials for submodules
2026-12-10T11:35:52.5428462Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'url\.https\:\/\/github\.com\/\.insteadOf' && git config --local --unset-all 'url.https://github.com/.insteadOf' || :"
2026-12-10T11:35:52.5713645Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:35:52.5780525Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local 'http.https://github.com/.extraheader' 'AUTHORIZATION: basic ***' && git config --local --show-origin --name-only --get-regexp remote.origin.url"
2026-12-10T11:35:52.6070561Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:35:52.6113714Z file:/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config	remote.origin.url
2026-12-10T11:35:52.6162833Z [command]/usr/bin/git submodule foreach --recursive git config --local --add 'url.https://github.com/.insteadOf' 'git@github.com:'
2026-12-10T11:35:52.6434012Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:35:52.6515838Z [command]/usr/bin/git submodule foreach --recursive git config --local --add 'url.https://github.com/.insteadOf' 'org-327914282@github.com:'
2026-12-10T11:35:52.6778901Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:35:52.6833997Z ##[endgroup]
2026-12-10T11:35:52.6891207Z [command]/usr/bin/git log -1 --format=%H
2026-12-10T11:35:52.6922700Z ddd4a28e5f3f83ebd75404cecb39f4b4e5a58e86
2026-12-10T11:35:52.7144919Z ##[group]Run # A project created on the phone can carry the device's ARM64
2026-12-10T11:35:52.7145560Z # A project created on the phone can carry the device's ARM64
2026-12-10T11:35:52.7146050Z # aapt2 and local SDK paths in gradle.properties /
2026-12-10T11:35:52.7146501Z # local.properties. Neither exists on GitHub's x86_64 runner,
2026-12-10T11:35:52.7147020Z # so drop them and let AGP use its own aapt2 and ANDROID_HOME.
2026-12-10T11:35:52.7147438Z if [ -f gradle.properties ]; then
2026-12-10T11:35:52.7147955Z   sed -i.bak -E '/^[[:space:]]*android\.aapt2FromMavenOverride[[:space:]]*=/d' gradle.properties
2026-12-10T11:35:52.7148440Z fi
2026-12-10T11:35:52.7148668Z if [ -f local.properties ]; then
2026-12-10T11:35:52.7149097Z   sed -i.bak -E '/^[[:space:]]*(sdk|ndk)\.dir[[:space:]]*=/d' local.properties
2026-12-10T11:35:52.7149500Z fi
2026-12-10T11:35:52.7185924Z shell: /usr/bin/bash -e {0}
2026-12-10T11:35:52.7186212Z ##[endgroup]
2026-12-10T11:35:52.7310953Z ##[group]Run # AGP's on-the-fly debug keystore generation fails here: an older
2026-12-10T11:35:52.7311694Z # AGP's on-the-fly debug keystore generation fails here: an older
2026-12-10T11:35:52.7312194Z # BouncyCastle pulled onto the build classpath (nyx plugin) breaks
2026-12-10T11:35:52.7312710Z # its certificate builder with NoSuchFieldError: xmss_SHAKE128_512ph.
2026-12-10T11:35:52.7313214Z # Pre-create the standard debug keystore and expose it through
2026-12-10T11:35:52.7313706Z # ANDROID_DEBUG_KEYSTORE; the signing init script wires it into the
2026-12-10T11:35:52.7314202Z # debug signing config so validateSigningDebug never generates.
2026-12-10T11:35:52.7314902Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-debug.jks"
2026-12-10T11:35:52.7315263Z if [ ! -f "$KEYSTORE_FILE" ]; then
2026-12-10T11:35:52.7315561Z   keytool -genkeypair -v \
2026-12-10T11:35:52.7315898Z     -keystore "$KEYSTORE_FILE" \
2026-12-10T11:35:52.7316274Z     -storetype PKCS12 -storepass android -keypass android \
2026-12-10T11:35:52.7316779Z     -alias androiddebugkey -keyalg RSA -keysize 2048 -validity 10000 \
2026-12-10T11:35:52.7317215Z     -dname "CN=Android Debug,O=Android,C=US"
2026-12-10T11:35:52.7317522Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T11:35:52.7317769Z fi
2026-12-10T11:35:52.7317952Z {
2026-12-10T11:35:52.7318197Z   echo "ANDROID_DEBUG_KEYSTORE=$KEYSTORE_FILE"
2026-12-10T11:35:52.7318533Z   echo "ANDROID_DEBUG_STORE_PASS=android"
2026-12-10T11:35:52.7318878Z   echo "ANDROID_DEBUG_KEY_ALIAS=androiddebugkey"
2026-12-10T11:35:52.7319223Z   echo "ANDROID_DEBUG_KEY_PASS=android"
2026-12-10T11:35:52.7319516Z } >> "$GITHUB_ENV"
2026-12-10T11:35:52.7319758Z mkdir -p ~/.android
2026-12-10T11:35:52.7320055Z cp -f "$KEYSTORE_FILE" ~/.android/debug.keystore
2026-12-10T11:35:52.7350334Z shell: /usr/bin/bash -e {0}
2026-12-10T11:35:52.7350595Z ##[endgroup]
2026-12-10T11:35:54.0626772Z Generating 2048-bit RSA key pair and self-signed certificate (SHA384withRSA) with a validity of 10,000 days
2026-12-10T11:35:54.0645138Z 	for: CN=Android Debug, O=Android, C=US
2026-12-10T11:35:54.4114075Z [Storing /home/runner/work/_temp/phoneide-debug.jks]
2026-12-10T11:35:54.6479080Z ##[group]Run actions/setup-java@v4
2026-12-10T11:35:54.6479380Z with:
2026-12-10T11:35:54.6479578Z   distribution: temurin
2026-12-10T11:35:54.6479800Z   java-version: 17
2026-12-10T11:35:54.6480010Z   java-package: jdk
2026-12-10T11:35:54.6480227Z   check-latest: false
2026-12-10T11:35:54.6480434Z   server-id: github
2026-12-10T11:35:54.6480645Z   server-username: GITHUB_ACTOR
2026-12-10T11:35:54.6480897Z   server-password: GITHUB_TOKEN
2026-12-10T11:35:54.6481146Z   overwrite-settings: true
2026-12-10T11:35:54.6481373Z   job-status: success
2026-12-10T11:35:54.6484227Z   token: ***
2026-12-10T11:35:54.6484622Z env:
2026-12-10T11:35:54.6484917Z   ANDROID_DEBUG_KEYSTORE: /home/runner/work/_temp/phoneide-debug.jks
2026-12-10T11:35:54.6485322Z   ANDROID_DEBUG_STORE_PASS: android
2026-12-10T11:35:54.6485598Z   ANDROID_DEBUG_KEY_ALIAS: androiddebugkey
2026-12-10T11:35:54.6485882Z   ANDROID_DEBUG_KEY_PASS: android
2026-12-10T11:35:54.6486127Z ##[endgroup]
2026-12-10T11:35:54.8272879Z ##[warning]setup-java v4 is deprecated and will no longer receive updates. Please migrate to actions/setup-java@v5.
2026-12-10T11:35:54.8285997Z ##[group]Installed distributions
2026-12-10T11:35:54.8321744Z Resolved Java 17.0.21+2 from tool-cache
2026-12-10T11:35:54.8322313Z Setting Java 17.0.21+2 as the default
2026-12-10T11:35:54.8333444Z (node:2675) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:35:54.8334863Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:35:54.8337334Z Creating toolchains.xml for JDK version 17 from temurin
2026-12-10T11:35:54.8415867Z Writing to /home/runner/.m2/toolchains.xml
2026-12-10T11:35:54.8416623Z 
2026-12-10T11:35:54.8416799Z Java configuration:
2026-12-10T11:35:54.8417225Z   Distribution: temurin
2026-12-10T11:35:54.8417659Z   Version: 17.0.21+2
2026-12-10T11:35:54.8418264Z   Path: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:35:54.8418808Z 
2026-12-10T11:35:54.8419322Z ##[endgroup]
2026-12-10T11:35:54.8439658Z Creating settings.xml with server-id: github
2026-12-10T11:35:54.8472750Z Writing to /home/runner/.m2/settings.xml
2026-12-10T11:35:54.8880069Z ##[group]Run gradle/actions/setup-gradle@v4
2026-12-10T11:35:54.8880594Z with:
2026-12-10T11:35:54.8880928Z   cache-disabled: false
2026-12-10T11:35:54.8881305Z   cache-read-only: false
2026-12-10T11:35:54.8881685Z   cache-write-only: false
2026-12-10T11:35:54.8882087Z   cache-overwrite-existing: false
2026-12-10T11:35:54.8882524Z   cache-cleanup: on-success
2026-12-10T11:35:54.8882992Z   gradle-home-cache-includes: caches
notifications

2026-12-10T11:35:54.8883517Z   add-job-summary: always
2026-12-10T11:35:54.8883957Z   add-job-summary-as-pr-comment: never
2026-12-10T11:35:54.8884657Z   dependency-graph: disabled
2026-12-10T11:35:54.8885165Z   dependency-graph-report-dir: dependency-graph-reports
2026-12-10T11:35:54.8885786Z   dependency-graph-continue-on-failure: true
2026-12-10T11:35:54.8886376Z   build-scan-publish: false
2026-12-10T11:35:54.8886777Z   validate-wrappers: true
2026-12-10T11:35:54.8887179Z   allow-snapshot-wrappers: false
2026-12-10T11:35:54.8887688Z   gradle-home-cache-strict-match: false
2026-12-10T11:35:54.8888155Z   workflow-job-context: null
2026-12-10T11:35:54.8893161Z   github-token: ***
2026-12-10T11:35:54.8893542Z env:
2026-12-10T11:35:54.8894067Z   ANDROID_DEBUG_KEYSTORE: /home/runner/work/_temp/phoneide-debug.jks
2026-12-10T11:35:54.8894888Z   ANDROID_DEBUG_STORE_PASS: android
2026-12-10T11:35:54.8895333Z   ANDROID_DEBUG_KEY_ALIAS: androiddebugkey
2026-12-10T11:35:54.8895711Z   ANDROID_DEBUG_KEY_PASS: android
2026-12-10T11:35:54.8896292Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:35:54.8897133Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:35:54.8897785Z ##[endgroup]
2026-12-10T11:35:56.5855350Z Merged default JDK locations into /home/runner/.m2/toolchains.xml
2026-12-10T11:35:56.5875522Z Preparing cache for cleanup.
2026-12-10T11:35:56.5886275Z ##[group]Restore Gradle state from cache
2026-12-10T11:35:56.6556984Z Cache hit for restore-key: gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-6c967a3e3f30c6751b30e735dab4e61c1ac152ee
2026-12-10T11:35:56.9703099Z Received 14443067 of 14443067 (100.0%), 52.8 MBs/sec
2026-12-10T11:35:56.9705690Z Cache Size: ~14 MB (14443067 B)
2026-12-10T11:35:56.9734847Z [command]/usr/bin/tar -xf /home/runner/work/_temp/dd7f7a6c-3d8f-4079-a264-aad9e34ebbfa/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:35:57.2420870Z Cache restored successfully
2026-12-10T11:35:57.2432314Z Restored cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-ddd4a28e5f3f83ebd75404cecb39f4b4e5a58e86 to /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 656ms
2026-12-10T11:35:57.3143491Z Cache hit for: gradle-transforms-v1-ed153c033463f3f3d7ef5de8be4a1984
2026-12-10T11:35:57.3230403Z Cache hit for: gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3
2026-12-10T11:35:57.3248794Z Cache hit for: gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d
2026-12-10T11:35:57.3251686Z Cache hit for: gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516
2026-12-10T11:35:57.3253688Z Cache hit for: gradle-kotlin-dsl-v1-0eb8e09a979b009dbab154a20918ff15
2026-12-10T11:35:57.3307532Z Cache hit for: gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80
2026-12-10T11:35:57.3343117Z Cache hit for: gradle-dependencies-v1-b5ced112aefa3add75fae1a8667fbdb7
2026-12-10T11:35:57.5600097Z Received 127077 of 127077 (100.0%), 0.9 MBs/sec
2026-12-10T11:35:57.5602366Z Cache Size: ~0 MB (127077 B)
2026-12-10T11:35:57.6625216Z Received 203973 of 203973 (100.0%), 0.9 MBs/sec
2026-12-10T11:35:57.6626000Z Cache Size: ~0 MB (203973 B)
2026-12-10T11:35:57.7790794Z Received 2038021 of 2038021 (100.0%), 5.3 MBs/sec
2026-12-10T11:35:57.7791757Z Cache Size: ~2 MB (2038021 B)
2026-12-10T11:35:58.0061305Z [command]/usr/bin/tar -xf /home/runner/work/_temp/3a61946c-2c0e-45c2-8164-66fbb2408c4d/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:35:58.0940486Z Cache restored successfully
2026-12-10T11:35:58.0996251Z Restored cache entry with key gradle-instrumented-jars-v1-755b8cb0fd1eba32f20647d07c617d80 to /home/runner/.gradle/caches/jars-*/*/ in 854ms
2026-12-10T11:35:58.1391307Z [command]/usr/bin/tar -xf /home/runner/work/_temp/9482dec4-4d1e-46e9-85be-6fcc8cf8a8ed/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:35:58.2619473Z Cache restored successfully
2026-12-10T11:35:58.2677494Z Restored cache entry with key gradle-groovy-dsl-v1-17f79545db2e356fefad3e55005b1516 to /home/runner/.gradle/caches/*/groovy-dsl/*/ in 1019ms
2026-12-10T11:35:58.3534105Z Received 54525952 of 267224174 (20.4%), 51.7 MBs/sec
2026-12-10T11:35:58.4026824Z Received 71303168 of 137363988 (51.9%), 65.3 MBs/sec
2026-12-10T11:35:58.4048502Z Received 32455087 of 40843695 (79.5%), 30.5 MBs/sec
2026-12-10T11:35:58.4067387Z [command]/usr/bin/tar -xf /home/runner/work/_temp/01f4b9da-e87f-4fcd-a6a9-968abcacd512/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:35:58.4934025Z Received 33554432 of 454332790 (7.4%), 31.4 MBs/sec
2026-12-10T11:35:58.8892855Z Received 40843695 of 40843695 (100.0%), 25.9 MBs/sec
2026-12-10T11:35:58.8896074Z Cache Size: ~39 MB (40843695 B)
2026-12-10T11:35:58.9863863Z Received 137363988 of 137363988 (100.0%), 80.5 MBs/sec
2026-12-10T11:35:58.9865239Z Cache Size: ~131 MB (137363988 B)
2026-12-10T11:35:59.1081312Z [command]/usr/bin/tar -xf /home/runner/work/_temp/378891e7-29f1-4e54-b231-e1ededa64e16/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:35:59.2765293Z [command]/usr/bin/tar -xf /home/runner/work/_temp/4cbbc1ea-3dbc-47fd-9cd9-2a592e10bd0c/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:35:59.3670329Z Received 163577856 of 267224174 (61.2%), 77.6 MBs/sec
2026-12-10T11:35:59.4965602Z Received 134217728 of 454332790 (29.5%), 63.4 MBs/sec
2026-12-10T11:35:59.6822677Z Cache restored successfully
2026-12-10T11:35:59.7327822Z Restored cache entry with key gradle-kotlin-dsl-v1-0eb8e09a979b009dbab154a20918ff15 to /home/runner/.gradle/caches/*/kotlin-dsl/accessors/*/,/home/runner/.gradle/caches/*/kotlin-dsl/scripts/*/ in 2487ms
2026-12-10T11:35:59.7673820Z Cache restored successfully
2026-12-10T11:35:59.7868320Z Restored cache entry with key gradle-generated-gradle-jars-v1-8b02b97fb417a75a34543e345c4e56f3 to /home/runner/.gradle/caches/8.8/generated-gradle-jars/gradle-api-8.8.jar in 2543ms
2026-12-10T11:35:59.8467588Z Cache restored successfully
2026-12-10T11:35:59.8706776Z Restored cache entry with key gradle-wrapper-zips-v1-9b12742562b89ad80b153fd0e40e926d to /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1 in 2625ms
2026-12-10T11:36:00.0321316Z Received 267224174 of 267224174 (100.0%), 94.9 MBs/sec
2026-12-10T11:36:00.0322212Z Cache Size: ~255 MB (267224174 B)
2026-12-10T11:36:00.0952205Z [command]/usr/bin/tar -xf /home/runner/work/_temp/c1ec101a-6fd8-4269-b1c5-9c08a3380f75/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:36:00.5085790Z Received 289406976 of 454332790 (63.7%), 91.2 MBs/sec
2026-12-10T11:36:01.2220098Z Received 454332790 of 454332790 (100.0%), 115.7 MBs/sec
2026-12-10T11:36:01.2223010Z Cache Size: ~433 MB (454332790 B)
2026-12-10T11:36:01.2258834Z [command]/usr/bin/tar -xf /home/runner/work/_temp/325817b7-c28e-4fd0-970c-5e1d93a344b7/cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --use-compress-program unzstd
2026-12-10T11:36:02.6395884Z Cache restored successfully
2026-12-10T11:36:02.7014897Z Restored cache entry with key gradle-dependencies-v1-b5ced112aefa3add75fae1a8667fbdb7 to /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 5457ms
2026-12-10T11:36:04.1798639Z Cache restored successfully
2026-12-10T11:36:04.1957999Z Restored cache entry with key gradle-transforms-v1-ed153c033463f3f3d7ef5de8be4a1984 to /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 6949ms
2026-12-10T11:36:04.3005404Z ##[endgroup]
2026-12-10T11:36:04.4535176Z ##[group]All Gradle Wrapper jars are valid
2026-12-10T11:36:04.4537000Z ✓ Found known Gradle Wrapper JAR files:
2026-12-10T11:36:04.4538103Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 composite-builds/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:36:04.4539280Z   cb0da6751c2b753a16ac168bb354870ebb1e162e9083f116729cec9c781156b8 gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:36:04.4540792Z   d3b261c2820e9e3d8d639ed084900f11f4a86050a8f83342ade7b6bc9b0d2bdd testing/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:36:04.4542300Z   33ad4583fd7ee156f533778736fa1b4940bd83b433934d1cc4e9f608e99a6a89 testing/resources/test-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:36:04.4543656Z   575098db54a998ff1c6770b352c3b16766c09848bee7555dab09afc34e8cf590 tooling/plugin/src/test/resources/sample-project/build-logic/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:36:04.4545396Z   91941f522fbfd4431cf57e445fc3d5200c85f957bda2de5251353cf11174f4b5 tooling/plugin/src/test/resources/sample-project/gradle/wrapper/gradle-wrapper.jar
2026-12-10T11:36:04.4546582Z ##[endgroup]
2026-12-10T11:36:04.5442152Z ##[group]Run # The release keystore is never committed. It is stored once as
2026-12-10T11:36:04.5443274Z # The release keystore is never committed. It is stored once as
2026-12-10T11:36:04.5444186Z # a repository secret and rebuilt on this runner only. Missing
2026-12-10T11:36:04.5445445Z # secrets keep the old debug-signing fallback so a project
2026-12-10T11:36:04.5446284Z # without a keystore can still produce an installable build.
2026-12-10T11:36:04.5447090Z KEYSTORE_FILE="$RUNNER_TEMP/phoneide-release.jks"
2026-12-10T11:36:04.5447785Z if [ -n "${KEYSTORE_BASE64:-}" ]; then
2026-12-10T11:36:04.5448631Z   if [ -z "${KEYSTORE_PASSWORD:-}" ] || [ -z "${KEY_ALIAS:-}" ] || [ -z "${KEY_PASSWORD:-}" ]; then
2026-12-10T11:36:04.5449919Z     echo "::error::The keystore base64 secret is set, but a password or alias secret is empty. Add all required secrets."
2026-12-10T11:36:04.5450953Z     exit 1
2026-12-10T11:36:04.5451374Z   fi
2026-12-10T11:36:04.5451960Z   printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$KEYSTORE_FILE"
2026-12-10T11:36:04.5452716Z   chmod 600 "$KEYSTORE_FILE"
2026-12-10T11:36:04.5453282Z   if [ -z "${KEYSTORE_TYPE:-}" ]; then
2026-12-10T11:36:04.5454049Z     if [ "$(od -An -tx1 -N4 "$KEYSTORE_FILE" | tr -d ' \n')" = "feedfeed" ]; then
2026-12-10T11:36:04.5455044Z       KEYSTORE_TYPE="JKS"
2026-12-10T11:36:04.5455554Z     else
2026-12-10T11:36:04.5455980Z       KEYSTORE_TYPE="PKCS12"
2026-12-10T11:36:04.5456490Z     fi
2026-12-10T11:36:04.5456888Z   fi
2026-12-10T11:36:04.5457263Z   {
2026-12-10T11:36:04.5457751Z     echo "ANDROID_KEYSTORE_FILE=$KEYSTORE_FILE"
2026-12-10T11:36:04.5458488Z     echo "ANDROID_KEYSTORE_PASSWORD=$KEYSTORE_PASSWORD"
2026-12-10T11:36:04.5459183Z     echo "ANDROID_KEY_ALIAS=$KEY_ALIAS"
2026-12-10T11:36:04.5459838Z     echo "ANDROID_KEY_PASSWORD=$KEY_PASSWORD"
2026-12-10T11:36:04.5460516Z     echo "ANDROID_KEYSTORE_TYPE=$KEYSTORE_TYPE"
2026-12-10T11:36:04.5461336Z   } >> "$GITHUB_ENV"
2026-12-10T11:36:04.5461796Z else
2026-12-10T11:36:04.5462860Z   echo "::warning::No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore."
2026-12-10T11:36:04.5464178Z fi
2026-12-10T11:36:04.5464739Z 
2026-12-10T11:36:04.5465274Z # Inject the signing config into every Android application
2026-12-10T11:36:04.5466090Z # module, including Flutter's nested android/app module,
2026-12-10T11:36:04.5466837Z # without editing the project's build.gradle.
2026-12-10T11:36:04.5467548Z GRADLE_HOME_DIR="${GRADLE_USER_HOME:-$HOME/.gradle}"
2026-12-10T11:36:04.5468228Z mkdir -p "$GRADLE_HOME_DIR/init.d"
2026-12-10T11:36:04.5469003Z cat > "$GRADLE_HOME_DIR/init.d/phoneide-ci-signing.gradle" <<'GRADLE'
2026-12-10T11:36:04.5469772Z allprojects { p ->
2026-12-10T11:36:04.5470282Z     p.afterEvaluate {
2026-12-10T11:36:04.5470968Z         if (!p.plugins.hasPlugin('com.android.application')) return
2026-12-10T11:36:04.5471798Z         def android = p.extensions.findByName('android')
2026-12-10T11:36:04.5472598Z         def release = android?.buildTypes?.findByName('release')
2026-12-10T11:36:04.5473370Z         if (android == null || release == null) return
2026-12-10T11:36:04.5473961Z 
2026-12-10T11:36:04.5474663Z         def storePath = System.getenv('ANDROID_KEYSTORE_FILE')
2026-12-10T11:36:04.5475486Z         if (storePath != null && new File(storePath).isFile()) {
2026-12-10T11:36:04.5476345Z             def signing = android.signingConfigs.findByName('release')
2026-12-10T11:36:04.5477342Z             if (signing == null) {
2026-12-10T11:36:04.5478058Z                 signing = android.signingConfigs.create('release')
2026-12-10T11:36:04.5478736Z             }
2026-12-10T11:36:04.5479342Z             def storeType = System.getenv('ANDROID_KEYSTORE_TYPE')
2026-12-10T11:36:04.5480160Z             if (storeType != null && !storeType.trim().isEmpty()) {
2026-12-10T11:36:04.5480911Z                 signing.storeType = storeType.trim()
2026-12-10T11:36:04.5481504Z             }
2026-12-10T11:36:04.5482026Z             signing.storeFile = new File(storePath)
2026-12-10T11:36:04.5482880Z             signing.storePassword = System.getenv('ANDROID_KEYSTORE_PASSWORD')
2026-12-10T11:36:04.5483815Z             signing.keyAlias = System.getenv('ANDROID_KEY_ALIAS')
2026-12-10T11:36:04.5484875Z             signing.keyPassword = System.getenv('ANDROID_KEY_PASSWORD')
2026-12-10T11:36:04.5485671Z             release.signingConfig = signing
2026-12-10T11:36:04.5486586Z             println '::notice::Release APK/AAB will be signed with the repository keystore secret.'
2026-12-10T11:36:04.5487449Z         } else {
2026-12-10T11:36:04.5488070Z             def debug = android.signingConfigs.findByName('debug')
2026-12-10T11:36:04.5488774Z             if (debug != null) {
2026-12-10T11:36:04.5489478Z                 def debugStore = System.getenv('ANDROID_DEBUG_KEYSTORE')
2026-12-10T11:36:04.5490343Z                 if (debugStore != null && new File(debugStore).isFile()) {
2026-12-10T11:36:04.5491140Z                     debug.storeFile = new File(debugStore)
2026-12-10T11:36:04.5491988Z                     debug.storePassword = System.getenv('ANDROID_DEBUG_STORE_PASS')
2026-12-10T11:36:04.5492939Z                     debug.keyAlias = System.getenv('ANDROID_DEBUG_KEY_ALIAS')
2026-12-10T11:36:04.5493859Z                     debug.keyPassword = System.getenv('ANDROID_DEBUG_KEY_PASS')
2026-12-10T11:36:04.5495180Z                     println '::notice::Debug builds will be signed with the pre-created CI debug keystore.'
2026-12-10T11:36:04.5496270Z                 }
2026-12-10T11:36:04.5496794Z                 release.signingConfig = debug
2026-12-10T11:36:04.5497752Z                 println '::warning::Release signing has no usable keystore secret; using the debug keystore.'
2026-12-10T11:36:04.5498649Z             }
2026-12-10T11:36:04.5499078Z         }
2026-12-10T11:36:04.5499477Z     }
2026-12-10T11:36:04.5499859Z }
2026-12-10T11:36:04.5500231Z GRADLE
2026-12-10T11:36:04.5543523Z shell: /usr/bin/bash -e {0}
2026-12-10T11:36:04.5544012Z env:
2026-12-10T11:36:04.5545027Z   ANDROID_DEBUG_KEYSTORE: /home/runner/work/_temp/phoneide-debug.jks
2026-12-10T11:36:04.5546019Z   ANDROID_DEBUG_STORE_PASS: android
2026-12-10T11:36:04.5547057Z   ANDROID_DEBUG_KEY_ALIAS: androiddebugkey
2026-12-10T11:36:04.5547881Z   ANDROID_DEBUG_KEY_PASS: android
2026-12-10T11:36:04.5548761Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:36:04.5549898Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:36:04.5550926Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:36:04.5551786Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:36:04.5552522Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:36:04.5553318Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:36:04.5554530Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:36:04.5555739Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:36:04.5556529Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:36:04.5578309Z   KEYSTORE_BASE64: 
2026-12-10T11:36:04.5578827Z   KEYSTORE_PASSWORD: 
2026-12-10T11:36:04.5579606Z   KEY_ALIAS: 
2026-12-10T11:36:04.5580012Z   KEY_PASSWORD: 
2026-12-10T11:36:04.5580416Z   KEYSTORE_TYPE: 
2026-12-10T11:36:04.5580832Z ##[endgroup]
2026-12-10T11:36:04.5660930Z ##[warning]No PHONEIDE_ANDROID_KEYSTORE_BASE64 (or legacy ANDROID_KEYSTORE_BASE64) secret; release builds fall back to the debug keystore.
2026-12-10T11:36:04.5772272Z ##[group]Run if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:36:04.5773257Z if [ ! -f settings.gradle ] && [ ! -f settings.gradle.kts ]; then
2026-12-10T11:36:04.5774703Z   echo "::error::No settings.gradle or settings.gradle.kts at the repository root. This is not an Android/Gradle project root."
2026-12-10T11:36:04.5775765Z   exit 1
2026-12-10T11:36:04.5776160Z fi
2026-12-10T11:36:04.5819557Z shell: /usr/bin/bash -e {0}
2026-12-10T11:36:04.5820043Z env:
2026-12-10T11:36:04.5820609Z   ANDROID_DEBUG_KEYSTORE: /home/runner/work/_temp/phoneide-debug.jks
2026-12-10T11:36:04.5821331Z   ANDROID_DEBUG_STORE_PASS: android
2026-12-10T11:36:04.5821982Z   ANDROID_DEBUG_KEY_ALIAS: androiddebugkey
2026-12-10T11:36:04.5822577Z   ANDROID_DEBUG_KEY_PASS: android
2026-12-10T11:36:04.5823297Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:36:04.5824425Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:36:04.5825232Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:36:04.5825828Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:36:04.5826399Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:36:04.5826991Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:36:04.5827832Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:36:04.5828742Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:36:04.5829363Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:36:04.5829902Z ##[endgroup]
2026-12-10T11:36:04.7505656Z ##[group]Run chmod +x gradlew 2>/dev/null || true
2026-12-10T11:36:04.7506388Z chmod +x gradlew 2>/dev/null || true
2026-12-10T11:36:04.7507414Z if [ -x ./gradlew ]; then ./gradlew assembleDebug --stacktrace; else gradle assembleDebug --stacktrace; fi
2026-12-10T11:36:04.7550976Z shell: /usr/bin/bash -e {0}
2026-12-10T11:36:04.7551458Z env:
2026-12-10T11:36:04.7552030Z   ANDROID_DEBUG_KEYSTORE: /home/runner/work/_temp/phoneide-debug.jks
2026-12-10T11:36:04.7552767Z   ANDROID_DEBUG_STORE_PASS: android
2026-12-10T11:36:04.7553328Z   ANDROID_DEBUG_KEY_ALIAS: androiddebugkey
2026-12-10T11:36:04.7553903Z   ANDROID_DEBUG_KEY_PASS: android
2026-12-10T11:36:04.7554773Z   JAVA_HOME: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:36:04.7555704Z   JAVA_HOME_17_X64: /opt/hostedtoolcache/Java_Temurin-Hotspot_jdk/17.0.21-2/x64
2026-12-10T11:36:04.7556512Z   GRADLE_ACTION_ID: gradle/actions/setup-gradle
2026-12-10T11:36:04.7557161Z   GRADLE_USER_HOME: /home/runner/.gradle
2026-12-10T11:36:04.7557738Z   GRADLE_BUILD_ACTION_SETUP_COMPLETED: true
2026-12-10T11:36:04.7558323Z   GRADLE_BUILD_ACTION_CACHE_RESTORED: true
2026-12-10T11:36:04.7559166Z   DEVELOCITY_INJECTION_INIT_SCRIPT_NAME: gradle-actions.inject-develocity.init.gradle
2026-12-10T11:36:04.7560101Z   DEVELOCITY_INJECTION_CUSTOM_VALUE: gradle-actions
2026-12-10T11:36:04.7560721Z   GITHUB_DEPENDENCY_GRAPH_ENABLED: false
2026-12-10T11:36:04.7561254Z ##[endgroup]
2026-12-10T11:36:07.7465799Z Starting a Gradle Daemon (subsequent builds will be faster)
2026-12-10T11:36:16.2486109Z Type-safe project accessors is an incubating feature.
2026-12-10T11:36:20.7466364Z Project version: v0.1.1-internal.1+branch.dev.commit.ddd4a28.timestamp.20261210113617
2026-12-10T11:36:23.4521111Z 
2026-12-10T11:36:23.4527156Z > Configure project :build-logic:desugaring
2026-12-10T11:36:23.4546596Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:36:23.4575710Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:36:23.8485584Z 
2026-12-10T11:36:23.8502743Z > Configure project :build-logic:plugins
2026-12-10T11:36:23.8515121Z WARNING: Unsupported Kotlin plugin version.
2026-12-10T11:36:23.8532291Z The `embedded-kotlin` and `kotlin-dsl` plugins rely on features of Kotlin `1.9.22` that might work differently than in the requested version `1.9.24`.
2026-12-10T11:36:24.7467569Z 
2026-12-10T11:36:24.7474986Z > Task :build-logic:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:36:25.1461586Z > Task :build-deps-common:desugaring-core:compileJava
2026-12-10T11:36:25.1465415Z > Task :build-deps-common:desugaring-core:processResources NO-SOURCE
2026-12-10T11:36:25.1468207Z > Task :build-deps-common:desugaring-core:classes
2026-12-10T11:36:25.1469298Z > Task :build-logic:desugaring:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:36:25.2475415Z > Task :build-deps-common:desugaring-core:jar
2026-12-10T11:36:25.9460868Z > Task :build-logic:plugins:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:36:25.9510386Z > Task :build-logic:common:processResources NO-SOURCE
2026-12-10T11:36:25.9578478Z > Task :build-logic:desugaring:pluginDescriptors
2026-12-10T11:36:25.9625122Z > Task :build-logic:desugaring:processResources
2026-12-10T11:36:25.9655594Z > Task :build-logic:plugins:extractPrecompiledScriptPluginPlugins
2026-12-10T11:36:25.9656541Z > Task :build-logic:properties-parser:processResources NO-SOURCE
2026-12-10T11:36:25.9657486Z > Task :build-logic:plugins:generateScriptPluginAdapters
2026-12-10T11:36:26.0465273Z > Task :build-logic:plugins:pluginDescriptors
2026-12-10T11:36:26.0466515Z > Task :build-logic:plugins:processResources
2026-12-10T11:36:34.3472743Z > Task :build-logic:common:compileKotlin
2026-12-10T11:36:34.4495503Z > Task :build-logic:common:compileJava NO-SOURCE
2026-12-10T11:36:36.4462509Z > Task :build-logic:desugaring:compileKotlin
2026-12-10T11:36:36.6510899Z > Task :build-logic:properties-parser:compileJava
2026-12-10T11:36:36.6534935Z > Task :build-logic:desugaring:compileJava NO-SOURCE
2026-12-10T11:36:36.7483582Z > Task :build-logic:plugins:generateExternalPluginSpecBuilders
2026-12-10T11:36:36.7505738Z > Task :build-logic:common:classes UP-TO-DATE
2026-12-10T11:36:36.8481193Z > Task :build-logic:common:jar
2026-12-10T11:36:36.8515388Z > Task :build-logic:desugaring:classes
2026-12-10T11:36:36.8565335Z > Task :build-logic:desugaring:jar
2026-12-10T11:36:41.7469903Z > Task :build-logic:plugins:compilePluginsBlocks
2026-12-10T11:36:41.7470710Z > Task :build-logic:properties-parser:classes
2026-12-10T11:36:41.8469117Z > Task :build-logic:properties-parser:jar
2026-12-10T11:36:42.5460797Z > Task :build-logic:plugins:generatePrecompiledScriptPluginAccessors
2026-12-10T11:36:48.8463350Z > Task :build-logic:plugins:compileKotlin
2026-12-10T11:36:49.5460547Z > Task :build-logic:plugins:compileJava
2026-12-10T11:36:49.5461681Z > Task :build-logic:plugins:classes
2026-12-10T11:36:49.6475658Z > Task :build-logic:plugins:jar
2026-12-10T11:36:52.8460628Z 
2026-12-10T11:36:52.8471553Z > Configure project :core:actions
2026-12-10T11:36:52.8472883Z WARNING: The option setting 'android.jetifier.ignorelist=common-30.2.2.jar' is experimental.
2026-12-10T11:36:52.8474761Z Simple version name is '0.1.1-internal' (from version v0.1.1-internal.1+branch.dev.commit.ddd4a28.timestamp.20261210113617)
2026-12-10T11:36:52.8476127Z Version code is '11' (from version 0.1.1-internal).
2026-12-10T11:36:52.8478937Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:36:52.8479948Z Signing key not found. Debug signing will be used.
2026-12-10T11:36:56.1457951Z 
2026-12-10T11:36:56.1461857Z > Configure project :build-deps:appintro
2026-12-10T11:36:56.1463080Z IDE_SIGNING_URL is not set. Debug key will be used to sign the APK
2026-12-10T11:36:56.1464063Z Signing key not found. Debug signing will be used.
2026-12-10T11:36:56.4457923Z 
2026-12-10T11:36:56.4465420Z > Configure project :build-deps:google-java-format
2026-12-10T11:36:56.4467359Z Signing key not found. Debug signing will be used.
2026-12-10T11:36:59.0471148Z 
2026-12-10T11:36:59.0489068Z > Task :build-deps:logback-core:compileJava
2026-12-10T11:36:59.0546207Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/CoreConstants.java:224: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:36:59.0560152Z     public static final int UNBOUND_HISTORY = UNBOUNDED_HISTORY;
2026-12-10T11:36:59.0585038Z                             ^
2026-12-10T11:36:59.0616265Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/OptionHelper.java:262: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:36:59.0633531Z     public static boolean isEmpty(String str) {
2026-12-10T11:36:59.0646025Z                           ^
2026-12-10T11:36:59.0676114Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/StatusPrinter.java:29: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:36:59.0684986Z public class StatusPrinter {
2026-12-10T11:36:59.0713574Z        ^
2026-12-10T11:36:59.0727683Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:48: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:36:59.0756729Z                     AccessController.checkPermission(new RuntimePermission("getClassLoader"));
2026-12-10T11:36:59.0775434Z                     ^
2026-12-10T11:36:59.0778007Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:36:59.0780770Z         HAS_GET_CLASS_LOADER_PERMISSION = AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:36:59.0782385Z                                           ^
2026-12-10T11:36:59.0784767Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/Loader.java:159: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:36:59.0787366Z             return AccessController.doPrivileged(new PrivilegedAction<ClassLoader>() {
2026-12-10T11:36:59.0788425Z                    ^
2026-12-10T11:36:59.0790458Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/util/ExecutorServiceUtil.java:70: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:36:59.0792638Z     static public ExecutorService newExecutorService() {
2026-12-10T11:36:59.0793541Z                                   ^
2026-12-10T11:36:59.0795914Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/pattern/PatternLayoutBase.java:108: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:36:59.0798330Z     protected void setContextForConverters(Converter<E> head) {
2026-12-10T11:36:59.0799306Z                    ^
2026-12-10T11:36:59.0801425Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/pattern/PatternLayoutEncoderBase.java:55: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:36:59.0804024Z     public void setOutputPatternAsPresentationHeader(boolean outputPatternAsHeader) {
2026-12-10T11:36:59.0805352Z                 ^
2026-12-10T11:36:59.3463440Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/status/OnPrintStreamStatusListenerBase.java uses or overrides a deprecated API.
2026-12-10T11:36:59.3495263Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:36:59.3526170Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/external/logback-android/logback-core/src/main/java/ch/qos/logback/core/joran/sanity/SanityChecker.java uses unchecked or unsafe operations.
2026-12-10T11:36:59.3528258Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:36:59.3554917Z 9 warnings
2026-12-10T11:36:59.4458699Z 
2026-12-10T11:36:59.4480839Z > Task :build-deps:logback-core:processResources NO-SOURCE
2026-12-10T11:36:59.4482053Z > Task :build-deps:logback-core:classes
2026-12-10T11:36:59.5463848Z > Task :build-deps:logback-core:jar
2026-12-10T11:36:59.9471924Z 
2026-12-10T11:36:59.9485768Z > Configure project :core:app
2026-12-10T11:36:59.9493468Z ##[notice]Debug builds will be signed with the pre-created CI debug keystore.
2026-12-10T11:37:00.0460897Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:37:00.0463635Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:00.4459527Z 
2026-12-10T11:37:00.4485376Z > Configure project :core:common
2026-12-10T11:37:00.4505216Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:00.5469285Z 
2026-12-10T11:37:00.5493303Z > Configure project :core:indexing-api
2026-12-10T11:37:00.5494998Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:00.7458798Z 
2026-12-10T11:37:00.7465673Z > Configure project :core:indexing-core
2026-12-10T11:37:00.7466875Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:00.8468348Z 
2026-12-10T11:37:00.8469428Z > Configure project :core:lsp-api
2026-12-10T11:37:00.8470531Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:01.0460975Z 
2026-12-10T11:37:01.0468143Z > Configure project :core:lsp-models
2026-12-10T11:37:01.0470622Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:01.1458244Z 
2026-12-10T11:37:01.1458998Z > Configure project :core:projects
2026-12-10T11:37:01.1460286Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:01.2458049Z 
2026-12-10T11:37:01.2458974Z > Configure project :core:resources
2026-12-10T11:37:01.2460374Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:01.3476894Z 
2026-12-10T11:37:01.3505302Z > Configure project :editor:api
2026-12-10T11:37:01.3506253Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:01.6458128Z 
2026-12-10T11:37:01.6465418Z > Configure project :editor:impl
2026-12-10T11:37:01.6466189Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:03.9465325Z 
2026-12-10T11:37:03.9485619Z > Configure project :editor:treesitter
2026-12-10T11:37:03.9496969Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:04.1483791Z 
2026-12-10T11:37:04.1500150Z > Configure project :event:eventbus-android
2026-12-10T11:37:04.1502136Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:04.2468972Z 
2026-12-10T11:37:04.2483865Z > Configure project :event:eventbus-events
2026-12-10T11:37:04.2486040Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:04.4471879Z 
2026-12-10T11:37:04.4480177Z > Configure project :java:javac-services
2026-12-10T11:37:04.4481613Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:04.5458534Z 
2026-12-10T11:37:04.5485809Z > Configure project :java:lsp
2026-12-10T11:37:04.5494515Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:04.6458614Z 
2026-12-10T11:37:04.6459648Z > Configure project :logging:idestats
2026-12-10T11:37:04.6460951Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:05.0465188Z 
2026-12-10T11:37:05.0477695Z > Configure project :logging:logsender
2026-12-10T11:37:05.0478514Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:05.1457996Z 
2026-12-10T11:37:05.1459064Z > Configure project :logging:logsender-sample
2026-12-10T11:37:05.1460933Z ##[notice]Debug builds will be signed with the pre-created CI debug keystore.
2026-12-10T11:37:05.1464095Z ##[warning]Release signing has no usable keystore secret; using the debug keystore.
2026-12-10T11:37:05.1466100Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:07.1466702Z 
2026-12-10T11:37:07.1467544Z > Configure project :termux:application
2026-12-10T11:37:07.1468512Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:09.3460326Z Checking the license for package NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/licenses
2026-12-10T11:37:09.3461917Z License for package NDK (Side by side) 26.1.10909125 accepted.
2026-12-10T11:37:09.3462981Z Preparing "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125".
2026-12-10T11:37:21.7458816Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" ready.
2026-12-10T11:37:21.7460093Z Installing NDK (Side by side) 26.1.10909125 in /usr/local/lib/android/sdk/ndk/26.1.10909125
2026-12-10T11:37:21.7461302Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" complete.
2026-12-10T11:37:22.1476013Z "Install NDK (Side by side) 26.1.10909125 v.26.1.10909125" finished.
2026-12-10T11:37:22.6471675Z 
2026-12-10T11:37:22.6472695Z > Configure project :termux:emulator
2026-12-10T11:37:22.6473816Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:22.7458293Z 
2026-12-10T11:37:22.7459158Z > Configure project :termux:shared
2026-12-10T11:37:22.7460165Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:22.8462716Z 
2026-12-10T11:37:22.8485869Z > Configure project :termux:view
2026-12-10T11:37:22.8499952Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:22.9475223Z 
2026-12-10T11:37:22.9495486Z > Configure project :testing:androidTest
2026-12-10T11:37:22.9505299Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:23.0465207Z 
2026-12-10T11:37:23.0468505Z > Configure project :testing:benchmarks
2026-12-10T11:37:23.0469435Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:23.0470556Z WARNING: BuildType 'debug' is both debuggable and has 'isMinifyEnabled' set to true.
2026-12-10T11:37:23.0472559Z Debuggable builds are no longer name minified and all code optimizations and obfuscation will be disabled.
2026-12-10T11:37:23.2466105Z 
2026-12-10T11:37:23.2468870Z > Configure project :testing:lspTest
2026-12-10T11:37:23.2469971Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:23.3458363Z 
2026-12-10T11:37:23.3461184Z > Configure project :testing:unitTest
2026-12-10T11:37:23.3462133Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:24.2457666Z 
2026-12-10T11:37:24.2474594Z > Configure project :utilities:flashbar
2026-12-10T11:37:24.2475658Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:24.4462143Z 
2026-12-10T11:37:24.4483934Z > Configure project :utilities:preferences
2026-12-10T11:37:24.4485725Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:24.5457585Z 
2026-12-10T11:37:24.5459879Z > Configure project :utilities:templates-api
2026-12-10T11:37:24.5461225Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:24.6460246Z 
2026-12-10T11:37:24.6467374Z > Configure project :utilities:templates-impl
2026-12-10T11:37:24.6468441Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:24.7458491Z 
2026-12-10T11:37:24.7464025Z > Configure project :utilities:treeview
2026-12-10T11:37:24.7465303Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:24.8457891Z 
2026-12-10T11:37:24.8458671Z > Configure project :utilities:uidesigner
2026-12-10T11:37:24.8459682Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:24.9457982Z 
2026-12-10T11:37:24.9474864Z > Configure project :utilities:xml-inflater
2026-12-10T11:37:24.9476419Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:25.0474003Z 
2026-12-10T11:37:25.0495771Z > Configure project :xml:aaptcompiler
2026-12-10T11:37:25.0506088Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:25.2475522Z 
2026-12-10T11:37:25.2495446Z > Configure project :xml:lsp
2026-12-10T11:37:25.2526612Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:25.6458002Z 
2026-12-10T11:37:25.6458992Z > Configure project :xml:resources-api
2026-12-10T11:37:25.6460207Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:25.7457941Z 
2026-12-10T11:37:25.7458885Z > Configure project :xml:utils
2026-12-10T11:37:25.7459873Z Signing key not found. Debug signing will be used.
2026-12-10T11:37:32.4474953Z 
2026-12-10T11:37:32.4515592Z > Task :core:actions:preBuild UP-TO-DATE
2026-12-10T11:37:32.4516516Z > Task :core:actions:preDebugBuild UP-TO-DATE
2026-12-10T11:37:32.8489281Z > Task :core:actions:mergeDebugJniLibFolders
2026-12-10T11:37:32.8526294Z > Task :core:actions:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:37:32.8562878Z > Task :core:actions:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:37:32.8567330Z > Task :utilities:build-info:generateBuildInfo
2026-12-10T11:37:32.9505598Z > Task :utilities:build-info:compileJava
2026-12-10T11:37:32.9565245Z > Task :utilities:framework-stubs:compileJava NO-SOURCE
2026-12-10T11:37:32.9595541Z > Task :utilities:shared:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:33.0466027Z > Task :utilities:shared:processResources NO-SOURCE
2026-12-10T11:37:33.0475497Z > Task :editor:lexers:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:33.0505575Z > Task :editor:lexers:compileKotlin NO-SOURCE
2026-12-10T11:37:34.2466895Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:53: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.2484739Z 
2026-12-10T11:37:34.2485066Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:37:34.2544870Z import java.security.AccessController;
2026-12-10T11:37:34.2545669Z                     ^
2026-12-10T11:37:34.3463389Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.3495163Z import java.security.AccessController;
2026-12-10T11:37:34.3524860Z                     ^
2026-12-10T11:37:34.3576493Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.3635249Z import java.security.AccessController;
2026-12-10T11:37:34.3665068Z                     ^
2026-12-10T11:37:34.3696210Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.3698701Z import java.security.AccessControlContext;
2026-12-10T11:37:34.3724864Z                     ^
2026-12-10T11:37:34.3751144Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.3774935Z import java.security.AccessController;
2026-12-10T11:37:34.3804868Z                     ^
2026-12-10T11:37:34.3836076Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.3838486Z import java.security.AccessController;
2026-12-10T11:37:34.3864878Z                     ^
2026-12-10T11:37:34.4506716Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:48: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.4535231Z import java.security.AccessController;
2026-12-10T11:37:34.4564946Z                     ^
2026-12-10T11:37:34.4576360Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:49: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.4595168Z import java.security.AccessControlContext;
2026-12-10T11:37:34.4624977Z                     ^
2026-12-10T11:37:34.4636176Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.4655072Z import java.security.AccessController;
2026-12-10T11:37:34.4684948Z                     ^
2026-12-10T11:37:34.4716238Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.4724931Z import java.security.AccessController;
2026-12-10T11:37:34.4745048Z                     ^
2026-12-10T11:37:34.5516982Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serialize/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.5519481Z import java.security.AccessController;
2026-12-10T11:37:34.5545043Z                     ^
2026-12-10T11:37:34.5576878Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/CharInfo.java:54: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.5597071Z import java.security.AccessController;
2026-12-10T11:37:34.5601201Z                     ^
2026-12-10T11:37:34.5630747Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xml/internal/serializer/OutputPropertiesFactory.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:34.5654984Z import java.security.AccessController;
2026-12-10T11:37:34.5657411Z                     ^
2026-12-10T11:37:35.1496990Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/bcel/internal/util/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:35.1525248Z import java.security.AccessController;
2026-12-10T11:37:35.1555078Z                     ^
2026-12-10T11:37:35.5470027Z 
2026-12-10T11:37:35.5515588Z > Task :core:actions:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:37:37.1478840Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/xsltc/trax/TemplatesImpl.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1480831Z 
2026-12-10T11:37:37.1525233Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:37:37.1555437Z import java.security.AccessController;
2026-12-10T11:37:37.1665234Z                     ^
2026-12-10T11:37:37.1726521Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xalan/internal/utils/SecuritySupport.java:50: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1793565Z import java.security.AccessController;
2026-12-10T11:37:37.1835031Z                     ^
2026-12-10T11:37:37.1866398Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/xinclude/SecuritySupport.java:45: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1868625Z import java.security.AccessController;
2026-12-10T11:37:37.1869248Z                     ^
2026-12-10T11:37:37.1871205Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/utils/SecuritySupport.java:46: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1904936Z import java.security.AccessController;
2026-12-10T11:37:37.1928666Z                     ^
2026-12-10T11:37:37.1929845Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:43: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1931022Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1931439Z                 ^
2026-12-10T11:37:37.1932411Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:60: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1933514Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1933899Z             ^
2026-12-10T11:37:37.1935337Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:72: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1937533Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.1938276Z                 ^
2026-12-10T11:37:37.1939864Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:86: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1941758Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1942170Z             ^
2026-12-10T11:37:37.1943107Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:103: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.1944135Z                     return new Boolean(f.exists());
2026-12-10T11:37:37.1944860Z                            ^
2026-12-10T11:37:37.1946569Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1948557Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1949261Z             ^
2026-12-10T11:37:37.1950914Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/xml/sax/helpers/NewInstance.java:72: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.1952810Z         if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.1953417Z                   ^
2026-12-10T11:37:37.1958499Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:175: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.1960574Z                 if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.1961300Z                           ^
2026-12-10T11:37:37.1963195Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:363: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1973996Z               AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1974892Z               ^
2026-12-10T11:37:37.1976551Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:387: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1978445Z             : (String) AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1979128Z                        ^
2026-12-10T11:37:37.1980835Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/org/w3c/dom/bootstrap/DOMImplementationRegistry.java:415: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1982826Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1983520Z                 ^
2026-12-10T11:37:37.1985264Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/namespace/QName.java:130: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1987305Z             String valueUseCompatibleSerialVersionUID = (String) AccessController.doPrivileged(
2026-12-10T11:37:37.1988256Z                                                                  ^
2026-12-10T11:37:37.1990489Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1992399Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1993062Z                 ^
2026-12-10T11:37:37.1994962Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:75: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.1997237Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.1997919Z             ^
2026-12-10T11:37:37.1999599Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:87: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2001594Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2002344Z                 ^
2026-12-10T11:37:37.2004002Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:101: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2006066Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2006716Z             ^
2026-12-10T11:37:37.2008336Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:118: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2010078Z                     return new Boolean(f.exists());
2026-12-10T11:37:37.2010644Z                            ^
2026-12-10T11:37:37.2012333Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/SecuritySupport.java:116: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2014195Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2015014Z             ^
2026-12-10T11:37:37.2016571Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2018319Z         if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.2018899Z                   ^
2026-12-10T11:37:37.2020553Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/datatype/FactoryFinder.java:309: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2022496Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:37:37.2023227Z                    ^
2026-12-10T11:37:37.2025039Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:63: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2026964Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2027658Z                 ^
2026-12-10T11:37:37.2029267Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:76: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2031131Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2031799Z             ^
2026-12-10T11:37:37.2033356Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:88: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2035676Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2036452Z                 ^
2026-12-10T11:37:37.2038075Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2040183Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2040977Z                 ^
2026-12-10T11:37:37.2042665Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:117: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2044762Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2045424Z             ^
2026-12-10T11:37:37.2047069Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:135: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2049044Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2049793Z             ^
2026-12-10T11:37:37.2051470Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:155: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2053342Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2053988Z             ^
2026-12-10T11:37:37.2055712Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:172: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2057489Z                     return new Boolean(f.exists());
2026-12-10T11:37:37.2058062Z                            ^
2026-12-10T11:37:37.2059771Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/SecuritySupport.java:170: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2061698Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2062366Z             ^
2026-12-10T11:37:37.2064011Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:259: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2065954Z         if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.2066529Z                   ^
2026-12-10T11:37:37.2068172Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:350: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2069970Z         if (System.getSecurityManager() == null) {
2026-12-10T11:37:37.2070563Z                   ^
2026-12-10T11:37:37.2072261Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:390: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2074103Z             AccessControlContext acc) {
2026-12-10T11:37:37.2074787Z             ^
2026-12-10T11:37:37.2076429Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:391: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2078464Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:37:37.2079418Z                ^
2026-12-10T11:37:37.2080945Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2082995Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:37:37.2083645Z               ^
2026-12-10T11:37:37.2085254Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:412: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2087142Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:37:37.2087824Z                                          ^
2026-12-10T11:37:37.2089425Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/xpath/XPathFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2091220Z             return AccessController.doPrivileged(new PrivilegedAction<XPathFactory>() {
2026-12-10T11:37:37.2091942Z                    ^
2026-12-10T11:37:37.2093402Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2095226Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2095818Z                 ^
2026-12-10T11:37:37.2097354Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2099264Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2099883Z             ^
2026-12-10T11:37:37.2101400Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2103431Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2104235Z                 ^
2026-12-10T11:37:37.2116471Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2118502Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2119228Z             ^
2026-12-10T11:37:37.2120894Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2122733Z                     return new Boolean(f.exists());
2026-12-10T11:37:37.2123361Z                            ^
2026-12-10T11:37:37.2135451Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2137452Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2138125Z             ^
2026-12-10T11:37:37.2139608Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:198: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2141330Z         if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.2142167Z                   ^
2026-12-10T11:37:37.2143740Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/stream/FactoryFinder.java:358: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2146024Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:37:37.2146753Z                    ^
2026-12-10T11:37:37.2148409Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2150399Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2151119Z         ^
2026-12-10T11:37:37.2152983Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:77: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2155165Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2155889Z             ^
2026-12-10T11:37:37.2157618Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:89: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2159706Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2160514Z                 ^
2026-12-10T11:37:37.2162253Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:103: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2194603Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2195409Z             ^
2026-12-10T11:37:37.2197147Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:120: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2199008Z                     return new Boolean(f.exists());
2026-12-10T11:37:37.2199648Z                            ^
2026-12-10T11:37:37.2201479Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/SecuritySupport.java:118: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2203535Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2204490Z             ^
2026-12-10T11:37:37.2206224Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:178: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2208164Z         if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.2208783Z                   ^
2026-12-10T11:37:37.2210493Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:219: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2212435Z         if (System.getSecurityManager() == null) {
2026-12-10T11:37:37.2213027Z                   ^
2026-12-10T11:37:37.2214663Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/transform/FactoryFinder.java:340: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2216657Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:37:37.2217389Z                    ^
2026-12-10T11:37:37.2219406Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:64: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2221604Z         AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2222320Z         ^
2026-12-10T11:37:37.2224056Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2256491Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2257241Z             ^
2026-12-10T11:37:37.2258939Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2261060Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2261869Z                 ^
2026-12-10T11:37:37.2263632Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:106: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2265903Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2266701Z                 ^
2026-12-10T11:37:37.2268431Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2270442Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2271137Z             ^
2026-12-10T11:37:37.2272855Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:138: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2275140Z             AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2275912Z             ^
2026-12-10T11:37:37.2277640Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:158: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2279621Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2280330Z             ^
2026-12-10T11:37:37.2282016Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:175: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2283885Z                     return new Boolean(f.exists());
2026-12-10T11:37:37.2315375Z                            ^
2026-12-10T11:37:37.2317265Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SecuritySupport.java:173: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2319547Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2320304Z             ^
2026-12-10T11:37:37.2322079Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:264: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2324036Z         if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.2324911Z                   ^
2026-12-10T11:37:37.2327146Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:355: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2329145Z         if (System.getSecurityManager() == null) {
2026-12-10T11:37:37.2330096Z                   ^
2026-12-10T11:37:37.2331963Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:394: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2333973Z             AccessControlContext acc) {
2026-12-10T11:37:37.2334768Z             ^
2026-12-10T11:37:37.2336574Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:395: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2338796Z         return AccessController.doPrivileged(new PrivilegedAction<Boolean>() {
2026-12-10T11:37:37.2339620Z                ^
2026-12-10T11:37:37.2341394Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2343525Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:37:37.2344213Z               ^
2026-12-10T11:37:37.2376367Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:414: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2378463Z         final AccessControlContext acc = AccessController.getContext();
2026-12-10T11:37:37.2379264Z                                          ^
2026-12-10T11:37:37.2381179Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/validation/SchemaFactoryFinder.java:416: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2383367Z             return AccessController.doPrivileged(new PrivilegedAction<SchemaFactory>() {
2026-12-10T11:37:37.2384221Z                    ^
2026-12-10T11:37:37.2415725Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:62: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2417802Z                 AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2418542Z                 ^
2026-12-10T11:37:37.2420297Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:79: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2422330Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2423053Z             ^
2026-12-10T11:37:37.2424967Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:91: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2427103Z                 AccessController.doPrivileged(new PrivilegedExceptionAction() {
2026-12-10T11:37:37.2427911Z                 ^
2026-12-10T11:37:37.2429651Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:105: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2431660Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2432379Z             ^
2026-12-10T11:37:37.2441784Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:122: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2444051Z                     return new Boolean(f.exists());
2026-12-10T11:37:37.2444901Z                            ^
2026-12-10T11:37:37.2446730Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/SecuritySupport.java:120: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2448773Z             AccessController.doPrivileged(new PrivilegedAction() {
2026-12-10T11:37:37.2449498Z             ^
2026-12-10T11:37:37.2451203Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:197: warning: [removal] getSecurityManager() in System has been deprecated and marked for removal
2026-12-10T11:37:37.2453097Z         if (System.getSecurityManager() != null) {
2026-12-10T11:37:37.2453723Z                   ^
2026-12-10T11:37:37.2455676Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/xml/parsers/FactoryFinder.java:306: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:37.2457787Z             return AccessController.doPrivileged(new PrivilegedAction<T>() {
2026-12-10T11:37:37.2458579Z                    ^
2026-12-10T11:37:37.2460429Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:137: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2462868Z         supportedProps.put(Constants.SAX_FEATURE_PREFIX + Constants.STRING_INTERNING_FEATURE , new Boolean(true));
2026-12-10T11:37:37.2464047Z                                                                                                ^
2026-12-10T11:37:37.2486944Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:139: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2489495Z         supportedProps.put(Constants.XERCES_FEATURE_PREFIX + Constants.ALLOW_JAVA_ENCODINGS_FEATURE,  new Boolean(true)) ;
2026-12-10T11:37:37.2490662Z                                                                                                       ^
2026-12-10T11:37:37.2492713Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:142: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2495026Z         supportedProps.put(Constants.READER_IN_DEFINED_STATE, new Boolean(true));
2026-12-10T11:37:37.2495853Z                                                               ^
2026-12-10T11:37:37.2497805Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:143: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2499884Z         supportedProps.put(Constants.REUSE_INSTANCE, new Boolean(true));
2026-12-10T11:37:37.2500701Z                                                      ^
2026-12-10T11:37:37.2502595Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jaxp/src/main/java/jaxp/sun/org/apache/xerces/internal/impl/PropertyManager.java:144: warning: [removal] Boolean(boolean) in Boolean has been deprecated and marked for removal
2026-12-10T11:37:37.2505161Z         supportedProps.put(Constants.ZEPHYR_PROPERTY_PREFIX + Constants.STAX_REPORT_CDATA_EVENT , new Boolean(false));
2026-12-10T11:37:37.2506602Z                                                                                                   ^
2026-12-10T11:37:38.1459942Z 
2026-12-10T11:37:38.1495282Z > Task :editor:lexers:compileJava
2026-12-10T11:37:38.1503348Z > Task :editor:lexers:processResources NO-SOURCE
2026-12-10T11:37:38.1538983Z > Task :editor:lexers:classes
2026-12-10T11:37:38.2468753Z > Task :editor:lexers:jar
2026-12-10T11:37:38.3466267Z > Task :logging:logger:processResources NO-SOURCE
2026-12-10T11:37:38.3485676Z > Task :utilities:build-info:processResources NO-SOURCE
2026-12-10T11:37:38.3514951Z > Task :utilities:build-info:classes
2026-12-10T11:37:38.3544967Z > Task :utilities:build-info:jar
2026-12-10T11:37:38.3559487Z > Task :event:eventbus:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:38.3605000Z > Task :event:eventbus:compileKotlin NO-SOURCE
2026-12-10T11:37:38.7462217Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses or overrides a deprecated API.
2026-12-10T11:37:38.7463645Z 
2026-12-10T11:37:38.7490201Z > Task :event:eventbus:compileJava
2026-12-10T11:37:38.7493749Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:37:38.7519045Z 
2026-12-10T11:37:38.7520429Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus/src/main/java/org/greenrobot/eventbus/meta/AbstractSubscriberInfo.java uses unchecked or unsafe operations.
2026-12-10T11:37:38.7545056Z > Task :event:eventbus:processResources NO-SOURCE
2026-12-10T11:37:38.7545993Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:37:38.7568756Z > Task :event:eventbus:classes
2026-12-10T11:37:38.7591874Z > Task :event:eventbus:jar
2026-12-10T11:37:38.7615134Z > Task :core:actions:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:41.4465801Z > Task :core:actions:generateDebugResValues
2026-12-10T11:37:41.4515041Z > Task :core:actions:generateDebugResources
2026-12-10T11:37:41.6465449Z > Task :core:actions:packageDebugResources
2026-12-10T11:37:41.6485149Z > Task :core:common:preBuild UP-TO-DATE
2026-12-10T11:37:41.6515226Z > Task :core:common:preDebugBuild UP-TO-DATE
2026-12-10T11:37:41.6519185Z > Task :core:actions:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:37:41.6565693Z > Task :core:common:generateDebugResValues
2026-12-10T11:37:41.7464852Z > Task :core:common:generateDebugResources
2026-12-10T11:37:42.3488233Z > Task :core:common:packageDebugResources
2026-12-10T11:37:42.4465975Z > Task :core:resources:preBuild UP-TO-DATE
2026-12-10T11:37:42.4473718Z > Task :core:resources:preDebugBuild UP-TO-DATE
2026-12-10T11:37:42.4515022Z > Task :core:common:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:37:42.4545096Z > Task :core:resources:generateDebugResValues
2026-12-10T11:37:42.8495759Z > Task :core:resources:generateDebugResources
2026-12-10T11:37:43.5485811Z > Task :core:resources:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:37:44.1458964Z > Task :core:resources:packageDebugResources
2026-12-10T11:37:44.3458835Z > Task :core:resources:dataBindingGenBaseClassesDebug
2026-12-10T11:37:44.3475488Z > Task :event:eventbus-android:preBuild UP-TO-DATE
2026-12-10T11:37:44.3504968Z > Task :event:eventbus-android:preDebugBuild UP-TO-DATE
2026-12-10T11:37:44.3505964Z > Task :event:eventbus-android:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:37:44.3526573Z > Task :event:eventbus-android:generateDebugResValues
2026-12-10T11:37:44.3529490Z > Task :event:eventbus-android:generateDebugResources
2026-12-10T11:37:44.3538025Z > Task :event:eventbus-android:packageDebugResources
2026-12-10T11:37:44.4462772Z > Task :event:eventbus-android:dataBindingGenBaseClassesDebug
2026-12-10T11:37:44.4495201Z > Task :event:eventbus-events:preBuild UP-TO-DATE
2026-12-10T11:37:44.4496337Z > Task :event:eventbus-events:preDebugBuild UP-TO-DATE
2026-12-10T11:37:44.4525119Z > Task :event:eventbus-events:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:37:44.4554960Z > Task :event:eventbus-events:generateDebugResValues
2026-12-10T11:37:44.4585411Z > Task :event:eventbus-events:generateDebugResources
2026-12-10T11:37:44.4586331Z > Task :event:eventbus-events:packageDebugResources
2026-12-10T11:37:44.4614994Z > Task :event:eventbus-events:dataBindingGenBaseClassesDebug
2026-12-10T11:37:44.4644928Z > Task :utilities:flashbar:preBuild UP-TO-DATE
2026-12-10T11:37:44.4666447Z > Task :utilities:flashbar:preDebugBuild UP-TO-DATE
2026-12-10T11:37:44.5468702Z > Task :utilities:flashbar:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:37:44.5475367Z > Task :utilities:flashbar:generateDebugResValues
2026-12-10T11:37:44.5505045Z > Task :utilities:flashbar:generateDebugResources
2026-12-10T11:37:44.6458830Z > Task :utilities:flashbar:packageDebugResources
2026-12-10T11:37:44.7475094Z > Task :utilities:flashbar:dataBindingGenBaseClassesDebug
2026-12-10T11:37:44.8485351Z > Task :core:common:dataBindingGenBaseClassesDebug
2026-12-10T11:37:44.9495964Z > Task :core:actions:dataBindingGenBaseClassesDebug
2026-12-10T11:37:44.9515239Z > Task :core:actions:generateDebugBuildConfig
2026-12-10T11:37:45.1459759Z > Task :core:actions:parseDebugLocalResources
2026-12-10T11:37:45.1460930Z > Task :core:common:parseDebugLocalResources
2026-12-10T11:37:45.2495784Z > Task :event:eventbus-android:parseDebugLocalResources
2026-12-10T11:37:45.2538324Z > Task :event:eventbus-events:parseDebugLocalResources
2026-12-10T11:37:45.3465961Z > Task :core:resources:parseDebugLocalResources
2026-12-10T11:37:45.3494751Z > Task :event:eventbus-android:generateDebugRFile
2026-12-10T11:37:45.3525187Z > Task :event:eventbus-events:generateDebugRFile
2026-12-10T11:37:45.4485519Z > Task :core:common:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:45.4515293Z > Task :core:common:generateDebugBuildConfig
2026-12-10T11:37:45.4545199Z > Task :core:resources:generateDebugBuildConfig
2026-12-10T11:37:45.5485411Z > Task :core:resources:javaPreCompileDebug
2026-12-10T11:37:45.5515227Z > Task :event:eventbus-android:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:45.5545137Z > Task :event:eventbus-android:generateDebugBuildConfig
2026-12-10T11:37:45.5575161Z > Task :event:eventbus-android:compileDebugKotlin NO-SOURCE
2026-12-10T11:37:45.5605241Z > Task :utilities:flashbar:parseDebugLocalResources
2026-12-10T11:37:45.6469478Z > Task :event:eventbus-events:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:45.6495416Z > Task :event:eventbus-events:generateDebugBuildConfig
2026-12-10T11:37:45.6525077Z > Task :event:eventbus-events:javaPreCompileDebug
2026-12-10T11:37:45.6555185Z > Task :utilities:flashbar:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:45.6556123Z > Task :utilities:flashbar:generateDebugBuildConfig
2026-12-10T11:37:45.6584949Z > Task :event:eventbus-android:javaPreCompileDebug
2026-12-10T11:37:45.7475886Z > Task :utilities:flashbar:javaPreCompileDebug
2026-12-10T11:37:45.8515739Z > Task :core:resources:generateDebugRFile
2026-12-10T11:37:46.1486229Z > Task :event:eventbus-android:compileDebugJavaWithJavac
2026-12-10T11:37:46.5465952Z > Task :utilities:flashbar:generateDebugRFile
2026-12-10T11:37:46.8475576Z > Task :core:resources:compileDebugJavaWithJavac
2026-12-10T11:37:47.0485649Z > Task :core:resources:bundleLibCompileToJarDebug
2026-12-10T11:37:47.1470676Z > Task :core:common:generateDebugRFile
2026-12-10T11:37:47.1485881Z > Task :event:eventbus-android:bundleLibCompileToJarDebug
2026-12-10T11:37:47.9465844Z > Task :core:actions:generateDebugRFile
2026-12-10T11:37:47.9555758Z > Task :core:actions:extractDeepLinksForAarDebug
2026-12-10T11:37:47.9595290Z > Task :core:common:javaPreCompileDebug
2026-12-10T11:37:48.0471415Z > Task :core:actions:javaPreCompileDebug
2026-12-10T11:37:48.0505303Z > Task :core:actions:mergeDebugShaders
2026-12-10T11:37:48.0565738Z > Task :core:actions:compileDebugShaders NO-SOURCE
2026-12-10T11:37:48.0705822Z > Task :core:actions:generateDebugAssets UP-TO-DATE
2026-12-10T11:37:48.0725323Z > Task :core:actions:packageDebugAssets
2026-12-10T11:37:48.0755220Z > Task :core:actions:prepareDebugArtProfile
2026-12-10T11:37:48.4536116Z > Task :core:actions:prepareLintJarForPublish
2026-12-10T11:37:48.4565199Z > Task :core:actions:processDebugManifest
2026-12-10T11:37:48.4625088Z > Task :core:app:preBuild UP-TO-DATE
2026-12-10T11:37:48.4626655Z > Task :core:app:preDebugBuild UP-TO-DATE
2026-12-10T11:37:48.4628013Z > Task :core:app:mergeDebugNativeDebugMetadata NO-SOURCE
2026-12-10T11:37:48.5525779Z > Task :tooling:api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:48.5546211Z > Task :tooling:builder-model-impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:48.9485767Z > Task :core:actions:writeDebugAarMetadata
2026-12-10T11:37:49.0466600Z > Task :tooling:events:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:52.3495619Z Note: Some input files use or override a deprecated API.
2026-12-10T11:37:52.3496204Z 
2026-12-10T11:37:52.3555302Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:37:52.3556096Z > Task :build-deps:jaxp:compileJava
2026-12-10T11:37:52.3645711Z Note: Some input files additionally use or override a deprecated API that is marked for removal.
2026-12-10T11:37:52.3750455Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:37:52.3835441Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:37:52.3895213Z 100 warnings
2026-12-10T11:37:52.3955579Z only showing the first 100 warnings, of 102 total; use -Xmaxwarns if you would like to see more
2026-12-10T11:37:56.0459673Z 
2026-12-10T11:37:56.0515891Z > Task :tooling:model:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:56.0585441Z > Task :xml:dom:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:56.0615156Z > Task :tooling:impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:56.0705424Z > Task :tooling:impl:processResources NO-SOURCE
2026-12-10T11:37:56.0775575Z > Task :tooling:impl:deleteExistingJarFiles UP-TO-DATE
2026-12-10T11:37:56.0835884Z > Task :tooling:api:processResources NO-SOURCE
2026-12-10T11:37:56.0855291Z > Task :tooling:builder-model-impl:processResources NO-SOURCE
2026-12-10T11:37:56.0915416Z > Task :tooling:events:processResources NO-SOURCE
2026-12-10T11:37:56.0955645Z > Task :tooling:model:processResources NO-SOURCE
2026-12-10T11:37:56.1015833Z > Task :xml:dom:processResources NO-SOURCE
2026-12-10T11:37:56.2466892Z > Task :tooling:plugin-config:compileJava
2026-12-10T11:37:56.2506460Z > Task :tooling:plugin-config:processResources NO-SOURCE
2026-12-10T11:37:56.2534951Z > Task :tooling:plugin-config:classes
2026-12-10T11:37:56.2595329Z > Task :tooling:plugin-config:jar
2026-12-10T11:37:56.2619195Z > Task :utilities:lookup:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:56.2693082Z > Task :utilities:lookup:processResources NO-SOURCE
2026-12-10T11:37:56.2736464Z > Task :core:app:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:37:56.3493647Z > Task :build-deps:jaxp:processResources
2026-12-10T11:37:56.3575421Z > Task :build-deps:jaxp:classes
2026-12-10T11:37:57.1465717Z > Task :tooling:builder-model-impl:compileKotlin
2026-12-10T11:37:57.3524940Z > Task :tooling:builder-model-impl:compileJava NO-SOURCE
2026-12-10T11:37:57.3595775Z > Task :tooling:builder-model-impl:classes UP-TO-DATE
2026-12-10T11:37:57.4516661Z > Task :tooling:builder-model-impl:jar
2026-12-10T11:37:57.4535397Z > Task :core:actions:extractDebugSupportedLocales
2026-12-10T11:37:57.5505416Z > Task :core:app:generateDebugResValues
2026-12-10T11:37:57.6469894Z > Task :build-deps:jaxp:jar
2026-12-10T11:37:57.6487581Z > Task :core:app:extractDebugSupportedLocales
2026-12-10T11:37:57.7465706Z > Task :core:common:extractDebugSupportedLocales
2026-12-10T11:37:57.7536757Z > Task :core:indexing-api:preBuild UP-TO-DATE
2026-12-10T11:37:57.7585656Z > Task :core:indexing-api:preDebugBuild UP-TO-DATE
2026-12-10T11:37:57.7675723Z > Task :core:indexing-api:generateDebugResValues
2026-12-10T11:37:57.7765736Z > Task :core:indexing-api:extractDebugSupportedLocales
2026-12-10T11:37:57.7863227Z > Task :core:indexing-core:preBuild UP-TO-DATE
2026-12-10T11:37:57.7908211Z > Task :core:indexing-core:preDebugBuild UP-TO-DATE
2026-12-10T11:37:57.7950201Z > Task :core:indexing-core:generateDebugResValues
2026-12-10T11:37:57.8017729Z > Task :core:indexing-core:extractDebugSupportedLocales
2026-12-10T11:37:57.8116584Z > Task :core:lsp-api:preBuild UP-TO-DATE
2026-12-10T11:37:57.8165317Z > Task :core:lsp-api:preDebugBuild UP-TO-DATE
2026-12-10T11:37:57.8195230Z > Task :core:lsp-api:generateDebugResValues
2026-12-10T11:37:57.8473764Z > Task :core:lsp-api:extractDebugSupportedLocales
2026-12-10T11:37:57.8535395Z > Task :core:lsp-models:preBuild UP-TO-DATE
2026-12-10T11:37:57.8599594Z > Task :core:lsp-models:preDebugBuild UP-TO-DATE
2026-12-10T11:37:57.8606020Z > Task :core:lsp-models:generateDebugResValues
2026-12-10T11:37:57.8666319Z > Task :core:lsp-models:extractDebugSupportedLocales
2026-12-10T11:37:57.8755321Z > Task :core:projects:preBuild UP-TO-DATE
2026-12-10T11:37:57.8776091Z > Task :core:projects:preDebugBuild UP-TO-DATE
2026-12-10T11:37:57.8835276Z > Task :core:projects:generateDebugResValues
2026-12-10T11:37:57.9475597Z > Task :core:projects:extractDebugSupportedLocales
2026-12-10T11:37:57.9510210Z > Task :core:resources:extractDebugSupportedLocales
2026-12-10T11:37:57.9577570Z > Task :editor:api:preBuild UP-TO-DATE
2026-12-10T11:37:57.9594847Z > Task :editor:api:preDebugBuild UP-TO-DATE
2026-12-10T11:37:57.9655121Z > Task :editor:api:generateDebugResValues
2026-12-10T11:37:57.9705161Z > Task :editor:api:extractDebugSupportedLocales
2026-12-10T11:37:57.9765049Z > Task :editor:impl:preBuild UP-TO-DATE
2026-12-10T11:37:57.9825125Z > Task :editor:impl:preDebugBuild UP-TO-DATE
2026-12-10T11:37:57.9876877Z > Task :editor:impl:generateDebugResValues
2026-12-10T11:37:58.0505672Z > Task :editor:impl:extractDebugSupportedLocales
2026-12-10T11:37:58.0565262Z > Task :editor:treesitter:preBuild UP-TO-DATE
2026-12-10T11:37:58.0601847Z > Task :editor:treesitter:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.0655040Z > Task :editor:treesitter:generateDebugResValues
2026-12-10T11:37:58.0745308Z > Task :editor:treesitter:extractDebugSupportedLocales
2026-12-10T11:37:58.0855373Z > Task :event:eventbus-android:extractDebugSupportedLocales
2026-12-10T11:37:58.0885303Z > Task :event:eventbus-events:extractDebugSupportedLocales
2026-12-10T11:37:58.0955197Z > Task :java:javac-services:preBuild UP-TO-DATE
2026-12-10T11:37:58.0985059Z > Task :java:javac-services:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.1045336Z > Task :java:javac-services:generateDebugResValues
2026-12-10T11:37:58.1046189Z > Task :java:javac-services:extractDebugSupportedLocales
2026-12-10T11:37:58.1119426Z > Task :java:lsp:preBuild UP-TO-DATE
2026-12-10T11:37:58.1195419Z > Task :java:lsp:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.1245388Z > Task :java:lsp:generateDebugResValues
2026-12-10T11:37:58.1305384Z > Task :java:lsp:extractDebugSupportedLocales
2026-12-10T11:37:58.1389568Z > Task :logging:idestats:preBuild UP-TO-DATE
2026-12-10T11:37:58.1415450Z > Task :logging:idestats:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.1487682Z > Task :logging:idestats:generateDebugResValues
2026-12-10T11:37:58.1515651Z > Task :logging:idestats:extractDebugSupportedLocales
2026-12-10T11:37:58.1600612Z > Task :logging:logsender:preBuild UP-TO-DATE
2026-12-10T11:37:58.1654616Z > Task :logging:logsender:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.1685233Z > Task :logging:logsender:generateDebugResValues
2026-12-10T11:37:58.1686234Z > Task :logging:logsender:extractDebugSupportedLocales
2026-12-10T11:37:58.1715070Z > Task :termux:application:preBuild UP-TO-DATE
2026-12-10T11:37:58.1735312Z > Task :termux:application:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.1755244Z > Task :termux:application:generateDebugResValues
2026-12-10T11:37:58.2490611Z > Task :termux:application:extractDebugSupportedLocales
2026-12-10T11:37:58.2555914Z > Task :termux:emulator:preBuild UP-TO-DATE
2026-12-10T11:37:58.2575420Z > Task :termux:emulator:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.2598570Z > Task :termux:emulator:generateDebugResValues
2026-12-10T11:37:58.2638372Z > Task :termux:emulator:extractDebugSupportedLocales
2026-12-10T11:37:58.2715333Z > Task :termux:shared:preBuild UP-TO-DATE
2026-12-10T11:37:58.2765104Z > Task :termux:shared:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.3485669Z > Task :termux:shared:generateDebugResValues
2026-12-10T11:37:58.3564039Z > Task :termux:shared:extractDebugSupportedLocales
2026-12-10T11:37:58.3594934Z > Task :termux:view:preBuild UP-TO-DATE
2026-12-10T11:37:58.3675534Z > Task :termux:view:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.3745465Z > Task :termux:view:generateDebugResValues
2026-12-10T11:37:58.3836330Z > Task :termux:view:extractDebugSupportedLocales
2026-12-10T11:37:58.3865433Z > Task :utilities:flashbar:extractDebugSupportedLocales
2026-12-10T11:37:58.3925228Z > Task :utilities:preferences:preBuild UP-TO-DATE
2026-12-10T11:37:58.3970592Z > Task :utilities:preferences:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.4485608Z > Task :utilities:preferences:generateDebugResValues
2026-12-10T11:37:58.4515331Z > Task :utilities:preferences:extractDebugSupportedLocales
2026-12-10T11:37:58.4565276Z > Task :utilities:templates-api:preBuild UP-TO-DATE
2026-12-10T11:37:58.4566460Z > Task :utilities:templates-api:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.4587585Z > Task :utilities:templates-api:generateDebugResValues
2026-12-10T11:37:58.4588542Z > Task :utilities:templates-api:extractDebugSupportedLocales
2026-12-10T11:37:58.4589419Z > Task :utilities:templates-impl:preBuild UP-TO-DATE
2026-12-10T11:37:58.4590257Z > Task :utilities:templates-impl:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.4591114Z > Task :utilities:templates-impl:generateDebugResValues
2026-12-10T11:37:58.4592072Z > Task :utilities:templates-impl:extractDebugSupportedLocales
2026-12-10T11:37:58.4593018Z > Task :utilities:treeview:preBuild UP-TO-DATE
2026-12-10T11:37:58.4593860Z > Task :utilities:treeview:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.5475576Z > Task :utilities:treeview:generateDebugResValues
2026-12-10T11:37:58.5532324Z > Task :utilities:treeview:extractDebugSupportedLocales
2026-12-10T11:37:58.5533250Z > Task :utilities:uidesigner:preBuild UP-TO-DATE
2026-12-10T11:37:58.5565161Z > Task :utilities:uidesigner:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.5595303Z > Task :utilities:uidesigner:generateDebugResValues
2026-12-10T11:37:58.5625860Z > Task :utilities:uidesigner:extractDebugSupportedLocales
2026-12-10T11:37:58.5626701Z > Task :utilities:xml-inflater:preBuild UP-TO-DATE
2026-12-10T11:37:58.5655271Z > Task :utilities:xml-inflater:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.5684906Z > Task :utilities:xml-inflater:generateDebugResValues
2026-12-10T11:37:58.5735319Z > Task :utilities:xml-inflater:extractDebugSupportedLocales
2026-12-10T11:37:58.5775223Z > Task :xml:aaptcompiler:preBuild UP-TO-DATE
2026-12-10T11:37:58.5776005Z > Task :xml:aaptcompiler:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.5805185Z > Task :xml:aaptcompiler:generateDebugResValues
2026-12-10T11:37:58.6475692Z > Task :xml:aaptcompiler:extractDebugSupportedLocales
2026-12-10T11:37:58.6505424Z > Task :xml:lsp:preBuild UP-TO-DATE
2026-12-10T11:37:58.6535386Z > Task :xml:lsp:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.6565016Z > Task :xml:lsp:generateDebugResValues
2026-12-10T11:37:58.6565763Z > Task :xml:lsp:extractDebugSupportedLocales
2026-12-10T11:37:58.6566525Z > Task :xml:resources-api:preBuild UP-TO-DATE
2026-12-10T11:37:58.6567297Z > Task :xml:resources-api:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.6568050Z > Task :xml:resources-api:generateDebugResValues
2026-12-10T11:37:58.6568786Z > Task :xml:resources-api:extractDebugSupportedLocales
2026-12-10T11:37:58.6569484Z > Task :xml:utils:preBuild UP-TO-DATE
2026-12-10T11:37:58.6570096Z > Task :xml:utils:preDebugBuild UP-TO-DATE
2026-12-10T11:37:58.7505421Z > Task :xml:utils:generateDebugResValues
2026-12-10T11:37:58.7565143Z > Task :xml:utils:extractDebugSupportedLocales
2026-12-10T11:37:58.7598358Z > Task :core:app:generateDebugResources
2026-12-10T11:37:58.7625029Z > Task :core:indexing-api:generateDebugResources
2026-12-10T11:37:58.8486062Z > Task :core:indexing-api:packageDebugResources
2026-12-10T11:37:58.8490660Z > Task :core:indexing-core:generateDebugResources
2026-12-10T11:37:58.8491505Z > Task :core:indexing-core:packageDebugResources
2026-12-10T11:37:58.9525589Z > Task :core:lsp-api:generateDebugResources
2026-12-10T11:37:58.9579036Z > Task :core:lsp-api:packageDebugResources
2026-12-10T11:37:58.9655555Z > Task :core:lsp-models:generateDebugResources
2026-12-10T11:37:59.0495709Z > Task :core:lsp-models:packageDebugResources
2026-12-10T11:37:59.0496660Z > Task :core:projects:generateDebugResources
2026-12-10T11:37:59.0543742Z > Task :core:projects:packageDebugResources
2026-12-10T11:37:59.0554760Z > Task :editor:api:generateDebugResources
2026-12-10T11:37:59.1486835Z > Task :editor:api:packageDebugResources
2026-12-10T11:37:59.1505177Z > Task :editor:impl:generateDebugResources
2026-12-10T11:37:59.2515040Z > Task :editor:impl:packageDebugResources
2026-12-10T11:37:59.2577921Z > Task :editor:treesitter:generateDebugResources
2026-12-10T11:37:59.3484118Z > Task :editor:treesitter:packageDebugResources
2026-12-10T11:37:59.3595438Z > Task :java:javac-services:generateDebugResources
2026-12-10T11:37:59.3606454Z > Task :java:javac-services:packageDebugResources
2026-12-10T11:37:59.4479290Z > Task :java:lsp:generateDebugResources
2026-12-10T11:37:59.4521055Z > Task :java:lsp:packageDebugResources
2026-12-10T11:37:59.4535063Z > Task :logging:idestats:generateDebugResources
2026-12-10T11:37:59.5468325Z > Task :logging:idestats:packageDebugResources
2026-12-10T11:37:59.5505308Z > Task :logging:logsender:generateDebugResources
2026-12-10T11:37:59.6490760Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:49: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.6492781Z > Task :logging:logsender:packageDebugResources
2026-12-10T11:37:59.6545202Z import java.security.AccessController;
2026-12-10T11:37:59.6545957Z > Task :termux:application:generateDebugResources
2026-12-10T11:37:59.6556234Z 
2026-12-10T11:37:59.6574909Z                     ^
2026-12-10T11:37:59.6585027Z > Task :build-deps:java-compiler:compileJava
2026-12-10T11:37:59.6646489Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jimage/BasicImageReader.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.6734502Z import java.security.AccessController;
2026-12-10T11:37:59.6735221Z                     ^
2026-12-10T11:37:59.6786663Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/JrtFileSystemProvider.java:38: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.6825276Z import java.security.AccessController;
2026-12-10T11:37:59.6865237Z                     ^
2026-12-10T11:37:59.6906592Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/javac/internal/jrtfs/SystemImage.java:34: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.6929536Z import java.security.AccessController;
2026-12-10T11:37:59.6970171Z                     ^
2026-12-10T11:37:59.6996487Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:93: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.7025296Z     private static final boolean isWindows = AccessController.doPrivileged(
2026-12-10T11:37:59.7026156Z                                              ^
2026-12-10T11:37:59.7028434Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:122: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.7030435Z         boolean writeable = AccessController.doPrivileged(
2026-12-10T11:37:59.7031021Z                             ^
2026-12-10T11:37:59.7033210Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:291: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.7035750Z             AccessController.doPrivileged((PrivilegedExceptionAction<Void>) () -> {
2026-12-10T11:37:59.7036591Z             ^
2026-12-10T11:37:59.7038414Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/java-compiler/src/main/java/com/itsaky/androidide/zipfs2/ZipFileSystem.java:326: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:37:59.7040480Z                     AccessController.doPrivileged(
2026-12-10T11:37:59.7041095Z                     ^
2026-12-10T11:37:59.7473446Z 
2026-12-10T11:37:59.7525648Z > Task :termux:application:packageDebugResources
2026-12-10T11:37:59.8515473Z > Task :termux:emulator:generateDebugResources
2026-12-10T11:37:59.8541238Z > Task :termux:emulator:packageDebugResources
2026-12-10T11:37:59.8641415Z > Task :termux:shared:generateDebugResources
2026-12-10T11:37:59.8765621Z > Task :core:app:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:00.1459286Z > Task :termux:shared:packageDebugResources
2026-12-10T11:38:00.1460200Z > Task :termux:view:generateDebugResources
2026-12-10T11:38:00.2487016Z > Task :termux:view:packageDebugResources
2026-12-10T11:38:00.2515245Z > Task :utilities:preferences:generateDebugResources
2026-12-10T11:38:00.3465498Z > Task :utilities:preferences:packageDebugResources
2026-12-10T11:38:00.3508294Z > Task :utilities:templates-api:generateDebugResources
2026-12-10T11:38:00.4475651Z > Task :utilities:templates-api:packageDebugResources
2026-12-10T11:38:00.4505139Z > Task :utilities:templates-impl:generateDebugResources
2026-12-10T11:38:00.5458869Z > Task :utilities:templates-impl:packageDebugResources
2026-12-10T11:38:00.5486388Z > Task :utilities:treeview:generateDebugResources
2026-12-10T11:38:00.6458679Z > Task :utilities:treeview:packageDebugResources
2026-12-10T11:38:00.6485112Z > Task :utilities:uidesigner:generateDebugResources
2026-12-10T11:38:00.8475511Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:38:00.8501641Z 
2026-12-10T11:38:00.8525291Z > Task :build-deps:java-compiler:compileJava
2026-12-10T11:38:00.8555070Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:38:00.8555546Z 
2026-12-10T11:38:00.8555768Z 8 warnings
2026-12-10T11:38:00.8566060Z > Task :build-deps:javapoet:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:38:00.8595206Z > Task :build-deps:javapoet:compileKotlin NO-SOURCE
2026-12-10T11:38:00.8615386Z > Task :utilities:uidesigner:packageDebugResources
2026-12-10T11:38:00.8644963Z > Task :utilities:xml-inflater:generateDebugResources
2026-12-10T11:38:00.9485518Z > Task :utilities:xml-inflater:packageDebugResources
2026-12-10T11:38:00.9486680Z > Task :xml:aaptcompiler:generateDebugResources
2026-12-10T11:38:00.9516489Z > Task :xml:aaptcompiler:packageDebugResources
2026-12-10T11:38:00.9566076Z > Task :xml:lsp:generateDebugResources
2026-12-10T11:38:01.0475576Z > Task :xml:lsp:packageDebugResources
2026-12-10T11:38:01.0515435Z > Task :xml:resources-api:generateDebugResources
2026-12-10T11:38:01.0565080Z > Task :xml:resources-api:packageDebugResources
2026-12-10T11:38:01.0585165Z > Task :xml:utils:generateDebugResources
2026-12-10T11:38:01.1475346Z > Task :xml:utils:packageDebugResources
2026-12-10T11:38:01.2505348Z > Task :tooling:events:compileKotlin
2026-12-10T11:38:01.2545411Z > Task :tooling:events:compileJava NO-SOURCE
2026-12-10T11:38:01.2595114Z > Task :tooling:events:classes UP-TO-DATE
2026-12-10T11:38:01.3461968Z > Task :tooling:events:jar
2026-12-10T11:38:01.3536664Z > Task :core:projects:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.3617372Z > Task :java:javac-services:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.4505789Z > Task :java:javac-services:dataBindingGenBaseClassesDebug
2026-12-10T11:38:01.4535470Z > Task :xml:resources-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.4546209Z > Task :xml:resources-api:dataBindingGenBaseClassesDebug
2026-12-10T11:38:01.4605431Z > Task :core:indexing-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.4677062Z > Task :xml:utils:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.4733238Z > Task :xml:aaptcompiler:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.5515597Z > Task :xml:aaptcompiler:dataBindingGenBaseClassesDebug
2026-12-10T11:38:01.5565572Z > Task :xml:utils:dataBindingGenBaseClassesDebug
2026-12-10T11:38:01.5603276Z > Task :core:projects:dataBindingGenBaseClassesDebug
2026-12-10T11:38:01.5685795Z > Task :core:indexing-api:dataBindingGenBaseClassesDebug
2026-12-10T11:38:01.5770898Z > Task :core:lsp-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.6459796Z > Task :core:indexing-core:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.6485282Z > Task :core:lsp-models:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:01.6494969Z > Task :core:indexing-core:dataBindingGenBaseClassesDebug
2026-12-10T11:38:01.6514626Z 
2026-12-10T11:38:01.6544877Z > Task :utilities:flashbar:compileDebugKotlin
2026-12-10T11:38:01.6555876Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:91:19 'getRealSize(Point!): Unit' is deprecated. Deprecated in Java
2026-12-10T11:38:01.6575997Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:97:38 'getter for defaultDisplay: Display!' is deprecated. Deprecated in Java
2026-12-10T11:38:01.6605869Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/flashbar/src/main/java/com/itsaky/androidide/flashbar/util/CommonUtils.kt:99:18 'getSize(Point!): Unit' is deprecated. Deprecated in Java
2026-12-10T11:38:01.7495000Z 
2026-12-10T11:38:01.7507568Z > Task :core:lsp-models:dataBindingGenBaseClassesDebug
2026-12-10T11:38:02.0462134Z > Task :utilities:preferences:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:02.2458396Z > Task :utilities:flashbar:compileDebugJavaWithJavac
2026-12-10T11:38:02.5462885Z > Task :build-deps:javapoet:compileJava
2026-12-10T11:38:02.5475361Z > Task :build-deps:javapoet:processResources NO-SOURCE
2026-12-10T11:38:02.5495157Z > Task :build-deps:javapoet:classes
2026-12-10T11:38:02.5525016Z > Task :build-deps:javapoet:jar
2026-12-10T11:38:02.5555161Z > Task :build-deps:layoutlib-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:38:02.5565285Z > Task :build-deps:layoutlib-api:compileKotlin NO-SOURCE
2026-12-10T11:38:02.9465589Z > Task :logging:logger:compileJava
2026-12-10T11:38:03.1466041Z > Task :build-deps:layoutlib-api:compileJava
2026-12-10T11:38:03.1525686Z > Task :build-deps:layoutlib-api:processResources NO-SOURCE
2026-12-10T11:38:03.1585209Z > Task :build-deps:layoutlib-api:classes
2026-12-10T11:38:03.2475428Z > Task :build-deps:layoutlib-api:jar
2026-12-10T11:38:03.6458626Z > Task :build-deps:jdk-compiler:compileProperties
2026-12-10T11:38:08.0467076Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:35: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:38:08.0468716Z 
2026-12-10T11:38:08.0515594Z import java.security.AccessControlContext;
2026-12-10T11:38:08.0516366Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:38:08.0535057Z                     ^
2026-12-10T11:38:08.0589770Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:36: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:38:08.0635079Z import java.security.AccessController;
2026-12-10T11:38:08.0655159Z                     ^
2026-12-10T11:38:08.4495447Z 
2026-12-10T11:38:08.4535520Z > Task :logging:logger:classes
2026-12-10T11:38:08.4544939Z > Task :logging:logger:jar
2026-12-10T11:38:08.5485720Z > Task :utilities:preferences:dataBindingGenBaseClassesDebug
2026-12-10T11:38:08.5495004Z > Task :core:lsp-api:dataBindingGenBaseClassesDebug
2026-12-10T11:38:08.6465641Z > Task :utilities:flashbar:bundleLibCompileToJarDebug
2026-12-10T11:38:08.6484969Z > Task :editor:api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:08.6485813Z > Task :editor:impl:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.0476152Z > Task :editor:api:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.0561165Z > Task :java:lsp:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.1459073Z > Task :editor:treesitter:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.1460459Z > Task :java:lsp:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.1485362Z > Task :editor:treesitter:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.2465557Z > Task :xml:lsp:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.2495699Z > Task :logging:idestats:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.2525274Z > Task :xml:lsp:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.3458249Z > Task :editor:impl:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.4505489Z > Task :logging:idestats:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.4535558Z > Task :termux:application:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.5458376Z > Task :termux:emulator:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.5526409Z > Task :termux:emulator:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.5555114Z > Task :termux:shared:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.6487052Z > Task :termux:view:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.6488135Z > Task :termux:view:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.6515295Z > Task :utilities:templates-api:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:09.7518057Z > Task :termux:shared:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.8457877Z > Task :termux:application:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.9458086Z > Task :utilities:templates-api:dataBindingGenBaseClassesDebug
2026-12-10T11:38:09.9485505Z > Task :utilities:templates-impl:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:10.1465710Z > Task :utilities:templates-impl:dataBindingGenBaseClassesDebug
2026-12-10T11:38:10.1476964Z > Task :utilities:treeview:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:10.1535542Z > Task :utilities:uidesigner:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:10.2465509Z > Task :utilities:treeview:dataBindingGenBaseClassesDebug
2026-12-10T11:38:10.2515274Z > Task :core:app:generateDebugBuildConfig
2026-12-10T11:38:10.2561925Z > Task :core:app:generateSafeArgsDebug
2026-12-10T11:38:10.2602230Z > Task :annotation:annotations:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:38:10.2631400Z > Task :annotation:annotations:processResources NO-SOURCE
2026-12-10T11:38:10.2665097Z > Task :annotation:processors:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:38:10.3480844Z > Task :annotation:processors:processResources NO-SOURCE
2026-12-10T11:38:10.3505737Z > Task :utilities:xml-inflater:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:38:10.4495661Z > Task :utilities:xml-inflater:dataBindingGenBaseClassesDebug
2026-12-10T11:38:10.6473620Z > Task :utilities:uidesigner:dataBindingGenBaseClassesDebug
2026-12-10T11:38:10.6495225Z > Task :core:actions:compileDebugLibraryResources
2026-12-10T11:38:10.6555614Z > Task :core:indexing-api:writeDebugAarMetadata
2026-12-10T11:38:10.6585823Z > Task :core:common:writeDebugAarMetadata
2026-12-10T11:38:10.6619014Z > Task :core:indexing-core:writeDebugAarMetadata
2026-12-10T11:38:10.6685534Z > Task :core:lsp-api:writeDebugAarMetadata
2026-12-10T11:38:10.7525463Z > Task :core:projects:writeDebugAarMetadata
2026-12-10T11:38:10.7569419Z > Task :core:lsp-models:writeDebugAarMetadata
2026-12-10T11:38:10.7645694Z > Task :core:resources:writeDebugAarMetadata
2026-12-10T11:38:10.7695376Z > Task :editor:api:writeDebugAarMetadata
2026-12-10T11:38:10.8515509Z > Task :editor:impl:writeDebugAarMetadata
2026-12-10T11:38:10.8555309Z > Task :editor:treesitter:writeDebugAarMetadata
2026-12-10T11:38:10.8675593Z > Task :event:eventbus-android:writeDebugAarMetadata
2026-12-10T11:38:10.8791458Z > Task :event:eventbus-events:writeDebugAarMetadata
2026-12-10T11:38:10.8887575Z > Task :java:javac-services:writeDebugAarMetadata
2026-12-10T11:38:10.8945218Z > Task :java:lsp:writeDebugAarMetadata
2026-12-10T11:38:10.9515489Z > Task :logging:idestats:writeDebugAarMetadata
2026-12-10T11:38:10.9516713Z > Task :termux:application:writeDebugAarMetadata
2026-12-10T11:38:10.9545066Z > Task :utilities:shared:compileKotlin
2026-12-10T11:38:10.9605481Z > Task :logging:logsender:writeDebugAarMetadata
2026-12-10T11:38:11.0491806Z > Task :termux:emulator:writeDebugAarMetadata
2026-12-10T11:38:11.6506540Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/shared/src/main/java/com/itsaky/androidide/utils/Cache.java uses or overrides a deprecated API.
2026-12-10T11:38:11.6507872Z 
2026-12-10T11:38:11.6508261Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:38:11.6521694Z > Task :utilities:shared:compileJava
2026-12-10T11:38:11.6545972Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/shared/src/main/java/com/itsaky/androidide/utils/ServiceLoader.java uses unchecked or unsafe operations.
2026-12-10T11:38:11.6547350Z 
2026-12-10T11:38:11.6586159Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:38:11.6587141Z > Task :utilities:shared:classes
2026-12-10T11:38:11.6615124Z > Task :utilities:shared:jar
2026-12-10T11:38:15.2478001Z > Task :utilities:lookup:kaptGenerateStubsKotlin
2026-12-10T11:38:15.4466063Z > Task :event:eventbus-events:compileDebugKotlin
2026-12-10T11:38:15.7505504Z > Task :xml:dom:compileKotlin
2026-12-10T11:38:16.3486550Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/event/eventbus-events/src/main/java/com/itsaky/androidide/eventbus/events/Event.java uses unchecked or unsafe operations.
2026-12-10T11:38:16.3487925Z 
2026-12-10T11:38:16.3505275Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:38:16.3506138Z > Task :event:eventbus-events:compileDebugJavaWithJavac
2026-12-10T11:38:16.5461353Z 
2026-12-10T11:38:16.5477659Z > Task :utilities:lookup:kaptKotlin
2026-12-10T11:38:16.5535613Z > Task :event:eventbus-events:bundleLibCompileToJarDebug
2026-12-10T11:38:18.1465872Z > Task :xml:dom:compileJava
2026-12-10T11:38:22.6477048Z > Task :xml:dom:classes
2026-12-10T11:38:22.6525470Z > Task :xml:dom:jar
2026-12-10T11:38:22.6554746Z 
2026-12-10T11:38:22.6618147Z > Task :tooling:model:compileKotlin
2026-12-10T11:38:22.6656667Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:120:7 'androidTestSourceProvider: DefaultSourceProvider?' is deprecated. Contained in deviceTestSourceProviders
2026-12-10T11:38:22.6716789Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:120:50 'androidTestSourceProvider: SourceProvider?' is deprecated. Contained in deviceTestSourceProviders
2026-12-10T11:38:22.6736480Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:123:7 'unitTestSourceProvider: DefaultSourceProvider?' is deprecated. Contained in hostTestSourceProviders
2026-12-10T11:38:22.6806927Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/model/src/main/java/com/itsaky/androidide/tooling/api/util/AndroidModulePropertyCopier.kt:123:47 'unitTestSourceProvider: SourceProvider?' is deprecated. Contained in hostTestSourceProviders
2026-12-10T11:38:23.2476979Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:145: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:38:23.2479058Z 
2026-12-10T11:38:23.2484938Z > Task :build-deps:jdk-compiler:compileJava
2026-12-10T11:38:23.2515207Z         final AccessControlContext acc;
2026-12-10T11:38:23.2545358Z               ^
2026-12-10T11:38:23.2606577Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:150: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:38:23.2665192Z                 AccessControlContext acc) {
2026-12-10T11:38:23.2694959Z                 ^
2026-12-10T11:38:23.2726258Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:161: warning: [removal] AccessControlContext in java.security has been deprecated and marked for removal
2026-12-10T11:38:23.2728296Z                 AccessControlContext acc) {
2026-12-10T11:38:23.2728887Z                 ^
2026-12-10T11:38:23.2730605Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:202: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:38:23.2732605Z                     result = AccessController.doPrivileged(pa, acc);
2026-12-10T11:38:23.2733311Z                              ^
2026-12-10T11:38:23.2735344Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/jdk-compiler/src/main/java/openjdk/tools/doclint/DocLint.java:248: warning: [removal] AccessController in java.security has been deprecated and marked for removal
2026-12-10T11:38:23.2737295Z                     p = AccessController.doPrivileged(pa, acc);
2026-12-10T11:38:23.2737982Z                         ^
2026-12-10T11:38:25.3486137Z Note: Some input files use or override a deprecated API.
2026-12-10T11:38:25.3515235Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:38:25.3545191Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:38:25.3546230Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:38:25.3547397Z 7 warnings
2026-12-10T11:38:25.5473761Z 
2026-12-10T11:38:25.5486216Z > Task :tooling:model:compileJava NO-SOURCE
2026-12-10T11:38:26.6478878Z > Task :utilities:lookup:compileKotlin
2026-12-10T11:38:26.6536962Z > Task :tooling:model:classes UP-TO-DATE
2026-12-10T11:38:26.7495405Z > Task :tooling:model:jar
2026-12-10T11:38:26.7555304Z > Task :tooling:model:copyToTestDir NO-SOURCE
2026-12-10T11:38:30.0486965Z > Task :tooling:api:compileKotlin
2026-12-10T11:38:30.3515983Z > Task :build-deps:javac:compileJava NO-SOURCE
2026-12-10T11:38:30.3525203Z > Task :build-deps:javac:processResources NO-SOURCE
2026-12-10T11:38:30.3629400Z > Task :build-deps:javac:classes UP-TO-DATE
2026-12-10T11:38:30.4468046Z > Task :build-deps:javac:jar
2026-12-10T11:38:30.5475688Z > Task :build-deps:jdk-compiler:processResources
2026-12-10T11:38:30.5535497Z > Task :build-deps:jdk-compiler:classes
2026-12-10T11:38:30.6476253Z > Task :utilities:lookup:compileJava
2026-12-10T11:38:30.8465544Z > Task :tooling:api:compileJava
2026-12-10T11:38:30.9475348Z > Task :tooling:api:classes
2026-12-10T11:38:30.9505195Z > Task :tooling:api:jar
2026-12-10T11:38:31.0465644Z > Task :utilities:lookup:classes
2026-12-10T11:38:31.0515258Z > Task :utilities:lookup:jar
2026-12-10T11:38:31.7465488Z > Task :build-deps:jdk-compiler:jar
2026-12-10T11:38:31.7485116Z > Task :build-deps:java-compiler:processResources NO-SOURCE
2026-12-10T11:38:31.7507801Z > Task :build-deps:java-compiler:classes
2026-12-10T11:38:31.8485441Z > Task :build-deps:java-compiler:jar
2026-12-10T11:38:31.8565575Z > Task :build-deps:google-java-format:preBuild UP-TO-DATE
2026-12-10T11:38:31.8595510Z > Task :build-deps:google-java-format:preDebugBuild UP-TO-DATE
2026-12-10T11:38:31.9465701Z > Task :build-deps:google-java-format:generateDebugResValues
2026-12-10T11:38:31.9475227Z > Task :build-deps:google-java-format:extractDebugSupportedLocales
2026-12-10T11:38:31.9505102Z > Task :build-deps:appintro:preBuild UP-TO-DATE
2026-12-10T11:38:31.9535287Z > Task :build-deps:appintro:preDebugBuild UP-TO-DATE
2026-12-10T11:38:31.9555329Z > Task :build-deps:appintro:generateDebugResValues
2026-12-10T11:38:32.1535732Z > Task :build-deps:appintro:extractDebugSupportedLocales
2026-12-10T11:38:32.1555702Z > Task :build-deps:google-java-format:generateDebugResources
2026-12-10T11:38:32.3475672Z > Task :build-deps:google-java-format:packageDebugResources
2026-12-10T11:38:32.3505522Z > Task :build-deps:appintro:generateDebugResources
2026-12-10T11:38:33.0522382Z > Task :build-deps:appintro:packageDebugResources
2026-12-10T11:38:33.3470423Z 
2026-12-10T11:38:33.3535643Z > Task :core:common:compileDebugKotlin
2026-12-10T11:38:33.3584628Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/core/common/src/main/java/com/itsaky/androidide/tasks/TaskExecutor.kt:19:20 'ProgressDialog' is deprecated. Deprecated in Java
2026-12-10T11:38:33.8471519Z 
2026-12-10T11:38:33.8515736Z > Task :build-deps:google-java-format:writeDebugAarMetadata
2026-12-10T11:38:33.8545340Z > Task :annotation:annotations:compileKotlin
2026-12-10T11:38:34.5465530Z > Task :tooling:impl:kaptGenerateStubsKotlin
2026-12-10T11:38:34.8465677Z > Task :build-deps:appintro:writeDebugAarMetadata
2026-12-10T11:38:34.8485130Z > Task :build-deps:google-java-format:extractDeepLinksDebug
2026-12-10T11:38:34.8505104Z > Task :build-deps:appintro:extractDeepLinksDebug
2026-12-10T11:38:35.0475749Z > Task :build-deps:google-java-format:processDebugManifest
2026-12-10T11:38:35.0493241Z > Task :build-deps:appintro:processDebugManifest
2026-12-10T11:38:35.0525149Z > Task :core:common:compileDebugJavaWithJavac
2026-12-10T11:38:35.2496376Z > Task :build-deps:google-java-format:parseDebugLocalResources
2026-12-10T11:38:35.3465487Z > Task :core:common:bundleLibCompileToJarDebug
2026-12-10T11:38:35.5458855Z > Task :build-deps:google-java-format:generateDebugRFile
2026-12-10T11:38:35.6458490Z > Task :build-deps:appintro:parseDebugLocalResources
2026-12-10T11:38:35.7458573Z > Task :build-deps:appintro:generateDebugRFile
2026-12-10T11:38:36.1477276Z > Task :build-deps:google-java-format:compileDebugLibraryResources
2026-12-10T11:38:36.2475372Z > Task :tooling:impl:kaptKotlin
2026-12-10T11:38:37.5495903Z > Task :core:app:generateDebugLocaleConfig
2026-12-10T11:38:37.5525365Z > Task :core:actions:kaptGenerateStubsDebugKotlin
2026-12-10T11:38:38.0465520Z > Task :build-deps:appintro:compileDebugLibraryResources
2026-12-10T11:38:39.2475455Z > Task :build-deps:jdt:compileJava
2026-12-10T11:38:39.2515738Z > Task :build-deps:jdt:processResources NO-SOURCE
2026-12-10T11:38:39.2545227Z > Task :build-deps:jdt:classes
2026-12-10T11:38:39.2605352Z > Task :build-deps:jdt:jar
2026-12-10T11:38:39.5516829Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/fuzzysearch/src/main/java/com/itsaky/androidide/fuzzysearch/algorithms/Utils.java uses unchecked or unsafe operations.
2026-12-10T11:38:39.5518241Z 
2026-12-10T11:38:39.5585602Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:38:39.5586239Z > Task :build-deps:fuzzysearch:compileJava
2026-12-10T11:38:39.5644755Z 
2026-12-10T11:38:39.5706010Z > Task :build-deps:fuzzysearch:processResources NO-SOURCE
2026-12-10T11:38:39.5762441Z > Task :build-deps:fuzzysearch:classes
2026-12-10T11:38:39.6522958Z > Task :build-deps:fuzzysearch:jar
2026-12-10T11:38:39.6536893Z > Task :build-deps:jdk-jdeps:compileProperties
2026-12-10T11:38:44.3458115Z 
2026-12-10T11:38:44.3459087Z > Task :tooling:impl:compileKotlin
2026-12-10T11:38:44.3487168Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/internal/ProjectImpl.kt:81:30 Elvis operator (?:) always returns the left operand of non-nullable type DefaultProjectSyncIssues
2026-12-10T11:38:44.3516258Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/util/LogbackStatusListener.kt:22:33 'StatusPrinter' is deprecated. Deprecated in Java
2026-12-10T11:38:44.3546229Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/tooling/impl/src/main/java/com/itsaky/androidide/tooling/impl/util/LogbackStatusListener.kt:47:5 'StatusPrinter' is deprecated. Deprecated in Java
2026-12-10T11:38:46.6464867Z 
2026-12-10T11:38:46.6485435Z > Task :build-deps:jdk-jdeps:compileJava
2026-12-10T11:38:46.7505618Z > Task :build-deps:jdk-jdeps:processResources
2026-12-10T11:38:46.7535257Z > Task :build-deps:jdk-jdeps:classes
2026-12-10T11:38:46.9475518Z > Task :build-deps:jdk-jdeps:jar
2026-12-10T11:38:51.0525420Z > Task :build-deps:google-java-format:javaPreCompileDebug
2026-12-10T11:38:52.8465449Z > Task :core:actions:kaptDebugKotlin
2026-12-10T11:38:52.8525133Z > Task :tooling:impl:compileJava
2026-12-10T11:38:52.9465377Z > Task :tooling:impl:classes
2026-12-10T11:38:52.9485390Z > Task :tooling:impl:jar
2026-12-10T11:38:53.0482884Z 
2026-12-10T11:38:53.0487071Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2337: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoOneOf_JavaInputAstVisitor_AnnotationOrModifier
2026-12-10T11:38:53.0490795Z   abstract static class AnnotationOrModifier implements Comparable<AnnotationOrModifier> {
2026-12-10T11:38:53.0529383Z > Task :build-deps:google-java-format:compileDebugJavaWithJavac
2026-12-10T11:38:53.0585669Z                   ^
2026-12-10T11:38:53.0618063Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/composite-builds/build-deps/google-java-format/src/main/java/com/google/googlejavaformat/java/JavaInputAstVisitor.java:2393: warning: [AutoValueCouldNotWrite] Could not write generated class com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations: javax.annotation.processing.FilerException: Attempt to recreate a file for type com.google.googlejavaformat.java.AutoValue_JavaInputAstVisitor_DeclarationModifiersAndTypeAnnotations
2026-12-10T11:38:53.0651569Z   abstract static class DeclarationModifiersAndTypeAnnotations {
2026-12-10T11:38:53.0705167Z                   ^
2026-12-10T11:38:54.8495691Z Note: Some input files use or override a deprecated API.
2026-12-10T11:38:54.8535448Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:38:54.8565362Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:38:54.8628798Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:38:54.8643727Z 2 warnings
2026-12-10T11:38:55.8459016Z 
2026-12-10T11:38:55.8516312Z > Task :core:actions:compileDebugKotlin
2026-12-10T11:38:56.0485633Z > Task :build-deps:appintro:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:38:56.1475818Z > Task :core:app:mergeDebugResources
2026-12-10T11:38:56.3465572Z > Task :build-deps:google-java-format:bundleLibCompileToJarDebug
2026-12-10T11:38:56.7476203Z > Task :build-deps:appintro:javaPreCompileDebug
2026-12-10T11:38:56.7514112Z > Task :build-deps:google-java-format:mergeDebugShaders
2026-12-10T11:38:56.7532332Z > Task :build-deps:google-java-format:compileDebugShaders NO-SOURCE
2026-12-10T11:38:56.7555286Z > Task :build-deps:google-java-format:generateDebugAssets UP-TO-DATE
2026-12-10T11:38:56.7585608Z > Task :build-deps:google-java-format:packageDebugAssets
2026-12-10T11:38:56.8496155Z > Task :build-deps:appintro:mergeDebugShaders
2026-12-10T11:38:56.8525348Z > Task :build-deps:appintro:compileDebugShaders NO-SOURCE
2026-12-10T11:38:56.8575495Z > Task :build-deps:appintro:generateDebugAssets UP-TO-DATE
2026-12-10T11:38:56.8635073Z > Task :build-deps:appintro:packageDebugAssets
2026-12-10T11:38:56.8675269Z > Task :build-deps:google-java-format:processDebugJavaRes
2026-12-10T11:38:56.9486711Z > Task :build-deps:google-java-format:bundleLibRuntimeToJarDebug
2026-12-10T11:38:57.0486992Z > Task :build-deps:google-java-format:mergeDebugJniLibFolders
2026-12-10T11:38:57.0505436Z > Task :build-deps:google-java-format:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:38:58.7465512Z > Task :build-deps:google-java-format:copyDebugJniLibsProjectOnly
2026-12-10T11:38:58.7495348Z > Task :build-deps:appintro:mergeDebugJniLibFolders
2026-12-10T11:38:58.8465450Z > Task :build-deps:appintro:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:38:58.8525455Z > Task :build-deps:appintro:copyDebugJniLibsProjectOnly
2026-12-10T11:39:03.3485778Z > Task :tooling:impl:shadowJar
2026-12-10T11:39:03.4475321Z > Task :core:actions:extractDebugAnnotations
2026-12-10T11:39:03.9485677Z > Task :core:actions:compileDebugJavaWithJavac
2026-12-10T11:39:03.9505151Z > Task :core:actions:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:04.0468566Z > Task :core:actions:mergeDebugConsumerProguardFiles
2026-12-10T11:39:04.0489504Z > Task :core:actions:processDebugJavaRes
2026-12-10T11:39:04.0515072Z > Task :tooling:impl:copyJar
2026-12-10T11:39:04.1465378Z > Task :core:actions:bundleLibCompileToJarDebug
2026-12-10T11:39:04.2485374Z > Task :core:actions:mergeDebugJavaResource
2026-12-10T11:39:04.8477837Z > Task :core:app:dataBindingGenBaseClassesDebug
2026-12-10T11:39:04.8515575Z > Task :core:actions:syncDebugLibJars
2026-12-10T11:39:04.9459308Z > Task :core:actions:bundleDebugAar
2026-12-10T11:39:04.9497004Z > Task :core:actions:assembleDebug
2026-12-10T11:39:04.9535877Z > Task :annotation:annotations:compileJava NO-SOURCE
2026-12-10T11:39:04.9575349Z > Task :annotation:annotations:classes UP-TO-DATE
2026-12-10T11:39:04.9604945Z > Task :annotation:annotations:jar
2026-12-10T11:39:05.0495512Z > Task :annotation:processors:compileKotlin NO-SOURCE
2026-12-10T11:39:05.2495782Z > Task :annotation:processors:compileJava
2026-12-10T11:39:05.2513029Z > Task :annotation:processors:classes
2026-12-10T11:39:05.2530633Z > Task :annotation:processors:jar
2026-12-10T11:39:05.3472694Z > Task :termux:shared:writeDebugAarMetadata
2026-12-10T11:39:05.3495027Z > Task :termux:view:writeDebugAarMetadata
2026-12-10T11:39:05.3535990Z > Task :utilities:flashbar:writeDebugAarMetadata
2026-12-10T11:39:05.3587820Z > Task :utilities:preferences:writeDebugAarMetadata
2026-12-10T11:39:05.3641245Z > Task :utilities:templates-api:writeDebugAarMetadata
2026-12-10T11:39:05.3665131Z > Task :utilities:templates-impl:writeDebugAarMetadata
2026-12-10T11:39:05.4488865Z > Task :utilities:treeview:writeDebugAarMetadata
2026-12-10T11:39:05.4535294Z > Task :utilities:uidesigner:writeDebugAarMetadata
2026-12-10T11:39:05.4565295Z > Task :utilities:xml-inflater:writeDebugAarMetadata
2026-12-10T11:39:05.4625700Z > Task :xml:aaptcompiler:writeDebugAarMetadata
2026-12-10T11:39:05.4725521Z > Task :xml:lsp:writeDebugAarMetadata
2026-12-10T11:39:05.4745230Z > Task :xml:resources-api:writeDebugAarMetadata
2026-12-10T11:39:05.5469713Z > Task :xml:utils:writeDebugAarMetadata
2026-12-10T11:39:05.5484846Z > Task :core:app:mapDebugSourceSetPaths
2026-12-10T11:39:05.7475866Z > Task :core:app:createDebugCompatibleScreenManifests
2026-12-10T11:39:05.7495459Z > Task :core:actions:extractDeepLinksDebug
2026-12-10T11:39:05.7515600Z > Task :core:app:checkDebugAarMetadata
2026-12-10T11:39:05.7525155Z > Task :core:app:extractDeepLinksDebug
2026-12-10T11:39:05.7555185Z > Task :core:common:extractDeepLinksDebug
2026-12-10T11:39:05.8480492Z > Task :core:indexing-api:extractDeepLinksDebug
2026-12-10T11:39:05.8515505Z > Task :core:common:processDebugManifest
2026-12-10T11:39:05.8585210Z > Task :core:indexing-core:extractDeepLinksDebug
2026-12-10T11:39:05.8615474Z > Task :core:indexing-api:processDebugManifest
2026-12-10T11:39:05.8658771Z > Task :core:lsp-api:extractDeepLinksDebug
2026-12-10T11:39:05.8713653Z > Task :core:indexing-core:processDebugManifest
2026-12-10T11:39:05.9465552Z > Task :core:lsp-models:extractDeepLinksDebug
2026-12-10T11:39:05.9495221Z > Task :core:lsp-api:processDebugManifest
2026-12-10T11:39:05.9569919Z > Task :core:projects:extractDeepLinksDebug
2026-12-10T11:39:05.9615084Z > Task :core:lsp-models:processDebugManifest
2026-12-10T11:39:05.9655185Z > Task :core:projects:processDebugManifest
2026-12-10T11:39:05.9725409Z > Task :core:resources:extractDeepLinksDebug
2026-12-10T11:39:06.0477575Z > Task :build-deps:appintro:compileDebugKotlin
2026-12-10T11:39:06.0497004Z > Task :build-deps:appintro:compileDebugJavaWithJavac NO-SOURCE
2026-12-10T11:39:06.0565379Z > Task :editor:api:extractDeepLinksDebug
2026-12-10T11:39:06.0625255Z > Task :core:resources:processDebugManifest
2026-12-10T11:39:06.0705433Z > Task :editor:impl:extractDeepLinksDebug
2026-12-10T11:39:06.0765281Z > Task :editor:api:processDebugManifest
2026-12-10T11:39:06.0779085Z > Task :build-deps:appintro:bundleLibCompileToJarDebug
2026-12-10T11:39:06.0855058Z > Task :build-deps:appintro:processDebugJavaRes
2026-12-10T11:39:06.0879763Z > Task :editor:impl:processDebugManifest
2026-12-10T11:39:06.0935131Z > Task :editor:treesitter:extractDeepLinksDebug
2026-12-10T11:39:06.1025238Z > Task :event:eventbus-android:extractDeepLinksDebug
2026-12-10T11:39:06.1525641Z > Task :build-deps:appintro:bundleLibRuntimeToJarDebug
2026-12-10T11:39:06.1555164Z > Task :editor:treesitter:processDebugManifest
2026-12-10T11:39:06.1615205Z > Task :event:eventbus-events:extractDeepLinksDebug
2026-12-10T11:39:06.1675177Z > Task :event:eventbus-android:processDebugManifest
2026-12-10T11:39:06.1735305Z > Task :java:javac-services:extractDeepLinksDebug
2026-12-10T11:39:06.1786881Z > Task :event:eventbus-events:processDebugManifest
2026-12-10T11:39:06.1815118Z > Task :java:lsp:extractDeepLinksDebug
2026-12-10T11:39:06.1875268Z > Task :java:javac-services:processDebugManifest
2026-12-10T11:39:06.1905219Z > Task :logging:idestats:extractDeepLinksDebug
2026-12-10T11:39:06.1965126Z > Task :java:lsp:processDebugManifest
2026-12-10T11:39:06.2485412Z > Task :logging:logsender:extractDeepLinksDebug
2026-12-10T11:39:06.2545241Z > Task :logging:idestats:processDebugManifest
2026-12-10T11:39:06.2575169Z > Task :termux:application:extractDeepLinksDebug
2026-12-10T11:39:06.2605095Z > Task :logging:logsender:processDebugManifest
2026-12-10T11:39:06.2634926Z > Task :termux:emulator:extractDeepLinksDebug
2026-12-10T11:39:06.2664889Z > Task :termux:shared:extractDeepLinksDebug
2026-12-10T11:39:06.2682580Z > Task :termux:emulator:processDebugManifest
2026-12-10T11:39:06.2745463Z > Task :termux:application:processDebugManifest
2026-12-10T11:39:06.3462330Z > Task :termux:view:extractDeepLinksDebug
2026-12-10T11:39:06.3489093Z > Task :termux:shared:processDebugManifest
2026-12-10T11:39:06.3490118Z > Task :utilities:flashbar:extractDeepLinksDebug
2026-12-10T11:39:06.3490946Z > Task :termux:view:processDebugManifest
2026-12-10T11:39:06.3491764Z > Task :utilities:preferences:extractDeepLinksDebug
2026-12-10T11:39:06.3492586Z > Task :utilities:flashbar:processDebugManifest
2026-12-10T11:39:06.3493441Z > Task :utilities:preferences:processDebugManifest
2026-12-10T11:39:06.3494502Z > Task :utilities:templates-api:extractDeepLinksDebug
2026-12-10T11:39:06.3495394Z > Task :utilities:templates-api:processDebugManifest
2026-12-10T11:39:06.3496282Z > Task :utilities:templates-impl:extractDeepLinksDebug
2026-12-10T11:39:06.3497150Z > Task :utilities:treeview:extractDeepLinksDebug
2026-12-10T11:39:06.3498003Z > Task :utilities:templates-impl:processDebugManifest
2026-12-10T11:39:06.3498823Z > Task :utilities:treeview:processDebugManifest
2026-12-10T11:39:06.3499636Z > Task :utilities:uidesigner:extractDeepLinksDebug
2026-12-10T11:39:06.3500483Z > Task :utilities:xml-inflater:extractDeepLinksDebug
2026-12-10T11:39:06.4459964Z > Task :utilities:xml-inflater:processDebugManifest
2026-12-10T11:39:06.4492264Z > Task :utilities:uidesigner:processDebugManifest
2026-12-10T11:39:06.4515044Z > Task :xml:aaptcompiler:extractDeepLinksDebug
2026-12-10T11:39:06.4545055Z > Task :xml:aaptcompiler:processDebugManifest
2026-12-10T11:39:06.4546444Z > Task :xml:lsp:extractDeepLinksDebug
2026-12-10T11:39:06.4575287Z > Task :xml:resources-api:extractDeepLinksDebug
2026-12-10T11:39:06.4604913Z > Task :xml:lsp:processDebugManifest
2026-12-10T11:39:06.4634900Z > Task :xml:utils:extractDeepLinksDebug
2026-12-10T11:39:06.4635858Z > Task :xml:resources-api:processDebugManifest
2026-12-10T11:39:06.4665109Z > Task :core:indexing-api:compileDebugLibraryResources
2026-12-10T11:39:06.4685163Z > Task :xml:utils:processDebugManifest
2026-12-10T11:39:06.4705035Z > Task :core:common:compileDebugLibraryResources
2026-12-10T11:39:06.4738250Z > Task :core:indexing-api:parseDebugLocalResources
2026-12-10T11:39:06.9465214Z 
2026-12-10T11:39:06.9477865Z > Task :core:app:processDebugMainManifest
2026-12-10T11:39:06.9495715Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/core/app/src/main/AndroidManifest.xml:32:5-37 Warning:
2026-12-10T11:39:06.9505960Z 	android:extractNativeLibs should not be specified in this source AndroidManifest.xml file. See https://d.android.com/guide/topics/manifest/application-element#extractNativeLibs for more information.
2026-12-10T11:39:06.9525842Z The AGP Upgrade Assistant can remove the attribute from the AndroidManifest.xml file and update the build file accordingly. See https://d.android.com/studio/build/agp-upgrade-assistant for more information.
2026-12-10T11:39:07.0486321Z 
2026-12-10T11:39:07.0488205Z > Task :core:app:processDebugManifest
2026-12-10T11:39:07.0535252Z > Task :java:javac-services:parseDebugLocalResources
2026-12-10T11:39:07.0565021Z > Task :core:projects:parseDebugLocalResources
2026-12-10T11:39:07.0616959Z > Task :core:app:processDebugManifestForPackage
2026-12-10T11:39:07.0644993Z > Task :xml:resources-api:parseDebugLocalResources
2026-12-10T11:39:07.1475906Z > Task :xml:aaptcompiler:parseDebugLocalResources
2026-12-10T11:39:07.1495367Z > Task :xml:utils:parseDebugLocalResources
2026-12-10T11:39:07.1525270Z > Task :xml:resources-api:generateDebugRFile
2026-12-10T11:39:07.1555174Z > Task :core:indexing-core:compileDebugLibraryResources
2026-12-10T11:39:07.1597915Z > Task :core:lsp-api:compileDebugLibraryResources
2026-12-10T11:39:07.1635949Z > Task :xml:aaptcompiler:generateDebugRFile
2026-12-10T11:39:07.1685497Z > Task :core:indexing-core:parseDebugLocalResources
2026-12-10T11:39:07.1694910Z > Task :java:javac-services:generateDebugRFile
2026-12-10T11:39:07.1735272Z > Task :core:lsp-api:parseDebugLocalResources
2026-12-10T11:39:07.1795151Z > Task :core:lsp-models:parseDebugLocalResources
2026-12-10T11:39:07.2465490Z > Task :utilities:preferences:parseDebugLocalResources
2026-12-10T11:39:07.2545218Z > Task :core:lsp-models:compileDebugLibraryResources
2026-12-10T11:39:07.2585292Z > Task :core:projects:compileDebugLibraryResources
2026-12-10T11:39:07.2615156Z > Task :xml:utils:generateDebugRFile
2026-12-10T11:39:07.4465635Z > Task :utilities:preferences:generateDebugRFile
2026-12-10T11:39:07.4485267Z > Task :core:resources:compileDebugLibraryResources
2026-12-10T11:39:07.4486148Z > Task :editor:api:compileDebugLibraryResources
2026-12-10T11:39:07.4486823Z > Task :core:lsp-models:generateDebugRFile
2026-12-10T11:39:07.4487463Z > Task :editor:api:parseDebugLocalResources
2026-12-10T11:39:07.4488352Z > Task :editor:impl:compileDebugLibraryResources
2026-12-10T11:39:07.4489162Z > Task :editor:treesitter:parseDebugLocalResources
2026-12-10T11:39:07.4490093Z > Task :java:lsp:parseDebugLocalResources
2026-12-10T11:39:07.4535019Z > Task :editor:impl:parseDebugLocalResources
2026-12-10T11:39:07.4565411Z > Task :editor:treesitter:compileDebugLibraryResources
2026-12-10T11:39:07.4576110Z > Task :event:eventbus-android:compileDebugLibraryResources
2026-12-10T11:39:07.4605042Z > Task :xml:lsp:parseDebugLocalResources
2026-12-10T11:39:07.4617114Z > Task :core:projects:generateDebugRFile
2026-12-10T11:39:07.4641483Z > Task :event:eventbus-events:compileDebugLibraryResources
2026-12-10T11:39:07.5475695Z > Task :java:javac-services:compileDebugLibraryResources
2026-12-10T11:39:07.5485198Z > Task :java:lsp:compileDebugLibraryResources
2026-12-10T11:39:07.5605522Z > Task :logging:idestats:compileDebugLibraryResources
2026-12-10T11:39:07.5606646Z > Task :logging:idestats:parseDebugLocalResources
2026-12-10T11:39:07.5635179Z > Task :logging:logsender:compileDebugLibraryResources
2026-12-10T11:39:07.5655696Z > Task :logging:logsender:parseDebugLocalResources
2026-12-10T11:39:07.6484140Z > Task :logging:logsender:generateDebugRFile
2026-12-10T11:39:07.6485176Z > Task :termux:application:compileDebugLibraryResources
2026-12-10T11:39:07.6545166Z > Task :core:indexing-api:generateDebugRFile
2026-12-10T11:39:07.6575064Z > Task :termux:application:parseDebugLocalResources
2026-12-10T11:39:07.6604973Z > Task :logging:idestats:generateDebugRFile
2026-12-10T11:39:07.6634907Z > Task :core:lsp-api:generateDebugRFile
2026-12-10T11:39:07.6664919Z > Task :termux:emulator:parseDebugLocalResources
2026-12-10T11:39:07.7565702Z > Task :termux:shared:parseDebugLocalResources
2026-12-10T11:39:07.8475839Z > Task :termux:emulator:generateDebugRFile
2026-12-10T11:39:07.8535061Z > Task :core:indexing-core:generateDebugRFile
2026-12-10T11:39:07.8595656Z > Task :termux:view:parseDebugLocalResources
2026-12-10T11:39:07.8606697Z > Task :termux:emulator:compileDebugLibraryResources
2026-12-10T11:39:07.8654860Z > Task :editor:api:generateDebugRFile
2026-12-10T11:39:07.8684830Z > Task :xml:lsp:generateDebugRFile
2026-12-10T11:39:07.9465861Z > Task :termux:shared:compileDebugLibraryResources
2026-12-10T11:39:07.9502367Z > Task :termux:view:compileDebugLibraryResources
2026-12-10T11:39:07.9505091Z > Task :termux:view:generateDebugRFile
2026-12-10T11:39:07.9535513Z > Task :utilities:flashbar:compileDebugLibraryResources
2026-12-10T11:39:07.9565021Z > Task :editor:treesitter:generateDebugRFile
2026-12-10T11:39:07.9594998Z > Task :utilities:preferences:compileDebugLibraryResources
2026-12-10T11:39:07.9625158Z > Task :utilities:templates-api:compileDebugLibraryResources
2026-12-10T11:39:07.9627773Z > Task :java:lsp:generateDebugRFile
2026-12-10T11:39:07.9655203Z > Task :utilities:templates-api:parseDebugLocalResources
2026-12-10T11:39:08.0498328Z > Task :utilities:templates-impl:compileDebugLibraryResources
2026-12-10T11:39:08.0513339Z > Task :utilities:templates-impl:parseDebugLocalResources
2026-12-10T11:39:08.0538622Z > Task :utilities:treeview:compileDebugLibraryResources
2026-12-10T11:39:08.0555122Z > Task :utilities:treeview:parseDebugLocalResources
2026-12-10T11:39:08.1465673Z > Task :termux:shared:generateDebugRFile
2026-12-10T11:39:08.1485008Z > Task :utilities:templates-api:generateDebugRFile
2026-12-10T11:39:08.1514970Z > Task :utilities:treeview:generateDebugRFile
2026-12-10T11:39:08.2491349Z > Task :utilities:uidesigner:compileDebugLibraryResources
2026-12-10T11:39:08.2505051Z > Task :termux:application:generateDebugRFile
2026-12-10T11:39:08.2506697Z > Task :utilities:templates-impl:generateDebugRFile
2026-12-10T11:39:08.2507684Z > Task :utilities:xml-inflater:parseDebugLocalResources
2026-12-10T11:39:08.2508597Z > Task :utilities:xml-inflater:compileDebugLibraryResources
2026-12-10T11:39:08.3465683Z > Task :utilities:uidesigner:parseDebugLocalResources
2026-12-10T11:39:08.3485297Z > Task :editor:impl:generateDebugRFile
2026-12-10T11:39:08.3512916Z > Task :xml:aaptcompiler:compileDebugLibraryResources
2026-12-10T11:39:08.3565171Z > Task :xml:lsp:compileDebugLibraryResources
2026-12-10T11:39:08.3595014Z > Task :xml:resources-api:compileDebugLibraryResources
2026-12-10T11:39:08.3624993Z > Task :xml:utils:compileDebugLibraryResources
2026-12-10T11:39:08.3665137Z > Task :core:indexing-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:08.3694985Z > Task :core:indexing-api:generateDebugBuildConfig
2026-12-10T11:39:08.3725070Z > Task :core:projects:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:08.3755328Z > Task :core:projects:generateDebugBuildConfig
2026-12-10T11:39:08.3761875Z > Task :java:javac-services:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:08.3782329Z > Task :java:javac-services:generateDebugBuildConfig
2026-12-10T11:39:08.3783564Z > Task :utilities:xml-inflater:generateDebugRFile
2026-12-10T11:39:08.7485742Z > Task :xml:resources-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:08.7515277Z > Task :java:javac-services:javaPreCompileDebug
2026-12-10T11:39:08.8495409Z > Task :xml:resources-api:generateDebugBuildConfig
2026-12-10T11:39:08.8524852Z > Task :xml:resources-api:extractDebugProto
2026-12-10T11:39:08.9465385Z > Task :utilities:uidesigner:generateDebugRFile
2026-12-10T11:39:09.0485478Z > Task :xml:resources-api:extractIncludeDebugProto
2026-12-10T11:39:09.3477780Z > Task :xml:resources-api:extractProto
2026-12-10T11:39:09.5470291Z > Task :xml:resources-api:generateDebugProto
2026-12-10T11:39:10.6485625Z > Task :xml:resources-api:javaPreCompileDebug
2026-12-10T11:39:10.6486980Z > Task :xml:aaptcompiler:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:10.6507783Z > Task :xml:aaptcompiler:generateDebugBuildConfig
2026-12-10T11:39:10.6520173Z > Task :xml:aaptcompiler:javaPreCompileDebug
2026-12-10T11:39:10.6556962Z > Task :xml:utils:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:10.6574879Z > Task :xml:utils:generateDebugBuildConfig
2026-12-10T11:39:10.6604974Z > Task :xml:utils:javaPreCompileDebug
2026-12-10T11:39:10.7473922Z > Task :core:projects:javaPreCompileDebug
2026-12-10T11:39:10.7485310Z > Task :core:indexing-api:javaPreCompileDebug
2026-12-10T11:39:10.7515244Z > Task :core:indexing-core:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:10.7516491Z > Task :core:indexing-core:generateDebugBuildConfig
2026-12-10T11:39:10.7545050Z > Task :core:indexing-core:javaPreCompileDebug
2026-12-10T11:39:10.7577460Z > Task :core:lsp-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:10.7599476Z > Task :core:lsp-api:generateDebugBuildConfig
2026-12-10T11:39:10.7615193Z > Task :core:lsp-models:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:10.7645105Z > Task :core:lsp-models:generateDebugBuildConfig
2026-12-10T11:39:15.0515635Z > Task :core:lsp-models:compileDebugKotlin
2026-12-10T11:39:15.1485474Z > Task :core:lsp-models:javaPreCompileDebug
2026-12-10T11:39:15.2458064Z > Task :java:javac-services:compileDebugKotlin
2026-12-10T11:39:15.6475507Z > Task :core:lsp-models:compileDebugJavaWithJavac
2026-12-10T11:39:16.5475490Z Note: Some input files use unchecked or unsafe operations.
2026-12-10T11:39:16.5476142Z 
2026-12-10T11:39:16.5476953Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:39:16.5477773Z > Task :java:javac-services:compileDebugJavaWithJavac
2026-12-10T11:39:16.5504742Z 
2026-12-10T11:39:16.5538630Z > Task :java:javac-services:bundleLibCompileToJarDebug
2026-12-10T11:39:16.5565073Z > Task :utilities:preferences:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:16.5566232Z > Task :utilities:preferences:generateDebugBuildConfig
2026-12-10T11:39:16.5594891Z > Task :core:lsp-models:bundleLibCompileToJarDebug
2026-12-10T11:39:16.7458005Z > Task :core:app:processDebugResources
2026-12-10T11:39:16.8465409Z > Task :utilities:preferences:javaPreCompileDebug
2026-12-10T11:39:16.8485058Z > Task :editor:api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:16.8505103Z > Task :core:lsp-api:javaPreCompileDebug
2026-12-10T11:39:16.8535177Z > Task :editor:api:generateDebugBuildConfig
2026-12-10T11:39:16.9459241Z > Task :editor:impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:16.9485421Z > Task :editor:api:javaPreCompileDebug
2026-12-10T11:39:16.9515081Z > Task :editor:impl:generateDebugBuildConfig
2026-12-10T11:39:16.9545223Z > Task :annotation:processors-ksp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:16.9546509Z > Task :annotation:processors-ksp:processResources NO-SOURCE
2026-12-10T11:39:16.9575423Z > Task :editor:treesitter:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:16.9604947Z > Task :editor:treesitter:generateDebugBuildConfig
2026-12-10T11:39:16.9634788Z > Task :editor:treesitter:javaPreCompileDebug
2026-12-10T11:39:16.9635734Z > Task :java:lsp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:16.9664875Z > Task :java:lsp:generateDebugBuildConfig
2026-12-10T11:39:17.0477468Z > Task :java:lsp:javaPreCompileDebug
2026-12-10T11:39:17.0505325Z > Task :xml:lsp:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:17.0506570Z > Task :xml:lsp:generateDebugBuildConfig
2026-12-10T11:39:17.0534906Z > Task :xml:lsp:javaPreCompileDebug
2026-12-10T11:39:17.0565128Z > Task :logging:idestats:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:17.0595125Z > Task :logging:idestats:generateDebugBuildConfig
2026-12-10T11:39:17.0624889Z > Task :logging:idestats:javaPreCompileDebug
2026-12-10T11:39:18.0474658Z > Task :annotation:processors-ksp:kaptGenerateStubsKotlin
2026-12-10T11:39:18.0515128Z > Task :logging:logsender:compileDebugAidl
2026-12-10T11:39:18.1475728Z > Task :logging:logsender:generateDebugBuildConfig
2026-12-10T11:39:18.1565444Z > Task :logging:logsender:javaPreCompileDebug
2026-12-10T11:39:18.3475697Z > Task :annotation:processors-ksp:kaptKotlin
2026-12-10T11:39:18.5498324Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/logging/logsender/src/main/java/com/itsaky/androidide/logsender/LogSenderService.java uses or overrides a deprecated API.
2026-12-10T11:39:18.5499625Z 
2026-12-10T11:39:18.5524991Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:39:18.5525703Z > Task :logging:logsender:compileDebugJavaWithJavac
2026-12-10T11:39:18.6484740Z 
2026-12-10T11:39:18.6575474Z > Task :logging:logsender:bundleLibCompileToJarDebug
2026-12-10T11:39:18.6686076Z > Task :termux:application:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:18.6744193Z > Task :termux:application:generateDebugBuildConfig
2026-12-10T11:39:18.6855528Z > Task :termux:emulator:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:18.6975484Z > Task :termux:emulator:generateDebugBuildConfig
2026-12-10T11:39:18.7035220Z > Task :termux:emulator:compileDebugKotlin NO-SOURCE
2026-12-10T11:39:18.7095067Z > Task :termux:emulator:javaPreCompileDebug
2026-12-10T11:39:19.5476473Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/emulator/src/main/java/com/termux/terminal/TerminalSession.java uses or overrides a deprecated API.
2026-12-10T11:39:19.5477918Z 
2026-12-10T11:39:19.5485758Z > Task :termux:emulator:compileDebugJavaWithJavac
2026-12-10T11:39:19.5504738Z 
2026-12-10T11:39:19.5535035Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:39:19.5550594Z > Task :termux:emulator:bundleLibCompileToJarDebug
2026-12-10T11:39:19.5551363Z > Task :termux:shared:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:19.5552061Z > Task :termux:shared:generateDebugBuildConfig
2026-12-10T11:39:19.5552732Z > Task :termux:view:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:19.5553424Z > Task :termux:view:generateDebugBuildConfig
2026-12-10T11:39:19.5554016Z > Task :termux:view:compileDebugKotlin NO-SOURCE
2026-12-10T11:39:19.5554766Z > Task :termux:view:javaPreCompileDebug
2026-12-10T11:39:20.1472213Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/view/src/main/java/com/termux/view/TerminalView.java uses or overrides a deprecated API.
2026-12-10T11:39:20.1485457Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:39:20.1485969Z 
2026-12-10T11:39:20.1565435Z > Task :termux:view:compileDebugJavaWithJavac
2026-12-10T11:39:20.1624812Z 
2026-12-10T11:39:20.1685730Z > Task :termux:view:bundleLibCompileToJarDebug
2026-12-10T11:39:20.1715432Z > Task :termux:shared:javaPreCompileDebug
2026-12-10T11:39:20.1817591Z > Task :termux:application:javaPreCompileDebug
2026-12-10T11:39:20.1856929Z > Task :utilities:templates-api:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:20.2485513Z > Task :utilities:templates-api:generateDebugBuildConfig
2026-12-10T11:39:20.2571646Z > Task :utilities:templates-api:javaPreCompileDebug
2026-12-10T11:39:20.2674745Z > Task :utilities:templates-impl:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:20.2705223Z > Task :utilities:templates-impl:generateDebugBuildConfig
2026-12-10T11:39:20.2795298Z > Task :utilities:templates-impl:javaPreCompileDebug
2026-12-10T11:39:20.3475739Z > Task :utilities:treeview:generateDebugBuildConfig
2026-12-10T11:39:20.3543829Z > Task :utilities:treeview:javaPreCompileDebug
2026-12-10T11:39:20.9466290Z Note: /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/utilities/treeview/src/main/java/com/unnamed/b/atv/model/TreeNode.java uses unchecked or unsafe operations.
2026-12-10T11:39:20.9505027Z > Task :annotation:processors-ksp:compileKotlin
2026-12-10T11:39:20.9534563Z 
2026-12-10T11:39:20.9564941Z Note: Recompile with -Xlint:unchecked for details.
2026-12-10T11:39:20.9566058Z > Task :utilities:treeview:compileDebugJavaWithJavac
2026-12-10T11:39:20.9581769Z 
2026-12-10T11:39:20.9582320Z > Task :annotation:processors-ksp:compileJava NO-SOURCE
2026-12-10T11:39:20.9583434Z > Task :annotation:processors-ksp:classes UP-TO-DATE
2026-12-10T11:39:20.9584473Z > Task :utilities:preferences:compileDebugKotlin
2026-12-10T11:39:21.0505412Z > Task :annotation:processors-ksp:jar
2026-12-10T11:39:21.3480770Z > Task :utilities:preferences:compileDebugJavaWithJavac
2026-12-10T11:39:21.3482191Z > Task :utilities:preferences:bundleLibCompileToJarDebug
2026-12-10T11:39:21.4485638Z > Task :editor:impl:javaPreCompileDebug
2026-12-10T11:39:21.4487179Z > Task :termux:shared:compileDebugKotlin NO-SOURCE
2026-12-10T11:39:22.7485468Z > Task :logging:idestats:compileDebugKotlin
2026-12-10T11:39:23.9476435Z Note: Some input files use or override a deprecated API.
2026-12-10T11:39:23.9477885Z 
2026-12-10T11:39:23.9478231Z > Task :termux:shared:compileDebugJavaWithJavac
2026-12-10T11:39:23.9480020Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:39:24.2475089Z 
2026-12-10T11:39:24.2492016Z > Task :logging:idestats:compileDebugJavaWithJavac
2026-12-10T11:39:24.3465352Z > Task :logging:idestats:bundleLibCompileToJarDebug
2026-12-10T11:39:24.3493538Z > Task :utilities:uidesigner:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:24.3524951Z > Task :utilities:treeview:bundleLibCompileToJarDebug
2026-12-10T11:39:24.3554970Z > Task :utilities:uidesigner:generateDebugBuildConfig
2026-12-10T11:39:24.3584980Z > Task :utilities:xml-inflater:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:39:24.3614791Z > Task :utilities:xml-inflater:generateDebugBuildConfig
2026-12-10T11:39:24.3637923Z > Task :termux:shared:bundleLibCompileToJarDebug
2026-12-10T11:39:24.3674848Z > Task :utilities:xml-inflater:javaPreCompileDebug
2026-12-10T11:39:24.4485547Z > Task :utilities:uidesigner:javaPreCompileDebug
2026-12-10T11:39:24.4554218Z > Task :core:app:javaPreCompileDebug
2026-12-10T11:39:24.6495328Z > Task :core:app:addAndroidJarToAssets
2026-12-10T11:39:24.6524823Z > Task :core:app:mergeDebugShaders
2026-12-10T11:39:24.6584924Z > Task :core:app:compileDebugShaders NO-SOURCE
2026-12-10T11:39:24.8495825Z > Task :core:app:copyDebugToolingApiJar
2026-12-10T11:39:24.8515296Z > Task :core:app:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:24.8544975Z > Task :core:app:generateDebugInitScript
2026-12-10T11:39:25.5465926Z > Task :core:app:generateGradleWrapper
2026-12-10T11:39:25.5495603Z > Task :core:common:mergeDebugShaders
2026-12-10T11:39:25.5511760Z > Task :core:common:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.5535215Z > Task :core:common:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.5545603Z > Task :core:common:packageDebugAssets
2026-12-10T11:39:25.6465593Z > Task :core:indexing-api:mergeDebugShaders
2026-12-10T11:39:25.6495099Z > Task :core:indexing-api:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.6535329Z > Task :core:indexing-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.6565313Z > Task :core:indexing-api:packageDebugAssets
2026-12-10T11:39:25.6635414Z > Task :core:indexing-core:mergeDebugShaders
2026-12-10T11:39:25.6655439Z > Task :core:indexing-core:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.6715570Z > Task :core:indexing-core:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.6769348Z > Task :core:indexing-core:packageDebugAssets
2026-12-10T11:39:25.6786913Z > Task :core:lsp-api:mergeDebugShaders
2026-12-10T11:39:25.6855456Z > Task :core:lsp-api:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.6875643Z > Task :core:lsp-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.6916853Z > Task :core:lsp-api:packageDebugAssets
2026-12-10T11:39:25.7007151Z > Task :core:lsp-models:mergeDebugShaders
2026-12-10T11:39:25.7045132Z > Task :core:lsp-models:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.7071735Z > Task :core:lsp-models:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.7135754Z > Task :core:lsp-models:packageDebugAssets
2026-12-10T11:39:25.7475387Z > Task :core:projects:mergeDebugShaders
2026-12-10T11:39:25.7535645Z > Task :core:projects:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.7585231Z > Task :core:projects:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.7605111Z > Task :core:projects:packageDebugAssets
2026-12-10T11:39:25.7655042Z > Task :core:resources:mergeDebugShaders
2026-12-10T11:39:25.7745427Z > Task :core:resources:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.7795267Z > Task :core:resources:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.7825040Z > Task :core:resources:packageDebugAssets
2026-12-10T11:39:25.7854979Z > Task :editor:api:mergeDebugShaders
2026-12-10T11:39:25.7884985Z > Task :editor:api:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.7915043Z > Task :editor:api:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.8495583Z > Task :editor:api:packageDebugAssets
2026-12-10T11:39:25.8496327Z > Task :editor:impl:mergeDebugShaders
2026-12-10T11:39:25.8556434Z > Task :editor:impl:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.8615369Z > Task :editor:impl:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.8664985Z > Task :editor:impl:packageDebugAssets
2026-12-10T11:39:25.8695031Z > Task :editor:treesitter:mergeDebugShaders
2026-12-10T11:39:25.9485483Z > Task :editor:treesitter:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.9515347Z > Task :editor:treesitter:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.9575146Z > Task :editor:treesitter:packageDebugAssets
2026-12-10T11:39:25.9616209Z > Task :event:eventbus-android:mergeDebugShaders
2026-12-10T11:39:25.9685143Z > Task :event:eventbus-android:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.9745108Z > Task :event:eventbus-android:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.9775158Z > Task :event:eventbus-android:packageDebugAssets
2026-12-10T11:39:25.9836196Z > Task :event:eventbus-events:mergeDebugShaders
2026-12-10T11:39:25.9906187Z > Task :event:eventbus-events:compileDebugShaders NO-SOURCE
2026-12-10T11:39:25.9925249Z > Task :event:eventbus-events:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:25.9974878Z > Task :event:eventbus-events:packageDebugAssets
2026-12-10T11:39:26.0524027Z > Task :java:javac-services:mergeDebugShaders
2026-12-10T11:39:26.0555029Z > Task :java:javac-services:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.0584919Z > Task :java:javac-services:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.0626898Z > Task :java:javac-services:packageDebugAssets
2026-12-10T11:39:26.0645680Z > Task :java:lsp:mergeDebugShaders
2026-12-10T11:39:26.0672827Z > Task :java:lsp:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.0687564Z > Task :java:lsp:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.1475862Z > Task :java:lsp:packageDebugAssets
2026-12-10T11:39:26.1503115Z > Task :logging:idestats:mergeDebugShaders
2026-12-10T11:39:26.1535076Z > Task :logging:idestats:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.1565030Z > Task :logging:idestats:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.1565876Z > Task :logging:idestats:packageDebugAssets
2026-12-10T11:39:26.1615282Z > Task :logging:logsender:mergeDebugShaders
2026-12-10T11:39:26.2470862Z > Task :logging:logsender:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.2486382Z > Task :logging:logsender:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.2518248Z > Task :logging:logsender:packageDebugAssets
2026-12-10T11:39:26.2544868Z > Task :termux:application:mergeDebugShaders
2026-12-10T11:39:26.2569517Z > Task :termux:application:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.2594929Z > Task :termux:application:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.2606371Z > Task :termux:application:packageDebugAssets
2026-12-10T11:39:26.2642126Z > Task :termux:emulator:mergeDebugShaders
2026-12-10T11:39:26.3505864Z > Task :termux:emulator:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.3525004Z > Task :termux:emulator:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.3582470Z > Task :termux:emulator:packageDebugAssets
2026-12-10T11:39:26.3634906Z > Task :termux:shared:mergeDebugShaders
2026-12-10T11:39:26.3679357Z > Task :termux:shared:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.3706657Z > Task :termux:shared:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.3725086Z > Task :termux:shared:packageDebugAssets
2026-12-10T11:39:26.3754816Z > Task :termux:view:mergeDebugShaders
2026-12-10T11:39:26.4485895Z > Task :termux:view:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.4516660Z > Task :termux:view:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.4545102Z > Task :termux:view:packageDebugAssets
2026-12-10T11:39:26.4585069Z > Task :utilities:flashbar:mergeDebugShaders
2026-12-10T11:39:26.4625191Z > Task :utilities:flashbar:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.4626031Z > Task :utilities:flashbar:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.4695078Z > Task :utilities:flashbar:packageDebugAssets
2026-12-10T11:39:26.4709370Z > Task :utilities:preferences:mergeDebugShaders
2026-12-10T11:39:26.5482215Z > Task :utilities:preferences:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.5483137Z > Task :utilities:preferences:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.5504947Z > Task :utilities:preferences:packageDebugAssets
2026-12-10T11:39:26.5534892Z > Task :utilities:templates-api:mergeDebugShaders
2026-12-10T11:39:26.5535755Z > Task :utilities:templates-api:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.5576866Z > Task :utilities:templates-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.5615000Z > Task :utilities:templates-api:packageDebugAssets
2026-12-10T11:39:26.6468264Z > Task :utilities:templates-impl:mergeDebugShaders
2026-12-10T11:39:26.6485299Z > Task :utilities:templates-impl:compileDebugShaders NO-SOURCE
2026-12-10T11:39:26.6514949Z > Task :utilities:templates-impl:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:26.6525008Z > Task :utilities:templates-impl:packageDebugAssets
2026-12-10T11:39:26.6544560Z 
2026-12-10T11:39:26.6595136Z > Task :termux:application:compileDebugKotlin
2026-12-10T11:39:26.6636847Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/termux/application/src/main/java/com/itsaky/androidide/activities/TerminalActivity.kt:78:36 The corresponding parameter in the supertype 'TermuxActivity' is named 'outState'. This may cause problems when calling this function with named arguments.
2026-12-10T11:39:26.7464734Z 
2026-12-10T11:39:26.7505463Z > Task :utilities:treeview:mergeDebugShaders
2026-12-10T11:39:27.6458570Z Note: Some input files use or override a deprecated API.
2026-12-10T11:39:27.6459137Z 
2026-12-10T11:39:27.6459451Z > Task :termux:application:compileDebugJavaWithJavac
2026-12-10T11:39:27.6459912Z 
2026-12-10T11:39:27.6460200Z > Task :utilities:treeview:compileDebugShaders NO-SOURCE
2026-12-10T11:39:27.6460937Z > Task :utilities:treeview:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:27.6461733Z > Task :termux:application:bundleLibCompileToJarDebug
2026-12-10T11:39:27.6462442Z > Task :utilities:treeview:packageDebugAssets
2026-12-10T11:39:27.6463546Z Note: Recompile with -Xlint:deprecation for details.
2026-12-10T11:39:27.7460648Z > Task :utilities:uidesigner:mergeDebugShaders
2026-12-10T11:39:27.7505108Z > Task :utilities:uidesigner:compileDebugShaders NO-SOURCE
2026-12-10T11:39:27.7506503Z > Task :utilities:uidesigner:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:27.7534894Z > Task :utilities:uidesigner:packageDebugAssets
2026-12-10T11:39:27.7545051Z > Task :utilities:xml-inflater:mergeDebugShaders
2026-12-10T11:39:27.7565028Z > Task :utilities:xml-inflater:compileDebugShaders NO-SOURCE
2026-12-10T11:39:27.7595021Z > Task :utilities:xml-inflater:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:27.7624895Z > Task :utilities:xml-inflater:packageDebugAssets
2026-12-10T11:39:27.7635021Z > Task :xml:aaptcompiler:mergeDebugShaders
2026-12-10T11:39:27.7654958Z > Task :xml:aaptcompiler:compileDebugShaders NO-SOURCE
2026-12-10T11:39:27.7684954Z > Task :xml:aaptcompiler:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:27.7714972Z > Task :xml:aaptcompiler:packageDebugAssets
2026-12-10T11:39:27.7725069Z > Task :xml:lsp:mergeDebugShaders
2026-12-10T11:39:27.7744935Z > Task :xml:lsp:compileDebugShaders NO-SOURCE
2026-12-10T11:39:27.7774916Z > Task :xml:lsp:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:27.7785152Z > Task :xml:lsp:packageDebugAssets
2026-12-10T11:39:27.7804899Z > Task :xml:resources-api:mergeDebugShaders
2026-12-10T11:39:27.7835020Z > Task :xml:resources-api:compileDebugShaders NO-SOURCE
2026-12-10T11:39:27.7864948Z > Task :xml:resources-api:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:27.7885106Z > Task :xml:resources-api:packageDebugAssets
2026-12-10T11:39:27.7886124Z > Task :xml:utils:mergeDebugShaders
2026-12-10T11:39:27.7886932Z > Task :xml:utils:compileDebugShaders NO-SOURCE
2026-12-10T11:39:27.7887800Z > Task :xml:utils:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:27.7888659Z > Task :xml:utils:packageDebugAssets
2026-12-10T11:39:28.0467193Z > Task :core:app:mergeDebugAssets
2026-12-10T11:39:28.0526022Z > Task :core:common:processDebugJavaRes
2026-12-10T11:39:28.0578133Z > Task :core:lsp-models:processDebugJavaRes
2026-12-10T11:39:28.0605378Z > Task :core:resources:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:28.0635254Z > Task :event:eventbus-android:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:28.1505666Z > Task :event:eventbus-events:processDebugJavaRes
2026-12-10T11:39:28.1535043Z > Task :java:javac-services:processDebugJavaRes
2026-12-10T11:39:28.1565041Z > Task :logging:idestats:processDebugJavaRes
2026-12-10T11:39:28.1595016Z > Task :logging:logsender:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:28.1625016Z > Task :termux:application:processDebugJavaRes
2026-12-10T11:39:28.1645145Z > Task :termux:emulator:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:28.1647718Z > Task :termux:shared:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:28.1662119Z > Task :termux:view:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:28.1663135Z > Task :utilities:flashbar:processDebugJavaRes
2026-12-10T11:39:28.1664124Z > Task :utilities:preferences:processDebugJavaRes
2026-12-10T11:39:28.2507009Z > Task :utilities:treeview:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:29.5465585Z > Task :core:app:l8DexDesugarLibDebug
2026-12-10T11:39:29.6475551Z > Task :core:app:desugarDebugFileDependencies
2026-12-10T11:39:29.6537200Z > Task :core:app:checkDebugDuplicateClasses
2026-12-10T11:39:29.6559723Z > Task :core:app:mergeDebugStartupProfile
2026-12-10T11:39:29.9475308Z > Task :core:app:compressDebugAssets
2026-12-10T11:39:30.3458492Z > Task :core:actions:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.3515412Z > Task :core:common:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.3565513Z > Task :core:resources:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.4465818Z > Task :core:lsp-models:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.4530735Z > Task :event:eventbus-android:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.4585098Z > Task :event:eventbus-events:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.5468490Z > Task :java:javac-services:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.5509311Z > Task :utilities:flashbar:bundleLibRuntimeToJarDebug
2026-12-10T11:39:30.6505707Z > Task :utilities:preferences:bundleLibRuntimeToJarDebug
2026-12-10T11:39:31.0496084Z > Task :logging:idestats:bundleLibRuntimeToJarDebug
2026-12-10T11:39:31.3465410Z > Task :termux:application:bundleLibRuntimeToJarDebug
2026-12-10T11:39:31.3495168Z > Task :termux:emulator:bundleLibRuntimeToJarDebug
2026-12-10T11:39:31.4475577Z > Task :termux:shared:bundleLibRuntimeToJarDebug
2026-12-10T11:39:31.4565019Z > Task :termux:view:bundleLibRuntimeToJarDebug
2026-12-10T11:39:36.1465427Z > Task :utilities:treeview:bundleLibRuntimeToJarDebug
2026-12-10T11:39:36.4465613Z > Task :logging:logsender:bundleLibRuntimeToJarDebug
2026-12-10T11:39:36.7462795Z > Task :core:actions:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.3465391Z > Task :core:app:setupAapt2
2026-12-10T11:39:37.4459189Z > Task :core:app:mergeDebugJniLibFolders
2026-12-10T11:39:37.4475222Z > Task :core:common:mergeDebugJniLibFolders
2026-12-10T11:39:37.4501113Z > Task :core:common:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.4525037Z > Task :core:common:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.4555031Z > Task :core:indexing-api:mergeDebugJniLibFolders
2026-12-10T11:39:37.4565028Z > Task :core:indexing-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.4585153Z > Task :core:indexing-api:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.4617218Z > Task :core:indexing-core:mergeDebugJniLibFolders
2026-12-10T11:39:37.4635020Z > Task :core:indexing-core:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.4654900Z > Task :core:indexing-core:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.5473758Z > Task :core:lsp-api:mergeDebugJniLibFolders
2026-12-10T11:39:37.5506231Z > Task :core:lsp-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.5524957Z > Task :core:lsp-api:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.5584968Z > Task :core:lsp-models:mergeDebugJniLibFolders
2026-12-10T11:39:37.5585849Z > Task :core:lsp-models:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.5614942Z > Task :core:lsp-models:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.5674889Z > Task :core:projects:mergeDebugJniLibFolders
2026-12-10T11:39:37.5704978Z > Task :core:projects:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.5735008Z > Task :core:projects:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.5764891Z > Task :core:resources:mergeDebugJniLibFolders
2026-12-10T11:39:37.5794483Z > Task :core:resources:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.5824865Z > Task :core:resources:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.6515433Z > Task :editor:api:mergeDebugJniLibFolders
2026-12-10T11:39:37.6525133Z > Task :editor:api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.6575052Z > Task :editor:api:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.6595080Z > Task :editor:impl:mergeDebugJniLibFolders
2026-12-10T11:39:37.6655065Z > Task :editor:impl:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.6675267Z > Task :editor:impl:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.6695210Z > Task :editor:treesitter:mergeDebugJniLibFolders
2026-12-10T11:39:37.6714965Z > Task :editor:treesitter:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.6745100Z > Task :editor:treesitter:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.6774934Z > Task :event:eventbus-android:mergeDebugJniLibFolders
2026-12-10T11:39:37.6795817Z > Task :event:eventbus-android:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.6855047Z > Task :event:eventbus-android:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.6882270Z > Task :event:eventbus-events:mergeDebugJniLibFolders
2026-12-10T11:39:37.6895484Z > Task :event:eventbus-events:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.7495685Z > Task :event:eventbus-events:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.7525097Z > Task :java:javac-services:mergeDebugJniLibFolders
2026-12-10T11:39:37.7555059Z > Task :java:javac-services:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.7585058Z > Task :java:javac-services:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.7608037Z > Task :java:lsp:mergeDebugJniLibFolders
2026-12-10T11:39:37.7634933Z > Task :java:lsp:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.7635638Z > Task :java:lsp:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.7636688Z > Task :logging:idestats:mergeDebugJniLibFolders
2026-12-10T11:39:37.7637731Z > Task :logging:idestats:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.7638469Z > Task :logging:idestats:copyDebugJniLibsProjectOnly
2026-12-10T11:39:37.7639605Z > Task :logging:logsender:mergeDebugJniLibFolders
2026-12-10T11:39:37.7640346Z > Task :logging:logsender:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:37.7641100Z > Task :logging:logsender:copyDebugJniLibsProjectOnly
2026-12-10T11:39:38.4458501Z > Task :termux:application:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:39:39.2465598Z > Task :termux:application:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:39:39.5467151Z > Task :termux:application:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:39:39.5515931Z > Task :xml:resources-api:compileDebugKotlin
2026-12-10T11:39:40.3485651Z > Task :termux:application:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:39:40.5458613Z > Task :termux:application:configureNdkBuildDebug[x86_64]
2026-12-10T11:39:41.4458220Z > Task :termux:application:buildNdkBuildDebug[x86_64]
2026-12-10T11:39:41.4485227Z > Task :termux:application:mergeDebugJniLibFolders
2026-12-10T11:39:41.8465539Z > Task :termux:emulator:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:39:42.1475432Z > Task :termux:application:mergeDebugNativeLibs
2026-12-10T11:39:42.2465390Z > Task :termux:emulator:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:39:42.5458550Z > Task :termux:application:copyDebugJniLibsProjectOnly
2026-12-10T11:39:42.5475525Z > Task :termux:emulator:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:39:42.8461977Z > Task :core:app:mergeExtDexDebug
2026-12-10T11:39:42.8475117Z > Task :termux:emulator:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:39:42.9458568Z > Task :termux:emulator:configureNdkBuildDebug[x86_64]
2026-12-10T11:39:43.1475477Z > Task :termux:emulator:buildNdkBuildDebug[x86_64]
2026-12-10T11:39:43.1504979Z > Task :termux:emulator:mergeDebugJniLibFolders
2026-12-10T11:39:43.1505780Z > Task :termux:emulator:mergeDebugNativeLibs
2026-12-10T11:39:43.2515576Z > Task :termux:shared:configureNdkBuildDebug[arm64-v8a]
2026-12-10T11:39:43.2545016Z > Task :termux:emulator:copyDebugJniLibsProjectOnly
2026-12-10T11:39:44.0486084Z > Task :termux:shared:buildNdkBuildDebug[arm64-v8a]
2026-12-10T11:39:44.1458388Z > Task :termux:shared:configureNdkBuildDebug[armeabi-v7a]
2026-12-10T11:39:44.8458908Z > Task :termux:shared:buildNdkBuildDebug[armeabi-v7a]
2026-12-10T11:39:44.9458681Z > Task :termux:shared:configureNdkBuildDebug[x86_64]
2026-12-10T11:39:45.6501075Z > Task :termux:shared:buildNdkBuildDebug[x86_64]
2026-12-10T11:39:45.6515258Z > Task :termux:shared:mergeDebugJniLibFolders
2026-12-10T11:39:45.6545532Z > Task :termux:view:mergeDebugJniLibFolders
2026-12-10T11:39:45.6567805Z > Task :termux:view:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.6592643Z > Task :termux:view:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.6619106Z > Task :utilities:flashbar:mergeDebugJniLibFolders
2026-12-10T11:39:45.6652295Z > Task :utilities:flashbar:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.6678737Z > Task :utilities:flashbar:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.6734780Z > Task :termux:shared:mergeDebugNativeLibs
2026-12-10T11:39:45.6735569Z > Task :utilities:preferences:mergeDebugJniLibFolders
2026-12-10T11:39:45.6736398Z > Task :utilities:preferences:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.7470525Z > Task :utilities:preferences:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.7505172Z > Task :termux:shared:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.7534992Z > Task :utilities:templates-api:mergeDebugJniLibFolders
2026-12-10T11:39:45.7564947Z > Task :utilities:templates-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.7571079Z > Task :utilities:templates-api:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.7595256Z > Task :utilities:templates-impl:mergeDebugJniLibFolders
2026-12-10T11:39:45.7625171Z > Task :utilities:templates-impl:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.7655425Z > Task :utilities:templates-impl:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.7684989Z > Task :utilities:treeview:mergeDebugJniLibFolders
2026-12-10T11:39:45.7686446Z > Task :utilities:treeview:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.7715097Z > Task :utilities:treeview:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.7745018Z > Task :utilities:uidesigner:mergeDebugJniLibFolders
2026-12-10T11:39:45.7745861Z > Task :utilities:uidesigner:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.7805215Z > Task :utilities:uidesigner:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.7834945Z > Task :utilities:xml-inflater:mergeDebugJniLibFolders
2026-12-10T11:39:45.7895660Z > Task :utilities:xml-inflater:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.7941637Z > Task :utilities:xml-inflater:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.7986756Z > Task :xml:aaptcompiler:mergeDebugJniLibFolders
2026-12-10T11:39:45.7988162Z > Task :xml:aaptcompiler:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.8015332Z > Task :xml:aaptcompiler:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.8044881Z > Task :xml:lsp:mergeDebugJniLibFolders
2026-12-10T11:39:45.8074975Z > Task :xml:lsp:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.8075781Z > Task :xml:lsp:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.8135243Z > Task :xml:resources-api:mergeDebugJniLibFolders
2026-12-10T11:39:45.8165131Z > Task :xml:resources-api:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.8175014Z > Task :xml:resources-api:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.8194987Z > Task :xml:utils:mergeDebugJniLibFolders
2026-12-10T11:39:45.8225011Z > Task :xml:utils:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:39:45.8255049Z > Task :xml:utils:copyDebugJniLibsProjectOnly
2026-12-10T11:39:45.8255796Z > Task :core:app:validateSigningDebug
2026-12-10T11:39:46.1487082Z > Task :core:app:writeDebugAppMetadata
2026-12-10T11:39:46.1515344Z > Task :core:app:writeDebugSigningConfigVersions
2026-12-10T11:39:46.1545092Z > Task :core:common:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.1546475Z > Task :core:common:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.1577714Z > Task :core:common:extractDebugAnnotations
2026-12-10T11:39:46.1604977Z > Task :core:common:extractDeepLinksForAarDebug
2026-12-10T11:39:46.1635462Z > Task :core:common:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:46.1646569Z > Task :core:common:mergeDebugConsumerProguardFiles
2026-12-10T11:39:46.1664902Z > Task :core:common:prepareDebugArtProfile
2026-12-10T11:39:46.2465790Z > Task :core:common:prepareLintJarForPublish
2026-12-10T11:39:46.2485447Z > Task :core:indexing-api:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.2498618Z > Task :core:indexing-api:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.2524807Z > Task :core:common:mergeDebugJavaResource
2026-12-10T11:39:46.2544882Z > Task :core:indexing-api:extractDeepLinksForAarDebug
2026-12-10T11:39:46.2574952Z > Task :core:common:syncDebugLibJars
2026-12-10T11:39:46.2604794Z > Task :core:common:bundleDebugAar
2026-12-10T11:39:46.2612028Z > Task :core:common:assembleDebug
2026-12-10T11:39:46.2634886Z > Task :core:indexing-api:prepareDebugArtProfile
2026-12-10T11:39:46.2665045Z > Task :core:indexing-core:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.2694987Z > Task :core:indexing-api:prepareLintJarForPublish
2026-12-10T11:39:46.2702323Z > Task :core:indexing-core:extractDeepLinksForAarDebug
2026-12-10T11:39:46.2725044Z > Task :core:indexing-core:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.2754923Z > Task :core:indexing-core:prepareDebugArtProfile
2026-12-10T11:39:46.3485525Z > Task :core:indexing-core:prepareLintJarForPublish
2026-12-10T11:39:46.3545103Z > Task :core:lsp-api:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.3575032Z > Task :core:lsp-api:extractDeepLinksForAarDebug
2026-12-10T11:39:46.3605029Z > Task :core:lsp-api:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.3634958Z > Task :core:lsp-api:prepareDebugArtProfile
2026-12-10T11:39:46.3665015Z > Task :core:lsp-api:prepareLintJarForPublish
2026-12-10T11:39:46.3666098Z > Task :core:lsp-models:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.3666892Z > Task :core:lsp-models:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.3667604Z > Task :core:lsp-models:extractDebugAnnotations
2026-12-10T11:39:46.3668495Z > Task :core:lsp-models:extractDeepLinksForAarDebug
2026-12-10T11:39:46.3669211Z > Task :core:lsp-models:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:46.3669932Z > Task :core:lsp-models:mergeDebugConsumerProguardFiles
2026-12-10T11:39:46.3670599Z > Task :core:lsp-models:prepareDebugArtProfile
2026-12-10T11:39:46.3671240Z > Task :core:lsp-models:prepareLintJarForPublish
2026-12-10T11:39:46.3671922Z > Task :core:projects:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.3672638Z > Task :core:projects:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.3673324Z > Task :core:lsp-models:mergeDebugJavaResource
2026-12-10T11:39:46.3673911Z > Task :core:lsp-models:syncDebugLibJars
2026-12-10T11:39:46.3674637Z > Task :core:lsp-models:bundleDebugAar
2026-12-10T11:39:46.3675188Z > Task :core:lsp-models:assembleDebug
2026-12-10T11:39:46.3675778Z > Task :core:projects:extractDeepLinksForAarDebug
2026-12-10T11:39:46.4485647Z > Task :core:projects:prepareDebugArtProfile
2026-12-10T11:39:46.4495043Z > Task :core:projects:prepareLintJarForPublish
2026-12-10T11:39:46.4514937Z > Task :core:resources:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.4545127Z > Task :core:resources:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.4564899Z > Task :core:resources:extractDebugAnnotations
2026-12-10T11:39:46.4594956Z > Task :core:resources:extractDeepLinksForAarDebug
2026-12-10T11:39:46.4624964Z > Task :core:resources:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:46.4625941Z > Task :core:resources:mergeDebugConsumerProguardFiles
2026-12-10T11:39:46.4654925Z > Task :core:resources:prepareDebugArtProfile
2026-12-10T11:39:46.4655663Z > Task :core:resources:prepareLintJarForPublish
2026-12-10T11:39:46.4684954Z > Task :editor:api:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.4714797Z > Task :core:resources:mergeDebugJavaResource
2026-12-10T11:39:46.4715509Z > Task :editor:api:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:46.4716150Z > Task :core:resources:syncDebugLibJars
2026-12-10T11:39:46.5475502Z > Task :core:resources:bundleDebugAar
2026-12-10T11:39:46.5485085Z > Task :core:resources:assembleDebug
2026-12-10T11:39:46.5524930Z > Task :editor:api:extractDeepLinksForAarDebug
2026-12-10T11:39:46.7466065Z > Task :core:app:mergeDebugNativeLibs
2026-12-10T11:39:46.7478264Z > Task :editor:api:prepareDebugArtProfile
2026-12-10T11:39:46.7479071Z > Task :editor:api:prepareLintJarForPublish
2026-12-10T11:39:46.7479885Z > Task :editor:impl:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:46.7480851Z > Task :editor:impl:extractDeepLinksForAarDebug
2026-12-10T11:39:46.7481575Z > Task :editor:impl:prepareDebugArtProfile
2026-12-10T11:39:47.0485557Z > Task :editor:impl:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.0545058Z > Task :editor:treesitter:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:47.0545876Z > Task :editor:impl:prepareLintJarForPublish
2026-12-10T11:39:47.0604992Z > Task :editor:treesitter:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.0605871Z > Task :editor:treesitter:extractDeepLinksForAarDebug
2026-12-10T11:39:47.2458516Z > Task :core:app:stripDebugDebugSymbols
2026-12-10T11:39:47.2459263Z > Task :editor:treesitter:prepareDebugArtProfile
2026-12-10T11:39:47.3475602Z > Task :editor:treesitter:prepareLintJarForPublish
2026-12-10T11:39:47.3505020Z > Task :event:eventbus-android:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:47.3525224Z > Task :event:eventbus-android:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.3534893Z > Task :event:eventbus-android:extractDebugAnnotations
2026-12-10T11:39:47.3597665Z > Task :event:eventbus-android:extractDeepLinksForAarDebug
2026-12-10T11:39:47.3620668Z > Task :event:eventbus-android:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:47.3645546Z > Task :event:eventbus-android:mergeDebugConsumerProguardFiles
2026-12-10T11:39:47.3674905Z > Task :event:eventbus-android:prepareDebugArtProfile
2026-12-10T11:39:47.3704901Z > Task :event:eventbus-android:prepareLintJarForPublish
2026-12-10T11:39:47.3735018Z > Task :event:eventbus-events:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:47.3764796Z > Task :event:eventbus-android:mergeDebugJavaResource
2026-12-10T11:39:47.3794935Z > Task :event:eventbus-events:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.3795722Z > Task :event:eventbus-android:syncDebugLibJars
2026-12-10T11:39:47.3845101Z > Task :event:eventbus-android:bundleDebugAar
2026-12-10T11:39:47.3884838Z > Task :event:eventbus-android:assembleDebug
2026-12-10T11:39:47.3944923Z > Task :event:eventbus-events:extractDebugAnnotations
2026-12-10T11:39:47.3974959Z > Task :event:eventbus-events:extractDeepLinksForAarDebug
2026-12-10T11:39:47.4005003Z > Task :event:eventbus-events:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:47.4005943Z > Task :event:eventbus-events:mergeDebugConsumerProguardFiles
2026-12-10T11:39:47.4006755Z > Task :event:eventbus-events:prepareDebugArtProfile
2026-12-10T11:39:47.4007497Z > Task :event:eventbus-events:prepareLintJarForPublish
2026-12-10T11:39:47.4008279Z > Task :java:javac-services:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:47.4009047Z > Task :event:eventbus-events:mergeDebugJavaResource
2026-12-10T11:39:47.4009836Z > Task :java:javac-services:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.4010586Z > Task :event:eventbus-events:syncDebugLibJars
2026-12-10T11:39:47.4011230Z > Task :event:eventbus-events:bundleDebugAar
2026-12-10T11:39:47.4011839Z > Task :event:eventbus-events:assembleDebug
2026-12-10T11:39:47.4458765Z > Task :java:javac-services:extractDebugAnnotations
2026-12-10T11:39:47.4464593Z > Task :java:javac-services:extractDeepLinksForAarDebug
2026-12-10T11:39:47.4465756Z > Task :java:javac-services:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:47.4466988Z > Task :java:javac-services:mergeDebugConsumerProguardFiles
2026-12-10T11:39:47.4467978Z > Task :java:javac-services:prepareDebugArtProfile
2026-12-10T11:39:47.4468968Z > Task :java:javac-services:prepareLintJarForPublish
2026-12-10T11:39:47.4469957Z > Task :java:lsp:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:47.4471080Z > Task :java:lsp:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.4472051Z > Task :java:lsp:extractDeepLinksForAarDebug
2026-12-10T11:39:47.4472955Z > Task :java:javac-services:mergeDebugJavaResource
2026-12-10T11:39:47.4473883Z > Task :java:lsp:prepareDebugArtProfile
2026-12-10T11:39:47.4474999Z > Task :java:javac-services:syncDebugLibJars
2026-12-10T11:39:47.4475874Z > Task :java:javac-services:bundleDebugAar
2026-12-10T11:39:47.4476752Z > Task :java:javac-services:assembleDebug
2026-12-10T11:39:47.4477659Z > Task :java:lsp:prepareLintJarForPublish
2026-12-10T11:39:47.4478638Z > Task :logging:idestats:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:47.4479740Z > Task :logging:idestats:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.4480791Z > Task :logging:idestats:extractDebugAnnotations
2026-12-10T11:39:47.4481777Z > Task :logging:idestats:extractDeepLinksForAarDebug
2026-12-10T11:39:47.4483151Z > Task :logging:idestats:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:47.4484186Z > Task :logging:idestats:mergeDebugConsumerProguardFiles
2026-12-10T11:39:47.4485390Z > Task :logging:idestats:prepareDebugArtProfile
2026-12-10T11:39:47.4486371Z > Task :logging:idestats:prepareLintJarForPublish
2026-12-10T11:39:47.4487387Z > Task :logging:logsender:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:39:47.5475504Z > Task :logging:logsender:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:39:47.5485061Z > Task :logging:idestats:mergeDebugJavaResource
2026-12-10T11:39:47.5525154Z > Task :logging:logsender:extractDebugAnnotations
2026-12-10T11:39:47.5554975Z > Task :logging:idestats:syncDebugLibJars
2026-12-10T11:39:47.5584913Z > Task :logging:idestats:bundleDebugAar
2026-12-10T11:39:47.5625451Z > Task :logging:idestats:assembleDebug
2026-12-10T11:39:47.5634936Z > Task :logging:logsender:extractDeepLinksForAarDebug
2026-12-10T11:39:47.5665013Z > Task :logging:logsender:mergeDebugGeneratedProguardFiles
2026-12-10T11:39:47.5665830Z > Task :logging:logsender:mergeDebugConsumerProguardFiles
2026-12-10T11:39:47.5666854Z > Task :logging:logsender:prepareDebugArtProfile
2026-12-10T11:39:47.5667457Z > Task :logging:logsender:prepareLintJarForPublish
2026-12-10T11:39:47.5668071Z > Task :logging:logsender-sample:preBuild UP-TO-DATE
2026-12-10T11:39:47.5668711Z > Task :logging:logsender-sample:preDebugBuild UP-TO-DATE
2026-12-10T11:39:47.5669461Z > Task :logging:logsender-sample:mergeDebugNativeDebugMetadata NO-SOURCE
2026-12-10T11:39:47.5670182Z > Task :logging:logsender:mergeDebugJavaResource
2026-12-10T11:39:47.9459871Z > Task :logging:logsender-sample:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:39:47.9485162Z > Task :logging:logsender:syncDebugLibJars
2026-12-10T11:39:47.9515152Z > Task :logging:logsender:bundleDebugAar
2026-12-10T11:39:47.9516184Z > Task :logging:logsender:assembleDebug
2026-12-10T11:39:47.9545277Z > Task :logging:logsender-sample:generateDebugResValues
2026-12-10T11:39:47.9575064Z > Task :logging:logsender-sample:generateDebugResources
2026-12-10T11:39:48.9465564Z > Task :logging:logsender-sample:generateDebugBuildConfig
2026-12-10T11:39:49.2485599Z > Task :logging:logsender-sample:javaPreCompileDebug
2026-12-10T11:39:49.2546885Z > Task :logging:logsender-sample:mapDebugSourceSetPaths
2026-12-10T11:39:49.2592117Z > Task :logging:logsender-sample:createDebugCompatibleScreenManifests
2026-12-10T11:39:49.2615327Z > Task :logging:logsender-sample:extractDeepLinksDebug
2026-12-10T11:39:49.3515446Z > Task :logging:logsender-sample:checkDebugAarMetadata
2026-12-10T11:39:49.5458732Z > Task :logging:logsender-sample:processDebugMainManifest
2026-12-10T11:39:49.6465342Z > Task :logging:logsender-sample:processDebugManifest
2026-12-10T11:39:49.6475019Z > Task :logging:logsender-sample:mergeDebugResources
2026-12-10T11:39:49.6515646Z > Task :logging:logsender-sample:mergeDebugShaders
2026-12-10T11:39:49.6547087Z > Task :logging:logsender-sample:dataBindingGenBaseClassesDebug
2026-12-10T11:39:49.6555124Z > Task :logging:logsender-sample:compileDebugShaders NO-SOURCE
2026-12-10T11:39:49.6594936Z > Task :logging:logsender-sample:generateDebugAssets UP-TO-DATE
2026-12-10T11:39:49.7505761Z > Task :logging:logsender-sample:mergeDebugAssets
2026-12-10T11:39:49.7525069Z > Task :logging:logsender-sample:compressDebugAssets
2026-12-10T11:39:49.8463485Z > Task :logging:logsender-sample:processDebugManifestForPackage
2026-12-10T11:39:50.0458121Z > Task :logging:logsender-sample:processDebugJavaRes NO-SOURCE
2026-12-10T11:39:50.5495624Z > Task :logging:logsender-sample:l8DexDesugarLibDebug
2026-12-10T11:39:51.1465742Z > Task :logging:logsender-sample:checkDebugDuplicateClasses
2026-12-10T11:39:51.1475263Z > Task :logging:logsender-sample:processDebugResources
2026-12-10T11:39:51.4465868Z > Task :logging:logsender-sample:mergeDebugJavaResource
2026-12-10T11:39:51.6485993Z > Task :logging:logsender-sample:compileDebugJavaWithJavac
2026-12-10T11:39:51.6514973Z > Task :logging:logsender-sample:desugarDebugFileDependencies
2026-12-10T11:39:51.6544979Z > Task :logging:logsender-sample:mergeDebugStartupProfile
2026-12-10T11:40:09.8474889Z 
2026-12-10T11:40:09.8535349Z > Task :xml:resources-api:compileDebugKotlin
2026-12-10T11:40:09.8646085Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/ConfigDescription.kt:217:3 Unreachable code
2026-12-10T11:40:09.8681656Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/ResourceValues.kt:105:13 Unnecessary safe call on a non-null receiver of type ResourceName
2026-12-10T11:40:09.8705578Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/StringPool.kt:197:54 Parameter 'logger' is never used
2026-12-10T11:40:09.8796862Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/src/main/java/com/android/aaptcompiler/StringPool.kt:352:39 'toShort(): Short' is deprecated. Conversion of Char to Number is deprecated. Use Char.code property instead.
2026-12-10T11:40:17.6487980Z 
2026-12-10T11:40:17.6490061Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19158: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:40:17.6572467Z     private void setDimensionValueDeprecated(float value) {
2026-12-10T11:40:17.6573269Z > Task :xml:resources-api:compileDebugJavaWithJavac
2026-12-10T11:40:17.6625213Z                  ^
2026-12-10T11:40:17.6706431Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19167: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:40:17.6745417Z     private void clearDimensionValueDeprecated() {
2026-12-10T11:40:17.6764985Z                  ^
2026-12-10T11:40:17.6776190Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19204: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:40:17.6804060Z     private void setFractionValueDeprecated(float value) {
2026-12-10T11:40:17.6832450Z                  ^
2026-12-10T11:40:17.6839065Z /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/resources-api/build/generated/source/proto/debug/java/com/android/aapt/Resources.java:19213: warning: [dep-ann] deprecated item is not annotated with @Deprecated
2026-12-10T11:40:17.6857089Z     private void clearFractionValueDeprecated() {
2026-12-10T11:40:17.6895152Z                  ^
2026-12-10T11:40:17.6895730Z 4 warnings
2026-12-10T11:40:17.7464764Z 
2026-12-10T11:40:17.7495359Z > Task :xml:resources-api:processDebugJavaRes
2026-12-10T11:40:17.7568588Z > Task :xml:resources-api:bundleLibRuntimeToJarDebug
2026-12-10T11:40:17.7695705Z > Task :xml:resources-api:bundleLibCompileToJarDebug
2026-12-10T11:40:17.7755540Z > Task :logging:logsender:bundleLibRuntimeToDirDebug
2026-12-10T11:40:17.9485616Z > Task :logging:logsender-sample:mergeExtDexDebug
2026-12-10T11:40:18.9493916Z > Task :logging:logsender-sample:mergeLibDexDebug
2026-12-10T11:40:18.9558688Z > Task :logging:logsender-sample:dexBuilderDebug
2026-12-10T11:40:19.0490160Z > Task :logging:logsender-sample:mergeDebugJniLibFolders
2026-12-10T11:40:19.2533083Z > Task :logging:logsender-sample:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:40:19.2545100Z > Task :logging:logsender-sample:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:40:19.2545809Z > Task :logging:logsender-sample:validateSigningDebug
2026-12-10T11:40:19.2546400Z > Task :logging:logsender-sample:writeDebugAppMetadata
2026-12-10T11:40:19.2547037Z > Task :logging:logsender-sample:writeDebugSigningConfigVersions
2026-12-10T11:40:19.4525515Z > Task :logging:logsender-sample:mergeProjectDexDebug
2026-12-10T11:40:19.9555677Z > Task :termux:application:stripDebugDebugSymbols
2026-12-10T11:40:20.4475784Z > Task :termux:application:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:40:20.4522632Z > Task :termux:application:extractDebugAnnotations
2026-12-10T11:40:20.4582280Z > Task :termux:application:extractDeepLinksForAarDebug
2026-12-10T11:40:20.4651386Z > Task :termux:application:mergeDebugGeneratedProguardFiles
2026-12-10T11:40:20.4735515Z > Task :termux:application:mergeDebugConsumerProguardFiles
2026-12-10T11:40:20.5458530Z > Task :termux:application:prepareDebugArtProfile
2026-12-10T11:40:20.5485162Z > Task :termux:application:prepareLintJarForPublish
2026-12-10T11:40:20.5575553Z > Task :termux:application:mergeDebugJavaResource
2026-12-10T11:40:20.6461775Z > Task :termux:application:syncDebugLibJars
2026-12-10T11:40:25.9491531Z > Task :termux:application:bundleDebugAar
2026-12-10T11:40:25.9535621Z > Task :termux:application:assembleDebug
2026-12-10T11:40:25.9575600Z > Task :logging:logsender-sample:packageDebug
2026-12-10T11:40:25.9589941Z > Task :logging:logsender-sample:createDebugApkListingFileRedirect
2026-12-10T11:40:25.9647193Z > Task :logging:logsender-sample:assembleDebug
2026-12-10T11:40:26.0496402Z > Task :termux:emulator:extractDebugAnnotations
2026-12-10T11:40:26.0541309Z > Task :termux:emulator:extractDeepLinksForAarDebug
2026-12-10T11:40:26.0555098Z > Task :termux:emulator:mergeDebugGeneratedProguardFiles
2026-12-10T11:40:26.0615083Z > Task :termux:emulator:stripDebugDebugSymbols
2026-12-10T11:40:26.0615842Z > Task :termux:emulator:mergeDebugConsumerProguardFiles
2026-12-10T11:40:26.0655210Z > Task :termux:emulator:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:40:26.0684980Z > Task :termux:emulator:prepareDebugArtProfile
2026-12-10T11:40:26.0702751Z > Task :termux:emulator:prepareLintJarForPublish
2026-12-10T11:40:26.0734810Z > Task :termux:emulator:mergeDebugJavaResource
2026-12-10T11:40:26.0745087Z > Task :termux:shared:extractDebugAnnotations
2026-12-10T11:40:26.1475555Z > Task :termux:emulator:syncDebugLibJars
2026-12-10T11:40:26.1515260Z > Task :termux:shared:stripDebugDebugSymbols
2026-12-10T11:40:26.1535005Z > Task :termux:emulator:bundleDebugAar
2026-12-10T11:40:26.1554861Z > Task :termux:emulator:assembleDebug
2026-12-10T11:40:26.1595024Z > Task :termux:shared:extractDeepLinksForAarDebug
2026-12-10T11:40:26.1596094Z > Task :termux:shared:mergeDebugGeneratedProguardFiles
2026-12-10T11:40:26.1625046Z > Task :termux:shared:mergeDebugConsumerProguardFiles
2026-12-10T11:40:26.1652898Z > Task :termux:shared:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:40:26.1685037Z > Task :termux:shared:prepareDebugArtProfile
2026-12-10T11:40:26.1686048Z > Task :termux:shared:prepareLintJarForPublish
2026-12-10T11:40:26.1715096Z > Task :termux:view:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:40:26.1744993Z > Task :termux:shared:mergeDebugJavaResource
2026-12-10T11:40:26.1745926Z > Task :termux:view:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:40:26.2458144Z > Task :termux:shared:syncDebugLibJars
2026-12-10T11:40:26.6482689Z > Task :termux:shared:bundleDebugAar
2026-12-10T11:40:26.6520083Z > Task :termux:shared:assembleDebug
2026-12-10T11:40:26.6540678Z > Task :termux:view:extractDebugAnnotations
2026-12-10T11:40:26.6541406Z > Task :termux:view:extractDeepLinksForAarDebug
2026-12-10T11:40:26.6542106Z > Task :termux:view:mergeDebugGeneratedProguardFiles
2026-12-10T11:40:26.6542785Z > Task :termux:view:mergeDebugConsumerProguardFiles
2026-12-10T11:40:26.6543405Z > Task :termux:view:prepareDebugArtProfile
2026-12-10T11:40:26.6544027Z > Task :termux:view:prepareLintJarForPublish
2026-12-10T11:40:26.6545000Z > Task :testing:androidTest:preBuild UP-TO-DATE
2026-12-10T11:40:26.6545715Z > Task :testing:androidTest:preDebugBuild UP-TO-DATE
2026-12-10T11:40:26.6546406Z > Task :termux:view:mergeDebugJavaResource
2026-12-10T11:40:26.6547071Z > Task :testing:androidTest:mergeDebugJniLibFolders
2026-12-10T11:40:26.6547729Z > Task :termux:view:syncDebugLibJars
2026-12-10T11:40:26.7465374Z > Task :termux:view:bundleDebugAar
2026-12-10T11:40:26.7485207Z > Task :termux:view:assembleDebug
2026-12-10T11:40:26.7495130Z > Task :testing:androidTest:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:40:26.7496031Z > Task :testing:androidTest:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:40:26.7496979Z > Task :testing:androidTest:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:40:26.7497947Z > Task :testing:commonTest:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:40:26.9475343Z > Task :testing:commonTest:processResources NO-SOURCE
2026-12-10T11:40:26.9476461Z > Task :testing:androidTest:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:40:27.8475715Z > Task :testing:commonTest:kaptGenerateStubsKotlin
2026-12-10T11:40:28.0458476Z > Task :testing:androidTest:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:40:28.2465961Z > Task :testing:androidTest:generateDebugResValues
2026-12-10T11:40:28.2492275Z > Task :testing:androidTest:generateDebugResources
2026-12-10T11:40:28.3495787Z > Task :testing:androidTest:packageDebugResources
2026-12-10T11:40:28.3525179Z > Task :testing:androidTest:dataBindingGenBaseClassesDebug
2026-12-10T11:40:28.3555349Z > Task :testing:androidTest:generateDebugBuildConfig
2026-12-10T11:40:28.4461287Z > Task :testing:androidTest:extractDeepLinksForAarDebug
2026-12-10T11:40:28.4484930Z > Task :testing:androidTest:parseDebugLocalResources
2026-12-10T11:40:28.4534916Z > Task :testing:commonTest:kaptKotlin
2026-12-10T11:40:28.4555574Z > Task :testing:androidTest:javaPreCompileDebug
2026-12-10T11:40:28.5505387Z > Task :testing:androidTest:mergeDebugShaders
2026-12-10T11:40:28.5535543Z > Task :testing:androidTest:compileDebugShaders NO-SOURCE
2026-12-10T11:40:28.5585154Z > Task :testing:androidTest:generateDebugAssets UP-TO-DATE
2026-12-10T11:40:28.6485411Z > Task :testing:androidTest:packageDebugAssets
2026-12-10T11:40:28.6565617Z > Task :testing:androidTest:prepareDebugArtProfile
2026-12-10T11:40:28.6595047Z > Task :testing:androidTest:prepareLintJarForPublish
2026-12-10T11:40:28.6655036Z > Task :testing:androidTest:processDebugManifest
2026-12-10T11:40:28.7465578Z > Task :testing:androidTest:writeDebugAarMetadata
2026-12-10T11:40:28.7525086Z > Task :testing:benchmarks:preBuild UP-TO-DATE
2026-12-10T11:40:28.7534975Z > Task :testing:benchmarks:preDebugBuild UP-TO-DATE
2026-12-10T11:40:28.7535749Z > Task :testing:androidTest:generateDebugRFile
2026-12-10T11:40:28.7536503Z > Task :testing:benchmarks:mergeDebugJniLibFolders
2026-12-10T11:40:28.7537282Z > Task :testing:benchmarks:mergeDebugNativeLibs NO-SOURCE
2026-12-10T11:40:28.7538137Z > Task :testing:benchmarks:stripDebugDebugSymbols NO-SOURCE
2026-12-10T11:40:28.7539086Z > Task :testing:benchmarks:checkKotlinGradlePluginConfigurationErrors
2026-12-10T11:40:28.8495536Z > Task :testing:benchmarks:dataBindingMergeDependencyArtifactsDebug
2026-12-10T11:40:28.8496938Z > Task :testing:benchmarks:copyDebugJniLibsProjectAndLocalJars
2026-12-10T11:40:28.8577327Z > Task :testing:benchmarks:generateDebugResValues
2026-12-10T11:40:28.8595418Z > Task :testing:benchmarks:generateDebugResources
2026-12-10T11:40:28.8665215Z > Task :testing:benchmarks:packageDebugResources
2026-12-10T11:40:28.9475640Z > Task :testing:benchmarks:dataBindingGenBaseClassesDebug
2026-12-10T11:40:28.9535321Z > Task :testing:benchmarks:generateDebugBuildConfig
2026-12-10T11:40:28.9565018Z > Task :testing:benchmarks:parseDebugLocalResources
2026-12-10T11:40:28.9625471Z > Task :testing:benchmarks:extractDeepLinksForAarDebug
2026-12-10T11:40:28.9675048Z > Task :testing:benchmarks:generateDebugRFile
2026-12-10T11:40:28.9725133Z > Task :testing:benchmarks:javaPreCompileDebug
2026-12-10T11:40:28.9726281Z > Task :testing:benchmarks:compileDebugKotlin NO-SOURCE
2026-12-10T11:40:28.9751004Z > Task :testing:benchmarks:extractDebugAnnotations
2026-12-10T11:40:29.2493154Z > Task :testing:benchmarks:compileDebugJavaWithJavac
2026-12-10T11:40:29.2545663Z > Task :testing:benchmarks:mergeDebugGeneratedProguardFiles
2026-12-10T11:40:29.4475736Z > Task :testing:benchmarks:mergeDebugConsumerProguardFiles
2026-12-10T11:40:29.4525336Z > Task :testing:commonTest:compileKotlin
2026-12-10T11:40:29.4534891Z > Task :testing:benchmarks:mergeDebugShaders
2026-12-10T11:40:29.4625178Z > Task :testing:commonTest:compileJava NO-SOURCE
2026-12-10T11:40:29.4684998Z > Task :testing:commonTest:classes UP-TO-DATE
2026-12-10T11:40:29.4685679Z > Task :testing:commonTest:jar
2026-12-10T11:40:29.4725171Z > Task :testing:benchmarks:compileDebugShaders NO-SOURCE
2026-12-10T11:40:29.4744944Z > Task :testing:benchmarks:generateDebugAssets UP-TO-DATE
2026-12-10T11:40:29.4776435Z > Task :testing:benchmarks:packageDebugAssets
2026-12-10T11:40:30.4458559Z 
2026-12-10T11:40:30.4496671Z > Task :xml:aaptcompiler:compileDebugKotlin
2026-12-10T11:40:30.4555971Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/Pseudolocalizer.kt:112:17 Variable 'space' initializer is redundant
2026-12-10T11:40:30.4616390Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/ResourceTable.kt:602:27 Parameter 'name' is never used
2026-12-10T11:40:30.4632615Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:396:29 'getDimensionValueDeprecated(): Float' is deprecated. Deprecated in Java
2026-12-10T11:40:30.4706113Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:401:29 'getFractionValueDeprecated(): Float' is deprecated. Deprecated in Java
2026-12-10T11:40:30.4733221Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:610:3 Parameter 'valuePool' is never used
2026-12-10T11:40:30.4795914Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:611:3 Parameter 'config' is never used
2026-12-10T11:40:30.4825771Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:612:3 Parameter 'sourcePool' is never used
2026-12-10T11:40:30.4885873Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoDeserialize.kt:613:3 Parameter 'logger' is never used
2026-12-10T11:40:30.4915923Z w: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/xml/aaptcompiler/src/main/java/com/android/aaptcompiler/proto/ProtoSerialize.kt:208:3 Parameter 'logger' is never used
2026-12-10T11:40:31.0475359Z 
2026-12-10T11:40:31.0529375Z > Task :xml:aaptcompiler:compileDebugJavaWithJavac
2026-12-10T11:40:31.0579216Z > Task :xml:aaptcompiler:processDebugJavaRes
2026-12-10T11:40:31.0645155Z > Task :testing:benchmarks:prepareDebugArtProfile
2026-12-10T11:40:31.0735233Z > Task :xml:aaptcompiler:bundleLibCompileToJarDebug
2026-12-10T11:40:31.0795228Z > Task :testing:benchmarks:prepareLintJarForPublish
2026-12-10T11:40:31.0834998Z > Task :xml:aaptcompiler:bundleLibRuntimeToJarDebug
2026-12-10T11:40:31.3465684Z > Task :testing:benchmarks:processDebugManifest
2026-12-10T11:40:31.3565321Z > Task :testing:benchmarks:extractProguardFiles
2026-12-10T11:40:31.3595235Z > Task :testing:benchmarks:generateDebugLibraryProguardRules
2026-12-10T11:40:31.3699870Z > Task :testing:benchmarks:processDebugJavaRes NO-SOURCE
2026-12-10T11:40:31.3755091Z > Task :testing:benchmarks:mergeDebugJavaResource
2026-12-10T11:40:31.8466502Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:20:30 Unresolved reference: db
2026-12-10T11:40:31.8467838Z 
2026-12-10T11:40:31.8506190Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:22:11 Unresolved reference: realm
2026-12-10T11:40:31.8507901Z > Task :testing:androidTest:compileDebugKotlin
2026-12-10T11:40:31.8552597Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:23:11 Unresolved reference: realm
2026-12-10T11:40:31.8575847Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:24:11 Unresolved reference: realm
2026-12-10T11:40:31.8669340Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:38:80 Unresolved reference: Realm
2026-12-10T11:40:31.8692058Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:39:31 Unresolved reference: IRealmProvider
2026-12-10T11:40:31.8718579Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:40:17 Unresolved reference: IRealmProvider
2026-12-10T11:40:31.8754687Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:42:9 Unresolved reference: modules
2026-12-10T11:40:31.8800070Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:56:5 Unresolved reference: Realm
2026-12-10T11:40:31.8856480Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:57:5 Unresolved reference: RealmLog
2026-12-10T11:40:31.8897697Z e: file:///home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/testing/androidTest/src/main/java/com/itsaky/androidide/testing/android/rules/RealmDBTestRule.kt:57:23 Unresolved reference: LogLevel
2026-12-10T11:40:31.9482634Z 
2026-12-10T11:40:31.9564813Z > Task :testing:androidTest:compileDebugKotlin FAILED
2026-12-10T11:40:33.6458176Z > Task :xml:utils:kaptGenerateStubsDebugKotlin
2026-12-10T11:40:34.6458880Z > Task :testing:benchmarks:minifyDebugWithR8
2026-12-10T11:40:34.7463118Z gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run_5-1796902571948.json
2026-12-10T11:40:34.8457341Z 
2026-12-10T11:40:34.8466195Z FAILURE: Build failed with an exception.
2026-12-10T11:40:34.8467192Z 
2026-12-10T11:40:34.8467594Z * What went wrong:
2026-12-10T11:40:34.8468502Z Execution failed for task ':testing:androidTest:compileDebugKotlin'.
2026-12-10T11:40:34.8470295Z > A failure occurred while executing org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction
2026-12-10T11:40:34.8471800Z    > Compilation error. See log for more details
2026-12-10T11:40:34.8472365Z 
2026-12-10T11:40:34.8472684Z * Try:
2026-12-10T11:40:34.8473438Z > Run with --info or --debug option to get more log output.
2026-12-10T11:40:34.8474484Z > Run with --scan to get full insights.
2026-12-10T11:40:34.8475389Z > Get more help at https://help.gradle.org.
2026-12-10T11:40:34.8475972Z 
2026-12-10T11:40:34.8476328Z * Exception is:
2026-12-10T11:40:34.8477455Z org.gradle.api.tasks.TaskExecutionException: Execution failed for task ':testing:androidTest:compileDebugKotlin'.
2026-12-10T11:40:34.8479419Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.lambda$executeIfValid$1(ExecuteActionsTaskExecuter.java:130)
2026-12-10T11:40:34.8480535Z 
2026-12-10T11:40:34.8481121Z 	at org.gradle.internal.Try$Failure.ifSuccessfulOrElse(Try.java:282)
2026-12-10T11:40:34.8482727Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:128)
2026-12-10T11:40:34.8485105Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:40:34.8489090Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:40:34.8491275Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:40:34.8493405Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:40:34.8495615Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:40:34.8497423Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:40:34.8499257Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:40:34.8501059Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:40:34.8502940Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:40:34.8505060Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:40:34.8510912Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:40:34.8512883Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:40:34.8514804Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8516460Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:40:34.8518132Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8519766Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:40:34.8521376Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:40:34.8522870Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:40:34.8524836Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:40:34.8526830Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:40:34.8528651Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:40:34.8530238Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:40:34.8531788Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:40:34.8533314Z Deprecated Gradle features were used in this build, making it incompatible with Gradle 9.0.
2026-12-10T11:40:34.8533936Z 
2026-12-10T11:40:34.8535165Z You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.
2026-12-10T11:40:34.8536012Z 
2026-12-10T11:40:34.8536804Z For more on this, please refer to https://docs.gradle.org/8.8/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.
2026-12-10T11:40:34.8537917Z 1144 actionable tasks: 1144 executed
2026-12-10T11:40:34.8539157Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:40:34.8540695Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:40:34.8541939Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:40:34.8543205Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:40:34.8544658Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:40:34.8546640Z Caused by: org.gradle.workers.internal.DefaultWorkerExecutor$WorkExecutionException: A failure occurred while executing org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction
2026-12-10T11:40:34.8548791Z 	at org.gradle.workers.internal.DefaultWorkerExecutor$WorkItemExecution.waitForCompletion(DefaultWorkerExecutor.java:287)
2026-12-10T11:40:34.8550355Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.lambda$waitForItemsAndGatherFailures$2(DefaultAsyncWorkTracker.java:130)
2026-12-10T11:40:34.8551770Z 	at org.gradle.internal.Factories$1.create(Factories.java:31)
2026-12-10T11:40:34.8552844Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withoutLocks(DefaultWorkerLeaseService.java:336)
2026-12-10T11:40:34.8554179Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withoutLocks(DefaultWorkerLeaseService.java:319)
2026-12-10T11:40:34.8557274Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withoutLock(DefaultWorkerLeaseService.java:324)
2026-12-10T11:40:34.8558758Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForItemsAndGatherFailures(DefaultAsyncWorkTracker.java:126)
2026-12-10T11:40:34.8560332Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForItemsAndGatherFailures(DefaultAsyncWorkTracker.java:92)
2026-12-10T11:40:34.8561716Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForAll(DefaultAsyncWorkTracker.java:78)
2026-12-10T11:40:34.8563008Z 	at org.gradle.internal.work.DefaultAsyncWorkTracker.waitForCompletion(DefaultAsyncWorkTracker.java:66)
2026-12-10T11:40:34.8564487Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$3.run(TaskExecution.java:252)
2026-12-10T11:40:34.8565763Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:29)
2026-12-10T11:40:34.8567191Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$1.execute(DefaultBuildOperationRunner.java:26)
2026-12-10T11:40:34.8568192Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:40:34.8569081Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8569961Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:40:34.8570845Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8571719Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.run(DefaultBuildOperationRunner.java:47)
2026-12-10T11:40:34.8572532Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeAction(TaskExecution.java:229)
2026-12-10T11:40:34.8573320Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeActions(TaskExecution.java:212)
2026-12-10T11:40:34.8574195Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.executeWithPreviousOutputFiles(TaskExecution.java:195)
2026-12-10T11:40:34.8575741Z 	at org.gradle.api.internal.tasks.execution.TaskExecution.execute(TaskExecution.java:162)
2026-12-10T11:40:34.8576904Z 	at org.gradle.internal.execution.steps.ExecuteStep.executeInternal(ExecuteStep.java:105)
2026-12-10T11:40:34.8578090Z 	at org.gradle.internal.execution.steps.ExecuteStep.access$000(ExecuteStep.java:44)
2026-12-10T11:40:34.8579263Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:59)
2026-12-10T11:40:34.8580361Z 	at org.gradle.internal.execution.steps.ExecuteStep$1.call(ExecuteStep.java:56)
2026-12-10T11:40:34.8581972Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:40:34.8583990Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:40:34.8591077Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:40:34.8592874Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8594623Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:40:34.8596333Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8597914Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:40:34.8599460Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:56)
2026-12-10T11:40:34.8600595Z 	at org.gradle.internal.execution.steps.ExecuteStep.execute(ExecuteStep.java:44)
2026-12-10T11:40:34.8602056Z 	at org.gradle.internal.execution.steps.CancelExecutionStep.execute(CancelExecutionStep.java:41)
2026-12-10T11:40:34.8604237Z 	at org.gradle.internal.execution.steps.TimeoutStep.executeWithoutTimeout(TimeoutStep.java:74)
2026-12-10T11:40:34.8605849Z 	at org.gradle.internal.execution.steps.TimeoutStep.execute(TimeoutStep.java:55)
2026-12-10T11:40:34.8607542Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:50)
2026-12-10T11:40:34.8609238Z 	at org.gradle.internal.execution.steps.PreCreateOutputParentsStep.execute(PreCreateOutputParentsStep.java:28)
2026-12-10T11:40:34.8610670Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:67)
2026-12-10T11:40:34.8612101Z 	at org.gradle.internal.execution.steps.RemovePreviousOutputsStep.execute(RemovePreviousOutputsStep.java:37)
2026-12-10T11:40:34.8613553Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:61)
2026-12-10T11:40:34.8615223Z 	at org.gradle.internal.execution.steps.BroadcastChangingOutputsStep.execute(BroadcastChangingOutputsStep.java:26)
2026-12-10T11:40:34.8616833Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:67)
2026-12-10T11:40:34.8618466Z 	at org.gradle.internal.execution.steps.CaptureOutputsAfterExecutionStep.execute(CaptureOutputsAfterExecutionStep.java:45)
2026-12-10T11:40:34.8619964Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:40)
2026-12-10T11:40:34.8621314Z 	at org.gradle.internal.execution.steps.ResolveInputChangesStep.execute(ResolveInputChangesStep.java:29)
2026-12-10T11:40:34.8622670Z 	at org.gradle.internal.execution.steps.BuildCacheStep.executeWithoutCache(BuildCacheStep.java:189)
2026-12-10T11:40:34.8624001Z 	at org.gradle.internal.execution.steps.BuildCacheStep.lambda$execute$1(BuildCacheStep.java:75)
2026-12-10T11:40:34.8625220Z 	at org.gradle.internal.Either$Right.fold(Either.java:175)
2026-12-10T11:40:34.8626106Z 	at org.gradle.internal.execution.caching.CachingState.fold(CachingState.java:62)
2026-12-10T11:40:34.8627172Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:73)
2026-12-10T11:40:34.8628260Z 	at org.gradle.internal.execution.steps.BuildCacheStep.execute(BuildCacheStep.java:48)
2026-12-10T11:40:34.8629495Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:46)
2026-12-10T11:40:34.8630852Z 	at org.gradle.internal.execution.steps.StoreExecutionStateStep.execute(StoreExecutionStateStep.java:35)
2026-12-10T11:40:34.8632174Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.executeBecause(SkipUpToDateStep.java:76)
2026-12-10T11:40:34.8633453Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.lambda$execute$2(SkipUpToDateStep.java:54)
2026-12-10T11:40:34.8635100Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:54)
2026-12-10T11:40:34.8636443Z 	at org.gradle.internal.execution.steps.SkipUpToDateStep.execute(SkipUpToDateStep.java:36)
2026-12-10T11:40:34.8637964Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:37)
2026-12-10T11:40:34.8639799Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsFinishedStep.execute(MarkSnapshottingInputsFinishedStep.java:27)
2026-12-10T11:40:34.8641629Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:49)
2026-12-10T11:40:34.8643326Z 	at org.gradle.internal.execution.steps.ResolveIncrementalCachingStateStep.executeDelegate(ResolveIncrementalCachingStateStep.java:27)
2026-12-10T11:40:34.8645602Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:71)
2026-12-10T11:40:34.8647245Z 	at org.gradle.internal.execution.steps.AbstractResolveCachingStateStep.execute(AbstractResolveCachingStateStep.java:39)
2026-12-10T11:40:34.8648818Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:65)
2026-12-10T11:40:34.8650024Z 	at org.gradle.internal.execution.steps.ResolveChangesStep.execute(ResolveChangesStep.java:36)
2026-12-10T11:40:34.8651162Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:106)
2026-12-10T11:40:34.8652208Z 	at org.gradle.internal.execution.steps.ValidateStep.execute(ValidateStep.java:55)
2026-12-10T11:40:34.8653683Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:64)
2026-12-10T11:40:34.8656021Z 	at org.gradle.internal.execution.steps.AbstractCaptureStateBeforeExecutionStep.execute(AbstractCaptureStateBeforeExecutionStep.java:43)
2026-12-10T11:40:34.8657866Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.executeWithNonEmptySources(AbstractSkipEmptyWorkStep.java:125)
2026-12-10T11:40:34.8659482Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:61)
2026-12-10T11:40:34.8660926Z 	at org.gradle.internal.execution.steps.AbstractSkipEmptyWorkStep.execute(AbstractSkipEmptyWorkStep.java:36)
2026-12-10T11:40:34.8662542Z 	at org.gradle.internal.execution.steps.legacy.MarkSnapshottingInputsStartedStep.execute(MarkSnapshottingInputsStartedStep.java:38)
2026-12-10T11:40:34.8664238Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:36)
2026-12-10T11:40:34.8666316Z 	at org.gradle.internal.execution.steps.LoadPreviousExecutionStateStep.execute(LoadPreviousExecutionStateStep.java:23)
2026-12-10T11:40:34.8667825Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:75)
2026-12-10T11:40:34.8669193Z 	at org.gradle.internal.execution.steps.HandleStaleOutputsStep.execute(HandleStaleOutputsStep.java:41)
2026-12-10T11:40:34.8670663Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.lambda$execute$0(AssignMutableWorkspaceStep.java:35)
2026-12-10T11:40:34.8672064Z 	at org.gradle.api.internal.tasks.execution.TaskExecution$4.withWorkspace(TaskExecution.java:289)
2026-12-10T11:40:34.8673399Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:31)
2026-12-10T11:40:34.8675181Z 	at org.gradle.internal.execution.steps.AssignMutableWorkspaceStep.execute(AssignMutableWorkspaceStep.java:22)
2026-12-10T11:40:34.8676558Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:40)
2026-12-10T11:40:34.8677780Z 	at org.gradle.internal.execution.steps.ChoosePipelineStep.execute(ChoosePipelineStep.java:23)
2026-12-10T11:40:34.8679341Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.lambda$execute$2(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:40:34.8681181Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:67)
2026-12-10T11:40:34.8682960Z 	at org.gradle.internal.execution.steps.ExecuteWorkBuildOperationFiringStep.execute(ExecuteWorkBuildOperationFiringStep.java:39)
2026-12-10T11:40:34.8684641Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:46)
2026-12-10T11:40:34.8686369Z 	at org.gradle.internal.execution.steps.IdentityCacheStep.execute(IdentityCacheStep.java:34)
2026-12-10T11:40:34.8687509Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:48)
2026-12-10T11:40:34.8688580Z 	at org.gradle.internal.execution.steps.IdentifyStep.execute(IdentifyStep.java:35)
2026-12-10T11:40:34.8689763Z 	at org.gradle.internal.execution.impl.DefaultExecutionEngine$1.execute(DefaultExecutionEngine.java:61)
2026-12-10T11:40:34.8691449Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.executeIfValid(ExecuteActionsTaskExecuter.java:127)
2026-12-10T11:40:34.8693065Z 	at org.gradle.api.internal.tasks.execution.ExecuteActionsTaskExecuter.execute(ExecuteActionsTaskExecuter.java:116)
2026-12-10T11:40:34.8695194Z 	at org.gradle.api.internal.tasks.execution.FinalizePropertiesTaskExecuter.execute(FinalizePropertiesTaskExecuter.java:46)
2026-12-10T11:40:34.8696897Z 	at org.gradle.api.internal.tasks.execution.ResolveTaskExecutionModeExecuter.execute(ResolveTaskExecutionModeExecuter.java:51)
2026-12-10T11:40:34.8698567Z 	at org.gradle.api.internal.tasks.execution.SkipTaskWithNoActionsExecuter.execute(SkipTaskWithNoActionsExecuter.java:57)
2026-12-10T11:40:34.8700066Z 	at org.gradle.api.internal.tasks.execution.SkipOnlyIfTaskExecuter.execute(SkipOnlyIfTaskExecuter.java:74)
2026-12-10T11:40:34.8701534Z 	at org.gradle.api.internal.tasks.execution.CatchExceptionTaskExecuter.execute(CatchExceptionTaskExecuter.java:36)
2026-12-10T11:40:34.8703040Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.executeTask(EventFiringTaskExecuter.java:77)
2026-12-10T11:40:34.8704657Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:55)
2026-12-10T11:40:34.8706778Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter$1.call(EventFiringTaskExecuter.java:52)
2026-12-10T11:40:34.8708411Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:40:34.8710215Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:40:34.8711838Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:40:34.8713255Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8714924Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:40:34.8716606Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8718048Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:40:34.8719462Z 	at org.gradle.api.internal.tasks.execution.EventFiringTaskExecuter.execute(EventFiringTaskExecuter.java:52)
2026-12-10T11:40:34.8720750Z 	at org.gradle.execution.plan.LocalTaskNodeExecutor.execute(LocalTaskNodeExecutor.java:42)
2026-12-10T11:40:34.8722182Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:331)
2026-12-10T11:40:34.8723787Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$InvokeNodeExecutorsAction.execute(DefaultTaskExecutionGraph.java:318)
2026-12-10T11:40:34.8726122Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.lambda$execute$0(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:40:34.8727779Z 	at org.gradle.internal.operations.CurrentBuildOperationRef.with(CurrentBuildOperationRef.java:80)
2026-12-10T11:40:34.8729370Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:314)
2026-12-10T11:40:34.8731261Z 	at org.gradle.execution.taskgraph.DefaultTaskExecutionGraph$BuildOperationAwareExecutionAction.execute(DefaultTaskExecutionGraph.java:303)
2026-12-10T11:40:34.8732841Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.execute(DefaultPlanExecutor.java:463)
2026-12-10T11:40:34.8734223Z 	at org.gradle.execution.plan.DefaultPlanExecutor$ExecutorWorker.run(DefaultPlanExecutor.java:380)
2026-12-10T11:40:34.8736051Z 	at org.gradle.internal.concurrent.ExecutorPolicy$CatchAndRecordFailures.onExecute(ExecutorPolicy.java:64)
2026-12-10T11:40:34.8737570Z 	at org.gradle.internal.concurrent.AbstractManagedExecutor$1.run(AbstractManagedExecutor.java:47)
2026-12-10T11:40:34.8739092Z Caused by: org.jetbrains.kotlin.gradle.tasks.CompilationErrorException: Compilation error. See log for more details
2026-12-10T11:40:34.8740687Z 	at org.jetbrains.kotlin.gradle.tasks.TasksUtilsKt.throwExceptionIfCompilationFailed(tasksUtils.kt:20)
2026-12-10T11:40:34.8742051Z 	at org.jetbrains.kotlin.compilerRunner.GradleKotlinCompilerWork.run(GradleKotlinCompilerWork.kt:141)
2026-12-10T11:40:34.8743745Z 	at org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction.execute(GradleCompilerRunnerWithWorkers.kt:73)
2026-12-10T11:40:34.8745640Z 	at org.gradle.workers.internal.DefaultWorkerServer.execute(DefaultWorkerServer.java:63)
2026-12-10T11:40:34.8746999Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1$1.create(NoIsolationWorkerFactory.java:66)
2026-12-10T11:40:34.8748462Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1$1.create(NoIsolationWorkerFactory.java:62)
2026-12-10T11:40:34.8749951Z 	at org.gradle.internal.classloader.ClassLoaderUtils.executeInClassloader(ClassLoaderUtils.java:100)
2026-12-10T11:40:34.8751516Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1.lambda$execute$0(NoIsolationWorkerFactory.java:62)
2026-12-10T11:40:34.8752865Z 	at org.gradle.workers.internal.AbstractWorker$1.call(AbstractWorker.java:44)
2026-12-10T11:40:34.8753947Z 	at org.gradle.workers.internal.AbstractWorker$1.call(AbstractWorker.java:41)
2026-12-10T11:40:34.8755871Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:209)
2026-12-10T11:40:34.8757929Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$CallableBuildOperationWorker.execute(DefaultBuildOperationRunner.java:204)
2026-12-10T11:40:34.8759771Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:66)
2026-12-10T11:40:34.8761381Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner$2.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8763041Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:166)
2026-12-10T11:40:34.8764911Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.execute(DefaultBuildOperationRunner.java:59)
2026-12-10T11:40:34.8766533Z 	at org.gradle.internal.operations.DefaultBuildOperationRunner.call(DefaultBuildOperationRunner.java:53)
2026-12-10T11:40:34.8768097Z 	at org.gradle.workers.internal.AbstractWorker.executeWrappedInBuildOperation(AbstractWorker.java:41)
2026-12-10T11:40:34.8769602Z 	at org.gradle.workers.internal.NoIsolationWorkerFactory$1.execute(NoIsolationWorkerFactory.java:59)
2026-12-10T11:40:34.8771094Z 	at org.gradle.workers.internal.DefaultWorkerExecutor.lambda$submitWork$0(DefaultWorkerExecutor.java:174)
2026-12-10T11:40:34.8772824Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.runExecution(DefaultConditionalExecutionQueue.java:187)
2026-12-10T11:40:34.8775128Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.access$700(DefaultConditionalExecutionQueue.java:120)
2026-12-10T11:40:34.8777003Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner$1.run(DefaultConditionalExecutionQueue.java:162)
2026-12-10T11:40:34.8778279Z 	at org.gradle.internal.Factories$1.create(Factories.java:31)
2026-12-10T11:40:34.8779391Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.withLocks(DefaultWorkerLeaseService.java:264)
2026-12-10T11:40:34.8780981Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:128)
2026-12-10T11:40:34.8782626Z 	at org.gradle.internal.work.DefaultWorkerLeaseService.runAsWorkerThread(DefaultWorkerLeaseService.java:133)
2026-12-10T11:40:34.8784930Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.runBatch(DefaultConditionalExecutionQueue.java:157)
2026-12-10T11:40:34.8786848Z 	at org.gradle.internal.work.DefaultConditionalExecutionQueue$ExecutionRunner.run(DefaultConditionalExecutionQueue.java:126)
2026-12-10T11:40:34.8788053Z 	... 2 more
2026-12-10T11:40:34.8788465Z 
2026-12-10T11:40:34.8788472Z 
2026-12-10T11:40:34.8788663Z BUILD FAILED in 4m 29s
2026-12-10T11:40:35.4093575Z ##[error]Process completed with exit code 1.
2026-12-10T11:40:35.4325036Z Post job cleanup.
2026-12-10T11:40:35.6832015Z In post-action step
2026-12-10T11:40:35.6847868Z ##[group]Stopping Gradle daemons
2026-12-10T11:40:35.6848976Z Stopping Gradle daemons for /home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8
2026-12-10T11:40:35.6867040Z [command]/home/runner/.gradle/wrapper/dists/gradle-8.8-bin/dl7vupf4psengwqhwktix4v1/gradle-8.8/bin/gradle --stop
2026-12-10T11:40:36.6886584Z Stopping Daemon(s)
2026-12-10T11:40:36.6895730Z 1 Daemon stopped
2026-12-10T11:40:36.7138892Z ##[endgroup]
2026-12-10T11:40:36.7143576Z Not performing cache-cleanup due to build failure
2026-12-10T11:40:36.7145121Z ##[group]Caching Gradle state
2026-12-10T11:40:37.1988711Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:40:38.7712786Z Sent 129654 of 129654 (100.0%), 1.4 MBs/sec
2026-12-10T11:40:38.7809777Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:40:38.9254119Z Saved cache entry with key gradle-instrumented-jars-v1-c69b5aacdfe6dce9f5260242cb49075f from /home/runner/.gradle/caches/jars-*/*/ in 1752ms
2026-12-10T11:40:38.9627662Z Sent 208054 of 208054 (100.0%), 2.6 MBs/sec
2026-12-10T11:40:39.0454038Z Saved cache entry with key gradle-groovy-dsl-v1-b4090abffbcd0c83f71e76cd8529770b from /home/runner/.gradle/caches/*/groovy-dsl/*/ in 339ms
2026-12-10T11:40:39.3938454Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:40:42.0889960Z Sent 0 of 456779004 (0.0%), 0.0 MBs/sec
2026-12-10T11:40:42.9620319Z Sent 456779004 of 456779004 (100.0%), 232.6 MBs/sec
2026-12-10T11:40:43.0030370Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:40:43.0957547Z Saved cache entry with key gradle-dependencies-v1-035b9804b1c54e4428734cb7648a47fa from /home/runner/.gradle/caches/modules-*/files-*/*/*/*/* in 5940ms
2026-12-10T11:40:47.1445606Z Sent 13352611 of 281788067 (4.7%), 12.7 MBs/sec
2026-12-10T11:40:47.3504787Z Sent 281788067 of 281788067 (100.0%), 221.2 MBs/sec
2026-12-10T11:40:47.4618553Z Saved cache entry with key gradle-transforms-v1-015e750ca5618f5a753feb71fac346ec from /home/runner/.gradle/caches/transforms-4/*/,/home/runner/.gradle/caches/*/transforms/*/ in 7054ms
2026-12-10T11:40:49.6795210Z [command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev --files-from manifest.txt --use-compress-program zstdmt
2026-12-10T11:40:50.3159520Z Sent 14555776 of 14555776 (100.0%), 45.8 MBs/sec
2026-12-10T11:40:50.4071201Z Saved cache entry with key gradle-home-v1|Linux-X64|android[2cece330b67d031220a359d715b65bb6]-ddd4a28e5f3f83ebd75404cecb39f4b4e5a58e86 from /home/runner/.gradle/caches,/home/runner/.gradle/notifications,/home/runner/.gradle/.setup-gradle in 743ms
2026-12-10T11:40:50.4073471Z ##[endgroup]
2026-12-10T11:40:50.4078726Z Generating Job Summary
2026-12-10T11:40:50.4093123Z Completed post-action step
2026-12-10T11:40:50.4405123Z Post job cleanup.
2026-12-10T11:40:50.5755083Z (node:3874) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
2026-12-10T11:40:50.5756736Z (Use `node --trace-deprecation ...` to show where the warning was created)
2026-12-10T11:40:50.5975333Z Post job cleanup.
2026-12-10T11:40:50.6918349Z [command]/usr/bin/git version
2026-12-10T11:40:50.6969822Z git version 2.56.1
2026-12-10T11:40:50.7016204Z Temporarily overriding HOME='/home/runner/work/_temp/e0e45ec1-d668-4622-a236-9e790aabc5be' before making global git config changes
2026-12-10T11:40:50.7017762Z Adding repository directory to the temporary git global config as a safe directory
2026-12-10T11:40:50.7022742Z [command]/usr/bin/git config --global --add safe.directory /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev
2026-12-10T11:40:50.7068953Z [command]/usr/bin/git config --local --name-only --get-regexp core\.sshCommand
2026-12-10T11:40:50.7108181Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'core\.sshCommand' && git config --local --unset-all 'core.sshCommand' || :"
2026-12-10T11:40:50.7418236Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:40:50.7514146Z [command]/usr/bin/git config --local --name-only --get-regexp http\.https\:\/\/github\.com\/\.extraheader
2026-12-10T11:40:50.7545174Z http.https://github.com/.extraheader
2026-12-10T11:40:50.7575081Z [command]/usr/bin/git config --local --unset-all http.https://github.com/.extraheader
2026-12-10T11:40:50.7625985Z [command]/usr/bin/git submodule foreach --recursive sh -c "git config --local --name-only --get-regexp 'http\.https\:\/\/github\.com\/\.extraheader' && git config --local --unset-all 'http.https://github.com/.extraheader' || :"
2026-12-10T11:40:50.7961916Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:40:50.8000076Z http.https://github.com/.extraheader
2026-12-10T11:40:50.8060388Z [command]/usr/bin/git config --local --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:40:50.8098541Z [command]/usr/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
2026-12-10T11:40:50.8405747Z Entering 'composite-builds/external/logback-android'
2026-12-10T11:40:50.8424671Z file:/home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config	remote.origin.url
2026-12-10T11:40:50.8497297Z [command]/usr/bin/git config --file /home/runner/work/AndroidIDE-Dev/AndroidIDE-Dev/.git/modules/composite-builds/external/logback-android/config --name-only --get-regexp ^includeIf\.gitdir:
2026-12-10T11:40:50.8725159Z Cleaning up orphan processes
2026-12-10T11:40:50.9078528Z ##[warning]Node.js 20 is deprecated. The following actions target Node.js 20 but are being forced to run on Node.js 24: actions/checkout@v4, actions/setup-java@v4, gradle/actions/setup-gradle@v4. For more information see: https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/
