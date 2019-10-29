This guide expects that you are using [Slic3r](https://slic3r.org/), but it should also work with other slicers.

## Installation

Download latest Python 2.7 version from [here](https://python.org/downloads/windows/). During the installation make sure to select "Add python.exe to Path".

![Python setup](images/python_win.png)

Now open a command prompt, e.g. press the windows key and search for "cmd".

```
> mkdir AppData\Roaming\Slic3r\scripts\gcode_metadata
> cd AppData\Roaming\Slic3r\scripts\gcode_metadata
```

In the the next step [download](https://github.com/malnvenshorn/OctoPrint-MetadataPreprocessor/archive/master.zip) and extract the script. Then move the `analysis` folder to the above created directory `C:\Users\MyUser\AppData\Roaming\Slic3r\scripts\gcode_metadata`.

Go back to the command prompt.

```
> cd analysis
> pip install virtualenv
> virtualenv venv
> venv\Scripts\activate.bat
> python setup.py install
```

If you get the error "certificate verify failed" run `pip install certifi` and try again.

## Usage

```
> analysis --help
Usage: analysis [OPTIONS] PATH

Options:
  --speed-x FLOAT
  --speed-y FLOAT
  --offset <FLOAT FLOAT>...
  --max-t INTEGER
  --g90-extruder
  --help                     Show this message and exit.
```

## Slic3r

You can easily integrate the analysis script in your workflow with slic3r. Simply add the absolute path of the script under the [post-processing scripts](http://manual.slic3r.org/advanced/post-processing) option.

![Slic3r](images/slic3r_win.png)

If you want to supply arguments, e.g. `--g90-extruder`, you need to write a wrapper script. I placed mine under `C:\Users\MyUser\AppData\Roaming\Slic3r\scripts\gcode_metadata\generate_octoprint_metadata.sh`, see screenshot above.

```
C:\Users\MyUser\AppData\Roaming\Slic3r\scripts\gcode_metadata\analysis\venv\Scripts\analysis.exe --g90-extruder "%*"
```
