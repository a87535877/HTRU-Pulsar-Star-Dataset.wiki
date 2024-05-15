Welcome to the HTRU-Pulsar-Star-Dataset wiki!
![](https://www.google.com/url?sa=i&url=https%3A%2F%2Ftheconversation.com%2Fthis-newly-discovered-neutron-star-might-light-the-way-for-a-whole-new-class-of-stellar-object-184050&psig=AOvVaw10RJh7SNOnofGiqzkY0kq3&ust=1715884385272000&source=images&cd=vfe&opi=89978449&ved=0CBIQjRxqFwoTCJDrvtClkIYDFQAAAAAdAAAAABAE)

## @ Project Structure

### 1. Introduction
- Overview of the project and its objectives.
- Brief explanation of pulsar data and the parameters being analyzed.

### 2. Dataset Description
- Description of the dataset used for pulsar analysis.
- Columns in the dataset and their meanings:
  - Mean_Integrated
  - SD
  - EK
  - Skewness
  - Mean_DMSNR_Curve
  - SD_DMSNR_Curve
  - EK_DMSNR_Curve
  - Skewness_DMSNR_Curve
  - Class (Pulsar vs. Non-Pulsar)

### 3. Project Structure
```
pulsar_analysis_project/
│
├── data/
│   ├── pulsar_data.csv        # Main dataset file
│   └── ...
│
├── notebooks/
│   ├── data_exploration.ipynb # Jupyter Notebook for data exploration
│   ├── data_preprocessing.ipynb  # Jupyter Notebook for data preprocessing
│   └── analysis_visualization.ipynb  # Jupyter Notebook for analysis and visualization
│
├── reports/
│   ├── project_report.docx     # Final project report document
│   ├── analysis_results.xlsx    # Excel file for analysis results
│   └── ...
│
└── src/
    ├── data_loader.py        # Python script for loading and preprocessing data
    ├── data_visualization.py # Python script for data visualization
    └── model_training.py     # Python script for model training and evaluation
```

- **data/**: Directory containing the dataset and any related data files.
- **notebooks/**: Directory containing Jupyter Notebooks for data exploration, preprocessing, analysis, and visualization.
- **reports/**: Directory containing project reports, analysis results, and any other documentation.
- **src/**: Directory containing Python scripts for data loading, preprocessing, visualization, model training, and evaluation.

### 4. Workflow
1. Data Loading and Preprocessing
   - Load the dataset (pulsar_data.csv).
   - Preprocess the data to handle missing values, outliers, and data transformations if needed.
   
2. Data Exploration and Visualization
   - Explore the dataset to understand its structure, distributions, and correlations.
   - Visualize the data using plots, histograms, heatmaps, etc., to gain insights.

3. Statistical Analysis
   - Perform statistical analysis including descriptive statistics, correlation analysis, and hypothesis testing.

4. Machine Learning Modeling (Optional)
   - If applicable, build machine learning models for classification or regression tasks using the dataset.
   - Evaluate model performance using appropriate metrics and techniques.

5. Report Generation
   - Create a final project report (project_report.docx) summarizing the analysis, findings, and conclusions.
   - Include visualizations, tables, and interpretations in the report.
   - Save analysis results in an Excel file (analysis_results.xlsx) for reference.

***


### 5. Conclusion
- Summary of key findings and insights from the analysis.
- Conclusion about the dataset, parameters, and any patterns discovered.
- Future directions or recommendations for further analysis or improvements.

# High Time Resolution Universe (HTRU): All-sky survey for pulsars and radio transients at a frequency of 1400 MHz

# HTRU-I Dataset

### Abstract: 
Pulsar candidates collected during the HTRU survey. Pulsars are a type of star, of considerable scientific interest. Candidates must be classified in to pulsar and non-pulsar classes to aid discovery.

### Motivation
Pulsar stars are a very rare type of Neutron star that produce radio emission detectable on Earth and they are of considerable scientific interest as probes of space-time and states of matter. Their emission spreads across the sky and produces a detectable pattern of broadband radio emission. However in practice almost all detections are caused by radio frequency interference and noise, making legitimate signals hard to find.

Having said that, the main purpose of this problem is to build a simple classifier using deep learning tools in order to predict wether a detected signal comes from a pulsar star or from other sources such as noises, interferences, etc.

###### High Time Resolution Universe - 
The High Time Resolution Universe (HTRU) is an all-sky survey for pulsars and radio transients at a frequency of 1400 MHz.

The Southern Hemisphere is being observed with the Parkes Multi-Beam system, the Northern Hemisphere is being observed with the Effelsberg 7-beam system. It is expected that the survey sensitivity will be similar for  both hemispheres.

These surveys will have a much higher frequency and time resolution than previous surveys like the Parkes Multi-Beam Survey. Because of this, they will suffer much less from dispersive smearing and will therefore be able to detect a much larger number of millisecond pulsars, particularly near the Galactic plane, where we expect the most exciting binary systems and a much larger population of pulsars. These surveys will likely find hundreds of millisecond pulsars, which are great laboratories for the study of fundamental physics, gravitational astronomy and astrophysics in general. Furthermore, the Effelsberg part of the survey (HTRU-North) will survey the whole Northern Hemisphere for the first time in 30 years,allowing a new high-sensitive view onto this part of the sky. The Northern Hemisphere surveys have a great advantage that new discoveries can be followed up with a large variety of radio telescopes, which maximizes scientific output.

###### Link: 
https://archive.ics.uci.edu/ml/datasets/HTRU2

###### Method - 2: 
https://psrsigsim.readthedocs.io/en/latest/pulse_nulling_example.html

###### Deep Learning Method: 
https://datauab.github.io/pulsar_stars/

###### Source:
Dr Robert Lyon, University of Manchester, School of Physics and Astronomy, Alan Turing Building, Manchester M13 9PL, United Kingdom, robert.lyon '@' manchester.ac.uk

#### Data Set Information:
HTRU2 is a data set which describes a sample of pulsar candidates collected during the High Time Resolution Universe Survey (South) [1].

Pulsars are a rare type of Neutron star that produce radio emission detectable here on Earth. They are of considerable scientific interest as probes of space-time, the inter-stellar medium, and states of matter (see [2] for more uses).

As pulsars rotate, their emission beam sweeps across the sky, and when this crosses our line of sight, produces a detectable pattern of broadband radio emission. As pulsars
rotate rapidly, this pattern repeats periodically. Thus pulsar search involves looking for periodic radio signals with large radio telescopes.

Each pulsar produces a slightly different emission pattern, which varies slightly with each rotation (see [2] for an introduction to pulsar astrophysics to find out why). Thus a potential signal detection known as a 'candidate', is averaged over many rotations of the pulsar, as determined by the length of an observation. In the absence of additional info, each candidate could potentially describe a real pulsar. However in practice almost all detections are caused by radio frequency interference (RFI) and noise, making legitimate signals hard to find.

Machine learning tools are now being used to automatically label pulsar candidates to facilitate rapid analysis. Classification systems in particular are being widely adopted,
(see [4,5,6,7,8,9]) which treat the candidate data sets as binary classification problems. Here the legitimate pulsar examples are a minority positive class, and spurious examples the majority negative class. At present multi-class labels are unavailable, given the costs associated with data annotation.

The data set shared here contains 16,259 spurious examples caused by RFI/noise, and 1,639 real pulsar examples. These examples have all been checked by human annotators.

The data is presented in two formats: CSV and ARFF (used by the WEKA data mining tool). Candidates are stored in both files in separate rows. Each row lists the variables first, and the class label is the final entry. The class labels used are 0 (negative) and 1 (positive).

Please note that the data contains no positional information or other astronomical details. It is simply feature data extracted from candidate files using the PulsarFeatureLab tool (see [10]).

### Here are the terminologies corresponding to the columns in your pulsar star dataset:

1. **Mean of the integrated profile**: This refers to the average intensity of the integrated pulse profile of a pulsar. The integrated profile represents the combined signal intensity across different phases of the pulsar's rotation.

2. **Standard deviation of the integrated profile**: This measures the variability or spread of the integrated pulse profile intensities around the mean value. A higher standard deviation indicates greater variability in the profile's intensity.

3. **Excess kurtosis of the integrated profile**: Kurtosis is a statistical measure that describes the shape of a distribution's tails relative to its peak. Excess kurtosis quantifies how much the distribution deviates from a normal distribution in terms of its tail heaviness.

4. **Skewness of the integrated profile**: Skewness measures the asymmetry of a distribution. Positive skewness indicates a longer tail on the right side of the distribution, while negative skewness indicates a longer tail on the left side.

5. **Mean of the DM-SNR curve**: This represents the average signal-to-noise ratio (SNR) of the dynamic spectrum of the pulsar's emission. The DM-SNR curve reflects the dispersion and intensity variations of the pulsar signal across different frequencies.

6. **Standard deviation of the DM-SNR curve**: Similar to the standard deviation of the integrated profile, this parameter measures the variability or dispersion of the SNR values in the DM-SNR curve.

7. **Excess kurtosis of the DM-SNR curve**: Excess kurtosis of the DM-SNR curve quantifies the shape of the SNR distribution in the dynamic spectrum, indicating how heavy or light the tails of the distribution are compared to a normal distribution.

8. **Skewness of the DM-SNR curve**: Skewness of the DM-SNR curve measures the asymmetry of the SNR distribution in the dynamic spectrum. Positive skewness indicates asymmetry with a longer tail on the right side, while negative skewness indicates asymmetry with a longer tail on the left side.

9. **Class**: This column likely represents the classification or label of each data point, indicating whether it corresponds to a pulsar (positive class) or a non-pulsar (negative class).

These terminologies describe the statistical properties, distribution shapes, and signal characteristics captured by the columns in your dataset, providing valuable insights into the nature of pulsar stars and their observational data.

#### Citation Request:

If you use the dataset in your work, please cite us using the following paper:

R. J. Lyon, B. W. Stappers, S. Cooper, J. M. Brooke, J. D. Knowles, Fifty Years of Pulsar Candidate Selection: From simple filters to a new principled real-time classification approach, Monthly Notices of the Royal Astronomical Society 459 (1), 1104-1123, DOI: 10.1093/mnras/stw656

If possible, please also cite the DOI of the data set directly:
R. J. Lyon, HTRU2, DOI: 10.6084/m9.figshare.3080389.v1.

**Acknowledgements**

This data was obtained with the support of grant EP/I028099/1 for the University of Manchester Centre for Doctoral Training in Computer Science, from the UK Engineering and Physical Sciences Research Council (EPSRC). The raw observational data was collected by the High Time Resolution Universe Collaboration using the Parkes Observatory, funded by the Commonwealth of Australia and managed by the CSIRO.

### More Details:
https://www.mpifr-bonn.mpg.de/research/fundamental/htru

## Compare the relevant parameters in your dataset to understand their importance and relationships:

1. **Mean of the Integrated Profile vs. Standard Deviation of the Integrated Profile**:
   - The mean of the integrated profile provides information about the average intensity of the pulsar signal.
   - The standard deviation of the integrated profile measures the variability or spread of the signal intensities around the mean.
   - Comparing these two parameters helps understand both the average intensity level and the degree of variation in the pulsar's integrated profile.

2. **Excess Kurtosis of the Integrated Profile vs. Skewness of the Integrated Profile**:
   - Excess kurtosis of the integrated profile quantifies the shape of the intensity distribution, specifically focusing on the tail heaviness compared to a normal distribution.
   - Skewness of the integrated profile measures the asymmetry of the intensity distribution, indicating whether one tail is longer than the other.
   - These parameters together provide insights into the shape, tail behavior, and symmetry of the integrated pulse profile.

3. **Mean of the DM-SNR Curve vs. Standard Deviation of the DM-SNR Curve**:
   - The mean of the DM-SNR curve represents the average signal-to-noise ratio (SNR) across different frequencies.
   - The standard deviation of the DM-SNR curve measures the variability or dispersion of the SNR values in the dynamic spectrum.
   - Comparing these parameters helps understand both the average SNR level and the degree of variation in SNR values across frequencies.

4. **Excess Kurtosis of the DM-SNR Curve vs. Skewness of the DM-SNR Curve**:
   - Excess kurtosis of the DM-SNR curve quantifies the shape of the SNR distribution, focusing on tail behavior compared to a normal distribution.
   - Skewness of the DM-SNR curve measures the asymmetry of the SNR distribution, indicating whether one side of the distribution has a longer tail.
   - These parameters together provide insights into the shape, tail heaviness, and asymmetry of the SNR distribution in the dynamic spectrum.

5. **Class (Pulsar vs. Non-Pulsar)**:
   - The 'Class' column represents the classification or label of each data point, distinguishing between pulsar (positive class) and non-pulsar (negative class) instances.
   - This column is crucial for supervised learning tasks, where the goal is to build a predictive model to classify new instances as pulsars or non-pulsars based on the given parameters.

By comparing and analyzing these relevant parameters in your dataset, you can gain a comprehensive understanding of the characteristics, variability, and classification aspects of pulsar signals.