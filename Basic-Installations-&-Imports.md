* Set up a Lean, Robust Data Science Environment with [Miniconda](https://www.youtube.com/watch?v=ePS6lII4SEg) and Conda-Forge. You can find the latest version of Miniconda [here](https://docs.conda.io/en/latest/miniconda.html).
* Go to C:\Users\miniconda3\condabin (in cmd)
* Use the conda info --envs command to access a list of all available conda environments for your user profile.
* Use the following [command](https://eduand-alvarez.medium.com/setting-up-anaconda-on-your-windows-pc-6e39800c1afb) to create a new conda environment
* conda create — name <env_name> python==X.X.X
* Use the activate command
* conda activate <env_name>
* Use the conda install -c conda-forge jupyter install the [jupyter](https://jupyter.org/) package.
* Run jupyter notebook
* Use deactivate command upon exiting
* conda deactivate
* Within the Jupyter Notebook IDE:
* Setting up the working directory YOURPATH
* import os
* os.chdir('YOURPATH')    # Set working directory
* os. getcwd() 
* Installing and importing Python packages
* !pip install yfinance, plotly, scipy, matplotlib, quantstats, ta, datetime, seaborn, pandas_ta 
* !pip install pyfolio-reloaded 
* import numpy as np
* import pandas as pd
* import yfinance as yf
* import matplotlib.pyplot as plt
* from scipy.optimize import minimize
* from scipy.stats import norm
* from scipy.stats import skew, kurtosis
* from scipy.stats.mstats import gmean
* import plotly.express as px
* from plotly.subplots import make_subplots
* import plotly.graph_objects as go
* import quantstats as qs
* import ta
* from datetime import datetime as dt, timedelta as td
* import seaborn as sns
* import pandas_ta as taa
* import pyfolio as pf