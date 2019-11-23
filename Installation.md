The configurator requires __Python 3__ to be installed on your system. There are no strictly required dependencies on Python modules that are not part of the standard library. All the JavaScript libraries and fonts are loaded from CDN until (and including) version `0.3.7` (which means the configurator does __not work when you are offline__). The optional [GitPython](https://gitpython.readthedocs.io/) and [pyotp](https://github.com/pyotp/pyotp) modules will be automatically installed when installing the configurator via the `pip` command.  
After performing one of the standalone installation methods, you might want to proceed by reading the [Daemonizing](https://github.com/danielperna84/hass-configurator/wiki/Daemonizing) instructions.

## Standalone installation (using `pip`, recommended)
As of version `0.3.5` the configurator is available as a package on [PyPI](https://pypi.org/). To install it, execute the command `pip install hass-configurator`. This will add the executable to your systems default bin-path (like `/bin` on Linux).  
To start the configurator, execute `hass-configurator` in your shell. Append the `-h` flag to see which options are available.  
A particularily useful command is `hass-configurator -seb ${PWD}`, which starts the configurator in standalone-mode (it hides some Home Assistant related panels and doesn't try to communicate with the Home Assistant API), and locks access to the files and folders within the folder the command has been executed from.

## Standalone installation (legacy, version 0.3.7, no more updates planned)
- Copy [configurator.py](https://github.com/danielperna84/hass-configurator/blob/master/configurator.py) to your Home Assistant configuration directory (e.g `/home/homeassistant/.homeassistant`)
    - `wget https://raw.githubusercontent.com/danielperna84/hass-configurator/master/configurator.py` or
    - `curl -O https://raw.githubusercontent.com/danielperna84/hass-configurator/master/configurator.py`
- Make it executable (`sudo chmod 755 configurator.py`)
- (Optional) Set the `GIT` variable in `configurator.py` to `True` if [GitPython](https://gitpython.readthedocs.io/) is installed on your system
- (Optional) Install [pyotp](https://github.com/pyotp/pyotp) if you want to use the time based `SESAME` feature (see below).
- Execute it (`sudo ./configurator.py`)
- To terminate the process do the usual `CTRL+C`, maybe once or twice

## Docker
You can find Docker images for the configurator on [dockerhub](https://hub.docker.com/r/causticlab/hass-configurator-docker/). For usage visit the [repository](https://github.com/CausticLab/hass-configurator-docker).