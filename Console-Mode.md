## Introduction
The script carries additional functionality that allows the script to run in console mode, i.e. imputing parameters directly in a console rather than invoking the script each time.

:warning: Please note this functionality is experimental and it is not meant for production purposes. It was created while doing a lab on REST API and we decided to publish it so that it serves as a code example. 

## Starting the console
To start the console, we will invoke the argument `--console`
#### Example
```
./myacclaro.sh --console
```

### Available options
By typing `help` we will get on screen the available options for the console. Additional, the console supports navigation through the filesystem and basic bash parameters: `ls`, `cd`, `pwd`, `grep`, `find`, `cat`, `less`; `[CTRL+C]` is captured by this script and behaves in the same way as it would do in bash. 

:information_source: All file paths needed by the console are relative to the working directory, so the user can navigate to the directory of his/her convenience while running the console. 

#### Example:
```
MyAcclaro@test.acclaro.com> pwd
/home/user
MyAcclaro@test.acclaro.com> ls
test
MyAcclaro@test.acclaro.com> cd test
MyAcclaro@test.acclaro.com> pwd
/home/user/test
MyAcclaro@test.acclaro.com> ls
mySourceFile.docx
MyAcclaro@test.acclaro.com> send-file 15554 en-us de-de ./mySourceFile.docx
```

## Using the console
### Logging in
In order for the script to run, we need to set the domain of the MyAcclaro instance we will be connecting to and the API key. For this, the console mode has an interactive login which will prompt for these values and store these in memory to be used along the console session. These variables will be flushed once the script is terminated. 

#### Example
```
MyAcclaro@DISCONNECTED>login
Please enter the MyAcclaro domain: test.acclaro.com
Please paste your API key here: ep98r74985hkjdsafh21439857dlkjsafhdlkasjfho9843q25ryghadsl9o23r4ej
2021-09-09 16:12:56 :: [SUCCESS] - Welcome back User!
MyAcclaro@test.acclaro.com>
```

The rest of the commands can be ran directly after login, and there will be no need to input the API key or the domain again. 

### Create an Order
First of all we need to create an Order and set a name for it
#### Example
```
MyAcclaro@test.acclaro.com>create-order "My first Order"
...
```

### Add files to the Order
Now we will add source files to the given Order, which is the source content to be translated
#### Example
```
MyAcclaro@test.acclaro.com>send-file ... en-us de-de ./mySourceFile.docx
...
```
Please check the [example above](https://github.com/AcclaroInc/AcclaroAPI-Toolkits-Bash/wiki/Console-Mode#example-1) regarding the navigation options

### Submit the Order for translation
Once we have added the files we want to translate, we will submit the Order for translation
#### Example
```
MyAcclaro@test.acclaro.com>submit-order ...
...
```
### Checking for the Order Status
We can query for all Order statuses or for one specific Order status when needed
#### Example for all Orders
```
MyAcclaro@test.acclaro.com>get-all-order-details
...
```
#### Example for one Order
```
MyAcclaro@test.acclaro.com>get-order-details ...
...
```