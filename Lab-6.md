##Question 1:
Create a signup page with Basic details like First name, Last name, Image, Address etc. Image should be populated by using Camera or Gallery. Address should be populated using Location Manager. 

**************************
##Screenshot:
###Signup Page:
Created a signup page with basic details like Full Name, Username, Password, Email and address. Address has been populated using Location Manager. The getFromLocation() method provided by the Geocoder class accepts a latitude and longitude, and returns a list of addresses. 

<img src="https://github.com/bharathkumarna/ase_labassignments/blob/master/Lab-6/documentation/Signup.png" height=500>
###Dialog Box:
Once the user selects the image button, a dialog Box is shown to user with options such as Take photo and Choose from Gallery by creating AlertDialog.

<img src="https://github.com/bharathkumarna/ase_labassignments/blob/master/Lab-6/documentation/Builder.png" height=500>
###Get Image from Camera:
Once the user selects the 'Take photo' option, we use MediaStore.ACTION_IMAGE_CAPTURE for camera activity and by passing the cameraIntent in method startActivityForResult() which will return the image capture by camera.

<img src="https://github.com/bharathkumarna/ase_labassignments/blob/master/Lab-6/documentation/Camera_signup.png"height=500>
###Get Image from Gallery:
Once the user selects the 'Choose from gallery' option, we use Intent.ACTION_PICK to open gallery and select the desired image. Pass the galleryIntent in method startActivityForResult() which will return the selected image by the user.

<img src="https://github.com/bharathkumarna/ase_labassignments/blob/master/Lab-6/documentation/Gallery.png" height=500>
<img src="https://github.com/bharathkumarna/ase_labassignments/blob/master/Lab-6/documentation/Gallery_signup.png" height=500>

##Question 2:
After Signup, show an Activity named “Home” which has a Map with Custom Marker (Use the image from Signup form) at current location. 

**************************
##Screenshot:
Created Map Activity and used mMap.addMarker() method to add Custom Marker (used the image from signup form) at current location.
###Home Page:
<img src="https://github.com/bharathkumarna/ase_labassignments/blob/master/Lab-6/documentation/Camera_op.png" height=500>
<img src="https://github.com/bharathkumarna/ase_labassignments/blob/master/Lab-6/documentation/Gallery_op.png" height=500>
