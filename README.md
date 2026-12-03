# Methodology

Regression: OLS regression, a subset of linear regression.

## 1. Simple regression w/o control variable

**Why?**

To see if a linear relationship (at least broadly) exists between CAD/USD exchange rates and WTI front month prices. The CAD/USD exchange rate quantifies the value of the USD with respect to the CAD, i.e. how much CAD is needed to make a USD. I decided to view it as a proxy for the CAD's value. I did not include a control variable at this stage, so I could see the effects of considering one or more later on. I characterize the linear relationship using the R² metric (coefficient of determination).

## 2. Simple regression w/o control variable over 10-year periods

**Why?**

Given the original coefficient of determination was measured over multiple decades, I wanted to obtain the R² for each decade to see which decades would decrease the predictive power of WTI front month prices over the CAD/USD exchange rate.

## 3. Added the difference between US and CAD bond yields as a control variable

**Why?**

US and CA government bond yields are real-time instruments based on the respective countries' fixed interest rates. The difference in two countries' bond yields impacts their currency's value by driving foreign investment. For example, if the difference in bond yields between the US and CA is positive, i.e. US bond yields are higher, foreign investment into the US bond market will increase, and so will the USD's value, which will lead to the CAD/USD exchange rate increasing. I defined the US-CAD bond yield difference as a control variable because I want to isolate interest rates and their market effect on currency from my cross-decade linear regression, since I'm interested in the relationship between CAD/USD exchange rates and WTI front month prices specifically.

## 4. Simple regression w/ bond yields diff as control variable over 10-year periods

**Why?**

To see if the R² changes now that interest rates are isolated from the CAD/USD exchange rate. It's worth noting that I was only able to find official 10-year bond yield data for CA from 2001 onwards. So I had to truncate the US bond yield data (older data was available) to align it with CA's.

## 5. ADF test on CAD/USD exchange rates & WTI front month prices (undifferenced)

**Why?**

I noticed that the R² values for the remaining decades after adding the control variable were unusually high. For example, in the 2010s, the R² was 0.917. Concretely, that means 91.7% of the variance in CAD/USD exchange rates can be explained by WTI front month prices, leaving 8.3% of variance to omitted variables, random noise, measurement error, etc. R² values that high are uncommon for regressions involving financial time series. Also, I knew both series had a general upward progression over the decades in question. Non-stationarity is documented as one of the main causes of spurious regressions, so I wanted to run ADF tests to determine if it applied in my case.

The ADF test is a hypothesis test where the null hypothesis states that the series possesses a unit root. A unit root is a feature of a series that makes it non-stationary. Non-stationary means that in the long run, the series' mean, variance, and autocorrelation don't revert to some baseline, i.e. they wander. The mean is the average value the time series will take. The variance is the amount by which a given value will diverge from the mean. Autocorrelation is the correlation that a present value of a random variable will have with its previous value. Correlation is the size and direction of a link between two or more random variables.

## 6. ADF test on CAD/USD exchange rates & WTI front month prices (differenced)

**Why?**

The p-value for the ADF test on WTI front month prices was at the 0.065 mark (0.015 above the 0.05 threshold), a borderline/ambiguous result. So I wanted to be certain of the stationarity of the WTI front month prices. I differenced both time series and ran an ADF test on them. Differencing a time series means computing the difference between the series shifted forward by 1 and the initial series, to get a series of period-over-period changes. Differencing a time series is useful for checking stationarity because a series is, by definition, non-stationary if its differenced version is stationary.

I obtained very small p-values, below 0.05, meaning the differenced series were stationary. This confirmed that my previous regressions were spurious. They were spurious because both the CAD/USD exchange rate and WTI front month price wander and follow similar upward and downward trends, which over-inflated the R² values and simulated a linear relationship.

## 7. Cointegration test on CAD/USD exchange rates & WTI front month prices (undifferenced)

**Why?**

Cointegration is used to determine if a long-run equilibrium relationship exists between non-stationary time series, which correlation alone cannot establish, since a high correlation can arise even between series with no stable underlying relationship.

In this case, the cointegration test follows the Augmented Engle-Granger procedure. The p-value ended up being squarely above the 0.05 threshold, which meant that the undifferenced series were not cointegrated. It's worth pointing out that, unlike the previous tests, I did not run a cointegration test on the differenced time series, because cointegration requires non-stationarity to be meaningful.

## 8. Expected value of CAD/USD exchange rates (differenced)

**Why?**

At that point, I wanted to test if my undifferenced time series behaved like random walks. The ADF tests of Parts 5 and 6 pointed to the undifferenced time series being non-stationary and the differenced time series being stationary. However, I still had to show a set of properties in the differenced time series. In particular, I had to show that the expected value of the CAD/USD exchange rate was 0 in the long run.

Given I was dealing with a sufficiently large sample, I simply had to compute the mean of the sample and check if it was close to 0, since, by definition of the Law of Large Numbers, the sample mean would be a reliable estimator for the population's expected value. Then I ran Student's t-test to check if the deviation in my sample's mean from the population's mean (in this case assuming popmean = 0, to satisfy the property) came from sampling randomness. The p-value was squarely above 0.05, so I failed to reject the null hypothesis that the expected value of the differenced CAD/USD exchange rate was 0.

## 9. Expected value of WTI front month prices (differenced)

**Why?**

Same reason as above. I have to show that the expected value is 0 to satisfy one of the properties of differenced time series in the case of random walks.

## 10. Autocorrelation of CAD/USD exchange rates (differenced)

**Why?**

## 11. Autocorrelation of WTI front month prices (differenced)

**Why?**