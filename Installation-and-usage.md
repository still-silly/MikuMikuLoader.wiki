# MikuMikuLoader Usage
*Only Android with EN region is currently tested/supported. It's possible other platforms work, but they are untested.*
## Installation

You will need [Rust](https://www.rust-lang.org/tools/install) >= 1.74 and [Python](https://www.python.org/) >= 3.9 installed.  

Once installed, clone the repo, create an new Python virtual environment, and install UnityPy:
```bash
git clone https://github.com/timothyhay256/MikuMikuLoader.git
cd MikuMikuLoader
python3 -m venv ./
source bin/activate
pip install UnityPy
```

You should now be able to build and install with
```bash
cargo install --path .
```

## Usage

### First startup
For the first startup, you will need to generate the server and client certificates before the actual web server starts up. First, launch MikuMikuLoader with `MikuMikuLoader` and wait until it downloads all the requiured assets. Once it has finished, an browser window should have opened with the UI. If not, open any browser, and go to http://127.0.0.1:3939 to view the UI. 

### Generate certificates

> [!CAUTION]
> Never install an CA that you didn't generate yourself. Never share any .pem files that are generated.

Go to the section labeled "Generate Certificates", change any parameters if you wish (but note that doing so may require an custom configuration), and click both "Generate CA Certificate" and then "Generate Server Certificates". Once both have completed, restart the program.

### Install certificate authority and redirect Project Sekai traffic

Copy your generated `ca_cert.pem` to your target device, and install it as an user CA. The default lifetime is 10 years, so you shouldn't need to redo this until then (as you will of course be using this software in 10 years)

Once it is installed, you will need an way to redirect DNS queries pointing at Project Sekai's AssetBundle servers to the device running MikuMikuLoader. MikuMikuLoader by default attempts to start an DNS server that will redirect needed queries and forward others, but this won't always work. (And is broken/buggy at the moment)

Alternatively, you can just use [personalDNSfilter](https://github.com/IngoZenz/personaldnsfilter), with the following inside of the "Configure additional hosts" section of the advanced settings, replacing `your-device-ip` with the device running MikuMikuLoaders local ip address:

```
>assetbundle.sekai-en.com your-device-ip
>assetbundle-info.sekai-en.com your-device-ip
```

### Force Project Sekai to respect our totally real CA

By default (atleast on Android), Project Sekai uses SSL-pinning, which means it won't trust the CA you generated. To bypass this, you can either root your device and use something like [Cert Fixer](https://github.com/pwnlogs/cert-fixer) to install it as a system CA, or you can patch the APK with [android-ssl-pinning-bypass](https://github.com/timothyhay256/android-ssl-pinning-bypass-decompressed-aligned) (my fork linked with slight modifications to make it work properly) and install the newly patched APK. If you already have any copy of Project Sekai, you can also try using something like [APK-Renamer](https://github.com/dvaoru/ApkRenamer) to change the name and identifier, so you can have both copies installed.

You now should have successfully prepared an MITM attack on Project Sekai, and you can use MikuMikuLoader!

### Create custom story

To create an custom story, go to the "Add Custom Story" section. 

From here, you can add scenes, import and export custom stories, and set custom banner/background/logos.  

To create an scene, go to [SEKAI-Stories](https://sekai-stories.pages.dev/) and customize it to your liking.  
Note that you will need to keep the nametag as the characters name unmodified, e.g. Mizuki should be "Mizuki" or "mizuki". Additionally, custom backgrounds will not work, and multiple characters within the same scene may have issues and is overall untested. You should also remember to change the pose for each scene, or the same pose will be 
re-applied, which has an jerky effect. These are all issues that will (probably) be fixed.  

Once you have an scene, click the import/export symbol (`{}`) in the bottom left, and copy the JSON. Take the copied JSON, and paste it into an new scene in MikuMikuLoader.  

Do this for each scene that you desire to add.  

Once you have finished this, you can optionally select images to replace the default banner and background images. 

Finally, press "Generate and export mod from scenes", and MikuMikuLoader should generate 4 files:  
 - `StoryName.toml`: Contains a toml representation of the story
 - `StoryName.ab`: Contains an `scenario` assetbundle with the custom story
 - `StoryName-screenImage.ab`: Contains the banner and background images
 - `StoryName-logo.ab`: Contains the logo

Additionally, all necessary configuration files should now be modified to now inject your story.

### View Custom Story

With your target device having the CA installed, and configured to point at MikuMikuLoader via DNS or personalDNSfilter, you should be able to simply launch Project Sekai and have your stories injected! On the first launch, the game should ask to download an small amount of needed files, which are the 3 assetbundles generated beforehand.  

Now, just go to the stories, and scroll down to the story with either your custom logo, or the default MikuMikuLoader Custom Story logo. The "Whip yourself into shape" event should have been replaced with your new story. 