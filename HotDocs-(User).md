Application Info

Vendor : [HotDocs Limited](http://www.hotdocs.com/)

Application Type : Document automation

App-V Recipe :

1. Gather all documents related to the install (License Key, etc).
2. Install to the default location.
3. Launch the application during sequencing to capture first-run items/objects.
4. Select "Customize" after continuing through the defaults to modify the package.
5. Force applications to be fully downloaded and allow to run on any operating system and continue modifying the package.
6. Exclude LocalAppData from package
7. Under "Advanced", select all three check boxes.
8. Under "Common Documents", Add "HotDocs" and it's children to "Merge with Local Directory"
9. Save the package and deploy.