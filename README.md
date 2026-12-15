# Applied Statistics Assessment

Lecturer: Ian McLoughlin  
Applied Statistics S-2026  
Atlantic Technological University - ATU Galway Mayo.  

Author : Maroua EL imame  
Submission deadline : 20/12/2026


<br>
<br>
<br>
<br>


## Introduction

This project documents the development and completion of the tasks assigned for the Applied Statistics module assessment. The content follows the structure outlined in the assignment brief, addressing each problem in the sequence provided.
<br>


## Repository Structure

The repository contains the following files:

```text
├── problems.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── AGENTS.md
```

* problems.ipynb`: The main Jupyter Notebook containing the statistical analysis, Python code, mathematical explanations, visualisations and interpretation of results.

* README.md`: Provides an overview of the project, assessment problems, repository structure and instructions for reproducing the analysis.

* requirements.txt`: Lists the Python libraries required to run the notebook.

* .gitignore`: Specifies files and directories that should be excluded from Git version control.

* AGENTS.md`: Provides guidelines for the responsible use of AI as a learning and programming aid, supporting the student's understanding and independent development of the assessment.  
<br>

## Purpose & Target Audience

This project analyses and visualises the Iris dataset as part of my coursework. The README provides an overview of the analysis, explains how to set up the environment, and outlines how to run the code.  
It is intended for readers with a computing background who may be unfamiliar with the specific tools and libraries used in the project.
<br>  

## Assessment Problems

*   Problem 1: Exploring Petal Length. 

    This part investigates the distribution of petal lengths in the Iris dataset through statistical analysis and visualisation. By plotting histograms and overlaying normal distribution curves, the analysis aims to understand the patterns and variability in petal length across all 150 flowers and compare the three iris species.  
    The goal is to explore the differences between species and evaluate whether a normal distribution provides a suitable representation of petal length data. 
    <br>
<br>

___

*   Problem 2: Correlation Between Petal Length and Petal Width

    This part investigates the relationship between petal length and petal width in the Iris dataset through statistical analysis and visualisation. By calculating Pearson correlation coefficients and creating scatter plots with linear regression lines, the analysis examines the relationship across all 150 flowers and within each of the three Iris species.

    The goal is to explore and compare the strength and direction of the linear relationship between petal length and petal width across the complete dataset and within each species.
<br>

___


*   Problem 3: Comparing Species Using t-Tests

    This part investigates the differences in petal length and petal width between the three Iris species through statistical hypothesis testing. 
    By performing independent-samples t-tests, the analysis compares the mean petal length and mean petal width between each pair of species.

    The goal is to determine whether the differences between species are statistically significant using a significance level of 0.05, and to interpret the results of each comparison.
<br>

___

*   Problem 4: Comparing the Species Using ANOVA

<br>
-


## Research and documentation  

The Applied Statistics lecture videos and accompanying lecture notes provided by lecturer are the primary learning resources for this assessment.  

AI is used as a supplementary learning and programming aid. Guidelines for its responsible use are documented in the `AGENTS.md` file.  

Official documentation and relevant references are used to support the methods and tools applied throughout the project. The notebook includes explanations of key concepts, comments to clarify the code, and visualisations to support the analysis.   

References are provided where relevant to explain the methods used and their application to the assessment.  

<br>  

## Environment Setup   

Requirements:  

Python 3  
Visual Studio Code  
Python extension for VS Code  
Jupyter extension for VS Code  
Git (for cloning the repository)  


<br>  

Dataset

The Iris dataset is loaded directly from a URL in the notebook. An internet connection is required to access the data.  
No manual dataset download is necessary.  
<br>  

Setup Instructions:  

Install Python 3, Visual Studio Code and Git if they are not already installed.  
Install the Python and Jupyter extensions from the Extensions panel in VS Code.  

Clone the repository from GitHub to your local machine.  
Alternatively, download the repository as a ZIP file from GitHub and extract its contents.

Open the project folder in VS Code.  

Open the terminal using Terminal > New Terminal.  

Install the required libraries:  
```bash
pip install numpy pandas matplotlib scipy
```
or
```bash
python -m pip install -r requirements.txt
```


Open the problems.ipynb notebook file in VS Code.  
Select a Python kernel when prompted.  
Ensure that the selected Python environment is the same environment in which the required libraries were installed.
Run the notebook cells in order to reproduce the analysis.  
Alternatively, click Run All at the top of the notebook to execute all cells in sequence.  
The statistical calculations, tables and visualisations will be displayed directly within the notebook.

<br>

For further information refer to the VS Code, Python documentation and Jupyter Notebook documentation.  
[Jupyter Notebooks in VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)   
[Python Documentation](https://docs.python.org/3/)  
[Python in VS Code](https://code.visualstudio.com/docs/python/python-tutorial)  
[Python Downloads](https://www.python.org/downloads/)  
[Visual Studio Code Downloads](https://code.visualstudio.com/download)  
[Git Downloads](https://git-scm.com/downloads)  






## Contact
Maroua El imame  
Author and sole contributor  
G00472980@atu.ie



