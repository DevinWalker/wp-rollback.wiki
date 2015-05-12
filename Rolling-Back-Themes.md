# Rolling Back Themes
The rollback experience for Themes in WP Rollback was designed to be as integrated with the standard WordPress themes browsing experience as possible. The aim is to make rollback as intuitive as possible. Here's the overview:

## 1. Go to the Themes Screen
When choosing a new theme, the first place you navigate to is "Appearance > Themes". Then, if you wanted to browse through your currently installed themes you would hover over one and then click "Theme Details". The same is true when you want to rollback a theme version. 

Once you click "Theme Details" you are presented with a modal popup. At the bottom of the popup are several tools available to you to manage your themes, like "Activate", "Live Preview" and "Delete". Now, with WP Rollback, you also will see the "Rollback" button in the bottom right hand side of the modal.
![The WP Rollback Themes Rollback Button](https://wordimpress.com/github/wprb/images/wprb-themes-rollback-button.png)

Click there and you'll be taken to the next screen.

## 2. Find the version you want to Rollback to
Now you're on the Rollback page.

![The WP Rollback Page for Themes](https://wordimpress.com/github/wprb/images/wprb-themes-rollback-menu.png)

As you can see, the various versions of the theme available to you are listed with radio buttons. Next to the version you currently have installed you'll see the words "Installed version". At this point no versions are selected and the "Rollback" button is disabled.

Once you select a different version -- either an older or newer version -- the "Rollback" button will darken and become available. Note that you can actually select the version you currently have installed. Perhaps you've made changes to the theme directly (not best practice, but it happens) and you want to reset the theme to the default code base -- this is how you could do that.

Click on the "Rollback" button and you'll see the Rollback Modal.

## 3. Review and Confirm the Rollback
Now you should see the Rollback modal pop-up:

![The WP Rollback Themes Modal Pop-up](https://wordimpress.com/github/wprb/images/wprb-themes-rollback-modal.png)

Here you can review the rollback you are about to perform. You will also see a notice reminding you -- yet again -- that proper backups are really, **REALLY** important.

If you are prepared to Rollback, hit the "Rollback" button and your Rollback will proceed.

## 4. Your Theme is Rolled Back
Next you will see a screen that should be familiar. It is the standard theme update screen. The difference here is that your theme is being "updated" to the version you designated. 

![The WP Rollback Theme Updated Screen](https://wordimpress.com/github/wprb/images/wprb-themes-updated.png)

WP Rollback uses the same functionality of the standard WordPress Core theme updater to deactivate and uninstall the current version, then fetch the version you asked for, download it, and activate it (if you choose). There is no special trickery involved. We pride ourselves on extending the natural functions of WordPress, not hacking it to be something totally different.
