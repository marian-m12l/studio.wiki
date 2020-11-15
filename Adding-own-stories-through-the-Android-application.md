The following instructions are to add your own stories (with own mp3) through the Android application.
We assume you are familiar with `adb` and command line. The instructions were written on a linux system.

## Preparation
First record a story with the phone application. That should give you a good way to start

## Exporting a backup of the lunii.studio files
1. `adb backup -noapk fr.lunii.studio`
2. Use [android-backup-extractor](https://github.com/nelenkov/android-backup-extractor/releases/tag/20181012025725-d750899) to extract the backup file: `java -jar abe-all.jar unpack backup.ab backup.tar`
3. Extract the archive: `tar xf backup.tar`
4. As Android seems to be picky about it, export the original file list to a file: `tar tf backup.tar | grep -F "fr.lunii.studio" > package.list`

## Editing / adding stories:
We need to copy the files in the right location, and edit the SQLite database with one record per story, and update the `package.list` file to list files we added.

1. Open the `apps/fr.lunii.studio/r/app_flutter/studio.db` with a SQLite database editor.  (I use [DB Browser for SQLite](https://sqlitebrowser.org/) on linux)

2. Open the `Packs` table. Add new rows using the existing rows as example
- `asset_url` is the small icon that will be shown on the screen. See below for a list of build-in asset icons, although I believe you might be able to upload your own file too.
- `cover_url` is aesthetic in the Android and Store browser. See below for a list of build-in cover images.
- `record_path` is the location of your `mp3` file containing the story, by default these should be stored in the `apps/fr.lunii.studio/r/app_flutter/record/` folder. 
- `record_title_path` points to your `mp3` file containing the title audio. (I record these myself on my laptop)
- `record_time` is the length of the `mp3`, this does not need to be exact.  Note: 10 minutes might be the maximum for a story.

3. Copy the `.mp3` files to the `apps/fr.lunii.studio/r/app_flutter/record/` folder.

## Create the new bundle and upload it to the phone:
1. Edit the `package.list` file. This file needs to contains the list of all files in the folders.
- manually remove lines that are folders (otherwise you will have duplicate files in your archive)
- in the same place as the original mp3 files, add the lines (filename + path) of your new mp3 files (stories + titles)
2. recreate the archive based on the updated filelist: `tar cf modified.tar -T package.list`
3. create the modified backup: `java -jar abe-all.jar pack modified.tar modified.ab`
4. upload the backup to the phone: `adb restore modified.ab` 
5. start lunii and test the audio.
6. upload each story to the lunii store, and then use the official application to sync to the lunii box.

Notes: 
- upload to the lunii store will fail if your mp3 file path is wrong
- it is likely that a story should be shorter than 10 minutes

## Asset cover images that are build-in:
You can use the following cover images:
```
assets/images/story_assets/house/cover/house_01.svg
assets/images/story_assets/nature/cover/nature_01.svg
assets/images/story_assets/nature/cover/nature_02.svg
assets/images/story_assets/pirate/cover/pirate_01.svg
assets/images/story_assets/pirate/cover/pirate_02.svg
assets/images/story_assets/pirate/cover/pirate_03.svg
assets/images/story_assets/pirate/cover/pirate_04.svg
assets/images/story_assets/pirate/cover/pirate_05.svg
assets/images/story_assets/space/cover/space_01.svg
assets/images/story_assets/space/cover/space_02.svg
assets/images/story_assets/space/cover/space_03.svg
assets/images/story_assets/space/cover/space_04.svg
assets/images/story_assets/space/cover/space_05.svg
assets/images/story_assets/wonderful/cover/wonderful_01.svg
assets/images/story_assets/wonderful/cover/wonderful_02.svg
```

## Asset icons that are build-in:
You can use the following icons for each story:
```
assets/images/story_assets/house/picto/house_color_01.svg
assets/images/story_assets/house/picto/house_color_02.svg
assets/images/story_assets/house/picto/house_color_03.svg
assets/images/story_assets/house/picto/house_color_04.svg
assets/images/story_assets/house/picto/house_color_05.svg
assets/images/story_assets/house/picto/house_color_06.svg
assets/images/story_assets/nature/picto/nature_color_01.svg
assets/images/story_assets/nature/picto/nature_color_02.svg
assets/images/story_assets/nature/picto/nature_color_03.svg
assets/images/story_assets/nature/picto/nature_color_04.svg
assets/images/story_assets/nature/picto/nature_color_05.svg
assets/images/story_assets/nature/picto/nature_color_06.svg
assets/images/story_assets/nature/picto/nature_color_07.svg
assets/images/story_assets/nature/picto/nature_color_08.svg
assets/images/story_assets/nature/picto/nature_color_09.svg
assets/images/story_assets/nature/picto/nature_color_10.svg
assets/images/story_assets/nature/picto/nature_color_11.svg
assets/images/story_assets/nature/picto/nature_color_12.svg
assets/images/story_assets/pirate/picto/pirate_color_01.svg
assets/images/story_assets/pirate/picto/pirate_color_02.svg
assets/images/story_assets/pirate/picto/pirate_color_03.svg
assets/images/story_assets/pirate/picto/pirate_color_04.svg
assets/images/story_assets/pirate/picto/pirate_color_05.svg
assets/images/story_assets/pirate/picto/pirate_color_06.svg
assets/images/story_assets/pirate/picto/pirate_color_07.svg
assets/images/story_assets/space/picto/space_color_01.svg
assets/images/story_assets/space/picto/space_color_02.svg
assets/images/story_assets/space/picto/space_color_03.svg
assets/images/story_assets/space/picto/space_color_04.svg
assets/images/story_assets/space/picto/space_color_05.svg
assets/images/story_assets/space/picto/space_color_06.svg
assets/images/story_assets/wonderful/picto/wonderful_color_01.svg
assets/images/story_assets/wonderful/picto/wonderful_color_02.svg
assets/images/story_assets/wonderful/picto/wonderful_color_03.svg
assets/images/story_assets/wonderful/picto/wonderful_color_04.svg
assets/images/story_assets/wonderful/picto/wonderful_color_05.svg
assets/images/story_assets/wonderful/picto/wonderful_color_06.svg
assets/images/story_assets/wonderful/picto/wonderful_color_07.svg
assets/images/story_assets/wonderful/picto/wonderful_color_08.svg
assets/images/story_assets/wonderful/picto/wonderful_color_09.svg
assets/images/story_assets/wonderful/picto/wonderful_color_10.svg
assets/images/story_assets/wonderful/picto/wonderful_color_11.svg
```
