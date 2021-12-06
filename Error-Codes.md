<div align="center">
<h1>Error Codes</h1>
This page will tell you a little info about the Error Codes and what the cause of the Problems also helps to troubleshoot it.<br>
<b>Cool isn't it?</b>
</div>

## Input Errors

<div align="center">

Error Code  | Description | Troubleshoot
------------- | ------------- | -------------
#1a  | The input is Empty. | You Probably Missed something
#2a  | The input have Punctuations or Unidentified Strings. | Don't Put all of these in the Input<br> **!@#\$%^\&*()_€£¥₩÷×~`¡¿<>%+{}**
#3a  | The input is Not a Number. | It's obvious right? **Don't put Non-Numbers** or this error will appear.
#4a  | The input is Out of Bounds between the Range. | Putting Non Existence Episode equals Error

</div>

## Package Errors

<div align="center">

Error Code  | Description | Troubleshoot
------------- | ------------- | -------------
#1b  |  The Specific Package is not installed on your Machine. | One of the Dependecies not Installed, try `apt install <package-name>`

</div>

## Indexing Errors

<div align="center">

Error Code  | Description | Troubleshoot
------------- | ------------- | -------------
#1c  |  Search Results Not Found. | Search for Other Anime
#2c  |  The Episode Not Found. | Search for the Listing of the Episodes

</div>

## Server Errors

<div align="center">

Error Code  | Description | Troubleshoot
------------- | ------------- | -------------
#1d  |  The Index Not Found. | This is a Problem From Database, Probably Search for Other Anime
#2d  |  The Request was Blocked. | Try Another Server, present `-t [server]` flag.
#3d  |  Server Not Found | Try Another Server, present `-t [server]` flag.
#4d  |  File Deleted by Webmaster | You Can't, It's Already Deleted.

</div>

## Config Errors <sub><sup><sub>/etc/emina/down.conf</sub></sup></sub>

<div align="center">

Error Code  | Description | Troubleshoot
------------- | ------------- | -------------
#1e  |  Unidentified or Invalid Value | Read the README for valid values for the Variables in Config Files
#2e  |  The Value is not Available | Try another value, this error will appear on Quality `Low`

</div>

## Argument Errors

<div align="center">

Error Code  | Description | Troubleshoot
------------- | ------------- | -------------
#1f  |  Invalid type of Mode or Quality in "-m, -q" Option | Read `README.md`
#2f  |  Arguments Presented but the Value is Empty | A mistake happens when you close quoting nothing Ex. `""`
#3f  |  The Value is not Specified | The Argument does not have Value, Ex. **`-s -e 1`** basically the `-s` flag must have value by quoting it `-s "Kaguya-Sama"`
#4f  |  Invalid Argument | Read `README.md` for listing of available Arguments 

</div>

## Permission Errors

<div align="center">

Error Code  | Description | Troubleshoot
------------- | ------------- | -------------
#1g  |  Permission Denied (Requires Root) | Simply give **Root** permission if needed by typing `sudo emina-cli`

</div>

## Exit Codes
<div align="center">

Exit Code  | Description
------------- | -------------
0  |  No Error
1  |  Input Errors
2  |  Package Errors
3  |  Indexing Errors
4  |  Server Errors
5  |  Config Errors
6  |  Argument Errors
7  |  Permission Errors

</div>
