# Google Map Application #

### Team Details ###

Greg Brown & Muhammad Ali

Links:

[Greg's Video](https://www.youtube.com/watch?v=p9WUcHq7O-k)

[Muhammad's Wiki](https://github.com/macgenius27/CS551_team_ICP/wiki/ICP_ASSIGMENT-5)

### Objective ###

Modify the provided MyMapsActivity class to display user’s current location with a marker on the map along with coordinate details (lat,long)

### Approach ###

In order to dynamically get the users location we need access to the google Maps API.  We get the API key for google maps in a very similar way to previous ICPs and we set the API key in 'res/values/strings.xml'
```xml
<string name="google_maps_key">[FAKED-KEY]-SyACCzHmPrwpw9g11peiFq6bTObUtMA6EEg</string>
```
We also specified the API key in gradle.properties (please note I have edited these keys as accessing this API required me to provide credit card information)
```text
GOOGLE_MAPS_API_KEY=[FAKED-KEY]-SyACCzHmPrwpw9g11peiFq6bTObUtMA6EEg
```

Next I was required to install Google Play Services
![Google Play Services Installation](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-5/Images/GooglePlayServices.png)

An at this point we have almost addressed all of the little 'fiddly-bits' that need to be addressed.  The last one was the make sure that the following line was included in the manifest:
```xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

Now we are all set to start modifying the MyMapActivity.java file.

First we will use some variables a few of we add to the file before onCreate()

```java
    private FusedLocationProviderClient mFusedLocationClient;
    Location currLoc;

    private static final int REQUEST_LOCATION_PERMISSION = 1;
```

Now, the first thing our application will do--after onCreate(),where we set up variables we will need including some mentioned above--is run onMapReady() using the Google Map that was created.  The only changes I made to this method were removing the dummy code provided, having it print out a message, that loading was successful (specifically a 'Toast' message), and calling getLocation().

```java
	public void onMapReady (GoogleMap googleMap){
            mMap = googleMap;
            if (mMap != null) {
                // Map is ready
                Toast.makeText(this, "Map Fragment loaded!", Toast.LENGTH_SHORT).show();
                getLocation();
            } else {
                Toast.makeText(this, "Error: map was null!", Toast.LENGTH_SHORT).show();
            }
	}
```

In getLocation() I first check if we have received the necessary permissions.  If we have then we use our mFusedLocationClient to getLastLocation().  If this fails an error message is printed, and if it succeeds this function calls updateLocation() passing the location received during the success of getLastLocation().

```java
    private void getLocation() {
        if (ActivityCompat.checkSelfPermission(this,
                android.Manifest.permission.ACCESS_FINE_LOCATION)
                != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this, new String[]
                            {android.Manifest.permission.ACCESS_FINE_LOCATION},
                    REQUEST_LOCATION_PERMISSION);
        } else {
            mFusedLocationClient.getLastLocation().addOnSuccessListener(
                    new OnSuccessListener<Location>() {
                        @Override
                        public void onSuccess(Location location) {
                            if (location != null) {
                                updateLocation(location);
                            } else {
                                System.out.println("Error: location was null");
                            }
                        }
                    }).addOnFailureListener(new OnFailureListener() {
                    @Override
                    public void onFailure(@NonNull Exception e) {
                        Log.d("MapDemoActivity", "Error trying to get last GPS location");
                        e.printStackTrace();
                    }
                });

        }
    }
```

In updateLocation(), supposing we got here with a valid location, we only need to create a LatLng from the location received, add a marker to the map at that location, and move the camera to that location. 

```java
    public void updateLocation(Location location){
        if (location == null) {
            //System.out.println("Error Location is null!");
            return;
        }
        // Report to the UI that the location was updated
        LatLng userLoc = new LatLng(location.getLatitude(), location.getLongitude());
        currLoc = location;
        String str = "Your Location: " +
                Double.toString(location.getLatitude()) + "," +
                Double.toString(location.getLongitude());
        Toast.makeText(this, str, Toast.LENGTH_LONG).show();
        //System.out.println("Lat, Long:\t"+ userLoc.latitude + ", " + userLoc.longitude);
        mMap.addMarker(new MarkerOptions().position(userLoc).title("You Are Here!")).showInfoWindow();
        mMap.animateCamera(CameraUpdateFactory.newLatLngZoom(userLoc, 15.0f));
    }
```

All-in-all the program logic was fairly straight forward.  Below is a screenshot of the code and the app, just initiated.

![Full Screenshot](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-5/Images/full%20screenshot.png)


### Input-Output ###

The input to this function comes from the device itself.  In my case the device provided the following location:

Longitude: -94.5766
Latitude: 39.0513

...and the below image shows the output.

![Output](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-5/Images/Output.png)

### Conclusion ###

In this lesson learned about setting up the manifest with the necessary user permissions for an android application, about use of fragments, abd about flow within an activity.  Through the use of this knowledge we accessed location data from android device and displayed on map.

### References ###

CS5551-Tutorial-V Source Code and PPT

[Google Developer Training WalkMyAndroid Tutorial](https://google-developer-training.gitbooks.io/android-developer-advanced-course-practicals/unit-4-add-geo-features-to-your-apps/lesson-7-location/7-1-p-use-the-device-location/7-1-p-use-the-device-location.html)

[Google Maps Platform Guide](https://developers.google.com/maps/documentation/android-sdk/current-place-tutorial)
