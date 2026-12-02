
# semi-automated label generator
## _Quick walkthrough_
1. The script is split into 2 parts for ease of debugging and tracing problems with custom labels from raw CSVs
2. `generateLabels.py` will take in up to 4 platforms' csv to sanitize, outputting `standardized_columns.csv`
3. `merge.py` will take `standardized_columns.csv` and merge all orders with the same ID or same address and receiver into a single label, outputting `merged_labels.csv`
4. To use this, simply extract the zip anywhere and replace the "_orders.csv" with your own and execute `generateLabels.py` then once it is complete (`standardized_columns.csv` appears), run `merge.py`. 
5. Later updates added 2 more QOL scripts to deal with tracking automation and parcel label creation.
6. `createLabels.py` will take `sendle_batch_csv_template.csv` as input and read the API token for Sendle in `secrets.json`, and outputs `YYYYMMDD_basic.pdf` and `YYYYMMDD_sendle.pdf`. Tracking information from sendle will also be output in `tracking_updates.csv`
7. `dispatch.py` takes in `ebay_orders.csv` `merged_labels.csv` `kogan_orders.csv` `tracking.csv` and outputs `koganDispatch.csv` and `ebayDispatch.csv`

#### `generateLabels.py`

> this script will deal with everything WITHIN a row
- this script requires the raw CSVs to be named as `<platform>`_orders.csv
- eg. eBay_orders.csv, Catch_orders.csv
- anything ending in "_orders.csv" WILL BE READ, so avoid this name for other files that might exist in the folder

#### `merge.py`
> this script will deal with everything involving multiple rows, hence the name merge
- this script requires the previous step CSV to be named exactly `standardized_columns.csv`
- if any unrecognisable envelope names are found, Error will be appended to its name
- this operates with the assumption as below
```
untracked:
every 3 small will be equivalent to 1 c5 
every 2 c5 will be equivalent to 1 c4
every 2 c4 will be equivalent to 1 parcel-medium
every 3 parcel-medium = 1 parcel exlarge

tracked:
every 2 tmp-small will be equivalent to 1 tmp-c5 
every 2 tmp-c5 will be equivalent to 1 parcel-medium
every 3 parcel-medium = 1 parcel exlarge

express:
every 3 express = 1 parcel-express
```
- it operates based on MINIMUM capacity, as defined in the files, and all computation is literally just summing the MINIMUM required capacity, then picking the closest one (capacity of 30 will return Parcel-Medium rather than Parcel-ExLarge)
- skips everything with only 1 packaging (no need to waste time computing merge with nothing)
- skips ? (please fix in listings)
- hierarchy diagram 
![Packages Diagram](images/package-hierarchy.png)

#### `createLabels.py` 
> this script is only responsible for drawing parcel labels and BUYING parcel labels from sendle (discontinued)
- this script will read the address and label information from  `sendle_batch_csv_template.csv` and read the API token for Sendle in `secrets.json`
- the labels will be generated in the specified format (alterable from code) and outputs `YYYYMMDD_basic.pdf` and `YYYYMMDD_sendle.pdf`. 
- Tracking information from Sendle will also be output in `tracking_updates.csv`
- The label return address can be toggled with -warehouse args (required)
- The label price threshold can be adjusted with -threshold (optional). Since Sendle shut down, the default has been set to 999 so no Sendle API requests will be sent.

#### `dispatch.py` 
> this script reads the downloaded tracking google sheet and combines the raw order files to generate importable dispatch files.
- Read raw order information from `ebay_orders.csv` and `kogan_orders.csv` 
- Read combined order details from `merged_labels.csv` 
- Read tracking info manually entered for dispatch in `tracking.csv` 
- Combines info from all the above to create importable`koganDispatch.csv` and `ebayDispatch.csv`

## HOW TO RUN
1. Download the latest Python (At the time of writing, I used python 3.13) https://www.python.org/downloads/
2. Open CMD or terminal in the location you extracted the files to
3. doing `ls` in the cmd or terminal should show you the .py files
4. in terminal or cmd:
```
python3 generateLabels.py && python3 merge.py
```

## If your computer cannot recognize python as a runnable
#### Windows Instructions
1. Open Environment Variables
> Press Win + S and search for Environment Variables.
Select Edit the system environment variables.
In the System Properties window, click Environment Variables.
2. Set a New Environment Variable
> Under User variables or System variables, click New.
Fill in:
Variable Name: (e.g., PYTHONPATH)
Variable Value: Add the path to the directory containing your Python files, separated by semicolons (;) if there are multiple paths (the path to your python3 FOLDER, the one holding your python executable). Example:
```bash
C:\Python39\python.exe
```
3. Edit an Existing Variable (Optional)
> Find an existing variable like PYTHONPATH.
Click Edit and append the directory path, separated by a semicolon (;).
4. Save and Apply
> Click OK to save changes.
Restart any open Command Prompt, PowerShell, or IDE for the changes to take effect.

#### macOS/Linux Instructions
1. Set a Permanent Environment Variable
>Open your shell configuration file:
For Bash: ~/.bashrc or ~/.bash_profile
For Zsh: ~/.zshrc
Add the following line: (the path to your python3 FOLDER, the one holding your python executable)
```bash
export PYTHONPATH=$PYTHONPATH:/usr/bin/python3
```
> Save the file and reload it:
```bash
source ~/.bashrc
```
or
```bash
source ~/.zshrc
```

#### Pre-requisites
Once python has been installed, do 
```bash 
python3 -m ensurepip --upgrade
```
to install the python package manager, which allows you to install dependencies easily, then once done, do:
```bash
pip install -r requirements.txt
```
To use the startup script without typing commands, please make sure to paste this in powershell as ADMIN
```bash
Set-ExecutionPolicy RemoteSigned
```

To use the Sendle/Basic Parcel automation, please get the secrets.json and place it in the project root 
![root Diagram](images/secrets.png)

### Easy Run Mode
To simplify the workflow, the scripts have autorun:
> For Windows:
```.\run.ps1```
> For MacOS:
```./run.sh```

If Windows blocks it
>If you get an error saying execution of scripts is disabled on the system, allow local scripts for the current user:
```Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser```
