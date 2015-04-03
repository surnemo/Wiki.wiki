Application Info

Vendor : [Adobe](http://www.adobe.com/)

Application Type : Vector image manipulation/creation.

App-V Steps :

Prepackage the application using the Adobe Tools to create the install .msi

Install the msi via the sequencer

Run Illustrator from the "first use task" menu and hide the "What's New" pop up

Exit Illustrator and continue to customize the package.

Check all boxes under "Advanced"

Remove "AppData" from the package files

Change the following D_WORD vaule to "4" (HKLM:\System\CurrentControlSet\services\AdobeUpdateService\Start). You may have to delete the subkey and create a new subkey to be injected on start up for the application.

Save and test the package.

