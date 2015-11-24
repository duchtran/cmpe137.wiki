# Product Functions

## Back-end Server (Duc)

### Data Structure

1. user data (ID/name/password/friend/album...)
2. album data (ID/name/description/shared_or_owned/photo...)
3. photo data (ID/name/notes/location/comments...)

### Database

database for the above data.

### Interface

the interface of above data.

enable front-end get and set specific data.

## Front-end User related (Ai)

### Splash Screen

show the name of application and the names of team members.

### Login Screen (ElbrusActivity)

login with user’s facebook account and enter Album Overview Screen.

### Invite Screen (InviteActivity)

invite user’s friends in the facebook.

### Album Share Screen (AlbumShareActivity)

share photos with one or more friends.

## Front-end Album related (Yunfan)

### Album Overview Screen (AlbumActivity)

show the username, the user’s albums and the sharing albums.

1. enter Invite Screen to invite friends.
2. enter Album Create Screen. to create new album.
3. enter Photo Search Screen to search photos.
4. enter Album Detail Screen to see photos in the album.

### Album Create Screen (AlbumCreateActivity)

create album with name and description

### Album Detail Screen (AlbumDetailActivity)

view or edit the name, description and the photos of this album.

1. enter Album Share Screen to share this album.
2. enter Photo Create Screen to create a new photo in this album.
3. enter Photo Detail Screen to see the photo.

## Front-end Photo related (Jon)

### Photo Create Screen (PhotoCreateActivity)

selection photo and enter the notes and location.

### Photo Detail Screen (PhotoDetailActivity)

view the photo and its comments or add new comments.

### Photo Search Screen (PhotoSearchActivity)

search keywords in the name and description.