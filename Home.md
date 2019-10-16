Welcome to the rnaseq_tutorial wiki!

### First things first 
For this tutorial, you will be using either your own Biowulf account, or a student account. 

1. See the instructor to get the login and password for a student account.

2. You will work in the /data directory of your account (or the student account). Use the cd command to change to the /data directory. If you don't know the cd command, do the "Unix Bootcamp" before going any further.

3. After you have logged into Biowulf, use the "sinteractive" command to start an interactive session. 

### Logging into Biowulf from a Windows PC
1. If you are using a Windows PC, you will need to download and install the PuTTy program (32 for 64 bit, check your machine to see which one you need). [https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)
2. After installing PuTTy, click on the desktop icon. A graphical interface will come up. Where it says "Host Name (or IP address) type "biowulf.nih.gov" (without the quotes). Leave the Port set at "22", and make sure the Connection Type is set to "SSH". 

### Logging into Biowulf from a Mac
1. If you are on a Mac, you do not need PuTTy. Find the program "Terminal" on your machine, and enter the following statement at the prompt:
ssh username@biowulf.nih.gov
where "username" is either your NIH/Biowulf login or your student number (student1, student2, etc.)
2. If this is your first time logging into Biowulf, you will see a warning statement with a yes/no choice. Choose "yes".
3. Type in your password at the prompt. **NOTE: The cursor will not move as you type your password!** Don't let this fool you. Type your password in once and hit "return/enter".