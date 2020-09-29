BetterPotter is a set of configuration files for NathanWolf's [MagicPlugin](https://github.com/elBukkit/MagicPlugin). The files are structured in a particular way so that it's easy for you to install, update, and add your own changes on top of thanks to the flexibility of Magic's configuration system.

## File Structure

[Root](https://github.com/grisstyl/BetterPotter)

A bit about the top level files and folders:

* MD files are information files. The [README](https://github.com/grisstyl/BetterPotter/blob/master/README.md) and [CHANGELOG](https://github.com/grisstyl/BetterPotter/blob/master/CHANGELOG.md) are two important ones.
* A `/defaults/` folder containing the combined configs describing the settings Magic uses by gathering from all the other folders plus their corresponding YAML file.
* A folder for each type. Each one has a corresponding YAML file (ending in `.yml`) which is empty. This is because BetterPotter occupies the folders for containing its configuration of the Magic plugin and leaves the YAML files in the root directory open so that additional configuration can easily be put there and BetterPotter can be updated.
* A file for each type ending in `.yml`. Each one has a corresponding folder where BetterPotter contains its settings for that particular feature.

## Configuration

As far as adding your own configuration on top of BetterPotter, I think the best way you could do this would be to write all your configurations into one file, preferably the main file in the root plugin directory for whatever you're editing (Ex: Placing spell adjustments in `spells.yml`, wand changes in `wands.yml`).

Using this method you would simply be able to replace your folders whenever BetterPotter updates and worry less about breakages between that config and your personal config.

### More Complex Way

If you want to take advantage of the folder system yourself I would place all the BetterPotter contents in each folder into a sub-folder in that same folder named `/betterpotter/` or something. I would then create another folder with your server name and begin your organization in a multi-file format.