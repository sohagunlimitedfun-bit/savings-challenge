Android launcher icon files for 365 Days Savings Challenge

1. Upload the five mipmap-* folders into:
   app/src/main/res/

2. In app/src/main/AndroidManifest.xml, add these attributes inside <application>:
   android:icon="@mipmap/ic_launcher"
   android:roundIcon="@mipmap/ic_launcher_round"

Keep the existing android:label, theme, and activity settings unchanged.
