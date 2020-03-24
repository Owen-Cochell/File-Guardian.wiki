# Let's be honest...
  Look, lets be honest. File Guardian is NOT a foolproof way of securing your files. It uses no encryption, or proprietary means of hiding files. It uses SYSTEM COMMANDS to add the attributes "hidden" and "system" to directories. These attributes can be removed with one command:
> attrib -h -s  (FILE_NAME)

  For one, this means file recovery is very simple. If you forget your password, then you can do some finagling in the command prompt and easily recover your files. BUT, if someone really wanted to break in, and they knew how to do it, it would be easy to access your sensitive files.

# Why would anybody use this anyway?
  To put it quite simply, convenience. This application is the download-and-go type of deal, and it works flawlessly without installing anything. Also, this script is meant to stop the AVERAGE USER. A average user will(probably) not be able to break this script. The Government will. Cyber-security experts will. Heck, anybody who knows how to use the "dir" command will have a pretty good shot at breaking into your files. This is just to stop normal users. With that out of the way, let's go over some ways to secure File Guardian.

# Best Security Practices

## Changing File Guardian to Executable/Setting Permissions

  This file is kept in batch format for editing purposes. For this reason, it is one of the major flaws of this script, as users who know how to right click can have the option to edit File Guardian. They can then see your password in clear text(or re-write it to display your password), or the path to the password location. Putting permissions, like restricting read and write, would be a good idea. Change it so that only your user can read/write, or make it so that only the admin can read/write(You will have run this script as admin). A very good article or permissions can be found [here](https://answers.microsoft.com/en-us/windows/forum/windows_10-files-winpc/give-permissions-to-files-and-folders-in-windows/78ee562c-a21f-4a32-8691-73aac1415373). You can also covert File Guardian to an executable. Their are websites that can do it, or you can make a windows self-extracting file. Cool article on that [here](https://www.installpackbuilder.com/explorer-menu-extension).

NOTE: YOU WILL NOT BE ABLE TO EDIT THE FILE ONCE IT IS AN EXECUTABLE.

NOTE: IF YOU MAKE FILE GUARDIAN A SELF_EXTRACTING EXECUTABLE, then you will need to change the path to the target directory, because the actual file is extracted to the users "temp" directory.

## Using Code Blocks
  If you enable the "oneblock" variable(Check out "General Usage" page for more info), then you have the option to set different passwords depending on the directory status. The framework is there, so check out the source!

## Using Text Documents
  This was mentioned briefly, but you have the option for File Guardian to get it's password form a text document, instead of having the password displayed in clear-text. This is great if you set permissions on the text document. Another option is storing the text document in the target directory. You can configure it so that even while the directory is locked, the script can look for the text document inside. You can configure it it like this:

1. Turn on "oneblock" feature
2. Go to ":open", and go through the procedures to have the script check a text document for the password(How to do this is mentioned earlier in this article).
3. Type in the path of text document, using the "unlocked" variable.
> C:\Users\Desktop\\%unlocked%\password.txt
 
4. Repeat steps 2-3, except under the ":closed" block, and replace "%unocked% with "%locked%".

# Conclusion
  Following these steps should ensure the protection of your sensitive files. Thank you!   


 