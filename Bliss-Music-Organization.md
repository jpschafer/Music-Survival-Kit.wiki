The following is the structure I follow for my Electronic/Everything Else Library. My Library is hopelessly weighted towards electronic music, so to declutter my head of how I want it organized, I have wrote the following page on how I ideally want everything done.

## Genre's ##
This is the trickiest part due to the sheer "liquidy" nature of genres, where one can easily translate to another. I have based off of Beatport and my own personal experiences in the EDM field, have comprised a list of genre's and subgenre's which will seemingly fit in my music collection. Please not that some of my top genre's are probably not truly the "original Genre's" of those fields, but I do not typically listen to older genre's except things like Breaks, so this list will be ever evolving. 

[!NOTE]
As of a few years ago, I collapsed this list to just major genres; Metal may consolidate into Rock, I'm not sure yet. Thanks, MusicBrainz/Discogs...

* Electronic
 * Dubstep
 * Electro House
  * Progressive House
  * Deep House 
 * Drum & Bass
  * Drumstep
* Metal
 * Thrash Metal (Things like Megadeth & Metallica)
 * Metalcore (Asking Alexandria, 
 * Melodic Metal
* Rock
* Pop


## Album Art ##
Album art is another tricky issue, which requires answers to a bunch of questions:
### What File Format should I use? ###
Answer: PNG
Rationale: PNG images are losslessly compressed unlike JPEG. The unfortunate truth is though, that a lot of album art sources are JPEG, so like converting from MP3 to FLAC, converting from JPEG to PNG seems to be useless, however, there are some reasons we still benefit.
* If the source image is NxN pixels, and we resize the raw data to a lower size of MxM and save to PNG, we can effectively obfuscate JPEG artifacting from being visible.
* If the image is shown in a browser or program that respects the format the image is in (ie. doesn't transcode it to RAW or JPEG on the fly for caching), then we won't have lossy artifacting on the resized images.

### What Size should I have my album art at? ###
Answer: 1024x1024
Album art sizes are tricky, not all original sources will provide images at very large resolutions. Typically the original album art is rendered at the minimum required for music stores, some examples:
* 7digital
* iTunes
* Google Play 
* Beatport

With this in mind, I wanted a size aesthetically pleasing for larger resolution rendering, but i also realize that its not realistic, nor efficient to retrieve 3000x3000 sources. I also wanted a number that had some personal meaning and was easy to remember: 1024 pixels or 2^10 pixels (1000x1000).

This is slightly over 1000 and is a very nice power of 2 number, while I don't think there is any technical benefit to that for the computer, it is just a nerdy number that comes up a lot in my studies that is easy to remember, and is what some sites commonly use like CD tagging repositories.

### New Album art considerations ###
Considering: 1500x1500
. I've started to as I returned to working on my personal library again after life got in the way, I'm trying to work towards just a "good enough" approach so I can get my library finally resolved.

### Should the image be embedded in the file or be stored in the filesystem? ###

Answer: Both

This is because each file should be able to be individually identified with its art as well as a whole, and there are too many technical differences between media servers and programs on what they prefer or can handle, so let's make it easy for ourselves.
*

## File Names ## 
I like the following format for my File Structure

```
<genre_name>/<album_artist>/<album_name>/<discnumber>?|Disk_<discnumber>/|<tracknumber>-<track_name>.<fileextension>
```

It helps keep my albums organized by genre, artist, and so forth; it also divides albums by disc if they are a CD-based album rip. Track number and name, as well as file extension is identified. This seems to be the most "elegant" organization structure I've identified so far for common tags that have low variability. 