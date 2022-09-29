# What is Forge

Forge is a Rules Engine for the game "Magic: the Gathering".  
Forge is not related in any way with Wizards of the Coast.  
Forge is open source software released under the GNU Public License.

On the right sidebar you will find the most common topics.

# Support
[Basic Troubleshooting](Troubleshooting-FAQ) - Check here first.

[Join the Discord](https://discord.gg/JqjchUw9f5)! - We're happy to help you get going.

[Other Frequently Asked Questions](Frequently-Asked-Questions) - For more advanced questions about forge mechanics and gameplay.

# Adventure Mode
Forge now has an Adventure Mode, along with the Classic deckbuilding and match game modes with AI.

Adventure mode is a work-in-progress game mode where you explore the ever-changing landscape of Shandalar, and duel creatures to gain gold and new cards ~~to become the best and collect them all!~~ to battle the bosses in the castles for each color. You can visit towns to buy equipment and cards, crawl through dungeons to find artifacts and loot to help you on your journey. Adventure mode is an awesome reimagining of the original "Shandalar" 90's PC Game in Forge.

Adventure is baked into the Android/Mobile release of Forge, and as a separate executable already provided in the Desktop release package.

# Downloads
* Select the most recent version here for full releases
  * [Full Release For Desktop](https://releases.cardforge.org/forge/forge-gui-desktop/)
  * [Full Release For Android](https://releases.cardforge.org/forge/forge-gui-android/)
* For bleeding edge snapshots that may contain more bugs (**but definitely gets newest cards faster**)
  * [Snapshots](https://downloads.cardforge.org/dailysnapshots/)
    * These are **NOT** automatically released, they are **NOT** daily. (Despite what the folder is named.) 
    * Snapshots are triggered manually, and provided when the dev team has time.

# Java Requirement

Forge Requires JAVA, please make sure you have Java installed on your machine prior to attempting to run. You're free to choose either, some newer java features are not available in JRE 8, but does not affect the game or performance. "Its just a number, it doesn't mean it's better."

* Java Runtime Environment 8 (JRE8) Oracle recommends JRE 8, and can be downloaded here;
  - [https://www.java.com/download/ie_manual.jsp](https://www.java.com/download/ie_manual.jsp)
* Java Standard Edition 17, 19 or higher (JSE); is NOT for consumers and can only be acquired through the Development Kit (JDK) or the OpenJDK. Continued development provides new features in those editions, therefore you need the Development Kit to run those newer versions, however they are "not" releases (it's a legal/licensing issue, they've been forced into because of Google/Android);
  - [https://jdk.java.net/](https://jdk.java.net/)
  - [https://github.com/openjdk/jdk/](https://github.com/openjdk/jdk/)

# Install and Run

Forge requires Java to run.

Pro Tip: Don't mix _release_ and _snapshot_ downloads. Download and unpack snapshots to their own folder!

* Desktop Windows:
  * Unpack "forge..SNAPSHOT.tar.**bz2**" with any unpacking/unzipping app (e.g. 7-zip, winrar, etc) 
    * You'll end up with "forge....SNAPSHOT.**tar**".
  * Unpack that ".tar" file once more into its own folder. 
  * Run Forge app/exe
* Desktop Linux/Mac:
  * Unpack "forge..SNAPSHOT.**tar.bz2**" with any unpacking app. (Check your package repository, or app store.)
    * You'll probably end up with just a folder, and fully extracted.
    * If you do end up with a ".tar" file, unpack that file also into it's own folder.
  * Run Forge script; 
    * Linux: Run the ".sh" file in a terminal (double clicking might work.)
    * MacOS/OSX: Run the ".command" file by double clicking in Finder, or run from the terminal.
       * If the command file doesn't appear to do anything, you'll need to [modify the permissions to be executable.](https://support.apple.com/guide/terminal/make-a-file-executable-apdd100908f-06b3-4e63-8a87-32e71241bab4/mac) (This is a temporary bug in the build process.)
* Android:
  * Sideload/Install "forge...apk"
  * Run Forge

## Play Adventure Mode on Desktop

* Run the Adventure Mode EXE or Script in the Folder you extracted.
* The game will start with an option for Adventure or Classic Mobile UI.
* Android or Mobile builds will always start with the Adventure Mode or Mobile UI.

