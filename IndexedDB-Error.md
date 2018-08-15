# What is this?
&nbsp;<img align="right" src="img/IndexedDBError.png" alt="Error screen">
Tab Session Manager replaced the session storage system from `storage.local API` to `IndexedDB` since `Version 3.0.0`.
This is an update that greatly improves performance, but problems that can not use IndexedDB may occur due to a [bug](https://bugzilla.mozilla.org/show_bug.cgi?id=944918) on firefox.
This problem is not specific to TSM, there is a problem with your browser profile.

#### When updating from the previous version and this error occurred:  
Please do not worry! The previous sessions has not disappeared.
In order to use `Version 3.x.x`, it is necessary to solve the IndexedDB error according to the following procedure.

# How to solve
IndexedDB error occurs for the following reasons.

* Firefox setting is set not to remenber the history
* IndexedDB is not enabled in `about:config`
* Corrupted file exists in firefox's storage

If any of these applies, IndexedDB can not be used.

## Firefox setting is set not to remenber the history
Please confirm that firefox setting is set to remenber history.

1. Open `Privacy & Security` of firefox settings  
![Privacy & Security](https://user-images.githubusercontent.com/29514424/44135097-8474a6ba-a0a2-11e8-860d-36246d6c4e48.PNG)

2. It is necessary to set `History` as follows:  
![remenber history](https://user-images.githubusercontent.com/29514424/44135104-8ac43170-a0a2-11e8-827b-3df17d2a9388.PNG)  
Or  
![custom settings](https://user-images.githubusercontent.com/29514424/44135099-88b9c9e4-a0a2-11e8-8b29-21ee04b0f818.PNG)

## IndexedDB is not enabled in `about:config`

1. Please access `about:config` and confirm that the value of `dom.indexedDB.enabled` is `true`.  
![about:config](img/aboutConfig.png)  
If `false`, change it to `true` and restart firefox.

## Corrupted file exists in firefox's storage

1. Please access `about: profiles` and open the `root directory`.  
![about:profiles](img/aboutProfiles.png)  

2. Please quit Firefox.

3. Please copy the `storage` folder to a different location and delete it.  
**Be sure to back up. It is necessary to restore data later.**  
![storage folder](img/storageFolder.png)   
By deleting the `storage` folder, the IndexedDB error is resolved.

#### If you update from `Version 2.x.x` to `Version 3.x.x`, the previous session will be available.
#### If you have already used `Version 3.x.x`, restore the previous session in the following way.

### Restore `Version 3.x.x` data

4. Please open Firefox.

5. Please access `about:debugging` and check that the `Internal UUID` of Tab Session Manager.  
![about:debugging](img/aboutDebugging1.png)  
![about:debugging](img/aboutDebugging2.png)  
In this case `Internal UUID` is `de50ed3a-7f77-40bc-af2e-c5953d30edbb`.

6. Please quit Firefox.

7. The add-ons and services data are stored in `storage/default` folder backed up in `step 4`.
The data of Tab Session Manager is included in the folder  starting from `moz-extension+++` and containing the `Internal UUID`, e.g. `moz-extension+++de50ed3a-7f77-40bc-af2e-c5953d30edbb`  
![extension folder](img/extensionsFolder.png)  

8. Please copy this folder (`moz-extension+++de50...`) to the `storage\default` folder. If the folder with the same name already exists, overwrite it.
(By deleting the `storage` folder and starting firefox, you should have created an clean `storage` folder.)

9. Please start firefox. The previous sessions will be loaded.

### Restore other data
The `storage` folder stores data of other add-ons and services.
If you want to restore them, please copy the folder of each service to the `storage` folder in the same way as in the example above.  

IndexedDB error occurs when a corrupted file exists in the `storage` folder. It is necessary to restore it by excluding corrupted files.

Please Copy folders one by one and check whether IndexedDB error occurs each time. You can identify currupted files.