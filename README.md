# Spark

A tiny spark of electricity that lives in the corner of your screen. He listens
all the time, but only acts after you say his name.

- "Spark, open Discord"
- "Spark, play Mr. Brightside"
- "Spark, pause" / "resume" / "stop" / "louder" / "quieter"
- "Spark, search for pizza near me"
- "Spark, your new name is Zap"
- "Spark, goodbye"

Speech recognition runs on your computer, so nothing you say is uploaded.

## Download (Windows)

1. Go to **Releases** (right side of this page) and download **Spark.exe**.
2. Double-click it. Windows may say "Windows protected your PC" because the app
   is new and unsigned. Click **More info**, then **Run anyway**.
3. Allow the microphone if asked. The first start downloads a 40 MB speech model.

Right-click Spark to quit. Drag him to move him.

## For the person publishing this (one time)

1. Make a free account at github.com and create a new public repository called `spark`.
2. Upload everything in this folder, including the hidden `.github` folder.
3. Go to Releases, then Draft a new release. Type `v1.0` as the tag, give it a title, and click Publish.
4. Wait about 5 minutes. GitHub builds Spark.exe and attaches it to the release.
   Progress shows under the Actions tab.
5. Share the repository link. Anyone can download Spark.exe from Releases.

To build it on your own PC instead, install Python 3.12 and run `build-windows.bat`.
The app appears in `dist\Spark.exe`.

## Run from source

Install Python 3.12, then `pip install -r requirements.txt` and `python spark.py`.
