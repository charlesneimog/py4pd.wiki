## Introduction

`py4pd` allows the use of Python within PureData. It has the same goal as py/pyext, being simpler to keep up to date, to use modules, and other things. The aim is to expand the PureData possibilities with all functions available with modules like `music21`, `neoscore`, and `om_py`, my module where I am implementing functions and methods from OpenMusic.

If you want to use `py4pd` (without Python Programing) I'd recommend to go to: `Object Documentation`.

#### Generations of Scores

<img src="https://user-images.githubusercontent.com/31707161/221920333-3c7cfba3-9140-4461-bcdd-a089bf66c577.gif" width=80% height=80%> 


## How to Install

First you need to install the `py4pd`, to do that, open PureData, go to `Help` → `Find Externals`, and search for `py4pd`. Finally install it. I am trying to make possible use py4pd without install Python, this is not possible yet, so you need to install Python. The Python version must be the same version that `py4pd` is using. This information is available in inside the py4pd help file or the the table:

<table style="width:100%">
  <tr>
    <th>py4pd Version</th>
    <th>Python Version</th>
  </tr>
  <tr>
    <td>0.5.0</td>
    <td>Python 3.11 <b> | </b> <a href="https://www.python.org/downloads/release/python-3110/" target="_blank">Download</a></td>
  </tr>
  <tr>
    <td>0.4.0</td>
    <td>Python 3.11 <b> | </b> <a href="https://www.python.org/downloads/release/python-3110/" target="_blank">Download</a></td>
  </tr>
  <tr>
    <td>0.3.0</td>
    <td>Python 3.11 <b> | </b> <a href="https://www.python.org/downloads/release/python-3110/" target="_blank">Download</a></td>
  </tr>
  <tr>
    <td>0.2.0</td>
    <td>Python 3.10 <b> | </b> <a href="https://www.python.org/downloads/release/python-3100/" target="_blank">Download</a></td>

  </tr>
  <tr>
    <td>0.1.0</td>
    <td>Python 3.10 <b> | </b> <a href="https://www.python.org/downloads/release/python-3100/" target="_blank">Download</a></td>
  </tr>
</table>

## Configuration

### Use External Modules in PureData Patches

The main aim of `py4pd` is to use external modules. To install modules to be used by `py4pd` you need to install modules inside a folder called `py-modules`. For example, if I want to use `neoscore` in my `pd` patches I can run `pip install neoscore -t py-modules` inside the folder where is the patch the you are working. The `-t` option means `target` or the folder where the external modules will be installed. 

#### Sharing patches
For research purposes, it is possible to re-use `py-modules` in another computers of the same plataform. For example, if `py-modules` is created in Windows computers, will be possible to re-use the folder without need a new installation. This can contribute with the share of your researcher make in pure Python. 

#### Using conda enviroment

It is possible to use enviroment of conda or others, for that you have 2 options.
* Send the `packages` message +  the pathname where the modules are, or
* Use one file called `py4pd.cfg` inside the folder where the `pd` patch is located.

For example, if I want to use my conda enviroment called `composition`, I can save the `py4pd.cfg` with the following config:
```
packages = /home/neimog/miniconda3/envs/composition/lib/python3.11/site-packages

```

#### Config for py4pd

The idea of packages can be used for others parameters, like `thread` or `editor`. Where `thread = 1` means that it is enable and `thread = 0` means it is disable for all `py4pd` objects inside the current `pd` patch. 

:warning: `py4pd` is not working with threads yet, I am waiting for the PEP 684 implementation in Python. It will be more stable and easy.

```
thread = 1

```

Finally, you can use this idea with the keyword `editor`. There are, for now, four implemented editors: `vscode`, `nvim` (tested), and `sublime` and `emacs` (not tested). The standard editor is `vscode`, if you want to use, for example, `nvim` you can set `editor = nvim` inside `py4pd.cfg` or use the message `editor nvim` from puredata.
```
editor = nvim
```
See the example in puredata environment. 

![Editor Example](https://user-images.githubusercontent.com/31707161/220961739-02cc8db3-6d5b-4d92-a4bf-e1aad27245f6.gif)
