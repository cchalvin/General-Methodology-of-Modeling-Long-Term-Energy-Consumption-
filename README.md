This model comes from our intuition that energy is periodically affected by seasonal wealth and regional economic activity over time. We use periodic normal density functions as basis functions to fit the seasonal effect and kernel smoothing to conclude the overall trend of the energy type. Finally, we also use the SARIMA model with a half-year period to extract extra cross-year information or the overall trend missed in the local kernel trend part to reduce model bias and enhance model fitness and robustness.

In conclusion, using a linear model on logarithmic energy consumption from the seasonal, local trend, and overall trend fits very well on Hong Kong energy data. Moreover, we may infer backward the reasons for the seasonal effect by choosing a suitably small K for the basis functions, and hopefully obtain the location and sparseness of that effect. However, this model faces a certain prediction error due to the randomness from SARIMA and model error, and awaits further improvement advice.


The report links are: https://cchalvin.github.io/General-Methodology-of-Modeling-Long-Term-Energy-Consumption-/

And the data of Hong Kong Energy Consumption are downloaded from https://www.censtatd.gov.hk/tc/web_table.html?id=915-91001. 






