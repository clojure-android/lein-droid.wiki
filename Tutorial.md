# Tutorial #

## Installation ##

Currently **lein-droid** works only with Leiningen 2.0. To install **lein-droid** as a plugin open your `~/.lein/profiles.clj` file and insert the following line into the plugins section:

    [lein-droid "0.0.5"]

Now, the first time you try to use the `droid` task Leiningen will automatically download the plugin from Clojars.

## Setting the path to Android SDK ##

You can specify the path to the SDK either globally in the `profiles.clj` file or on the per-project basis (in the `project.clj`). For the first option put this line into the `:user` profile:

    :android {:sdk-path "/home/unlogic/Software/android-sdk-linux_x86"}

For the latter variant put the same line into the project's root.

## Creating a new project ##

To create a new Android project execute the following command:

`lein droid new <project-name> <package-name> [optional-args]`

Project name is the name of the Clojure project to be created. By default it also acts as an Android application name but you can specify a custom application name in the optional args.

Package name is the name of the package which your application will belong to.

Optional args are specified in a key-value fashion. Available optional args:

* activity

* target-sdk

* app-name

For example:

    lein droid new clojuroid org.stuff.clojuroid :activity MyActivity :target-sdk 11 :app-name ClojureMeetsAndroid

## Exploring project.clj##

When a new project is created, `project.clj` is created automatically almost ready to be used. The only thing you have to change is to specify the path to your private keystore and key alias under the `:release` profile. It is needed to sign your release version of the application. When signing you will be prompted a store password and a key password.

For the development the debug keystore is used. It is usually located in the `~/.android/debug.keystore` and the key alias is `androiddebugkey`. Though you can change this variables by editing the `:dev` profile in the `project.clj`. For example:

    :dev { ...
           :android { ...
                      :keystore-path "path/to/debug/keystore"
                      :key-alias "customkeyalias"
                      ...

You can also notice that the `:dev` profile contains nREPL dependency. It is so because the REPL is only accessible while you develop the application, and doesn't go into the release to avoid the overhead.

## Compilation/building #

In order to compile/build your project execute the following:

    lein droid build

This creates R.java file from the resources, compiles the Java files (if available), and all the Clojure files including all dependencies. This takes some time (but only for the first time), and it is specific for the development build - the release version will include only those compiled files that are used.

After the compilation a DEX file is created. This is the most time-consuming operation in the whole process, it fully loads CPU and may last up to 2 minutes. The good thing is that you won't have to do it often since you'll have a REPL available.

**NOTE:** You can run two commands separately by executing `lein droid code-gen`, `lein droid compile` and `lein droid create-dex`.

## Packaging ##

To create an APK file of your application run this command:

    lein droid apk

It will crunch the resource, package them, create an APK file, sign it (with the debug or a real key - depends on the profile you use) and zipaligns it. The result file will be called **ApplicatioName-debug.apk** (for the debug build) or **ApplicationName.apk** (for the release build).

## Releasing ##

In order to make a release version of your application execute the following command:

    lein droid release

Debug versions are automatically signed with debug.keystore which has a standard password and parameters. For the release version you need to obtain/create the personalized keystore.
You can read a detailed information on what is a keystore and why do need signing your applications [here](http://developer.android.com/guide/publishing/app-signing.html).

To create a personal keystore execute this:

    keytool -genkey -keystore "/path/to/keystore/file" -alias "the_alias_for_you_key" -validity 36500

The last parameter _validity_ specifies in days for how long should the key be valid. In the example we set it to be 100 years.
After you execute the command you will be asked a few more questions, and after the keystore will be generated.

## Installing/running ##

To install the newly created application to the device run:

    lein droid install

After that, to run your application execute this (of course, you can run it from the device):

    lein droid run

The application will start and run the REPL server by default. To connect to it run the following command:

    lein droid forward-port, droid repl

The first command binds the port on the device to the port on the computer (by default they are both 9999). You only have to run this command once per development session (while **adb** daemon is running).

The second command connects to the nREPL server using REPLy client. If all goes well you'll see a REPL prompt. Then execute:

    (in-ns 'your_application_namespace)

Or switch to any other namespace with (ns ...) command. That's all, now you are able to execute Clojure code in a REPL on the Android device!

### Choosing the device

By default if you have only one device/emulator currently attached to your computer, the tasks `install`, `run` and `forward-port` will run against it. If there are multiple devices attached you will be prompted to choose the correct device from the list.

You can save some time (that is spent by lein-droid for running `adb devices`) by providing the special flags to the task. For example if there is only one actual device connected you can call the tasks in this way: `lein droid install -d` or for the only emulator: `lein droid install -e`. You can even directly specify the device in the command by its serial number:

    lein droid run -s I29751849af4

**NOTE:** subtasks don't share any information between them, so if you have two devices and you run `lein droid install, droid run, droid forward-port` you will be prompted to choose the device **three times**. To avoid this you can either specify the flag for each subtask or use the `lein droid deploy` meta-task which executes all above-mentioned tasks and asks for device only once.

## Troubleshooting ##

If something strange goes on, try to execute the command with the DEBUG variable set to 1 (I guess it is *NIX-only. For Windows you need to find out how to set the shell-local variables). For example:

    DEBUG=1 lein droid apk

This will provide the additional information and will show the exact shell commands that are spawned by the plugin.