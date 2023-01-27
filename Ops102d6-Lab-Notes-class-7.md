Justin Dotson
01-26-23

Ops102d6 Lab Notes class 7

Readings: Network Connectivity

Below you will find some reading materials and videos that support today’s topic and the upcoming lecture.

Reading
[SSH Protocol](https://www.ssh.com/ssh/protocol/)

What is the Secure Shell (SSH) Protocol?

>"The SSH protocol (also referred to as Secure Shell) is a method for secure remote login from one computer to another. It provides several alternative options for strong authentication, and it protects communications security and integrity with strong encryption. It is a secure alternative to the non-protected login protocols (such as [telnet](https://www.ssh.com/ssh/telnet), rlogin) and insecure file transfer methods (such as [FTP](https://www.ssh.com/ssh/ftp/))."

*SSH port:22*

its a translater, way to take commands and translates them to commands over a computer (kernel)

bash - Born again shell
zsh - another shell

What are the typical uses of the SSH protocol?

[SSH Protocol](https://www.ssh.com/academy/ssh/protocol) sources


>The protocol is used in corporate networks for:
providing secure access for users and automated processes
interactive and automated file transfers
issuing remote commands
managing network infrastructure and other mission-critical system components.

How does the SSH protocol work?

>The protocol works in the client-server model, which means that the connection is established by the SSH client connecting to the SSH server. The SSH client drives the connection setup process and uses public key cryptography to verify the identity of the SSH server. After the setup phase the SSH protocol uses strong symmetric encryption and hashing algorithms to ensure the privacy and integrity of the data that is exchanged between the client and server.


How is the data kept safe when transmitted between the SSH client and 
server?

    Data is secured using password or public / private key security mechanisms.

What is SFTP?

[SFTP Source](https://www.educba.com/what-is-sftp/)

>Secure File Transfer Protocol (SFTP) is a secure version of File Transfer Protocol (FTP) and a part of the SSH Protocol for easy data transfer and data access over a Secure Shell (SSH) data stream. SFTP is also known as SSH File Transfer Protocol. It provides a secure connection to transfer files and traverse the filesystem on both the local and remote systems. Encryption in SFTP is done using SSH connection, where files can be transferred using WinSCP and SFTP client.

[What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)

What is Windows Remote Desktop Connection?

>The Remote Desktop Protocol allows remote users to see and use Windows on a device in another location. Key peripherals like your keyboard and mouse are shared with the remote machine, allowing you to use and control it as if you were sat right in front of it.


What is RDP?

>Remote Desktop Protocol

What is the RDP port number?
>3389

