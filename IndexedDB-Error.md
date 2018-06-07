# What is this?
&nbsp;<img align="right" src="https://user-images.githubusercontent.com/29514424/37827655-b2092abc-2edb-11e8-8b0a-b6813b687563.png" alt="Error screen">
Tab Session Manager replaced the session storage system from `storage.local API` to `IndexedDB` since version 3.0.0.
This is an update that greatly improves performance, but problems that can not use indexedDB may occur due to a [bug](https://bugzilla.mozilla.org/show_bug.cgi?id=944918) on firefox.
This problem is not specific to TSM, there is a problem with your browser profile.

### When updating from the past version and this error occurred:  
Please do not worry! The past sessions has not disappeared.
**Once you install [version 2.1.1](https://addons.mozilla.org/en-US/firefox/addon/tab-session-manager/versions/#version-2.1.1) again, you can use it as before**
(Do not delete the add-on, please install overwrite).
In order to use Version 3.0.0 or later, the following actions are required.

# How to solve
1. Please access `about:config` and confirm that the value of `dom.indexedDB.enabled` is `true`.  
![about:config](https://user-images.githubusercontent.com/29514424/37825536-8d4929b4-2ed3-11e8-9b61-9539a84efd5f.PNG)  
If `false`, change it to `true` and restart firefox. TSM will be available.

2. Please access `about: profiles` and open the root directory.  
![about:profiles](https://user-images.githubusercontent.com/29514424/37826174-c11e523a-2ed5-11e8-9135-7efa63a64629.png)

3. Please quit firefox and delete "storage" folder.  
**Caution: Data on some add-ons and some of the services may be lost.  
Please make sure to create a backup of the file.  
Please execute after understanding the risk.**  
![explorer](https://user-images.githubusercontent.com/29514424/37826206-e7e80992-2ed5-11e8-92ec-7d8a51e6b29d.PNG)

4. Please open firefox and TSM will be available.