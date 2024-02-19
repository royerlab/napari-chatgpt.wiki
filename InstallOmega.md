## Installation from within napari:

You can install `napari-chatgpt` directly from within napari in the Plugins>
Install/Uninstall Plugins menu.
(Please note that the Omega agent will happily install packages in the
corresponding environment).

IMPORTANT NOTE: Make sure you have a recent version of napari! Ideally, the
latest one!

## Installation in a new conda environment (RECOMMENDED):

Make sure you have an [miniconda](https://docs.conda.io/en/latest/miniconda.html) installation on your system.
Ask [ChatGPT](https://chat.openai.com/auth/login) what that is all about if you are unsure ;-)

Create environment:

    conda create -y -n napari-chatgpt -c conda-forge python=3.9

Activate environment:

    conda activate napari-chatgpt 

Install [napari](napari.org) in the environment using conda-forge: (very important on Apple M1/M2)

    conda install -c conda-forge napari pyqt

**Or**, with pip (linux, windows, or Intel Macs, _not_ recommended on Apple M1/M2!):

    python -m pip install "napari[all]"

Install napari-chatgpt in the environment:

    python -m pip install napari-chatgpt

## Installation variations:

To install the latest development version (not recommended for end-users):

    conda create -y -n napari-chatgpt -c conda-forge python=3.9
    conda activate napari-chatgpt
    python -m pip install "napari[all]"
    git clone https://github.com/royerlab/napari-chatgpt.git
    cd napari-chatgpt
    pip install -e .
    pip install -e ".[testing]"

or:
    
    # same steps as above and then:
    pip install git+https://github.com/royerlab/napari-chatgpt.git

## System-specific tweaks:

On Ubuntu systems, I recommend setting changing the UI timeout, 
otherwise, whenever Omega is thinking, the UI will freeze, and a popup will block
everything which is very annoying:

    gsettings set org.gnome.mutter check-alive-timeout 60000