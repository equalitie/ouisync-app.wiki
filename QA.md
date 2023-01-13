QA Notes 6 January 2023, build 

* install goes OK
* Screen 1 - No repository found 

![Screenshot_20230106_101023](https://user-images.githubusercontent.com/121942562/210969277-081fcae6-5273-4604-afb7-43d24dab0e6b.png)
IN the above screen, the words uzed are: repository.  To me personally this is not very clear - what is a repsository within an app?  And on the second screen, the ones that opens when I tap on the 'Create Respository' button, I get 'this foder is empty'. 

# Repository

The language used seems to be inconsistent.  Is folder the same as repository? Or is repository something that contains a lot of folders?  Either way, in my view it would be nice is the language used was consistent.  This means that is I tap the button to create new repository, then the next scren should tell me that the respository is empty and not that the folder is empty. That kind of thing. It's a small thing, but users may find it confusing if language not consistent.(app)

* But as the first time user - I don't know why I should create a repo at all.  What is it for?  Why do I want one?  Or maybe I don't? What can I do with it that I cannot do without it? Some user onboarding here maybe, some i buttons that open the informaiton screen/dialogue? Also this is something to add to the future User Manual

* If I kill the app, then restart it, the repository is locked.  To unlock it, user needs to enter the password = OK
* But if I run the app in the background, and bring another app in the foreground, when I return to the ouisync app in the foreground the repo is not locked = OK

* Then I tap on the repo name at the top of the page 
![Screenshot 2023-01-06 at 10 27 44](https://user-images.githubusercontent.com/121942562/210972059-ce05145d-5fb6-4399-8784-20c6b4c2a076.png)

I see the fragment at the bottom of the screen which allows for the user to set the permissions to the repo: blind, read or write.

![Screenshot 2023-01-06 at 10 29 01](https://user-images.githubusercontent.com/121942562/210972227-89efee2b-1e2e-4ea5-8284-18268f442906.png)

## Setting levels of access privileges for a Repository
If I tap padlock here

![Screenshot 2023-01-06 at 10 29 53](https://user-images.githubusercontent.com/121942562/210972402-83d985c6-62ec-4bb4-af64-8138ffce6ad9.png)

I see the word 'blind' under my repo1 name.  But what does that mean? Maybe another i button with explanatory dialogue box?... Initially I didn't notice the explanations under these three options. (so draw user's attention to those in the User Manual) 

![Screenshot 2023-01-06 at 11 25 35](https://user-images.githubusercontent.com/121942562/210986886-f0f9fabd-06fb-4e23-a70c-921c46c84c8d.png)
![Screenshot 2023-01-06 at 11 25 56](https://user-images.githubusercontent.com/121942562/210986893-cbda6873-0f68-4633-a24c-8eb3bdf5b776.png)
![Screenshot 2023-01-06 at 11 26 14](https://user-images.githubusercontent.com/121942562/210986895-045289d8-1035-49e5-b1a3-7698e2b5451a.png)


* If the repo1 permissions are set to blind and I click on share... the 'blind' option should be selected by default?  But it is not.  The user has to select it again as no option is selected by default here .  

![Screenshot 2023-01-06 at 10 54 05](https://user-images.githubusercontent.com/121942562/210976655-c52524f8-967e-492f-8171-b63a45d5b3b5.png)

## Sharing the repository token link

### Sharing by copying the link = OK
* After I select the right level of access, I want to copy the link.  I tap on copy.. at the bottom of the screen I see a message "Repository link copied to the clipboard" 

* ON the other hand if I tap on share here 

![Screenshot 2023-01-06 at 11 11 05](https://user-images.githubusercontent.com/121942562/210979622-c1d4dbe8-0831-45d1-a0ca-5dc6ac6a64db.png)

Then I get this screen

![Screenshot 2023-01-06 at 11 12 01](https://user-images.githubusercontent.com/121942562/210980102-77d02cc3-a6f6-47d5-acfb-839d00181844.png)

And if I tap the copy here, 

![Screenshot 2023-01-06 at 11 12 43](https://user-images.githubusercontent.com/121942562/210980306-d9cb147a-c6c7-4d75-811b-0283d3995dae.png)

I get a little confirmation message 'copied'

![Screenshot 2023-01-06 at 11 13 37](https://user-images.githubusercontent.com/121942562/210980759-bd922c19-c7e3-4b88-8365-ea81fb8e2d62.png)

Maybe it is not my place to ask this - but still... is it necessary to have the Copy option here?  because in the previous screen, the user already decided that they wanted to share link, and not copy link?
If copy link is going to be avaiable in both of these screens/fragments, then the confirmation message 'copied' needs to be the same in both places? (talked in the call on 12 Jan 23 and agreed that this is not high priority for now, it can remain as it is for the time being)

* Also - what does it mean Direct Share Not Available? this is on Huawei device, and it might mean that the 'nearby share' is not available as Huawei phones cannot use android services. 

* To send the copied link to the receiving device, I use Briar app.  BUt it can be sent by any other means as well. 
* On the receiving device, I need to go to ouisync app > Add an existing repository and past the link in the box Repository link 
![Screenshot 2023-01-12 at 12 06 19](https://user-images.githubusercontent.com/121942562/212050991-8d01cf7e-1512-4040-b3c4-61660ffdda6a.png)
[User Manual] here again, we may have an inconsistency of terms used: The text above this box says Add a repository using a token link and in the box itself it says Repository link.  The word token seems to be introduced here, and the user may or may not know what is meant by Token?  

* Paste the link in the Repository link on the receiving device, and tap Add repository button.  This creates the repository on the receiving device. = OK
* If the user pastes the wrong thing in this box, there is an error message in red letter askign them to paste the correct link.  = OK

## Sharing via nearby services
* The screen that opens after tapping on 'share' button here
![Screenshot 2023-01-12 at 12 21 33](https://user-images.githubusercontent.com/121942562/212054033-f01304e4-1ed5-414e-ad7f-311c519bca68.png)
is called a Share screen and looks like this 
![Screenshot 2023-01-12 at 12 24 03](https://user-images.githubusercontent.com/121942562/212054542-88ab0ce0-1388-4514-8d92-16eaffeea06b.png)
* From here the user can copy the link and open one of the applications shown in the bottom bar of the screen and then proceed to paste in the usual way,or they can share nearby. 
* When sharing nearby, it seems necessary to put the two devices right next to each other, otherwise they do not 'see' each other.  What is used for nearby services, whether Blutooth, Bluetooth LowEnergy, NFC or another service  - the android decides automatically based on the data that the sharing device wishes to share and/or based on user's choices within the Nearby Share device setting. 
* once the devices see each other, the sending device needs to tap on the discovered device
* this will give rise to a notification on the receiving device, which when tapped will open this screen. 
![Screenshot_20230112_114101](https://user-images.githubusercontent.com/121942562/212267889-d1a00ee0-5dea-43a4-b6ba-23ea8deb1f67.png)

SCREENSHOT OF THE ACCEPT;;; tbc
![Screenshot_20230112_115021](https://user-images.githubusercontent.com/121942562/212267814-3c2c6e5b-f362-480f-b909-edeb0f7f26a0.png)








* My repo1 is 'blind'.   
![Screenshot 2023-01-06 at 11 20 34](https://user-images.githubusercontent.com/121942562/210983959-703c5742-2ad0-410f-bbd7-b36e37df9708.png)
I select it in this screen, and then I see this 
![Screenshot 2023-01-06 at 11 21 45](https://user-images.githubusercontent.com/121942562/210984534-0836e9ee-2c54-4649-b762-32d3153d8f96.png)

Is it blind or locked?  Does blind = Locked?  It may be better to use the same words when we mean the same things?  Otherwise - possibly confusing? 

* If I want to share and I select ouisync here 
![Screenshot 2023-01-06 at 11 32 57](https://user-images.githubusercontent.com/121942562/210989788-033e1e59-2ff6-4240-9fc2-f143bf049f62.png)

I see this popup... is that correct in this context?  Is that a message I should see when I want to share the link via ouisync?

![Screenshot 2023-01-06 at 11 33 46](https://user-images.githubusercontent.com/121942562/210990285-cc06fedb-4dcf-4913-ade4-a9538c35e0fc.png)
  



* If I create a folder within a repo and want to add a file, then what would be nice is to be able to go to camera from there and take a picture, which autmatically gets added to this folder/repo?

* I added a file to a folder within the repo2 from the galery.  Then I looked into the options 
* Can I add any kind of file tothe repo, or just certain types of files? 
* I added (by accident) a file generated by briar (encrypted briar message intended to be exported to an external drive) and when I looked into options for this file, I selected preview - this is what I saw 
![Screenshot 2023-01-09 at 11 43 42](https://user-images.githubusercontent.com/121942562/211290415-d78341f6-e72a-4696-bc01-0638a9f7b1c7.png)

this message to the user is not clear... it should be something like 'preview is not available for this file type'... 



