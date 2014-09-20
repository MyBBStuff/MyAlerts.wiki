MyAlerts version 2.0.0 (currently in active development) changes (and simplifies) the way developers integrate with MyAlerts. This guide will show the easiest way to get up and running with the system.

## Adding an alert type

The first step to working with MyAlerts is to register your custom alert type. This should ideally be done in your plugin's installation routine, and reversed in the uninstallation routine.

**Registering your alert type:**

```php
$alertType = new MybbStuff_MyAlerts_Entity_AlertType()->setCode('my_custom_alert_code')->setTitle('Custom Alert Type')->setEnabled(true);
$GLOBALS['mybbstuff_myalerts_alert_type_manager']->registerAlertType($alertType);
```

**Unregistering your alert type:**

```php
$GLOBALS['mybbstuff_myalerts_alert_type_manager']->removeAlertTypeByCode('my_custom_alert_code');
```

## Adding an alert

Once you're registered your alert type with the system, you can start adding new alerts for users. This is done very simply and transparently as follows. Alert type settings are checked automatically by the alert manager, as are duplicate alerts.

```php
$alert = new MybbStuff_MyAlerts_Entity_Alert::make($userToAlert['uid'], 'my_custom_alert_code', 0, array('custom_data' => 'This is a piece of custom data'));
$GLOBALS['mybbstuff_myalerts_alert_manager']->addAlert($alert);
```

## Displaying you custom alerts

In order to have your alerts display, you will have to register an alert formatter that creates a string used to display the alert. Below is an example alert formatter and the code required to register it.

```php
/**
 * Alert formatter for my custom alertsalerts.
 */
class MyCustomAlertFormatter extends MybbStuff_MyAlerts_Formatter_AbstractFormatter
{
	/**
	 * Format an alert into it's output string to be used in both the main alerts listing page and the popup.
	 *
	 * @param MybbStuff_MyAlerts_Entity_Alert $alert The alert to format.
	 * @return string The formatted alert string.
	 */
	public function formatAlert(MybbStuff_MyAlerts_Entity_Alert $alert, array $outputAlert)
	{
		return $this->lang->sprintf(
			$this->lang->mycustomalert_alert_format_string,
			$outputAlert['from_user_profilelink'],
			(int) $alert->getUserId(),
			$outputAlert['dateline']
		);
	}

	/**
	 * Init function called before running formatAlert(). Used to load language files and initialize other required resources.
	 *
	 * @return void
	 */
	public function init()
	{
		if (!$this->lang->mycustomalert) {
			$this->lang->load('mycustomalert');
		}
	}
}
```

```php
// Registering the formatter- should be done on global_start so it's available from the start of execution

$formatterManager->registerFormatter(new MyCustomAlertFormatter ($mybb, $lang, 'my_custom_alert_code'));
```

## Closing

Note that none of this is fully finalised, and some isn't yet even written, but I don't expect the approach to change much if at all. If you have any questions, please feel free to contact me at [MyBBStuff](http://www.mybbstuff.com).