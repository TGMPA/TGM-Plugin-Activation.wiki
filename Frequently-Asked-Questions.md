#### Question index
* My theme/plugin includes TGMPA version #, but it seems an older version of TGMPA is used. What gives ?
* How can I find out what version of TGMPA is being used ?
* A plugin says it needs an update, but when I try to update, it says "_The plugin is at the latest version_".
* I get a fatal PHP error `Fatal error: Call to protected TGM_Plugin_Activation::__construct() from invalid context`. Help!
* How do I remove TGMPA from my theme/plugin ?


#### My theme/plugin includes TGMPA version #, but it seems an older version of TGMPA is used. What gives ?

There may be more themes/plugins active on your WordPress install which use TGMPA. The first version of TGMPA WordPress encounters will be used. This may not be the version included in your theme/plugin.

If you or your end-user experience bugs which have been solved in recent versions of TGMPA, try and find out which other theme/plugin is installed which includes TGMPA and contact the theme/plugin author and urge them to upgrade their TGMPA version.

FYI - the loading order within WordPress is as follows:

1. Must-use plugins in alphabetical order
2. Plugins
3. The active theme


#### How can I find out what version of TGMPA is being used ?

For TGMPA 2.5 and up, you'll see the version used displayed on the bottom right-hand side of the TGMPA page.
For earlier versions, you'll have to check the actual TGMPA file and look for the version number in the file header. Please do keep the above mentioned loading order in mind and search your WP install to see if there are several versions of TGMPA in use and check all version numbers.


#### A plugin says it needs an update, but when I try to update, it says "_The plugin is at the latest version_".

Some - especially commercial - plugins will include their own upgrade routines which may overrule the TGMPA upgrade instructions.
Try deactivating the plugin before trying to update. If the upgrade works when the plugin is deactivated, the above will be the reason the update didn't work earlier.

If the update still doesn't work, please [[report this as a bug|Guidelines-for-reporting-bugs]].


#### I get a fatal PHP error `Fatal error: Call to protected TGM_Plugin_Activation::__construct() from invalid context`. Help!

Another theme/plugin also includes TGMPA and is using a really old version of TGMPA (2.3.6 or less - over two years old) which causes that error message. Please contact the theme/plugin author and urge them to upgrade the TGMPA version they include.


#### How do I remove TGMPA from my theme/plugin ?
Follow [[the removal instructions|Removing-TGM-Plugin-Activation-From-Your-Theme-Or-Plugin]]