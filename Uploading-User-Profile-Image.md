All the additional code implemented for Uploading User Profile Image are on this branch: 
- **Uploading User Profile Image**

**#TODO**: Image styling and rendering the image without having to refresh the page. (This is to be found in the Account.js file)

<strong> upload </strong>: POST - <code>/api/user/profile_image/upload</code>

<ins>input</ins>

- Image: Image
 
<ins>result</ins>

- on success, "Successfully added image name to user model.":
    - fieldname: 'myImage',
    - originalname: 'minion.jpg',
    - encoding: '7bit',
    - mimetype: 'image/jpeg',
    - destination: './client/public/images',
    - filename: 'IMAGE-1587958383897.jpg',
    - path: 'client/public/images/IMAGE-1587958383897.jpg',
    - size: 29833


- on failure, 'ERROR!'