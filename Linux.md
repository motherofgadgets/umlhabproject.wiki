# Linux 

* [Overview](#overview)
* [Permissions / sudo command](#permissions--sudo-command)
* [Terminal Commands](#terminal-commands)
* [Installing packages](#installing-packages)

## Overview
Linux is an open-source operating system that emphasizes efficiency and user customization. There are many different kinds of Linux Operating Systems (called “distributions” or “distros”) depending on what the system is intended to be used for. Raspberry Pi runs on a distro called Raspbian, which is based on Debian. Each major update of Debian is named after a Toy Story character, such as Wheezy, Stretch, Sid. The version we are using is Jessie.

Like Windows, Linux has a graphical interface that is fairly intuitive, and most actions can be performed by pointing and clicking. Most tutorials and help online will primarily use the command line or terminal. Most Windows users rarely, if ever, need to use the command line. For Linux, entering commands on a terminal is often the quickest and easiest way to do things, but it takes a little getting used to.

Because it allows a great degree of user customization, it has a downside in that it is relatively easy for a user to make a mistake that corrupts the system.

## Permissions / sudo command
Windows has an Administrator mode that allows you to install programs and change system settings. Linux has a mode called super user or root. When using Linux as a regular user, to install programs or change system values, you need to enter sudo before your command. In our raspberry pi, the default user is the super user, so you will likely not need to use this, but when looking at tutorials on the web, you will see the sudo command used frequently.

For ease of use, we have kept the raspberry pi login as the default
Login: pi
Password: raspberry


## Terminal Commands
<table width="665" cellspacing="0" cellpadding="4">
<thead>
<tr valign="top">
<th style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#669999" width="147">
<p>Command</p>
</th>
<th style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#669999" width="501">
<p>Description</p>
</th>
</tr>
</thead>
<tbody>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>man </strong><em>&lt;command&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>gives information about a command</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>Ctrl+Alt+T</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>opens terminal window</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>Ctrl+C</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>stops any command in terminal</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>Ctrl+Z</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>force stops any command in terminal</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>ifconfig</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>shows internet connections and settings</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>nano </strong><em>&lt;filename&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>opens file in a text editor</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>df</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>shows available disk space</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>du </strong><em>&lt;filename&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>shows disk usage of a file</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>./ </strong><em>&lt;name of executable file&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>runs executable file in current directory</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>halt</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>power off</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>reboot</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>reboot</p>
</td>
</tr>
<tr>
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" colspan="2" valign="top" bgcolor="#daeded" width="656">
<p align="center"><strong>Navigating the File System</strong></p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>pwd</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>prints the full directory you are currently in</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>ls</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>prints a list of the files in the current directory</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p style="margin-bottom: 0in;" align="center"><strong>cd </strong><em>&lt;path/to/</em></p>
<p align="center"><em>directory&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>changes current directory (pressing Tab can help auto-complete the path. Tab twice will list folders/files)</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>cd ..</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>go up one directory</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>mkdir </strong><em>&lt;folder name&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>create a folder</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>rm </strong><em>&lt;filename&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>delete a file</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>rm -r </strong><em>&lt;folder&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>deletes a folder and all files in it</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>touch </strong><em>&lt;filename&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>creates new file</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p style="margin-bottom: 0in;" align="center"><strong>cp &lt;</strong><em>filename&gt;</em> <em>&lt;path/to/new/</em></p>
<p align="center"><em>directory&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>copy file</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p style="margin-bottom: 0in;" align="center"><strong>mv &lt;</strong><em>filename&gt; &lt;path/to/new/</em></p>
<p align="center"><em>directory&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>move file</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>mv </strong><em>&lt;filename&gt; &lt;newfileame&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="501">
<p>rename file</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>locate </strong><em>&lt;filename&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="501">
<p>search for file</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>

## Installing packages
Many tools and programs for Linux are available as packages and are very easy to install through apt-get. Apt-get has a repository of packages that should be updated and upgraded from time to time. The commands to use apt-get are as follows:
<table width="665" cellspacing="0" cellpadding="4">
<thead>
<tr valign="top">
<th style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#669999" width="147">
<p>Command</p>
</th>
<th style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#669999" width="500">
<p>Description</p>
</th>
</tr>
</thead>
<tbody>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>apt-get update</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="500">
<p>updates package repository (can take some time)</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>apt-get upgrade</strong></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="500">
<p>upgrades the package system (can take some time)</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#b8d9d9" width="147">
<p align="center"><strong>apt-get install </strong><em>&lt;package name&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#b8d9d9" width="500">
<p>installs package</p>
</td>
</tr>
<tr valign="top">
<td style="border-top: 1px solid #000001; border-bottom: 1px solid #000001; border-left: 1px solid #000001; border-right: none; padding: 0.04in 0in 0.04in 0.04in;" bgcolor="#daeded" width="147">
<p align="center"><strong>apt-cache search &lt;</strong><em>package name&gt;</em></p>
</td>
<td style="border: 1px solid #000001; padding: 0.04in;" bgcolor="#daeded" width="500">
<p>searches repository for a package</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>

**Further reading**
https://diyhacking.com/linux-commands-for-beginners/
https://lifehacker.com/5743814/become-a-command-line-ninja-with-these-time-saving-shortcuts