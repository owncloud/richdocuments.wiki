# Collabora Online

## Group limiting

By default Collabora Online is enabled for all groups. It is possible to set collabora_group in ownCloud's config/config.php:

```php
	'collabora_group' => 'collabora',
```
This limits the app to group collabora.

## Collabora Online App Settings

### Collabora Online Server
URL (and port) of the Collabora Online server that provides the editing functionality as a WOPI client. Collabora Online should use the same protocol (http:// or https://) as the server installation. Naturally, https:// is recommended.

### Enable test server for specific groups
For the groups specified here, an alternative Collabora Online server will be used. It can be useful for testing a new version of Collabora Online for a tester group member.

### Enable edit for specific groups
By default all users can edit documents with Collabora Online. When this setting is active, only the members of specified groups can edit, others can only view documents.

### Use OOXML by default for new files
By default new files created by users are in OpenDocument Format (ODF). When this setting is active, new files will be created in Office Open XML (OOXML) format. 

### Enable access for external apps
ownCloud internally passes an access token to Collabora Online that is used later by it to do various operations. By default, it's not possible to generate this token by 3rd parties; only ownCloud can generate and pass it to Collabora
Online.

In some applications, it might be necessary to generate the token by a 3rd party application. For this, one needs to add the 3rd party application (external apps) in this setting. You need to add an application identifier and a secret
token. These credentials then can be used by the 3rd party application to make calls to `wopi/extapp/data/{fileId}` to fetch the access token and URL source for given fileId, both required to open a connection to Collabora Online.

### Use Canonical webroot
Canonical webroot, in case there are multiple, for Collabora to use. Provide the one with least restrictions. Eg: Use non-shibbolized webroot if this instance is accessed by both shibbolized and non-shibbolized webroots. You can ignore this setting if only one webroot is used to access this instance.

### Use Menu option
When enabled (default) there is a menu item called **Office** in the top left menu of ownCloud user interface. This Office menu invokes a special _Recent files_ view, where the recently opened office documents are listed. When the **Use Menu option** is disabled, this **Office** menu will not be displayed. 