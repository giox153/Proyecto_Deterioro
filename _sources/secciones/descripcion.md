# **4. Descripción del conjunto de datos**

import plotly.io as pio
pio.renderers.default = "notebook_connected"
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import plotly.express as px
import plotly.figure_factory as ff
import plotly.graph_objects as go
from plotly.subplots import make_subplots
import seaborn as sns
from IPython.display import display, Math
from scipy.stats import mannwhitneyu
import pingouin as pg
import warnings
warnings.filterwarnings("ignore")
from statsmodels.stats.outliers_influence import variance_inflation_factor
from IPython.display import IFrame, display, HTML

df = pd.read_excel(r"D:\garcieri\Documents\Curso Python\Historico.xlsx")
df.head()

df.shape

columns= df.columns
columns

