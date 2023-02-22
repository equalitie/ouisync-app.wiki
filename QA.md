QA Notes 6 January 2023, build 


## Screen 1  splash/welcome screen to come 
### USABILITY: Repository?  Or folder?
Initially, user is told there are no repositories, but then also that this 'folder' is empty.  To see if the users understand that these two words refer to the same thing?

It would be nice is the language used was consistent.  This means that is I tap the button to create new repository, then the next scren should tell me that the respository is empty and not that the folder is empty. That kind of thing. It's a small thing, but users may find it confusing if language not consistent.(app)

### USABILITY: Onboarding
Do users understand what the app does - after just viewing the onboarding screens? Do they understand what the screens are communicating?

### USABILITY: Create a new repository
Do users understand why they need to create a new repository and what is it for?   Some user onboarding here maybe, some i buttons that open the informaiton screen/dialogue? 

### USABILITY: secure with a password/biometrics



### USABILITY: Import an existing repo

Do users understand where they are importing the repo from?  ie do they understand that this means a repository on their freind's device for which they need to have a link/token?  Or repository on another device of their own, for which they can scan the QR code and import it that way?  (The can scan the QR code of their friend's repo as well, if the friend's device is at hand)

Do users udnerstand that they don't need to share the password with each other?  Each password locks a repository on own device,

### USABILITY: Change password for own repo/imported repo from repo settings > security
### USABILITY: add password to a repo later on

### USABILITY: Share repository 
Do users understand how to share a repository with another device?  
### REPOSITORY PERMISSIONS
Do users understand what each permissions is for? 
### SHARE BLIND REPOSITORY 
If a user shares blind repository with another device, it means that that repo is not going to be accessible on that device - ie not read or written to.  The purpose of that would be to store confidential data on another machine.  
But how to retrieve it? To retrieve it, the user has to generate the 'write' link for that repo and to keep it somewhere safe AS WELL AS sharing a blind token with another device.  If the user then deletes the repository that they shared blind on their device, they can 'reimport it' using the 'write' link that they kept somewhere safe.  The user can copy and paste the 'write link' and that will open their repository
### NO CHANGING OR PERMISSION LEVELS AFTER SHARING
If a user shares a rpeository with 'blind' permission levels, and then they want to give another device access to that blind repository, they need to generate 'read' or 'write' link and share that with the recipient.  However, currently, recipient has to first delete the existing 'blind' copy to be able to re-import the same repository with another permission level.
  









### Generated password without biometrics having been set up on device
- The setting for 'generated password' is checked by default.
- The user is reminded that they need to keep the password somewhere safe.
- [FEATURE REQUEST] There is also the question of the user possibly mistaking the characters like capital i for small l, 0 and O, 
 discussed in the call today 18 Jan 2023, #175
- [FEATURE REQUEST] 18 Jan 2023 And a field needs to be added for user to retype this generated password. Ticket #174?   
- When the user wants to reopen a repo, they need to retype this generated password, which if they have not kept it somewhere safe they will not be able to do. Also, it is a long password, so the user may find it frustrating having to type such a long password.  still to be decided.
### No biometrics are set up on device and User sets password
- User can switch the setting generate password OFF and then they can set their own passwords. 

![Screenshot 2023-01-13 at 11 23 38](https://user-images.githubusercontent.com/121942562/212297273-3a7dcd84-384c-4c0e-a7fd-9d7753b3bfb1.png)
- the passwords have to match otherwise, there is a little error message = OK
![Screenshot 2023-01-13 at 11 24 56](https://user-images.githubusercontent.com/121942562/212297533-d8216af5-a3ed-459b-8e10-e971539d3f8e.png)
- when the passwords match, the user needs to tap on Create to create the new repo. = OK

### Biometrics set up
The phones (that I have) offer two options for setting up the biometrics: 
- fingerprint
- face recognition
**Face recognition **
Today, 19/01/2023 using the build 5d709c5d, when I create a new repo, and I have face recognition set up (which is one type of biometrics), I am not given the option to secure using biometrics here 
![Screenshot 2023-01-19 at 11 47 48](https://user-images.githubusercontent.com/121942562/213428823-272f8124-1bac-4ce6-b9d5-04c252016c8a.png)

Question in MM - is this correct?  https://mattermost.equalit.ie/equalitie/pl/ouf1dfgukigbxd5pge3q71upgw

**Fingerprint**
- If I set up just one fingerprint in the phone settings, then it seems OK, but there is a question... should the message to the user be a bit clearer? If so... what could be a better message? https://mattermost.equalit.ie/equalitie/pl/jctwxrtsgbyp5koan17ayce7ue

- If I set up multiple fingerprints, when creating a repo, I can use any.  However, when I lock a repo, I am also able to use any fingerprint, not just the one I used when creating a repo.  Is this correct? https://mattermost.equalit.ie/equalitie/pl/upxizhiambnpfgwworg1eu44sw
This is correct.  It is handled by Android and both fingerprints are accepted. 

**Biometrics set up initially, but then deleted.  
- In this case, the user should be able to unlock the repos with just th epassword.  But... as things are today(20 Jan 23), when the user uses biometrics, the password associated with the biometircs is never seen by them, so they on't be able to unlock the repo that they secured using biometrics. In this case, the biometrics should be associated with the user set password, so that the user can see it, and use it to unlock the repos in case biometrics is disabled/deleted?  # TBD

## Add existing repository

- if the device 1 user adds an existing repository from device 2, the device 2 canshare that repo with three different levels of access. 
- blind
- read
- write

### Add a Blind repository by scanning the QR code
- when adding a blind repository the user is not given the opportunity to set up the password for it - which makes sense, as they cannot either read the contents or write to that repo, therefore they don't need the password. 
https://github.com/equalitie/ouisync-app/issues/177
- however, when the user taps on that repo, they see the 'repo is locked' screen. 
![Screenshot 2023-01-20 at 10 41 30](https://user-images.githubusercontent.com/121942562/213669599-905f4d95-ef77-47ba-b95e-31d22c5f3ecf.png)
- Tapping on unlock, the user is asked to enter the password (which they never set). 
- This is intended behaviour - see MM https://mattermost.equalit.ie/equalitie/pl/nt7tocrhi78ejywgynx61ntiyo
- the evice 1 user can only share this repo as 'blind' with other devices. = OK
### Add a 'read' repository
### Add a 'write'repository
### Try to import a previously received link from the repo that is now deleted.
## Backup use case
### Retrieve a blind repo from ouisync - Backup use case = OK
- for this use case, the user needs to first generate a share token for the 'write' repo that they want to create a backup for.  They need to keep this share token, or link, safe, and the token is necessary for retrieving the back up. 
- then the device 1 user can share the repo that they want to back up 'blind' with another device, that imports it as a 'blind' repo
- the device 2 has neither read nor write permission for that repo
- Then device 1 user, accidentally deleted the repo that they have backed up. 
- To retrieve the backup, the device 1 user needs to go to 'Add ran existing repository'
- and then paste the link that they kep safe in step 1 of this scenario in the provided field
- then tap Add. 
### delete the 'master' repo, and see how that delete gets propagated.
### delete the 'friends' repo, and see how that gets propagated. Friedn's repo can have write, read or blind permissions.
### try to import the file with name that already exists.  This is because: a file that is in ouisync cannot currently be edited within the ouisync.  It can be edited within the Linux.. but not in Android.  So to edit a file - maybe a text file or something, and try to import it into the same repo, with the same name.  The idea bieng that the new version should overwrite the old version.  But... does it?  To test. 
### Rename filesa nd folders within repos with different permissions.

# Add files and folders
## Create folders
- create many folders to test screen scrolling
## Create files
- create many files to test screen scrolling

## Locking the Repositories 
- to identify when they lock themselves up and when not? 
- app in background - doesn't seem to lock the repos
## Create many repositories one after another.  Note if they re all locked, or unlocked.  Then tap a lock button on one of them.  I did this and it seems that the app may crash when I did that, and also that the locked status has changed on all of them after that?  To tets properly. 

## Unlocking repositories
### Unlocking repositories, no biometrics are set up on device, generated password


### Unlocking repositories, no biometrics are set up on device, user set password


### Unlocking repositories, fingerprint set up on device, generated password


### Unlocking repositories, fingerprint set up on device, user set password

### Unlocking repositories, multiple fingerprints set up on device, user set password
In this case, if I use fingerprint 1 to create a repo, should I be able to unlock the repo only using that fingerprint? 
At the moment (19/01/2023)5d709c5d, I seem to be able to unlock a repo with either of the two fingerprints I have set up.  
https://mattermost.equalit.ie/equalitie/pl/upxizhiambnpfgwworg1eu44sw

### Unlocking repositories, face recognition set up on device, user set password




### Unlocking repositories, fingerprint removed from device, generated password
ticket https://github.com/equalitie/ouisync-app/issues/173

### Unlocking repositories, fingerprint removed device, user set password

If I kill the app, then restart it, the repository is locked.  To unlock it, user needs to enter the password = OK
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
![Screenshot 2023-01-13 at 08 58 06](https://user-images.githubusercontent.com/121942562/212268548-5f2ef7b3-d552-4ecb-b428-dc1e2268e7ee.png)
After accepting, the user will see a screen with a 'copy' button and 'open' button. 
![Screenshot 2023-01-13 at 08 58 27](https://user-images.githubusercontent.com/121942562/212275586-490ac5af-d7e1-4054-b9a1-ca42d4b9e40b.png)
The 'open' lead to the Ouisync page, and the 'Copy' will copy a link which can be pasted in the ouisync on the receiving device and that will create a new repo on that device which will be an identical copy of the repo on the sending device. 

### Verify that the repo on the receiving device has the same access level as on the sending device






TO test moving files between repositories - need to share from one repo and iport into another.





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


# Battery Optimisation
On first launch of ouisync, the user is asked to give the app permission to run in the background. The user can tap Allow or Deny 



