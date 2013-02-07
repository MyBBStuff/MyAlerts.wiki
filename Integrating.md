Whilst building MyALerts, a key focus has been making it easy for other users to integrate with the system from their own plugins. In this simple wiki page I will be outlining some of the key steps.

# Adding alerts from your plugin

Adding new alerts from your plugin couldn't be more simple thanks to the Alerts class. Take this snippet as an example - it adds an alert for a user receiving an award from a fictional awards plugin:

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

# Displaying your new alert on the alert listing and dropdown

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

# Adding alerts settings for your alert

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