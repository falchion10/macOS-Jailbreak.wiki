## Compiling [Ellekit](https://github.com/tealbathingsuit/ellekit)

Ellekit is the tweak injection platform we will be using for certain tweaks, such as AppSync.

Install Ellekit by compiling it from source. Type these commands to clone Ellekit's repo, make it for macOS:

```
git clone https://github.com/tealbathingsuit/ellekit
```

```
MAC=1 make
```

## Installing Ellekit

There should be a tar file in the packages folder inside the repo. Rename the file to `ellekit.tar` then run this command (you might get an error about timestamps, ignore it):

```
sudo tar -xvf ellekit.tar -C /
```

Resign the loader with `loader.xml`:

```
ldid -Sloader.xml /usr/local/bin/loader
```

Copy the loader to /Library/TweakInject/loader:

```
sudo cp -v /usr/local/bin/loader /Library/TweakInject/loader
```

Place the launch daemon named `com.evln.ellekit.startup.plist` to `/Library/LaunchDaemons`:

```
sudo cp -v com.evln.ellekit.startup.plist /Library/LaunchDaemons/com.evln.ellekit.startup.plist
```

Set the correct permissions:

```
sudo chmod 644 /Library/LaunchDaemons/com.evln.ellekit.startup.plist
```

```
sudo chown root:wheel /Library/LaunchDaemons/com.evln.ellekit.startup.plist
```

Make a CydiaSubstrate symlink for easy tweak injection:

```
sudo mkdir -p /Library/Frameworks/CydiaSubstrate.framework
```

```
sudo ln -s /Library/TweakInject/ellekit.dylib /Library/Frameworks/CydiaSubstrate.framework/CydiaSubstrate
```

```
reboot
```