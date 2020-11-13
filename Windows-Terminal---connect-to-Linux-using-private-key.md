	1. Generate a private key with PuTTY Ken:



	2. Export the key in OpenSSH key format:


	3. We need to change permissions on SSH key only to allow current user (replace c:\Certs\private.key with the path to your private key):
icacls c:\Certs\private.key /inheritance:r
icacls c:\Certs\private.key /grant:r "%username%":"(R)"

In Windows Terminal we need to edit the settings:



	4. Add the following entry in profile list (you can replace "azureuser" with your user and the path to your private key):
,
      {
        "guid": "{a7c98edb-0d21-43b3-ab58-2c789fcfeb04}",
        "name": "Ubuntu18",
        "icon": "ms-appx:///ProfileIcons/{9acb9455-ca41-5af7-950f-6bca1bc9722f}.png",
        "commandline": "ssh 20.56.137.38 -p 22 -l azureuser -i C:/Certs/private.key"
      }

To increase the buffer size add the following:
  // set Screen buffer size to 10 MB
  "screenBufferSize": 10485760,



	5. Restart Windows terminal and connect to Linux
	
	
	
