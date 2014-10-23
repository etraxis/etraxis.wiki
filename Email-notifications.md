To send email notifications eTraxis can use one of two possible methods:

* preconfigured PHP MTA
* built-in SMTP client

Please see options below for details.

##### EMAIL_NOTIFICATIONS_ENABLED

Email notifications functionality status. Possible values are:

```
0 — email notifications are disabled
1 — email notifications are enabled via preconfigured PHP MTA
2 — email notifications are enabled via built-in SMTP client
```

To use preconfigured PHP MTA (recommended if you would like to enable notifications) you have to set it up via following "php.ini" options:

* [SMTP](http://www.php.net/manual/mail.configuration.php#ini.smtp) (Windows only)
* [smtp_port](http://www.php.net/manual/mail.configuration.php#ini.smtp-port) (Windows only)
* [sendmail_path](http://www.php.net/manual/mail.configuration.php#ini.sendmail-path) (Unix only)

If you don't have ability to configure your PHP server, you can switch to built-in SMTP client, which settings are configured separately and are described in a dedicated "[SMTP settings](SMTP-settings)" chapter.

##### EMAIL_ATTACHMENTS_MAXSIZE

_(this option is ignored when emails are disabled)_

When user attaches some file to a record, the file will be sent as attachment of related email notification. This is a maximum allowed size of email notifications attachment (in kilobytes); files, exceeding this option, will not be attached to notification. Value of "0" (zero) disables email attachments.
