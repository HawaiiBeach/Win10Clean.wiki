## Tutorial

In order to successfully uninstall Edge using Win10Clean, you must modify the following file: `C:\Windows\System32\IntegratedServicesRegionPolicySet.json`

### Step 1

That file is owned by NT. In order to edit the file, you must change ownership. See YouTube video below for tutorial.

[YouTube tutorial](https://www.youtube.com/watch?v=_utrsNxQiR0&t=44s) (skip to 0:44)

### Step 2

Once you have ownership of the file, open it, and change the value of `defaultState` that belongs to `Edge is uninstallable` to `enabled`

**NOTE:** You probably have to move the file elsewhere first, or else when saving, your text editor will fail. BUT Notepad++ works fine, it will ask you to refresh with admin.

```
    {
      "$comment": "Edge is uninstallable.",
      "guid": "{1bca278a-5d11-4acf-ad2f-f9ab6d7f93a6}",
      "defaultState": "enabled", <<< change to this
      "conditions": {
        "region": {
          "enabled": ["AT", "BE", "BG", "CH", "CY", "CZ", "DE", "DK", "EE", "ES", "FI", "FR", "GF", "GP", "GR", "HR", "HU", "IE", "IS", "IT", "LI", "LT", "LU", "LV", "MT", "MQ", "NL", "NO", "PL", "PT", "RE", "RO", "SE", "SI", "SK", "YT"]
        }
      }
    },
```

### Step 3

Run `Uninstall Edge` in Win10Clean

## Todo

- Does not uninstall Edge Updater