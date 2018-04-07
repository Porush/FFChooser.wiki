Welcome to the FFChooser wiki!

# # Installation
Add this to your root build.gradle file under repositories:

```Gradle
allprojects {
	repositories {
		maven { url "https://jitpack.io" }
	}
}
```

Add this to your app level build.gradle as dependency:
```Gradle
compile 'com.github.Porush:FFChooser:v0.1-alpha'
```

# # Use
```Java
FFChooser ffChooser = new FFChooser(MainActivity.this, FFChooser.Select_Type_File);
ffChooser.setShowHidden(true);
ffChooser.setShowThumbnails(true);
ffChooser.setMultiSelect(true);
ffChooser.setOnSelectListener(new FFChooser.OnSelectListener() {
        @Override
        public void onSelect(int type, String path) {
                switch (type) {
                        case FFChooser.Type_None:
                                // Canceled
                                break;
                        case FFChooser.Type_Local_Storage:
                                break;
                        case FFChooser.Type_Google_Drive_Storage:
                                break;
                        case FFChooser.Type_One_Drive_Storage:
                                break;
                }
        }
});
ffChooser.show();
```