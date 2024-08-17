By default FortiOS will automatically save configuration changes applied via the GUI or CLI.  This behavior could cause a loss of connectivity due to mis-configuration or changes that require multiple updates to be successful..  In order to safely perform dangerous operations remotely you can disable the auto-save setting and have the config automatically revert to the previous configuration if the changes aren't manually saved within the designated time period.

 

1. Disable Auto-save / Enable Auto-revert

```
config system global
        set cfg-save revert
        set cfg-revert-timeout 600
end
```

2. Implement changes and verify that you still have access.  If you lose access, just wait until the timeout period expires and access will be restored when the configuration is reverted.

3. Prevent the configuration revert
```
execute cfg save
```
4. Re-enable Auto-save and disable Auto-revert.
```
config system global
        set cfg-save automatic
end
```
 