# Android Translate App #

### Team Details ###

Greg Brown & Muhammad Ali

Links:

[Greg's content_translate.xml](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-4/TranslateApp/app/src/main/res/layout/content_translate.xml)

[Greg's LoginActivity.java](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-4/TranslateApp/app/src/main/java/tutorial/cs5551/com/translateapp/LoginActivity.java)

[Greg's TranslateActivity.java](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-4/TranslateApp/app/src/main/java/tutorial/cs5551/com/translateapp/TranslateActivity.java)

[Greg's Video](https://youtu.be/Epmo6jNVXk4)

[Muhammad's Wiki](https://github.com/macgenius27/CS551_team_ICP/wiki/ICP_ASSIGMENT-4)

### Objective ###

1. Change the login username and password validation to your name and password.
2. Update Translate activity to enable user to select any available language as source and target.
3. Create a logout button in translate page to take back the user to login page.

### Approach ###

To complete the first objective we only need to change the two strings to which the userName and Password are compared to.  In the provided source code these start as "Admin" and "Admin".  Below you can see that I changed them toe "gbkhv" and "PW4cs5551".

```java
boolean validationFlag = false;
        //Verify if the username and password are not empty.
        if(!userName.isEmpty() && !password.isEmpty()) {
            if(userName.equals("gbkhv") && password.equals("PW4cs5551")) {
                validationFlag = true;
            }
        }
```

As you can see in the [content_login.xml](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-4/TranslateApp/app/src/main/res/layout/content_login.xml) when the Sign On button is clicked (onClick()) the checkCredentials() function from ActivityLogin.java (linked at top) is called.  This is the function we were editing above.  If the correct user name and password are entered this 'validationFlag' will be 'true' and so the following lines which redirect to the TranslateActivity.

```java
            Intent redirect = new Intent(LoginActivity.this, TranslateActivity.class);
            startActivity(redirect);
```

Next, in order to complete objective 2, I'll need to add two spinners to the content_translate.xml 

```xml
       <LinearLayout
            android:id="@+id/setLang"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_weight="0.04"
            android:orientation="horizontal">

            <Spinner
                android:id="@+id/fromLang"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_weight="1" />

            <Spinner
                android:id="@+id/toLang"
                android:layout_width="match_parent"
                android:layout_height="wrap_content"
                android:layout_weight="1" />
        </LinearLayout>
```
In order to get them to appear side by side, we add them to a horizontal linear layout.  Next we need to set up these Spinners in TranslateActivity.java.  First we import the Spinner and ArrayAdapter...

```java
import android.widget.ArrayAdapter;
import android.widget.Spinner;
```

...and then add two Spinners, corresponding to those we added to the xml, and string arrays of the language names and language codes.  These arrays are populated with the names and codes from the assignment (alphabetized).

```java
    Spinner fromLang, toLang;
    String[] langNames = {"Afrikaans", "Albanian", "Amharic", ...,  "Xhosa", "Yiddish"};
    String[] langCodes = {"af", "sq", "am", ..., "xh", "yi"};
```

Next we need to set up the spinners within the onCreate() function.  This involves identifying the spinners from the xml, setting up an ArrayAdapter to provide the names from langNames[] to the spinners, and finally providing that ArrayAdapter to the spinners.

```java
        fromLang = (Spinner) findViewById(R.id.fromLang);
        toLang = (Spinner) findViewById(R.id.toLang);
        ArrayAdapter<String> a = new ArrayAdapter<String>(this, android.R.layout.simple_spinner_item, langNames);
        a.setDropDownViewResource(android.R.layout.simple_spinner_dropdown_item); // The drop down view
        fromLang.setAdapter(a);
        toLang.setAdapter(a);
```
At this point our spinners are visible and show the language names we can select, so next we need to pass the language codes along in the request.  To do this we two string variables to the class TranslateActivity...

```java
    String f, t;
```
... and  add the following lines of code to translateText().
```java
        f = langCodes[fromLang.getSelectedItemPosition()];
        t = langCodes[toLang.getSelectedItemPosition()];
        String getURL = "https://translate.yandex.net/api/v1.5/tr.json/translate?" +
                "key=trnsl.1.1.20151023T145251Z.bf1ca7097253ff7e." +
                "c0b0a88bea31ba51f72504cc0cc42cf891ed90d2&text=" + sourceText +"&" +
                "lang=" + f + "-" + t + "&[format=plain]&[options=1]&[callback=set]";
```
This code simply puts the code at the same position as the selected language from the spinners into the f and t strings and puts those strings, rather than "en-es", in the url which will be used in the request.  See TranslateActivity.java (linked at top).

Lastly, in order to complete objective 3, we need to add a button to content_translate.xml.  I have used similar formatting to the 'Convert' button (though I changed that button name to 'Translate').
```xml
        <Button
            android:id="@+id/logout"
            style="@style/Base.Widget.AppCompat.Button"
            android:layout_width="118dp"
            android:layout_height="wrap_content"
            android:layout_gravity="center_horizontal"
            android:layout_marginTop="20dp"
            android:onClick="logout"
            android:text="Logout"
            android:textColor="#000787" />
```
As you can see when clicked this button runs logout() in TranslateActivity.java, so we need to create that function.  All logout() needs to do is redirect back to the LoginActivity.

```java
    public void logout(View v) {
        Intent redirect = new Intent(TranslateActivity.this, LoginActivity.class);
        startActivity(redirect);
    }
```
Thus all the objectives are complete.

### Input-Output ###

In the video tested example of italian to japanese.  Below are a couple image examples of what the running code looks like:

![Login page](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-4/Wiki/Images/App1.png)

![Example input/output](https://github.com/toadSTL/CS5551_2-2_ICP/blob/master/ICP-4/Wiki/Images/TranslateApp.png)

### Conclusion ###

This programming assignment introduced programming for android, while still using what we have learned thusfar about requesting and receiving information from APIs.  Importantly, it was good practice in using Android Studio and especially with understanding Activities and Intents, and with using AVDs to test the code (Android Virtual Devices).  The actual program logic is fairly straight forward, though perhaps there are more efficient or better practice was to store the language names and codes than I have shown.

Below are screenshot of the final code:

![LoginActivity](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-4/Wiki/Images/screenshotLogin.png)

![TranslateActivity](https://raw.githubusercontent.com/toadSTL/CS5551_2-2_ICP/master/ICP-4/Wiki/Images/screenshotTranslate.png)

### References ###

CS5551-Tutorial-IV.ppt
In Class Exercise-4.docx

### Questions ###

1.Differentiate –Linear, Framed, Relative & Constrained layouts

Linear layout aligns all contents either into one vertical column or one horizontal row.

Framed layout blocks out an area on the screen to show a single item.  All children will overlap and the size will be the size of the largest child so it is recommended to only have one child.

In a Relative Layout the positions of the children can be described either relative to one another or relative to the parent.

Constrained layout is similar to Relative layout, in that positions of children can be defined relatively but constrained layout is more flexible and offers a bias which can be used to position relative to the parent based on percentages.

2.Differentiate –implicit and explicit intent

Explicit intents call specific (specified components) e.g. 
```java
Intent redirect = new Intent(LoginActivity.this, TranslateActivity.class)
```
Implicit intents may not specify a component and instead specify an action and the data to perform the action.

3.Do the android apps have main() –Justify your answer in either case

Android apps us a modified runtime environment.  Instead of a main() function, Android environment finds the Launcher activity and begins from the onCreate() function of specified Launcher (specified in the manifest).