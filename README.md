# CMJ with accentuated eccentric loading (CMJAEL)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TommyEBright/CMJAEL/blob/main/CMJAEL_Notebook.ipynb)

A Python notebook for analysing countermovement jumps where handheld dumbbells are released on the way down. It finds when the dumbbells were released, splits the jump into phases and calculates a small set of variables, using vertical ground reaction force from one force platform or two.

**To try it,** click the button above, then **Runtime > Run all**. It runs on the trial data for this study, so there is nothing to set up. To use your own trials, follow the instructions at the top of the notebook. Reports are saved in a `Results` folder next to the trials you run, and nothing is sent back to GitHub.

**Not using Google?** Download this repository (**Code > Download ZIP**) and open the notebook in Jupyter.

## What's in here
The `.csv` files are the trial data for this study.

- `CMJAEL_Notebook.ipynb` is the notebook. The steps have the same numbers as the steps in the paper.
- `CMJAEL_Guide.pdf` is the notebook as a PDF, with the code, figures and results for one of the study trials. Use this if you just want to read through the steps.
- `CMJAEL_Workbook.xlsx` is an Excel version for anyone who would rather not use code. It follows the same steps and gives the same results.
- `acceptable trials` has six trials from three athletes, with loads of about 20, 30 and 40% of body mass.
- `unacceptable trials` has four trials from a fourth athlete that should have been repeated (not still before the jump, not still after ground contact, dumbbells released too early and platform vibration).
- `images` has the figures used in the notebook.

![Acceptable and unacceptable trials](images/acceptable_and_unacceptable_trials.png)

Dr Thomas E. Bright, Plymouth Marjon University
