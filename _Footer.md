# Additional Comments for Windows Users (08/01/2018)

1) Make the translation through: https://hosted.weblate.org/projects/manuskript/translations/

2) If the translation for your language is already available then review it.

3) Once you have finished and reviewed your translation, download QTlinguist on your device at https://github.com/thurask/Qt-Linguist/releases.

Download the .zip file, we have available at the moment: linguist_5.11.1.zip (https://github.com/thurask/Qt-Linguist/releases/download/20180620/linguist_5.11.1.zip)

4) After downloading, unzip the linguist_5.11.1.zip.

5) Go back to the translation site, item 1 above, and download the .ts files of your translation.
On the page, please click on "File" and then click "Download Original Translation File (Linguist QT Translation File)"

So by downloading the file with the name of your language type to "manuskript-translations-en_BR.ts" (manuskript-translations-your_language.ts)

6) Move the downloaded file ("manuskript-translations-en_BR.ts") to the inside of the folder unpacked in item 4, (linguist_5.11.1).

7) Then to convert the .ts file to the .qm format, we will use the "lconvert.exe" executable that is inside the "linguist_5.11.1" folder, via "shell" or "cmd".

8) Hold shift and right click and select open powershell (cmd) here. This will open a new window, the powershell or cmd.

9) In the window type:

lconvert.exe -i "infile" -o "outputfile"

In my case the command will be:

lconvert.exe -i. \ manuskript-translations-en_US.ts -o. \ manuskript-translations-en
BR.qm

10) Do not forget to rename the file properly:

Original Files:
manuskript-translations-en.BR
manuskript-translations-en_BR.ts


Renamed File:
manuskript_en.qm
manuskript_en.br

11) Copy these renamed files into the "manuskript \ i18n" folder

12) Follow the steps "D. Test your translation (optional but recommended)" in:
https://github.com/olivierkes/manuskript/wiki/Translate-Manuskript

Here they are:

Open manuskript / settingsWindow.py and after line 64 (or around there, search for tr ["Deutsch"] = "manuskript_de.qm") add: tr ["NAME-OF-YOUR-LANGUAGE"] = "manuskript_XX.qm" . Be careful to respect code indentation (the number of spaces before tr [...], or manuskript will crash.

This will tell manuskript to look for your translation file. (In the future, this could / should be automatic)

Run manuskript, and in the settings window (F8), chose your language.