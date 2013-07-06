Whilst building MyAlerts, a key focus has been making it easy for other developers to integrate with the system from their own plugins. In this wiki page I will be outlining some of the key steps. The [list of available functions](https://github.com/euantorano/MyAlerts/wiki/Integrating#functions) contains all the necessary informations about their usage.

## Adding alerts from your plugin

Adding new alerts from your plugin couldn't be more simple thanks to the **Alerts** class. Take this snippet as an example - it adds an alert for a user receiving an award from a fictional awards plugin:

```php
	function fictionalAwards_addAward()
	{
		global $mybb, $cache, $Alerts;

		if ($mybb->settings['myalerts_enabled'] AND $Alerts instanceof Alerts)
		{
			// UID to give alert to, alert type - should be unique - usually the name of your plugin, TID - use only if alert is related to specific thread, Alert from UID - in this case I want users to know who awarded them, Alert content - any specific content you wish to send in the alert
			$Alerts->addAlert((int) $uid, 'fictionalAward', 0, (int) $mybb->user['uid'], array('awardTitle' => $awardTitle)); 
		}
	}
```

## Displaying your new alert on the alert listing and dropdown

So now your plugin adds alerts when specific actions occur. It's about time we made these alerts display in the alerts listing and dropdown, right?

```php
	$plugins->add_hook('myalerts_alerts_output_start', 'fictionalAwards_alerts_output');
	function fictionalAwards_alerts_output(&$alert)
	{
		global $mybb, $lang;
		if ($alert['alert_type'] == 'fictionalAward' AND $mybb->user['myalerts_settings']['fictionalAward'])
		{
			$alert['message'] = $lang->sprintf($lang->fictionalAward_alert, $alert['user'], $awardURL, $alert['dateline']);
			$alert['rowType'] = 'fictionalAward';
		}
	}
```

## Adding alerts settings for your alert

We're nearly done, we should really let users turn off alerts for your plugin though. Thankfully, this is once again fairly easy to do...

```php
	$plugins->add_hook('myalerts_possible_settings', 'fictionalAwards_alerts_setting');
	function fictionalAwards_alerts_setting(&$possible_settings)
	{
		$possible_settings[] = 'fictionalAward';
		// And we should add a language variable $lang->myalerts_setting_fictionalAward
	}
```

And that **should** work. This is as yet un-tested though so if the above doesn't work and you manage to find a fix, feel free to open a new issue and I'll try resolve it ASAP!

<a name="functions"/>
# Work in progress documentation
# The Alerts class

Adding new alerts from your plugin couldn't be more simple thanks to the **Alerts** class. It contains all the functions used to interact with MyAlerts: the class must be required when you want to add an alert for your plugin, using either PHP's ```require_once``` or ```include_once```.

The following functions are available:

### addAlert($uid, $type, $tid, $from, $content, $forced)

> **Version introduced** 1.0

The addAlert function is used to add an alert to the database, thus to **create a new notification for a target user**. You can pass up to 6 arguments to this function:

#### $uid

This is the uid of the target user which will receive the alert. Before being inserted into the database, this parameter is _casted as integer_.

#### $type

This is the type of the alert, mainly used to identify the alert by an HTML class in the client-side and to prevent multiple alerts to be delivered in certain situations. We recommend to use an unique word to describe your alert, as the core of MyAlerts automatically handles eventual duplicates basing also on the type of the alert.

#### $tid

This is the tid of the related thread, if this is available. We recommend to store an eventual thread ID, if available, for the reasons explained above. If your alert cannot access a tid, just use "0" for this argument. Before being inserted into the database, this parameter is _casted as integer_.

#### $from

This is the uid of the user who's alerting the target user. For example, if user A is quoting user B, this would be user A and the target user would be user B. Before being inserted into the database, this parameter is _casted as integer_.

#### $content

This is either a string or an array of data you wish to store as additional informations related to the alert. For example, if you want to alert an user when he's banned from your board and you wish to include the expiry date, use this field to store the dateline and display it at a later time in the parsing function. We recommend to use arrays for this field, you'll feel more comfortable when using the informations at parsing.

#### $forced

> **Version introduced** 1.04

This is an optional parameter used to know if the alert is either "forced" or not. Forced alerts are delivered despite of the user's settings, "forcing" its view: you can use the "1" value to force your alert. Before being inserted into the database, this parameter is _casted as integer_.