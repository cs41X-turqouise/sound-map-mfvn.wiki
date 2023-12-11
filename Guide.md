# The Sound Map

### The SoundMap Explained
A Sound Map is a map that represents a given environment (the Tidewater region in this case) to allow users or artists to interact with the map by providing visual or audio markers (artifacts) to a set location on the map. The map is made to be interactive and gives the users an ability to preserve the artifacts tagged at a certain location to be played back for users at any time.

### The Map


![image](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/104028649/7c07f4b2-d52f-4634-9fb1-139c7e1d8671)


### What it contains
This is the home screen when first reaching to the Sound Map. You can see the following information such as:

Latitude and Longitude & Zoom level (top left, under the SoundMap logo)

Increase and decrease zoom buttons (bottom right)

Search button (top left)

Sign In With Google (top right)

GitHub Link Icon (bottom right)

Bottom center provides the name for the map (and this is clickable to see the About-Page)

## Uploading an Artifact on the Sound Map

Once signed in, users can upload artifacts to the Sound Map by following these steps:

1. **Select Location on the Map**: Click anywhere on the map to capture the latitude and longitude of that point, which will be displayed in the top right-hand corner of the screen. To change the location, simply click on a different area of the map.

2. **Open the Upload Modal**: Click the upload button, located under the latitude and longitude display in the top right corner, to open the upload modal.

3. **Fill in the Upload Fields**:
   - **Title, Description, Tags**: Enter the title, description, and tags for the artifact. *Tags are added one at a time and can be separated with spaces.*
   - **Latitude and Longitude**: These fields are automatically filled based on the selected location and cannot be edited within the modal. To change these, close the modal and select a new location on the map.
   
4. **Select Media Files**:
   - **Sound File**: A sound file is mandatory for the upload. The submission will not proceed without it.
   - **Images (Optional)**: Users can also choose to upload one or more images along with the sound file.

5. **Submit the Upload**: After completing all fields and selecting the media file(s), click the 'Submit' button to complete the upload process.

6. **Post-Submission**: Once submitted, the user will be redirected to the home page. The uploaded file(s) can be viewed in the user's profile but will not be visible on the map until approved by a moderator or admin. 

## Viewing an Artifact on the Sound Map

To view artifacts on the Sound Map, users can follow these steps:

1. **Select Location on the Map**: Click on the map at the location where you are interested in viewing uploads. The top right corner will display the 'Show Panel' and 'Upload Modal' with the latitude and longitude of the clicked location. There is also an 'X' to close this modal if desired.

2. **Open the Show Panel**: Click the 'Show Panel' button located in the modal in the top right corner. This action will open a side panel on the left.

3. **Navigating Through Uploads**: 
   - The side panel displays upload per page to fit the screen with page numbers at the bottom, allowing users to navigate to different pages or move forward and backward through the pages.
   - The location of each upload is determined by its distance from the point where you clicked. You can click anywhere on the map with the side panel open to change your latitude and longitude in the upper right modal, which will resort the uploads based on proximity to the new location.

4. **Interacting with Uploads**: Each upload has three buttons:
   - **Flag Button**: Located in the upper left, hovering over this button shows 'Report', allowing users to report any copyright or other issues with the post for admin review.
   - **Bookmark Icon**: Next to the flag, hovering shows 'Add Bookmark'. Clicking this adds the upload to the user's bookmarks, viewable in their user profile.
   - **Play Button**: Clicking the play button will relocate the map to the location of the upload. The pin pops up with information, and a media player appears where the play button was. Users can pause, play, and adjust the volume as needed.
   - **Upload Information**: Each upload area in the side panel contains the latitude and longitude data, the distance from your current position, the upload date, the uploader's username, a description of the upload, and associated tags.
   - **Image Carousel**: If there are multiple images, users can click the left and right arrows on the sides of the image to rotate through the image carousel and view all associated images.

## Search
### Navigating to Search: Click on the search icon in the upper left-hand corner.
![Search Bar](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/98424636/813c826f-b236-4f80-a36f-0aeb4e1694c2)
#### 1. Title Search
How to specifically search by title.
Example: "title: Example title" or using title filters.
#### 2. Creator Search
Steps to find content by a specific creator or author.
Example: "creator: John Doe".
#### 3. Description Search
Tips for searching based on content descriptions.
Example: Using keywords from the content description you want to find.
#### 4.Tags Search
How to utilize tags or categories for a more focused search.
Example: Type a specific tags correlated with an upload .
#### 5.Date Range Selection 
Setting a date range can be done using the calendar tool to click the specified date or manually typing the desired date.

## Logout
Once signed in, logging out is as simple as left clicking the `USER MENU` widget, then left clicking the `Logout` button.

## Admin Panel
### How to Access
![Access guide](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/218e3f90-307d-47fc-adb6-3b37d617a1a5)
#### 1. Admin Icon
Denotes that the current user is an admin and has admin privileges, such as access to the admin panel.
#### 2. Admin Panel Access
Button that takes user to the admin panel. This option is only available to those who have the admin or super admin role.
#### 3. Mail Access
Button that takes user to the mail panel.
### Admin Panel Overview
![Overview](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/580d2e07-245f-4ab6-9e59-ff0bc6697a2a)
#### 1. User List Panel
Click this to view the User List Panel (Described in User List Panel subsection)
#### 2. Upload Panel
Click this to view the Upload Panel (Described in Upload Panel subsection)
#### 3. Pending Panel
Click this to view the Pending Panel (Described in Pending Panel subsection)
#### 4. Report Panel
Click this to view the Report Panel (Described in Report Panel subsection)
#### 5. Return Button
Click the "2023 Sound Map for a Changing Landscape" text button to return to the Map View.

### User List Panel
![User Panel 1](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/617bbb31-ae2b-4134-ad05-ef63def6a1cb)
#### 1. User List
A list of all registered users for Sound Map for a Changing Landscape. Lists their avatar, user ID, full name, username, email, number of uploads, and current role. This list can be narrowed down by using the search bar.
#### 2. User ID
Lists the user ID for the specific user. Click on this button to see more information about this specific user.
#### 3. Search Bar
Allows for searching for users based on their full name, username, email, number of uploads, and user role.
### User Upload List
![User Panel 2](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/f6cb1a4f-28ee-47c5-a229-64fe9b715209)
#### 1. Uploaded Files Button
Click this to go to the User Upload List (The current view).
#### 2. Manage User Button
Click this to go to the Manage User menu (Described in Manage User subsection).
#### 3. Search Bar
Allows you to search this user's uploads by title, description, tags, and type.
#### 4. Media Player
Integrated tool that allows you to play the currently selected piece of media.
#### 5. Upload List
Lists all of the selected user's uploads, including their title, description, tags, file ID, upload date, file type, file name, file size, and upload location.
#### 6. Play Button
Click this to play this piece of media. Media playback can be controlled with the media player.
#### 7. Edit Button
Click this to edit this upload.
#### 8. Delete Button
Click this button to delete this piece of media from the sound map.
### Manage User Menu
![Manage User Menu](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/4549dfe7-385e-49d1-b227-96babd171a5b)
#### 1. Uploaded Files Button
Click this button to view the list of uploads for the currently selected user. For more Information, see User Upload List.
#### 2. Manage User Button
Click this button to view the manage user menu (current view).
#### 3. User Details
Shows details about the currently selected user, including their full name, email address, role, ban status, number of uploads, and number of bookmarks.
#### 4. Promote to Mod Button
Click this button to promote this user to the moderator role.
#### 5. Ban User Button
Click this button to ban this user. Banned users can still view the sound map and uploaded artifacts, but they will be unable to upload artifacts or file reports.
#### 6. Delete User Button
Click this button to delete the current user. This will completely remove their account.
#### 7. Change Username Button
Click this button to change the username for this user.
### Upload Panel
![Pending Uploads](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/26e8228f-6aa6-40b6-87b8-6c601a90d112)
#### 1. Search Bar
Allows you to search approved uploads by title, description, tags, and type.
#### 2. Media Player
Integrated tool that allows you to play the currently selected piece of media.
#### 3. Upload List
Lists all of the uploads that are currently approved and on the sound map. Shows the uploads, titles, descriptions, tags, types, locations, and uploaders.
#### 4. Play Button
Click this button to play this piece of media in the media player.
#### 5. Edit Button
Click this button to edit this upload.
#### 6. Delete Button
Click this button to delete this upload from the sound map.
#### 7. Show/Hide Button
Click this button to toggle if this upload is hidden or not. An eye means it is visible, a crossed out eye means it is hidden.
### Pending Uploads Panel
![Pending Uploads](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/2fe89da5-abc0-436b-b055-0f8923911e1a)
#### 1. Search Bar
Allows you to search pending uploads by title, description, tags, and type.
#### 2. Media Player
Integrated tool that allows you to play the currently selected piece of media.
#### 3. Pending Upload List
Lists all of the uploads that are still pending approval. Shows the uploads, titles, descriptions, tags, types, locations, and uploaders.
#### 4. Play Button
Click this button to play this piece of media in the media player.
#### 5. Edit Button
Click this button to edit this upload.
#### 6. Delete Button
Click this button to delete this upload from the sound map.
#### 7. Show/Hide Button
Click this button to toggle if this upload is hidden or not. An eye means it is visible, a crossed out eye means it is hidden.
#### 8. Disapprove Button
Click this button to disapprove the upload and prevent it from being displayed on the sound map.
#### 9. Approve Button
Click this button to approve the upload and allow it to display on the sound map.
### Report Panel
![Reports Panel](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/47a709a0-0ff8-401d-9787-b1c73baa47d6)
#### 1. Report List
Lists all of the reports that have been made, including the report ID, the user who reported the content, the reported artifact ID, the person who uploaded the reported artifact, and the date on which the report was made.
#### 2. View Upload Button
Click this button to open the user uploaded files list and go to the reported artifact
#### 3. Delete Button
Click this button to delete the artifact from the sound map
#### 4. Uploaded Files List
Shows a list of all the files the currently selected user has uploaded. For more information, see User Upload List.
#### 5. Uploaded Files Button
Click this button to see the user upload list for the currently selected user.
#### 6. Manage User Button
Click this button to see the manage user menu. For more information, see Manage User Menu.
#### 7. Highlighted Upload
The upload highlighted in blue is the reported artifact that shows the artifact selected when clicking the View Upload button.
### Mail
![mail panel](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/62624372-70f4-4e09-9989-929c3ec7603e)
![mail panel 2](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/123480563/058cdb5b-469f-4a7b-b0ed-395f357332e0)

#### 1. Search Bar
Allows you to search inbox by title, sender, or date received.
#### 2. Select All Button
Click this button to select every message in the inbox. If all messages are already selected, click this button again to deselect all messages. A selected message is indicated by a check mark in its respective select button.
#### 3. Refresh Button
Click this button to refresh the inbox. This button only appears if no messages are selected.
#### 4. Inbox
A list of all of the messages you have received. Shows the sender, title, and send date of each message. Click on any message to open and read it. Read messages are shown in white while unread messages are shown in gray.
#### 5. Delete Button
Click this button to delete this message from your inbox.
#### 6. Select Button
Click this button to select this message. If it is already selected (denoted by a check mark inside the box), click this button again to deselect this message. Multiple messages can be selected at once.
#### 7. Mark as Read
Click this button to mark all selected messages as read. This button only appears if one or more messages are selected.
#### 8. Mark as Unread
Click this button to mark all selected messages as unread. This button only appears if one or more messages are selected.
#### 9. Delete All Button
Click this button to delete all selected messages. This button only appears if one or more messages are selected.
## User Profile
![ProfileDiagram](https://github.com/cs41X-turqouise/sound-map-mfvn/assets/98424636/9f2b89da-edd0-4540-9324-0f9feadc061a)
#### 1. Media Player
This integrated tool enables you to play audio and video files within the platform.
#### 2. Edit Profile Name
This feature allows you to change your profile name. 
#### 3. Search Bar
The Search Bar is a powerful utility for quickly searching specific uploaded content by title, address, tags, creator, or description.  
#### 4. Play Audio File
Allows you to listen to audio files through the media player.
#### 5. Edit Uploaded Content
Gives you the capability to modify and update the title and description previously uploaded files. 
#### 6. Delete Upload
This option lets you permanently remove an uploaded file.
#### 7. Browse Uploaded Pages
Enables you to navigate through your uploaded content across different pages.
#### 8. Toggle Visibility
A privacy control feature that allows you to switch the visibility of your uploads between public and private. 
#### 9. Delete Image
This functionality enables the permanent deletion of an image you've uploaded in your uploaded content.
#### 10. User Menu
Your personal navigation area where you can access your inbox, go to the home page, switch to the admin view, or log out of your account. 
#### 11. Saved Favorites 
A dedicated space for all the content you have bookmarked. 
#### 12. User Uploads
This section displays all content you have uploaded, serving as a central repository for managing and reviewing your contributions to the platform.
