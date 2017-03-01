Welcome to the TransactionManager wiki!

# trouble

## mvn clean install

```
[vagrant@localhost ~]$ docker-enter j8t8m3_broadleaf
root@bb59acf21c91:/# cd /work/angular2/TransactionManager
root@bb59acf21c91:/work/angular2/TransactionManager# pwd
/work/angular2/TransactionManager
```

```
[INFO] --- frontend-maven-plugin:1.0:npm (npm build) @ transactionManager ---
[INFO] Running 'npm run build' in /work/angular2/TransactionManager/angular
[INFO]
[INFO] > angular@0.0.0 build /work/angular2/TransactionManager/angular
[INFO] > ng build
[INFO]
[INFO] (node:229) fs: re-evaluating native module sources is not supported. If you are using the graceful-fs module, please update it to a more recent version.
[INFO] Could not start watchman; falling back to NodeWatcher for file system events.
[INFO] Visit http://ember-cli.com/user-guide/#watchman for more info.
[INFO] Build failed.
[INFO] The Broccoli Plugin: [Funnel] failed with:
[INFO] Error: ENOENT: no such file or directory, lstat 'typings'
[INFO]     at Error (native)
[INFO]     at Object.fs.lstatSync (fs.js:982:18)
[INFO]     at symlink (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/symlink-or-copy/index.js:60:26)
[INFO]     at symlinkOrCopySync (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/symlink-or-copy/index.js:55:5)
[INFO]     at /work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/broccoli-plugin/read_compat.js:58:9
[INFO]     at lib$rsvp$$internal$$tryCatch (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1036:16)
[INFO]     at lib$rsvp$$internal$$invokeCallback (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1048:17)
[INFO]     at lib$rsvp$$internal$$publish (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1019:11)
[INFO]     at lib$rsvp$asap$$flush (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1198:9)
[INFO]     at _combinedTickCallback (internal/process/next_tick.js:67:7)
[INFO]     at process._tickCallback (internal/process/next_tick.js:98:9)
[INFO]
[INFO] The broccoli plugin was instantiated at:
[INFO]     at Funnel.Plugin (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/broccoli-plugin/index.js:10:31)
[INFO]     at new Funnel (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/broccoli-funnel/index.js:44:10)
[INFO]     at Angular2App._buildInputTree (/work/angular2/TransactionManager/angular/node_modules/angular-cli/lib/broccoli/angular2-app.js:93:7)
[INFO]     at new Angular2App (/work/angular2/TransactionManager/angular/node_modules/angular-cli/lib/broccoli/angular2-app.js:51:41)
[INFO]     at module.exports (/work/angular2/TransactionManager/angular/angular-cli-build.js:10:10)
[INFO]     at Class.setupBroccoliBuilder (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/models/builder.js:55:19)
[INFO]     at Class.init (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/models/builder.js:89:10)
[INFO]     at new Class (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/core-object/core-object.js:18:12)
[INFO]     at Class.run (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/tasks/build.js:15:19)
[INFO]     at /work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/angular-cli/lib/commands/build.js:32:24
[INFO]     at lib$rsvp$$internal$$tryCatch (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1036:16)
[INFO]     at lib$rsvp$$internal$$invokeCallback (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1048:17)
[INFO]     at /work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:331:11
[INFO]     at lib$rsvp$asap$$flush (/work/angular2/TransactionManager/angular/node_modules/angular-cli/node_modules/rsvp/dist/rsvp.js:1198:9)
[INFO]     at _combinedTickCallback (internal/process/next_tick.js:67:7)
[INFO]     at process._tickCallback (internal/process/next_tick.js:98:9)
[INFO]
[INFO]
[ERROR]
[ERROR] npm ERR! Linux 3.10.0-327.10.1.el7.x86_64
[ERROR] npm ERR! argv "/work/angular2/TransactionManager/temp/node/node" "/work/angular2/TransactionManager/temp/node/node_modules/npm/bin/npm-cli.js" "run" "build"
[ERROR] npm ERR! node v6.9.2
[ERROR] npm ERR! npm  v3.10.9
[ERROR] npm ERR! code ELIFECYCLE
[ERROR] npm ERR! angular@0.0.0 build: `ng build`
[ERROR] npm ERR! Exit status 1
[ERROR] npm ERR!
[ERROR] npm ERR! Failed at the angular@0.0.0 build script 'ng build'.
[ERROR] npm ERR! Make sure you have the latest version of node.js and npm installed.
[ERROR] npm ERR! If you do, this is most likely a problem with the angular package,
[ERROR] npm ERR! not with npm itself.
[ERROR] npm ERR! Tell the author that this fails on your system:
[ERROR] npm ERR!     ng build
[ERROR] npm ERR! You can get information on how to open an issue for this project with:
[ERROR] npm ERR!     npm bugs angular
[ERROR] npm ERR! Or if that isn't available, you can get their info via:
[ERROR] npm ERR!     npm owner ls angular
[ERROR] npm ERR! There is likely additional logging output above.
[ERROR]
[ERROR] npm ERR! Please include the following file with any support request:
[ERROR] npm ERR!     /work/angular2/TransactionManager/angular/npm-debug.log

```