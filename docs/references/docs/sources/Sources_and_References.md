# Sources and References

These are all the sources I used for my DATA 205 project, *Catching the Warning Signs Early: How Depression and Anxiety Are Linked to Suicidal Thoughts in Young People Ages 12 to 25*. The references are in APA 7th edition format.

## Datasets

Centers for Disease Control and Prevention. (n.d.). *Suicide data and statistics*. U.S. Department of Health and Human Services. https://www.cdc.gov/suicide/data/index.html

- My second dataset. I downloaded the data behind four charts on this page as CSV files: the suicide death rate from 2001 to 2024, and the rates by age group, by sex, and by race and ethnicity.

Substance Abuse and Mental Health Services Administration. (n.d.-a). *National Survey on Drug Use and Health 2024 (NSDUH-2024-DS0001)* [Data set]. https://www.samhsa.gov/data/data-we-collect/nsduh-national-survey-drug-use-and-health/datafiles/2024

- My main dataset. I downloaded the full 2024 public-use file as a CSV.

## Data Documentation

Centers for Disease Control and Prevention. (n.d.). *Web-based Injury Statistics Query and Reporting System (WISQARS)*. https://wisqars.cdc.gov/

- This is where the data on the CDC suicide page comes from. I used it to understand how the CDC counts suicide deaths and figures out the rates.

Substance Abuse and Mental Health Services Administration. (n.d.-b). *NSDUH 2024 public use file codebook*. https://www.samhsa.gov/data/system/files/media-puf-file/nsduh-2024-ds0001-info-codebook_v1.pdf

- I used the codebook to pick my 21 columns and to find out what every number code means.

## Articles

Spitzer, R. L., Kroenke, K., Williams, J. B. W., & Löwe, B. (2006). A brief measure for assessing generalized anxiety disorder: The GAD-7. *Archives of Internal Medicine, 166*(10), 1092–1097. https://doi.org/10.1001/archinte.166.10.1092

- The NSDUH anxiety score comes from the GAD-7. I used this article for the cutoff of 10 or more for moderate or severe anxiety.

## Tools and Software

Google. (n.d.). *Google Colaboratory* [Computer software]. https://colab.research.google.com/

- I wrote and ran all of my notebooks in Google Colab.

Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., Wieser, E., Taylor, J., Berg, S., Smith, N. J., Kern, R., Picus, M., Hoyer, S., van Kerkwijk, M. H., Brett, M., Haldane, A., del Río, J. F., Wiebe, M., Peterson, P., . . . Oliphant, T. E. (2020). Array programming with NumPy. *Nature, 585*(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2

- NumPy, used for cleaning and for my calculations.

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

- Matplotlib, used to make all of my graphs.

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., & Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830. https://jmlr.org/papers/v12/pedregosa11a.html

- scikit-learn, used for my random forest model.

Python Software Foundation. (n.d.). *Python* [Computer software]. https://www.python.org/

- The programming language for all of my code.

The pandas development team. (2020). *pandas-dev/pandas: Pandas* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.3509134

- pandas, used to load, clean, and explore my data.

Virtanen, P., Gommers, R., Oliphant, T. E., Haberland, M., Reddy, T., Cournapeau, D., Burovski, E., Peterson, P., Weckesser, W., Bright, J., van der Walt, S. J., Brett, M., Wilson, J., Millman, K. J., Mayorov, N., Nelson, A. R. J., Jones, E., Kern, R., Larson, E., . . . SciPy 1.0 Contributors. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*(3), 261–272. https://doi.org/10.1038/s41592-019-0686-2

- SciPy, used for my chi-square tests.
