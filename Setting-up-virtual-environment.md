Put this in your `~/.bash_profile`

```bash

make_venv(){

    echo "activating conda env " $1 " ..."
    conda activate $1

    echo "creating virtual environment venv-hpx360-win ..."
    python -m venv venv-hpx360-win --system-site-packages

    echo "adding conda environment auto-activate command ..."
    echo -e '\nconda activate ds-py38' >> venv-hpx360-win/Scripts/activate # for Windows
    echo -e '\nconda activate ds-py38' >> venv-hpx360-win/bin/activate # for Linux/macOs

}
```

Now make the virtual environment with conda environment of your choice as the base environment (for e.g. `ds-py38`)

```
$ make_venv ds-py38
activating conda env  ds-py38  ...
creating virtual environment venv-hpx360-win ...
adding conda environment auto-activate command ...
```

Choose the default interpreter for the project from vscode.