# Introduction
  Congratulations! You are now in possession of the hottest new script, File Guardian! Now, the only thing you need to do is configure it for your needs. Each Option will be will be mentioned here, from options in the script, to options in the source code.

# Options in-script
  While running this script, you will come across many different options in the script. This section of this article will be explaining all of the features of File Guardian.

## [A]: Unlock Directory
  This option is for unlocking your directory. Very self-explanatory. If an error occurs, you may see a screen like:

> +=======================================================+
> 
> There was an error in unlocking/locking the flash drive.
> The error should be displayed above.
> Please check for a possible solution.
> 
> +=======================================================+

This means that an error has occurred upon attempting to unlock/lock flash drive. I would recommend doing some research on your own(Google is your best friend here!). Remember, the command being used to "lock" the files is the "attrib" command, and we are adding the attributes "hidden", and "system" to the directory. Command:
> attrib -h -s (FILE_NAME)

Just look up some examples, and you should be able to figure it out. Remember, if you have any questions, feel free to open an issue!

## [B]: Lock Directory
  This option is for locking your directory. Again, very self-explanatory. See above for error details.

## [C]: Create Directory
   This option is for creating a directory to be locked/unlocked. You will need to confirm that you want to continue with the process. Also, you will see a warning if you already have a locked/unlocked directory of the same name. Making a new one would cause problems and might cause you to lose some data.

## [D]: Info
   This option takes you to the info screen. Not a big deal really, just some credits and some info(duh). 

## [E]: Exit
   This option exits the script. Don't think I need to elaborate.

# Options in-source
   These options are located in the source code of File Guardian. These are some of the most important options, as they have a major effect on the running of the script. 

## Name
   Your name is stored in the "name" variable. Don't use special characters, as these will probably break the script.

## Name of files
   The name of the directories will be stored in "locked" and "unlocked". These are important to get correct, as the script will be looking for the names defined in these variables. The name of the directory when unlocked will be stored in "unlocked", and the name of when it's locked will be stored in "locked".

## Custom Path
   The option to prompt the user for the path of the directory to lock/unlock will be stored in the "arc" variable. 0 to not ask(If target directory is in the same directory as File Guardian), 1 to ask for custom path(Good for if the targeted directory is NOT in the same directory as File Guardian).

## Executing code based on file status
   The option to execute different blocks of code based on the directory status is stored in the "oneblock" variable. If 0, then the same code will run regardless of directory status. if 1, then different blocks will be executed depending on status of targeted directory. Code under ":open" will run if the directory is unlocked, and code under ":closed" will run if the targeted directory is locked.

## Banner

  The option to display a banner is stored in the "banner" variable.  If 0, then banner will be displayed. If 1, then the banner will NOT be displayed(Why would you do this?).

## Password
  The password will be kept in the "var" variable. The password is defined in ":onepass" and ":open" and ":closed"(Great if you want different blocks to be executed depending on directory status). You can also have the password be defined in a text document. If so, you must comment-out 
> set var=(PASSWORD_HERE)

(This can be done by putting "::" in front of the line), and un-comment 
> set /p var=<(PATH_TO_FILE_NAME) 

The file containing the password MUST be a text document, and it MUST contain ONLY the password.

# Conclusion
  That was a complete overview of all the options available to you. Thank you for reading! 