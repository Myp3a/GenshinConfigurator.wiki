# CLI Short Usage
If the executable is called without parameters, the GUI would launch.  
Passing parameters to the executable will launch CLI.  
> Verbose parameter currently unused.

## Full parameters list:
```
  get        Returns current configuration
    -o, --output    (Default: human) Output format. Vaild values are: human, json, raw

  set        Changes current configuration
    -c, --config        Path to config file to load
    -e, --exec          Executable to run after applying settings
    -a, --execargs      Arguments to the executable
    -r, --resolution    Preferred resoluion. Format: {Width}x{Height}x{Fullscreen (0|1)}
    -s, --set           Changes graphics setting. Format: {SettingID}:{Value}

  help       Display more information on a specific command.

  version    Display version information.
```
# Get current config
 To get current config, execute
 ```
 GenshinConfigurator.exe get
 ```
 <details>
 <summary>Example output</summary>
 
 ```
 Overall Quality:          Custom
 V-Sync:                   On
 Render Resolution:        x1_5
 Shadow Quality:           High
 Visual Effects:           High
 SFX Quality:              High
 Environment Detail:       Highest
 FPS Limit:                f60
 Antialiasing:             SMAA
 Volumetric Fog:           On
 Reflections:              On
 Motion Blur:              Extreme
 Bloom:                    On
 Crowd Density:            High
 Teammate Effects:         On
 Subsurface Scattering:    High
 Anisotropic Filtering:    x16
 ```
 </details>

 You can customize the output with `-o` flag.  
 Possible values are: `human` (default), `json` and `raw`.  
 JSON string is the same one as in Genshin's config.  
 Raw string [could be used](#Set-some-settings) in combination with `-s` option to go back to same set of settings.  

 Example JSON output:
 ```Json
 {"currentVolatielGrade":-1,"customVolatileGrades":[{"key":1,"value":2},{"key":2,"value":8},{"key":3,"value":4},{"key":4,"value":4},{"key":5,"value":4},{"key":6,"value":5},{"key":7,"value":2},{"key":8,"value":3},{"key":9,"value":2},{"key":10,"value":2},{"key":11,"value":4},{"key":12,"value":2},{"key":13,"value":2},{"key":16,"value":1},{"key":15,"value":3},{"key":17,"value":5}],"volatileVersion":"OSRELWin2.4.0"}
 ```

 Example raw output:
 ```
 0:-1 1:2 2:8 3:4 4:4 5:4 6:5 7:2 8:3 9:2 10:2 11:4 12:2 13:2 16:1 15:3 17:5
 ```

# Set new config
 To set new config, use
 ```
 GenshinConfigurator.exe set
 ```

 ## Load predefined config
  To load previously defined config, you should use `-c` option. The value of the option is a path to config file.
  > This option cannot be used together with per-option settings edit.

  Example - loading a config from subdirectory `configs`:
  ```
  GenshinConfigurator.exe set -c configs\high_settings.json
  ```

 ## Set some settings
  You can modify individual settings with `-s` option. It can be used as `-s 1:1 -s 2:1` or `-s 1:1 2:1`.  
  Arguments for this option are a sequence of `key:value` pairs. You can find full list of them [here](Config-format#Graphics-settings-IDs).  

  Example - set FPS limit to 30 and render resolution to 0.6x:  
  ```
  GenshinConfigurator.exe set -s 7:1 -s 2:1
  ```

  > This option cannot be used together with config loading.

 ## Set resolution
  To set resolution, you can use `-r` option. Argument for it is `{Width}x{Height}x{Fullscreen(0|1)}`.  
  To set resolution to HD windowed, argument would be `-r 1280x720x0`.  
  For FullHD fullscreen, argument would be `-r 1920x1080x1`.  
  > This option cannot be used together with config loading.  

 ## Launch game
  For further automatization, game executable can be launched after applying settings. `-e` option is used for this.  
  It's argument is the path for the game executable. If you haven't changed install location, it would be `-e "C:\Program Files\Genshin Impact\Genshin Impact game\GenshinImpact.exe"`

  If you prefer launching the game with arguments, you can use `-a` option. Quoted string after it would be passed as arguments to game executable.  
  Currently, there is no well-known working launch arguments. If you happen to find some, you can add them to documentation.

