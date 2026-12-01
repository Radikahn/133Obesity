## Interactive Dashboard
* The dashboard was created and published on Tableau
    * Inside the interactive_dashboard folder, it contains an image and Tableau workbook to create the dashboard
    * Link to interact with dashboard: https://public.tableau.com/app/profile/ashley.dai/viz/cs133_proj_obesity/Dashboard1?publish=yes

### How to run / config this project
*This project is managed using  [UV](https://docs.astral.sh/uv/getting-started/installation/)

Before running any of the notebooks you must first install uv, then run:
```
uv sync
```
**there are no package install scripts in the notebooks! We are leveraging `uv.lock` to sync packages for easier group development**

Once you have installed all packages via UV, you can proceed with running the notebooks as normal in a supported text editor. Just ensure that you select your kernel to be the `UV .venv` that was automatically made by the sync command you ran earlier.

It is higly recommended that UV is used to ensure compatibility and repeatability across any system.


*If for any reason you are unable to setup and run with uv a `requirements.txt` is provided and can be used to install the dependencies to start the project.*

This can be done via `pip` (after initializing a `.venv`) by running:
```
pip install -r requirements.txt
```
**YOU MUST BE ON PYTHON VERSION 3.13**

