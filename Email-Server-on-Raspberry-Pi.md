Journey to set-up Email Server on Raspberry Pi.

# Configuring Raspberry Pi
Flash the Raspberry Pi with the latest Raspbian version. Raspbian Stretch (Release data: 2018-06-27).

## Configure the network for Ethernet and Wireless Connection.
Use `rasp-config` to set up keyboard and wifi country.

The configuration for the network can be done in the following file:

`/etc/network/interface`

Inside the file, interface, add the following lines. eth0 is the local connection and wlan0 is the wireless connection:
```
auto eth0
iface eth0 inet static
      address 192.168.1.50
      netmask 255.255.255.0

auto wlan0
allow-hotplug wlan0
iface wlan0 inet dhcp
      wpa-ssid "yourSSID"
      wpa-psk "yourWIFIpassword"
```
Once the configuration for the network is done, do a reboot. Use `ifconfig` to check if a ip address is assigned to wlan0.

## Update Raspberry Pi
To update the Raspberry Pi, use `apt-get update` and thereafter `apt-get upgrade`.

If there is any error message during `apt-get update`, such as `E: Failed to fetch http://103.1.138.146... Hash Sum mismatch`. This error might be caused by the ISP, M1.
Check the repository list, `/etc/apt/sources.list.d/raspi.list`, if the link is "http://..." change to "http**s**://"..

# Setting up Postfix
Postfix is an application for sending and receiving of email using Simple Mail Transfer Protocol (SMTP).
To install Postfix, use the following command:
`apt-get install postfix`
On the first prompt, select "Internet Site" and key in your own domain.

The configuration on postfix can be found at `/etc/postfix/main.cf`

Edit the main.cf file by using either `vim /etc/postfix/main.cf` or `nano /etc/postfix/main.cf`

change the `inet_protocols = all` to `inet_protocols = ipv4` to allowing ipv4 only.

Add the following lines at the bottom of main.cf:
```
home_mailbox = Maildir/
mailbox_command =
```
This will set the Maildir as the configuration of the mailbox. Maildir create one file for each email.

The following lines are added to restrict who are allowed to send emails to external mail server:
```
smtpd_recipient_restrictions =
        permit_sasl_authenticated, #permit user that has SASL authenticated to send email to any destination
        permit_mynetworks, #allow user to send email if user has connected to IP address defined within mynetwork
        reject_unauth_destination #reject email if none of the above conditions have met
```

The following lines are added to restrict incoming spam mails to the mail server:
```
smtpd_helo_required = yes
smtpd_helo_restrictions =
        permit_mynetworks,
        permit_sasl_authenticated,
        reject_invalid_helo_hostname,
        reject_non_fqdn_helo_hostname,
        reject_unknown_helo_hostname
```

The following line are added to block anyone claiming to be your domain name:
`check_helo_access hash:/etc/postfix/helo_access`

Create a file for the rules to block anyone claiming to be your domain:
`nano /etc/postfix/helo_access`
Add the following lines in the files:
```
raspclouds.com   REJECT   Get lost
mail.raspclouds.com   REJECT   Get lost
```

Once all the above added, restart postfix:
`service postfix restart or /etc/init.d/postfix restart`


# Install telnet
Install telnet to test Postfix configuration
`apt-get install telnet`

Use the following lines to test the configuration:
```
root@raspberry:/etc/postfix# telnet localhost 25
Trying ::1...
Connected to localhost.
Escape character is '^]'.
220 raspberry ESMTP Postfix (Debian/GNU)
```
Telnet will output as shown above.
Steps to use telnet:
1. `ehlo raspclouds.com` to let the server know who you are.
2. `mail from: pi` this indicates who is sending the email
3. `rcpt to: recipient@domain.com` this indicates who are you sending to
4. `data` to initialise your email content
5. End the content with a empty line with `.` to end the email content
6. type `quit` to exit

Check the recipient email if the email has been sent out. Check Spam mail for the email.

You can now send email out to external mail server!

 # Installing Dovecot
Dovecot allow SASL authentication and IMAP.

`apt-get install dovecot-core dovecot-imapd`

Key in the commands below to create the templates files which will be created when a new user is created:
```
maildirmake.dovecot /etc/skel/Maildir
maildirmake.dovecot /etc/skel/Maildir/.Drafts
maildirmake.dovecot /etc/skel/Maildir/.Sent
maildirmake.dovecot /etc/skel/Maildir/.Spam
maildirmake.dovecot /etc/skel/Maildir/.Trash
maildirmake.dovecot /etc/skel/Maildir/.Templates
```
Key in the commands below to copy the Maildir files to an existing user. In this case, we will do it to user: pi:
```
cp -r /etc/skel/Maildir /home/pi/
chown -R pi:pi /home/pi/Maildir
chmod -R 700 /home/pi/Maildir
```

Edit `/etc/dovecot/dovecot.conf` to allow IPv4 addresses only. 

look for `listen = *, ::` and change to `listen = *`

Direct Dovecot to indicate where the mailbox is located.
open `/etc/dovecot/conf.d/10-mail.conf` and look for `mail_location = mbox:~/mail:INBOX=/var/mail/%u`. Change the line to `mail_location = maildir:~/Maildir`

Add the following lines to `/etc/postfix/main.cf` to let Postfix to use Dovecot SASL authentication.
```
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
```
Go into `/etc/dovecot/conf.d/10-master.conf` and let Dovecot to listen for SASL authentication.
Locate the unix listener and change to the lines below.
```
service auth {
        unix_listener /var/spool/postfix/private/auth {
                mode = 0666
                user = postfix
                group = postfix
        }
}
```

Now going into ` /etc/dovecot/conf.d/10-auth.conf` to allow plain text login. locate and change `disable_plaintext_auth = yes` to `disable_plaintext_auth = no`. locate `auth_mechanisms = plain` and change to `auth_mechanisms = plain login`

Restart both postfix and dovecot once the above steps are done.
```
service postfix restart
service dovecot restart
```

Now create a new user to test SASL.
`adduser testmail`
Use the password: test1234

Now the server requires a base64 encoded version of the username and password.
The base64 of user: testmail and password: test1234 can be found by using this command:
`perl -MMIME::Base64 -e 'print encode_base64("\0testmail\0test1234");'`

The output should be `AHRlc3RtYWlsAHRlc3QxMjM0`

Now test out the new setting with SASL with `telnet localhost 25`
```
root@raspberry:~# telnet localhost 25
Trying ::1...
Trying 127.0.0.1...
Connected to localhost.
Escape character is '^]'.
220 raspberry ESMTP Postfix (Debian/GNU)
ehlo raspclouds.com
250-raspberry
250-PIPELINING
250-SIZE 10240000
250-VRFY
250-ETRN
250-STARTTLS
**250-AUTH PLAIN LOGIN**
250-ENHANCEDSTATUSCODES
250-8BITMIME
250-DSN
```
Type `AUTH PLAIN AHRlc3RtYWlsAHRlc3QxMjM0` for the authentication. `235 2.7.0 Authentication successful` will be shown once the authentication is completed.

Thereafter, try to send an email out using the same methods when using telnet to send out an email.







