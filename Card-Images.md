# About

Card images are assets used to represent the real cards in game. You DO NOT need images to play forge, however representing real cards is a nice ability forge provides. These images can be any image set you like, or custom images too.

Primarily there are two types of images you'll care about; cards, and tokens.

**Cards** - are the primary card image files, and can be generic (as all cards of the same name have the same rules) or per set since there may be different art work in different editions. Typically these are scans of the original cards and are provided by forge's FTP, or scryfall. You can customize a full generic set, or any edition if you desire... (you could for example, blur every card image and play a literal "blind" or "farsighted" game.)

**Tokens** - are the images for the cards replacing a generic "1/1 zombie" for example. These are less frequently updated, and are typically the bulk of what is missing when doing an audit. However, these are probably where the more true "custom" replacements are available, with either custom artwork, or modified of other existing.

# Downloading

You have multiple options for downloading the card images in forge, and for now one external link where you can download as to not overload forge's FTP. When Forge finds missing images, it will check the Forge FTP server first, then scryfall database server. There is a timer per card to prevent forge's ftp and scryfall's database from being "attacked." (AustereGrim says: Please do not try to circumvent these timers, I have provided my website so you can download the bulk of images there.)

## In Forge Downloaders:

**High Quality Download - Button**
- This is a large image file type that isn't terribly useful, it's not just high quality but it's just large and a memory hog. _Low Quality has been remastered and has high visual fidelity and resolution._ 
- This downloads 1 image per card of the same name (to the /pics/cards directory) as a generic card, and will not care what "set" or edition they are from.

**Low Quality Download - Button**
- This is using the standard "Super LQ" rescaled images provided by Kevlahnota. 
- This also downloads 1 image per card of the same name (to the /pics/cards directory) as a generic card, and will not care what "set" or edition they are from.

**Low Quality Sets Download - Button**
- If you're looking for **all the images** this is what you want to use in forge, but please use a bulk download source instead (see below) or prior to using this one, to keep your image cache up to date.
- This is using the standard "Super LQ" rescaled images as above, but downloads every image for every "set" or edition (as subdirectories, labeled by their set code, in /pics/cards). 
- This will take an extremely long time even on fast networks, due to card image download timing limits and large number of individual card images.

## In Forge Auto Download:

**Download Missing Images - Setting**
- This will download the images from the sources as the game requests the image in situ. 
- This can be useful if you don't want to have copies of every card... You can do small pre-caching by loading your decks in the deck editor prior to playing to download just those images.

## Bulk Download Sites: (Not in game)

- [http://download.austeregrim.net](http://download.austeregrim.net) 
  - Note from user AustereGrim;
> I provide my site for free for bulk downloading the entire image catalog. So you don't need to give those spam sites more advertising spots. If the server is loaded bandwidth is shared, right now it's not heavily used so please feel free to download the 4+gb zips, or the individual zips if you need sets. They are the images Kev has uploaded to my site, and the Zips are updated nightly automatically.

**(I'm not gatekeeping, please if you have a private location for bulk downloads or for alternate or custom arts, you can update this wiki too or let us know in the discord. I'll be happy to update the wiki page with additional sources.)**

# Storage

Card images are stored in `pics/cards`, and tokens in `pics/tokens`, in the Cache folder for forge: 

- **Windows** - `C:\Users\<username>\appdata\local\forge\Cache\`
  - You'll need to enable hidden folders.
- **Android 11+** - **Don't bother, you've been blocked from the obb folder.**
- **Android 8 to 10** (i think) - `/android/obb/forge.app/cache/`
  - You'll need a file browser that can view and edit the `obb` directory.
- **Android <8** (i think) - `/forge.app/cache/`
  - Any file browser should work.
- **Linux** - `/home/<username>/.cache/forge/`
- **MacOS** - `/Users/<username>/Library/caches/forge/`
  - Use `Command + Shift + /` to show hidden files.


# Subfolders

If you don't care about the edition's version of cards, images can be stored in the root directory of the cards folder.

`/cache/pics/cards/`

If you want the edition's versions of the cards, they need to go under the edition's code subfolder.

`/cache/pics/cards/AFR` for example for Adventures in the Forgotten Realms.

# File Naming

**File Names:**
- Cards file names follow a simple principle: `Card Name#.border.ext`
  - `Card Name` - Card Name with spaces.
  - `#` - Alternate Art number; if more than one art exists for the card.
  - `border` - Border Type; fullborder, crop. (I don't know all of them.)
  - `ext` - Extension, jpg or png are supported.

**Alternate images:**

Alternate images are defined as cards with the same name in the set's edition file, if the edition file does not have the alternate listed forge will not see the alternate there!

**Standard Alternate Arts:**

So for example the AFR set (as most sets) shows these 4 versions of swamp;
```
270 L Swamp @Piotr Dura
271 L Swamp @Sarah Finnigan
272 L Swamp @Titus Lunter
273 L Swamp @Adam Paquette
```
The file naming would be represented by a number after the name:
```
Swamp1.fullborder.jpg
Swamp2.fullborder.jpg
Swamp3.fullborder.jpg
Swamp4.fullborder.jpg
```

**Additional Alternate Arts:**

They may also be listed separately as "extended arts", "showcase", or "borderless" in the same editions file:
```
[cards]
90 U Black Dragon @Mark Zug
```
and 
```
[borderless]
291 U Black Dragon @Jason A. Engle
```
Where the files are:
```
black dragon1.fullborder.jpg
black dragon2.fullborder.jpg
```

**Forcing an Alternate:**

Renaming and creating a second of an existing card **will not work**, for example creating two "Burning hands" which does not have alternate art;
```
burning hands1.fullborder.jpg
burning hands2.fullborder.jpg
```
Forge will not see either of those, and will probably download the missing `burning hands.fullborder.jpg` for you. Similarly adding a 3rd black dragon `black dragon3.fullborder.jpg` will **not** work either.

