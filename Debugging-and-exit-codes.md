In this project we will try to use exit codes to make it easier to debug _molotov_ or even to show appropriate messages in the front-end in case of errors. The range for custom exit codes starts from 64 to 113 as proposed by the author [here](https://www.tldp.org/LDP/abs/html/exitcodes.html).

Here is the table for known codes:

| Exit code number | Meaning                    | Example                                                                         |
|------------------|----------------------------|---------------------------------------------------------------------------------|
| 0                | Success                    | It means that the script ran successfully                                       |
| 1                | Internal error             | Some crucial command exited with the status 1, such as mkfs.ntfs or fdisk       |
| 2                | Internal error             | Some crucial command exited with the status 2, such as mkfs.ntfs or fdisk       |
| 64               | Unknown parameter          | ./molotov -u                                                                    |
| 65               | Missing required arguments | It happens when the user omits either the -i or -d flag.                        |
| 66               | Iso image not found        | When the user passes as argument a non-existent ISO image                       |
| 67               | Target device not found    | When the user passes as argument a non-existent device.                         |
| 68               | Insufficient permissions   | It happens when the script is not ran as root.                                  |