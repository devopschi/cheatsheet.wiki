> ***
> # UserManagement
> ##  usermod
>  **summary switch**
> [-c "comment"]
[-d "home directory"]
[-e "expiry date ]
[-g "group"]
[-L "lock user"]
[-U "Unlock"]
[-a "append"]
[-G 'group"]
>  1. To add a comment for a user 
> * sudo usermod -c "This is test user" test_user
> 2. To change the home directory of a user
> * sudo usermod -d /home/manav test_user
> 3.  To change the expiry date of a user
> * sudo usermod -e 2020-05-29 test_user
> 4.  To change the group of a user 
> * sudo usermod -g admins test_user
> 5.  To lock a user
> * sudo usermod -L test_user
> 6. To unlock a user
> * sudo usermod -U test_user
> 7. To create a shell for the user
> * sudo usermod -s /bin/sh test_user
> 8. append admin to sudo group
> *  usermod -a admin - G sudo
> ***
> ## groupadd
>  is used to create a new user group.
> * sudo groupadd developers 
> ***
> ## passwd
> used to change the user account passwords
> ***

> # Time & Date Management
> ## date
> * date ==> Mon 15 May 2023 11:34:40 PM UTC
> * date "+%Y %m" ==> 2023 05
> * date "+%Y-%m-%d"==> 2023-05-15
> example : mkdir back-`date +%Y-%m-%d-%T`===>back-2023-05-15-23:53:18
> ## timedatectl
> * timedatectl list-timezones
> * timedatectl set-timezone Asia/Tehran
> ## NTP Client 
> * nano  /etc/systemd/timesyncd.conf
![image](https://github.com/devopschi/cheatsheet/assets/117500536/b1d5165b-95d0-466a-afa4-bcfdc474d017)
> * sudo systemctl status time-sync.target
> * timedatectl set-ntp true

