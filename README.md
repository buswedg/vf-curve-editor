# vf-curve-editor

Pulled the repo from [nvapioc](https://github.com/Demion/nvapioc) and made some changes to the source code to create 'nvapi-cmd', which you can find [here](https://github.com/buswedg/nvapi-cmd). One of the changes made allows voltage/frequency curves to be loaded and applied to the GPU direct from a csv file. Hence, I created a quick curve editor using [LibreOffice Calc](https://www.libreoffice.org/download/download-libreoffice/) which allows one to target undervolt parameters (target max voltage and frequency) and build the desired curve automatically.

I just got a 5090FE, so this is all focused around that card right now. But I'll continue to build on this as I come up with other ideas or work with other GPUs.

## Examples

Below are some example of how to make use of nvapi-cmd with a custom curve:

- Reset voltage/frequency curve (to default values) for GPU ID 1:

```bash
nvapi-cmd -curve 1 0
```

- Save voltage/frequency curve for GPU ID 1 to 'curve.csv':

```bash
nvapi-cmd -curve 1 -1 curve.csv
```

- Load and set voltage/frequency curve for GPU ID 1 from 'curve.csv':

```bash
nvapi-cmd -curve 1 1 curve.csv
```

- Example voltage/frequency curve file (`curve.csv`):

```csv
voltageUV,frequencyKHz
450000,210000
460000,210000
465000,210000
470000,210000
475000,210000
485000,255000
490000,300000
495000,330000
500000,375000
```
