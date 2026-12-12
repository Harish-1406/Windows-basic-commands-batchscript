# Windows-basic-commands-batchscript
Ex08-Windows-basic-commands-batchscript

# AIM:
To execute Windows basic commands and batch scripting

# DESIGN STEPS:

### Step 1:

Navigate to any Windows environment installed on the system or installed inside a virtual environment like virtual box/vmware 

### Step 2:

Write the Windows commands / batch file . Save each script in a file with a .bat extension. Ensure you have the necessary permissions to perform the operations. Adapt paths as needed based on your system configuration.
### Step 3:

Execute the necessary commands/batch file for the desired output. 




# WINDOWS COMMANDS:
## Exercise 1: Basic Directory and File Operations
Create a directory named "my-folder"

## COMMAND AND OUTPUT

Remove the directory "my-folder"

<img width="780" height="326" alt="image" src="https://github.com/user-attachments/assets/52468451-8bf7-4b67-b675-dd7f8e8eb856" />


## COMMAND AND OUTPUT

<img width="577" height="232" alt="image" src="https://github.com/user-attachments/assets/64f44f1a-ba21-42aa-90d4-31534bfdca89" />

Create the file Rose.txt

## COMMAND AND OUTPUT

<img width="732" height="113" alt="image" src="https://github.com/user-attachments/assets/33bbcf0c-0290-4748-a5ed-ef14cd124a3c" />


Create the file hello.txt using echo and redirection

## COMMAND AND OUTPUT

<img width="715" height="75" alt="image" src="https://github.com/user-attachments/assets/ecb9fab3-2d33-44b2-a2a3-94f59663492e" />


Copy the file hello.txt into the file hello1.txt

## COMMAND AND OUTPUT

<img width="587" height="41" alt="image" src="https://github.com/user-attachments/assets/fefb38d3-6d9b-4a30-819a-7dedd3813b5b" />


Remove the file hello1.txt

## COMMAND AND OUTPUT

<img width="526" height="175" alt="image" src="https://github.com/user-attachments/assets/48fec53c-f420-4d94-8ea5-8f0424b999e3" />


List out the file hello1.txt in the current directory

## COMMAND AND OUTPUT

<img width="705" height="747" alt="image" src="https://github.com/user-attachments/assets/f85d9b85-7f61-4bfa-92e4-5bc8e4f4eed9" />


List out all the associated file extensions 

## COMMAND AND OUTPUT

<img width="607" height="286" alt="image" src="https://github.com/user-attachments/assets/6d91a3cd-d46b-4439-bcff-35b759952fb4" />


Compare the file hello.txt and rose.txt

## COMMAND AND OUTPUT

## Exercise 2: Advanced Batch Scripting
Create a batch file named on the desktop. The batch file need to have a variable assigned with a desired name for ex. name="John" and display as "Hello, John".





## OUTPUT

<img width="423" height="100" alt="image" src="https://github.com/user-attachments/assets/efeca1cd-510b-4b1d-b6a6-d891d7871d19" />


Create a batch file  on the desktop that checks whether a user-input number is odd or not. The script should:
Prompt the user to enter a number.
Calculate the remainder when the number is divided by 2.
Display whether the number is odd or not.
Ask the user if they want to check another number.
Repeat the process if the user enters Y, and exit with a thank-you message if the user enters N.
Handle invalid inputs for the continuation prompt (Y/N) gracefully.



## OUTPUT

<img width="621" height="306" alt="image" src="https://github.com/user-attachments/assets/59321511-0c16-4ccb-9b8c-0ca875a732e4" />



Write a batch file that uses a FOR loop to iterate over a sequence of numbers (1 to 5) and displays each number with the label Number:. The output should pause at the end.




## OUTPUT

<img width="385" height="177" alt="image" src="https://github.com/user-attachments/assets/cc93d7ed-2e73-4b4e-b5f3-631a708683cc" />



Write a batch script to check whether a file named sample.txt exists in the current directory. If the file exists, display the message sample.txt exists. Otherwise, display sample.txt does not exist. Pause the script at the end to view the result.

Instructions:
Use the IF EXIST conditional statement.
Make sure the script works for files located in the same directory as the batch file.
Use pause to keep the command window open after displaying the message.
Expected Output (if the file exists):

## OUTPUT

<img width="658" height="237" alt="image" src="https://github.com/user-attachments/assets/b773df65-5b60-45d7-8da4-1d77b8884f58" />


Write a batch script that displays a simple menu with three options:
Say Hello – Displays the message Hello, World!
Create a File – Creates a file named newfile.txt with the content This is a new file
Exit – Exits the script with a goodbye message
The script should repeatedly display the menu until the user chooses to exit. Use goto statements to handle menu navigation.


## OUTPUT

<img width="431" height="422" alt="image" src="https://github.com/user-attachments/assets/e46d442f-4e31-4513-ac7e-bc9cf49f3ff5" />


# RESULT:
The commands/batch files are executed successfully.

