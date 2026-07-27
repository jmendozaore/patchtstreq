Forecasting the Future: Time-Series Analysis with SARIMAX and Volatility Modeling



Time-series analysis is a tool that quietly powers a lot of the predictions we rely on every day. At its core, it uses patterns in past data to understand what’s likely to happen next.

Most people think of stock prices when they hear “time-series,” but the applications are much broader. Companies use it to forecast how many people will be active on their app so they can balance server load. Retail teams use it to estimate foot traffic and plan staffing. Even call centers rely on it to predict how many support calls might come in during a typical afternoon.

It’s a simple idea with surprisingly wide reach: if something changes over time, chances are you can predict it with time-series analysis.

Understanding the Foundations: What Time-Series Models Need
To explore time-series modelling, I used the hourly electricity load data from PJM(Kaggle). The dataset spans several years and captures how much power the grid needed at each hour. It’s a great example of a real-world time series and we’ll shortly see why.

Press enter or click to view image in full size

The above plot shows the energy load data(in Megawatts) on an hourly basis. Immediately, we can clearly see yearly cycles(sharp peaks during hot summers) and daily fluctuations that repeat over time.

Once we break down the time-series into components that build it, some structures start to become even clearer.

Press enter or click to view image in full size

So, when we break down a time series, we’re essentially asking: what parts of this pattern are predictable, and what parts are just noise? Decomposition separates the data into three main components:

Trend: The long-term direction the series is moving in. It smooths out short-term fluctuations so you can see whether the overall level is rising, falling, or staying stable over months or years. In our use case, there’s a clear rise and fall pattern within each year. Some summers show noticeably higher peaks (e.g., 1999 and 2001), reflecting hotter days or higher overall demand. The trend isn’t monotonic instead it oscillates, but the multi-year shape is smooth.
Seasonality: These are recurring, calendar-driven patterns. In hourly electricity data, this usually shows up as daily cycles (people waking up, cooking, cooling homes), weekly cycles (weekday vs weekend patterns), and yearly effects (summer air conditioning, winter heating). In our dataset, this component is extremely strong and very consistent. The repeating spikes reflect the daily demand cycle, and the amplitude matches what we’d expect from hourly load. The tightly packed waves confirm that seasonality is one of the dominant drivers of this series.
Residuals (or Noise): This is what’s left when trend and seasonality are removed. This captures irregular spikes and drops which is anything that cannot be explained by predictable structure.
Once the structure of the time series is clear, the next question is whether it meets the statistical assumptions required for modeling. Many forecasting methods rely on the idea of stationarity, meaning the statistical properties of the series (mean, variance, autocorrelation) stay consistent over time.

We can often get a rough sense of this by looking at the decomposition plot: if the series oscillates around a stable level without drifting upward or downward indefinitely, it may already be close to stationary after seasonal effects are removed. But the more formal way to confirm this is with a Augmented Dickey-Fuller (ADF) test(for stationarity).

Press enter or click to view image in full size

Interpreting it is straightforward:

The p-value is essentially zero, well below the 0.05 threshold.
The test statistic is far more negative than all the critical values.
Together, these indicate that the null hypothesis of “the series is non-stationary” can be rejected. In other words, our data series is statistically stationary in the form we’re modeling.

Note: Even if a time series isn’t stationary to begin with, it’s not a deal-breaker. Techniques like differencing (and seasonal differencing) can often transform a non-stationary series into a stationary one. The purpose of this test is just to confirm where the series stands before choosing the right modeling approach.

Introducing SARIMAX
Once we know the series is stationary and strongly seasonal, we can move on to one of the most widely used forecasting models for this kind of data: SARIMAX(Seasonal AutoRegressive Integrated Moving Average with eXogenous factors).

At its core, SARIMAX captures five aspects of a time series:

how past values influence the future (Autoregression)
how past errors influence the future (Moving averages)
how differencing helps stabilize the series (Integration)
how all of this repeats in seasonal cycles(Seasonality)
and how external factors influence the predictions(eXogenous factors)
Understanding Model Parameters
A SARIMAX model is written as:

SARIMAX(p, d, q) × (P, D, Q, s)

Where the first set of parameters models the short-term structure, and the second set handles the seasonal patterns.

Non-seasonal parameters (p, d, q)
p: Autoregressive (AR) order: How many past values the model looks at. Higher p means the model uses deeper historical memory.
d: Differencing order: How many times the series is differenced to remove trends or non-stationarity. If the series is already stationary, d can be 0.
q: Moving Average (MA) order: How many past forecast errors the model uses. This helps capture residual noise patterns.
Seasonal parameters (P, D, Q, s)
P: Seasonal AR order: How many past seasonal values (e.g., last day, last week) influence the current point.
D: Seasonal differencing order: Helps remove seasonal trends. For hourly energy data with a daily cycle, this might be differencing at lag 24.
Q: Seasonal MA order: Uses past seasonal forecast errors to improve predictions.
s: Season length: The length of one full seasonal cycle. For hourly data with daily seasonality, s = 24.
Exogenous Factors
One of the advantages of using SARIMAX is the ability to include exogenous features which are external variables that help explain changes in the target series. Electricity demand, for example, isn’t influenced by past load alone but it’s shaped by factors like weather, human activity, and calendar effects.

Common exogenous features for energy forecasting include:

Temperature and humidity: Hotter days drive up air conditioning usage; colder days increase heating demand.
Day-of-week or holiday indicators: Weekends and major holidays often show lower commercial and industrial load.
Weather events: Storms, heatwaves, or sudden cold fronts can cause sharp spikes.
Economic or population indicators: Growth trends influence overall consumption.
Note: SARIMAX assumes that future values of any exogenous features are known at the time of forecasting.

Choosing the Best Parameters Using Auto ARIMA
Selecting optimal parameters for a SARIMAX model can be challenging due to the large search space of potential combinations for the non-seasonal and seasonal orders. To streamline this process, we can use auto ARIMA, a stepwise algorithm that searches over candidate parameters to find the best model using a pre-defined metric(AIC in our case).

Some observations from this training:

Simple models like ARIMA(1,0,1)(0,0,0)[24] and ARIMA(0,0,0)(0,0,0)[24] produced poor fit.
Including seasonal terms generally improved performance, with models incorporating seasonal components achieving significantly better fit.
Some parameter combinations resulted in computational instability or infinite AIC.
The best model identified by auto ARIMA was: SARIMAX(2,0,0) × (1,0,1,24)

This configuration balances model complexity and fit, capturing both short-term autocorrelation through the AR(2) term and daily seasonality through the seasonal AR(1) and MA(1) components.

Note: While auto ARIMA provides a strong starting point for model selection, these parameters may be refined further based on residual diagnostics or domain knowledge.

Evaluating Model Performance
Press enter or click to view image in full size

When looking the model metrics, the AIC and BIC values indicate the relative quality of the model in balancing goodness-of-fit and model complexity. While high, these metrics are expected given the large dataset size and inclusion of multiple exogenous features. I used Mean Absolute Percentage Error to evaluate the model. On average, the model’s forecasts deviate from actual values by less than 9%, which reflects a reasonably accurate fit given the hourly granularity and inherent volatility in the time series.

Press enter or click to view image in full size

Looking at the actuals Vs forecasted values for last 7 days of our test set, we can make the following interpretations

The AR(2) component effectively captures short-term autocorrelation, while the seasonal AR(1) and MA(1) terms account for daily patterns in the series (24-hour seasonality).
Inclusion of exogenous features(weekday indicators, season indicators) improves predictive performance by integrating external influences that affect the target variable.
Plotting the 95% confidence intervals, we see high levels of uncertainty which makes some predictions risky.

Press enter or click to view image in full size

Techniques to Further Improve Model Performance
While the SARIMAX model effectively captures trends, seasonality, and exogenous effects, it assumes that the variance of residuals is constant (homoskedasticity). However, sometimes, the time-series we are trying to model can exhibit volatility clustering, where periods of high variability are followed by periods of relative calm.

Press enter or click to view image in full size

From the Residuals of the SARIMA model, the peaks indicate moments where SARIMAX under- or over-predicted the series. The volatility clustering is also visible as consecutive periods of large residuals. From the conditional volatility graph, we can see the higher periods of higher risk or uncertainty in the forecast.

To address this, ARCH (Autoregressive Conditional Heteroskedasticity) and GARCH (Generalized ARCH) models can be applied to the residuals of a SARIMAX forecast:

ARCH: Models the conditional variance of residuals as a function of past squared errors. This captures short-term bursts of volatility.
GARCH: Extends ARCH by including past conditional variances, allowing the model to capture persistent volatility patterns over time.
Typically, we would implement it as following:

Fit the SARIMAX model to capture trends, seasonality, and exogenous influences.
Extract the residuals from the SARIMAX model.
Fit an ARCH/GARCH model to these residuals to model conditional variance.
Use the combined framework for forecasting both the mean and the variance of the series.
For this dataset, I empirically chose an E-GARCH(Exponential GARCH) model. The model was applied to the residuals of the SARIMAX forecast to capture time-varying volatility and potential asymmetries in positive versus negative shocks.

Press enter or click to view image in full size

Some key observations:

The model successfully identifies volatility clustering (4.88%) and all coefficients are statistically significant, indicating the presence of conditional heteroskedasticity in the residuals.
Residuals remain non-normal, which is typical for high-frequency data with spikes, and no additional differencing was applied since SARIMAX already handled trends and seasonality.
Model fit metrics (AIC = 158,520, BIC = 158,552) show reasonable fit, but integrating EGARCH did not improve the mean forecast accuracy (MAPE = ~8.73%).
While the point accuracy did not improve, incorporating EGARCH provided dynamic, volatility-aware confidence intervals, capturing periods of high uncertainty and risk.
Press enter or click to view image in full size

From the graph, we can infer that adding EGARCH component enhanced the interpretability and reliability of forecasts by improving forecast uncertainty metrics. This is really valuable for decision-making in high-variance or risk-sensitive contexts.

In conclusion, time-series analysis helps us turn patterns into predictions, capturing both trends and uncertainty. It powers decisions across industries. From forecasting electricity demand and staffing call centers to planning retail inventory and managing server load, these models help organizations anticipate change, allocate resources efficiently, and respond to patterns before they happen.

GitHub Repo: https://github.com/RituBansal12/time-series-modelling
