# Cheat sheet to Update alternatives
if you have 2 or more versions of the same command, you can use update-alternatives to set which one to use by default and switch between them easily.

update-alternatives will take the new executable in a custom location, we will use **/usr/local/bin/**, to easily allow to add and remove all possible versions to the alternative database.


| Command      | Description |
| ----------- | ----------- |
| update-alternatives --install [custom/location/where/new/binary/will/be/new-binary] [new-binary] [old-binary-to- impersonate]   [priority]   |  install the new custom binary that will be replacing the old binary with a specified priority      |
| update-alternatives --query [binary-name]  | list more information about a particular binary alternatives        |
