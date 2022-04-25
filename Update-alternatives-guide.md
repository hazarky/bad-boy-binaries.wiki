# Cheat sheet to Update alternatives
if you have 2 or more versions of the same command, you can use update-alternatives to set which one to use by default and switch between them easily.

update-alternatives will take the new executable in a custom location, we will use **/usr/local/bin/**, to easily allow to add and remove all possible versions to the alternative database.


| Command      | Description |
| ----------- | ----------- |
| update-alternatives --install [custom/location/where/new/binary/will/be/new-binary] [new-binary] [old-binary-to- impersonate]   [priority]   |  install the new custom binary that will be replacing the old binary with a specified priority      |
| update-alternatives --query [binary-name]  | list more information about a particular binary alternatives        |

Every altenatives in the update-alternatives database has 2 modes: **auto** and **manual**.

auto mode - the alternatives selects the command/executable/alternative with the highest available priority by default.

manual mode - select the default command/executable/alternative for the alternatives manually.

|  Command     | Description |
| ----------- | ----------- |
| sudo update-alternatives --config [binary]      | manually modify the alternatives to a specific binary.       |

It will list all the commands/alternatives you have installed for a binary.
The config structure is broken down into this:
- Selection -  a number for each version/alternative which you can use to select a version/alternative from the list.
- Path - the path of where that binary is located at
- Priority - the priority level of that alternative (higher means more power)
- Status - the type of mode of that alternative (auto or manual)


| Command      | Description |
| ----------- | ----------- |
| update-alternatives --auto [binary]     | switch to auto mode for the specific binary alternatives       |


## Removing alternatives
| Command      | Description |
| ----------- | ----------- |
| sudo update-alternatives --remove [binary name] [alternative:location/to/binary]      | remove a specific alternative from a binary       |
| sudo update-alternatives --remove-all [binary name]   |  remove all the available alternatives from the binary        |