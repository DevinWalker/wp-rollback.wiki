# Rolling Back Plugins
The rollback experience in WPRollback was designed to be as similar to the standard WordPress plugin update process as possible. The aim is to make rollback as intuitive as possible. Here's the overview:

## 1. Go to the Plugins Screen
Often, the first place you notice a new plugin update is on the Plugin screen. You'll see a red alert below the plugin row in the list. Similarly, if you are looking to configure a plugin's settings, you might go to the Plugin screen to look for the "Settings" link. Because those two items are already there, it is a natural place for a user to look for other items related to managing all your plugins. For that reason, WPRollback puts the "Rollback" link right there under the plugin name.

![The WPRollback Link](https://wordimpress.com/github/wprb/images/wprb-the-rollback-link.jpg)

Click there and you'll be taken to the next screen.

## 2. Find the version you want to Rollback to
Now you're on the Rollback page.

![The WPRollback Screen](https://wordimpress.com/github/wprb/images/wprb-rollback-screen.jpg)

As you can see, the various versions available to you are listed with radio buttons. The version you have installed will be selected automatically and you'll see the words "Installed version" next to the version number. At this point the "Rollback" button is disabled because you cannot "rollback" to the version that is already installed. If you were to hit the "Rollback" button now, you would see an alert that says:
`This version is already installed, please choose another version to rollback to.`

Once you select a different version -- either an older or newer version -- the "Rollback" button will darken and become available. Click on the "Rollback" button and you'll see the Rollback Modal.

## 3. Review and Confirm the Rollback
Now you should see the Rollback modal pop-up:

![The WPRollback Modal Pop-up](https://wordimpress.com/github/wprb/images/wprb-modal.jpg)

Here you can review the rollback you are about to perform. You will also see a notice reminding you -- yet again -- that proper backups are really, **REALLY** important.

If you are prepared to Rollback, hit the "Rollback" button and your Rollback will proceed.

## 4. Your Plugin is Rolled Back
Next you will see a screen that should be familiar. It is the standard plugin update screen. The difference here is that your plugin is being "updated" to the version you determined. 

![The WPRollback Modal Pop-up](https://wordimpress.com/github/wprb/images/wprb-plugin-updated.jpg)

WPRollback uses the same functionality of the standard WordPress Core plugin updater to deactivate and uninstall the current version, then fetch the version you asked for, download it, and activate it (if you choose). There is no special trickery involved. We pride ourselves on extending the natural functions of WordPress, not hacking it to be something totally different.

