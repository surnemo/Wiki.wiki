Application Info

Vendor : [HotDocs Limited](http://www.hotdocs.com/)

Application Type : Document automation

App-V Recipe :

1. Gather all documents related to the install (License Key, etc).
2. Customise the install/features and remove the PDF Driver and Tutorial Files.
3. Launch the application during sequencing to capture first-run items/objects.
4. Select "Customize" after continuing through the defaults to modify the package.
5. Force applications to be fully downloaded and allow to run on any operating system and continue modifying the package.
6. Under "Advanced", select all three check boxes.
7. GO to Virtual Registry and Remove all keys under the "USER\CUSID\Software\HotDocs\HotDocs\Locations" key.
8. Do the same with "Recent".
9. Remove "Document Files" and "Template Files" from within the "Window\Word Proc\Word 2010" key.
10. Perform the same action on the "Spelling" sub key as well.