# MLOps lab · Experiments 11–16

**[Download all six experiment folders](https://github.com/mustangtorq7-ctrl/MLOPS-LAB/raw/refs/heads/main/MLOPS-LAB.zip)** &nbsp; · &nbsp; **[Open the PDF guide](MLOPS-Lab-Guide.pdf)**

## Pick one experiment

| Download | Task | Lab PC needs |
|---|---|---|
| [Experiment11.zip](https://github.com/mustangtorq7-ctrl/MLOPS-LAB/raw/refs/heads/main/Experiment11.zip) | Compare and register models | Python 3.11–3.13 |
| [Experiment12.zip](https://github.com/mustangtorq7-ctrl/MLOPS-LAB/raw/refs/heads/main/Experiment12.zip) | Reproduce a saved run | Python 3.11–3.13 |
| [Experiment13.zip](https://github.com/mustangtorq7-ctrl/MLOPS-LAB/raw/refs/heads/main/Experiment13.zip) | Test the Flask API | Python and Postman |
| [Experiment14.zip](https://github.com/mustangtorq7-ctrl/MLOPS-LAB/raw/refs/heads/main/Experiment14.zip) | Run Streamlit and Docker | Python and Docker Desktop |
| [Experiment15.zip](https://github.com/mustangtorq7-ctrl/MLOPS-LAB/raw/refs/heads/main/Experiment15.zip) | Deploy and roll back | Docker Desktop |
| [Experiment16.zip](https://github.com/mustangtorq7-ctrl/MLOPS-LAB/raw/refs/heads/main/Experiment16.zip) | Validate with GitHub Actions | Docker Desktop, Git and GitHub |

## Run on a Windows lab PC

1. Click your experiment ZIP above. For all six in one download, use **Download all six experiment folders** at the top.
2. Open **Downloads**, right-click the ZIP and choose **Extract All**. Find the experiment folder that contains **RUN.cmd**.
3. Create **MLOPS** on the Desktop. Copy only your assigned folder into it. For example, the launcher should be at `Desktop\MLOPS\Experiment11\RUN.cmd`.
4. Double-click **RUN.cmd**. Alternatively, open that experiment folder in VS Code and enter `.\RUN.cmd` in PowerShell. Read the terminal for the local address.

If you used GitHub’s **Code → Download ZIP**, extract that archive first and then extract the ZIP for your experiment inside it. The links above save a step.

## Setup notes

- **11–14** use 64-bit Python 3.11, 3.12 or 3.13 with pip and venv. Each launcher creates a local .venv. Keep internet access on for the first installation. No manual activation is needed.
- **12** prepares the missing Experiment 11 run once in its own folder. Every download includes all required source files.
- **14** starts Streamlit locally. Stop it with Ctrl+C before launching **DOCKER.cmd**.
- **15 and 16** use Docker Desktop with Linux containers. The lab PC needs permission to run Docker. The final push for 16 requires Git, GitHub sign-in and a separate repository of your own.
- Keep your models, environments and credentials private. The included README in each experiment explains the manual commands.
