Hi! The next steps will teach you how to add new songs to the psalterio songs repository. These instructions show you the current steps, in the future, we will simplify by creating a psalterio "workshop" where all of this will be made automatically. 

First login to your GitHub account (or create a new one on [GitHub](https://github.com) in case you don't have one yet).

# 1. Check if the song exists
First, let's check if the song is already in the repository. 
A quick way to do this is to check on the github directory. As an example go to this link to check the songs in english 
: https://github.com/psalterio/repository/tree/master/songs/en.
Another way is to search on the website directly http://www.psalterio.net/search

Ok, if the song does not exist then proceed. 

# 2. Song ID number
Check the new id for the song via this link: http://www.psalterio.net/workshop/tools/db/check_new_id.php

# 3. Add the song
Go to the songs repository: https://github.com/psalterio/repository
. Select the folder "songs" then the two-letter language you want to add the song to. **"pt" Portuguese**, "en" for English, etc.

## 3.1 Add new file
at the top of the page, click the "**Create new file**" button to add a new file. A message will appear that says "You're creating a file in a project you don't have write access to ...". No problem. This means that a "fork" has been made from the repository to your GitHub account. After making the changes you will make a "Pull Request" to push your changes to the main repository.

## 3.2 Add new file

write the file name. The name is always the title of the song associated with the id and with the ".tex" extension at the end. Example "**viver_mais_a_esperanca_277.tex**"
   * **note 1**: the song id at the end of the filename avoids a conflict if there are songs with the same titles, this also serves to introduce different versions of the same song.
   * **note 2**: do not use special characters such as the cedilla "ç" in the file name. Special characters create problems when "clone" the repository and it is difficult to reverse errors. Example: "viver_mais_a_esperanca_277.tex" should be "viver_mais_a_esperanca_277.tex"


## 3.3 Copy the template
- open a new "tab" in your browser and open the example at this link https://github.com/psalterio/repository/blob/master/songs/template_simple.tex. Copy the template content to the new file you created in the previous step.


## 3.4 Edit the file
Let's now edit the new file
   1. Replace "Title here" with the new title of the new song (example: Viver Mais a Esperança)
   2. replace the new id 999 with the id from step 1. (example: 277)
   3. add the name of the author of the song and the lyrics (example: music_by = {Rúben M. F. dos Santos}), if you don't know the name of the authors, leave it blank
   4. add the lyrics and chords in each corresponding section (\beginverse ...
\endverse, \beginchorus ... \endchorus). You can always see an [example of another song](https://github.com/psalterio/repository/blob/master/songs/pt/a_paz_do_ceu_40.tex). It's ok if you don't have the chords now, we can always add them later.



## 3.5 Edit File
To save the file, click on the button "**Propose new file**" and then "**Create Pull Request**". Create the comment you think is necessary for anyone who will review your new file. Reload "**Create Pull Request**". Now just wait for one of the direct collaborators to approve your file. (If you would like to be a direct contributor send us an email with your github user to add you to the list - you can see the list of contributors at this link https://github.com/psalterio/repository/network/members).

If you are a direct contributor you can propagate updates from github to the database by running this script http://www.psalterio.net/update. This makes the website www.psalterio.net and the iOS and Android Apps up to date immediately.

Done!

If you are correcting several songs, the best thing to see the results almost immediately is to open 3 “tabs” in the browser:

1. the github link to edit the song online example:
https://github.com/psalterio/repository/edit/master/songs/pt/hino_dos_rebentos_198.tex

2. the link to update the database
 http://www.psalterio.net/update

3. the site to see the song you are working on
exemplo: http://www.psalterio.net/198