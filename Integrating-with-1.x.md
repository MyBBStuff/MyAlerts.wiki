# *MyAlerts 1.x is deprecated. Please use version 2.x with MyBB 1.8*

Whilst building MyAlerts, a key focus has been making it easy for other developers to integrate with the system from their own plugins. In this wiki page I will be outlining some of the key steps. The `list of available functions`__ at the end of this document contains all the necessary informations about their usage.

__ https://github.com/euantorano/MyAlerts/wiki/_preview#wiki-the-alerts-class

.. contents::
  :backlinks: top

Adding an alert from your plugin
================================

There are formerly 4 steps to create a new alert from your plugin:

1. Create an AdminCP setting
----------------------------

First of all you must provide a way for admins to toggle on and off your alert type. Generally this is done adding your setting to the existing MyAlerts group. MyAlerts automatically use it to generate also an UserCP setting to let normal users decide to receive your alert type or not. The following snippet should be used as an example and should be placed within your ``_install`` function:

```php
	// get the gid of the MyAlerts setting group
	$query = $db->simple_select("settinggroups", "gid", "name='myalerts'");
	$gid = (int) $db->fetch_field($query, "gid");
	
	$settings = array();
	
	// build the setting
	$settings[] = array(
		"name" => "warn", // the name of your alert. Should be unique
		"title" => $lang->setting_fictionalPlugin, // the title of your setting
		"description" => $lang->setting_fictionalPlugin_desc, // the description of your setting
		"optionscode" => "yesno", // yes/no radio, should be left as is
		"value" => "1" // enabled by default
	);
	
	$i = 20;
	foreach($settings as $setting)
	{
		// add some additional data to every setting and insert it into the database
		$setting['name'] = "myalerts_alert_".$setting['name'];
		$setting['disporder'] = $i;
		$setting['gid'] = $gid;
		
		$db->insert_query("settings", $setting);
		$i++;
	}
	
	// and finally rebuild settings
	rebuild_settings();
```

2. Add your language vars
-------------------------

Moving on, we must load our custom language variables that will be used to generate your alert at a later time. This is as simple as:

```php
$plugins->add_hook('myalerts_load_lang', 'fictionalPlugin_load_lang');
function fictionalPlugin_load_lang()
{
	global $lang;

	if (!$lang->fictionalPlugin) {
		$lang->load('fictionalPlugin');
	}
}
```

3. Generate the alert
---------------------

It's time to generate the alert. To do it just use either addAlert or addMassAlert functions. Take this snippet as an example - it adds an alert for a user receiving an award from a fictional awards plugin:

```php
function fictionalPlugin_addAward()
{
	global $mybb, $Alerts;

	if ($mybb->settings['myalerts_enabled'] AND $Alerts instanceof Alerts)
	{
		$Alerts->addAlert((int) $uid, 'fictionalAward', 0, (int) $mybb->user['uid'], array('awardTitle' => $awardTitle)); 
	}
}
```

4. Display your new alert on the alert listing and dropdown
-----------------------------------------------------------

So now your plugin adds alerts when specific actions occur. It's about time we made these alerts display in the alerts listing and dropdown, right?

```php
	$plugins->add_hook('myalerts_alerts_output_start', 'fictionalPlugin_parse');
	function fictionalPlugin_parse(&$alert)
	{
		global $mybb, $lang;
		
		// if the alert type is our custom type and user wants to receive the alert, let it happen
		if ($alert['alert_type'] == 'fictionalAward' AND $mybb->user['myalerts_settings']['fictionalAward'])
		{
			// $alert['content'] contains all the data passed as "content" in step #3. In this example, $alert['content']['awardTitle'] = $awardTitle.
			// this is the message that the user will see
			$alert['message'] = $lang->sprintf($lang->fictionalPlugin_alert, $alert['user'], $alert['content']['awardTitle'], $alert['dateline']);
			// this is the class used to 
			$alert['rowType'] = 'fictionalAward';
		}
	}
```

And we are done. You should now see the alert when somebody fires the action you have built the alert for.

The Alerts class
================

Adding new alerts from your plugin couldn't be more simple thanks to the **Alerts** class. It contains all the functions used to interact with MyAlerts: the class must be required when you want to add an alert for your plugin, using either PHP's ``require_once`` or ``include_once``.

The following functions are available:

**addAlert(** $uid, $type, $tid, $from, $content, $forced **)**
-------------------------------------------------------------

   **Version introduced** 1.0

The ``addAlert`` function is used to add an alert to the database, thus to **create a new notification for a target user**. You can pass up to 6 arguments to this function:

(int) $uid
~~~~~~~~~~

This is the uid of the target user who will receive the alert. Before being inserted into the database, this parameter is *casted as integer*.

(mixed) $type
~~~~~~~~~~~~~

This is the type of the alert, mainly used to identify the alert by an HTML class in the client-side and to prevent multiple alerts to be delivered in certain situations. We recommend to use an unique word to describe your alert, as the core of MyAlerts automatically handles eventual duplicates basing also on the type of the alert.

(int) $tid
~~~~~~~~~~

This is the tid of the related thread, if this is available. We recommend to store an eventual thread ID, if available, for the reasons explained above. If your alert cannot access a tid, just use "0" for this argument. Before being inserted into the database, this parameter is *casted as integer*.

(int) $from
~~~~~~~~~~~

This is the uid of the user who's alerting the target user. For example, if user A is quoting user B, this would be user A and the target user would be user B. Before being inserted into the database, this parameter is *casted as integer*.

(mixed) $content
~~~~~~~~~~~~~~~~

This is either a string or an array of data you wish to store as additional informations related to the alert. For example, if you want to alert an user when he's banned from your board and you wish to include the expiry date, use this field to store the dateline and display it at a later time in the parsing function. We recommend to use arrays for this field, you'll feel more comfortable when using the informations at parsing.

(int) $forced
~~~~~~~~~~~~~

   **Version introduced** 1.04

This is an optional parameter used to know if the alert is either "forced" or not. Forced alerts are delivered despite of the user's settings, "forcing" its view: you can use the "1" value to force your alert. Before being inserted into the database, this parameter is *casted as integer*.

**addMassAlert(** $uids, $type, $tid, $from, $content, $forced **)**
----------------------------------------------------------

   **Version introduced** 1.0

The ``addMassAlert`` function has the same purpose of addAlert function, but it delivers the same alert to multiple users at once using a single query. You can pass up to 6 arguments to this function which are exactly the same as the ones described above, except for the first one:

(array) $uids
~~~~~~~~~~~~~

This is an array of uids of the target users who will receive the alert.

**deleteAlerts(** $alerts **)**
---------------------

   **Version introduced** 1.0

The ``deleteAlerts`` function is used to delete one or more alerts in the database. It accepts one parameter:

(mixed) $alerts
~~~~~~~~~~~~~~~

This is an array or a string containing either a list of alerts IDs to delete or two keywords used to delete a massive quantity of alerts at once. You can use the following two keywords:

   **allRead** Deletes all alerts marked as "read", but preserves all other alerts  
   **allAlerts** Deletes all alerts in the database

**This function is mainly used by the core of MyAlerts which automatically handles its purpose and shouldn't be used by external plugins.**

**markRead(** $alerts **)**
-----------------

   **Version introduced** 1.0

The ``markRead`` function is used to mark as "read" one or more alerts. It accepts one parameter:

(array) $alerts
~~~~~~~~~~~~~~~

This is an array containing a list of alerts IDs to mark as "read".

**This function is mainly used by the core of MyAlerts which automatically handles its purpose and shouldn't be used by external plugins.**

**getUnreadAlerts()**
-----------------

   **Version introduced** 1.0

The ``getUnreadAlerts`` function is used to fetch all unread alerts for the currently logged in user.

**This function is mainly used by the core of MyAlerts which automatically handles its purpose and shouldn't be used by external plugins.**

**getAlerts(** $start, $limit **)**
-------------------------

   **Version introduced** 1.0

The ``getAlerts`` function is used to fetch all alerts for the currently logged in user. It accepts two arguments:

(int) $start
~~~~~~~~~~~~

This is an integer indicating where to start listing the alerts, primarily used to build multipages of alerts.

(int) $limit
~~~~~~~~~~~~

This is an integer indicating how many alerts should be returned by the function.

**This function is mainly used by the core of MyAlerts which automatically handles its purpose and shouldn't be used by external plugins.**

**getNumUnreadAlerts()**
--------------------

   **Version introduced** 1.0

The ``getNumUnreadAlerts`` function is used to fetch just the number of unread alerts for the currently logged in user.

**This function is mainly used by the core of MyAlerts which automatically handles its purpose and shouldn't be used by external plugins.**

**getNumAlerts()**
--------------

   **Version introduced** 1.0

The ``getNumAlerts`` function is used to fetch just the number of all alerts for the currently logged in user.

**This function is mainly used by the core of MyAlerts which automatically handles its purpose and shouldn't be used by external plugins.**