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
7. Remove the "AppData" registry key from the package
8. GO to Virtual Registry and Remove all keys under the "USER\CUSID\Software\HotDocs\HotDocs\Locations" key.
9. Do the same with "Recent".
10. Remove "Document Files" and "Template Files" from within the "Window\Word Proc\Word 2010" key.
11. Perform the same action on the "Spelling" sub key as well.
12. Within RES, create a process interception script to create the registry keys that were deleted.