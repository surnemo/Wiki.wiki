This Sysinternals tool is quite helpful and handy for a few reasons;

[Download latest here](https://technet.microsoft.com/en-us/library/bb896645.aspx)

- Determine what process/files are being written to where and what files are being accessed.
- Help refine preferences for non-persistent environments where user preferences need to be retained across multiple VMs.
- Block/Remove files/Edit registry keys after installations on user desktop.

What to typically set as a filter for application scanning before further refining;

- Path is %appdata%
- Path is HKCU\Software
- Process name is "<application>.exe"


Refine your filter after you've gathered more information and you may have to rerun the scan a few times to capture all data in reference to the application.