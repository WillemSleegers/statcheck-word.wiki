Thank you for helping us improve the statcheck Word add-in by wanting to test it out! We want to make this as easy for you as possible, so below we provide some useful information about how to get started.

# Installation

To test the add-in, you need to install add-in on your computer. This means you first need a manifest file. This is the file that represents the add-in and will need to be installed on your computer. Unfortunately, GitHub does not let you download individual files very easily, so the best way is to download all the files of this repository. You can do that by going to the Code page of this repository, click on the Code button, and then on 'Download ZIP'. Alternatively, you can click [here](https://github.com/WillemSleegers/statcheck-word/archive/master.zip).

Once the ZIP file is downloaded, unzip it, and navigate to the manifests folder. Here you will find multiple manifest files. The one we want you to use for testing is called 'manifest-uvt-test.xml'.

The next step is to install the manifest file so that Word knows where to find it. This differs depending on whether you use Mac or Windows.

## Mac

You can find instructions on how to install the manifest file [here](https://docs.microsoft.com/en-us/office/dev/add-ins/testing/sideload-an-office-add-in-on-ipad-and-mac#sideload-an-add-in-in-office-on-mac).

In short:
1. Go to `/Users/<username>/Library/Containers/com.microsoft.Word/Data/Documents/` and open the folder called 'wef'. If the folder does not exist, create it with a right-click in the folder and select 'New Folder'. 
2. Move or copy the manifest file into this folder
3. Open Word, or restart Word if it was open
4. In Word, choose Insert > Add-ins > My Add-ins (click on the drop-down menu), and then choose the add-in. It should be titled 'statcheck-uvt-test'.

## Windows

# Instructions

- We are primarily interested in the functionality of the app. In other words, does it work? 
- Use the test document to play around with the add-in
- Use one of your own manuscripts to test out the add-in

Additionally, we are interested in whether it is clear how you should use the app and interpret the output. 

What should you do if you found an issue?

- Go to the Issues page here on Github. Check if your issue is already among the reported issues. If not, click on New Issue to report yours. 
- When creating an issue, please report the necessary steps to reproduce the issue if possible. Let us know what you expected to see and what happens instead.

