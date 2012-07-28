# Processing e-mails

FitGoodies is capable to receive E-Mails via JavaMail. That means, if JavaMail is installed, FitGoodies can be used to test mail content. **Warning**: it is recommended to use dedicated mail accounts for testing, because FitGoodies deletes mails.

To setup mail processing, the account must be configured:

<table>
<tr><th>fitgoodies.mail.SetupFixture </th><td></td></tr>
<tr><td>host</td><td>localhost</td></tr>
<tr><td>protocol</td><td>pop3</td></tr>
<tr><td>username</td><td>popuser</td></tr>
<tr><td>password</td><td>popuser</td></tr>
</table>

FitGoodies uses these settings to download the latest mail and provides functions to check their content. Let's begin with an example:
<table>
<tr><th>fitgoodies.mail.MailFixture</th><td></td><td></td></tr>	
<tr><td>subject</td><td>contains</td><td>Status Report</td></tr>
<tr><td>body</td><td>contains</td><td>Everything is okay</td></tr>
<tr><td>Received</td><td>contains</td><td>secureserver</td></tr>
</table>

There is an optional [parameter](TableParameters) _delete_, which prevents FitGoodies from deleting a mail. But note: this way, you cannot check if a mail was sent, because there is the chance, that FitGoodies processes an old (perhaps even valid) mail.

The first column contains the field to analyze. Allowed values are body, which means both, an HTML and a plain text body, plainbody and htmlbody. Every other value is interpreted as the name of a header. FitGoodies works case-insensitive here.

The second column contains one of the keywords "contains" or "regex". The third column contains the actual value which is compared with the selected field. The third row allows the use of CrossReferences.

![MailFixture output](screenshots/mailfixture.jpg)