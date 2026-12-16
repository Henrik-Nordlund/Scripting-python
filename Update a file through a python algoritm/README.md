# IP Allow List Management

## Overview

This project demonstrates basic Python file manipulation and data processing through a security-related use case. The task is to update an IP allow list by removing addresses that are no longer authorized to access a restricted network.

The exercise was completed as part of the **Google Cybersecurity Professional Certificate** and demonstrates how Python can be used to read, process, filter, and update data stored in a text file.

## Scenario

A security professional at a healthcare organization maintains an IP allow list for a restricted network containing sensitive information.

When IP addresses no longer require access, they must be removed from the allow list. The task is to automate this update using Python.

## How It Works

The script performs the following steps:

1. **Define the input file** – Assign the name of the allow list file to a variable.
2. **Read the file** – Open the file and use `read()` to retrieve its contents.
3. **Convert the data** – Use `split()` to convert the file contents from a string into a list of IP addresses.
4. **Filter the list** – Iterate through the removal list and check whether each address exists in the allow list.
5. **Remove addresses** – Use `remove()` to delete addresses that are no longer authorized.
6. **Prepare the updated data** – Use `join()` to convert the updated list back into a newline-separated string.
7. **Write the changes** – Open the file in write mode and use `write()` to save the updated allow list.

<img width="1228" height="411" alt="Read the file contents" src="https://github.com/user-attachments/assets/6a939617-049b-4cfd-b9db-9e8dda638603" />       
Reading the allow list from a text file

<br>    

    

<img width="1136" height="501" alt="Convert the string into a list" src="https://github.com/user-attachments/assets/8844de2c-ec5f-42f5-97d5-4899f4822585" />         
Converting file contents into a list

<br>

        
<img width="773" height="221" alt="Remove IP addresses that are on the remove list" src="https://github.com/user-attachments/assets/99445bcd-d3c0-43da-8922-e42d68655acd" />     
Removing unauthorized IP addresses



## Python Concepts and Functions

| Concept | Purpose |
|---|---|
| Variables | Store the file name and IP address data |
| `with open()` | Open and manage file access |
| `read()` | Read the contents of a file |
| `split()` | Convert a string into a list |
| `for` loop | Iterate through the IP addresses to be removed |
| `if` statement | Check whether an address exists in the allow list |
| `in` | Test membership in a list |
| `remove()` | Remove an address from a list |
| `join()` | Convert a list into a newline-separated string |
| `write()` | Write the updated data back to the file |

## Code

```python
# Assign the file name
import_file = "allow_list.txt"

# IP addresses that should no longer have access
remove_list = [
    "192.168.97.225",
    "192.168.158.170",
    "192.168.201.40",
    "192.168.58.57"
]

# Read the initial contents of the file
with open(import_file, "r") as file:
    ip_addresses = file.read()

# Convert the file contents into a list
ip_addresses = ip_addresses.split()

# Remove IP addresses that are no longer authorized
for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)

# Convert the updated list into a string
ip_addresses = "\n".join(ip_addresses)

# Write the updated contents back to the file
with open(import_file, "w") as file:
    file.write(ip_addresses)
```

## Skills Demonstrated

- Python fundamentals and control flow
- Reading and writing text files
- String and list manipulation
- Conditional filtering of data
- Basic automation of a security-related administrative task

## Learning Outcome

This exercise demonstrates a practical application of Python for handling structured text data and automating a simple access-management task. It combines file operations, data conversion, iteration, conditional logic, and list manipulation into one coherent workflow.
