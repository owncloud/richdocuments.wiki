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

### Canonical webroot
Canonical webroot, in case there are multiple, for Collabora to use. Provide the one with least restrictions. Eg: Use non-shibbolized webroot if this instance is accessed by both shibbolized and non-shibbolized webroots. You can ignore this setting if only one webroot is used to access this instance.