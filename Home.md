#Empirical Test on Return Predictability of The Taiwan Stock Market

## Abstract

This study discusses the return predictability of the Taiwan stock market. This article uses the regression of continuously compounded return on the dividend-­price ratio featured in Fama and French (1988), to show the relation between the predictable component of the stock return and dividend-­price ratio in different time horizons. The dividend-­ratio model in Campbell and Shiller (1989) is also adopted to support the relation. With vector auto-­regression, the dividend-­ratio model is used to further decide the statistical significance of expectations in relation to future dividends and discount rates for log dividend price ratio

## Introduction
### Taiwan stock market is predictable
* The proportion of outstanding shares in the market held by juristic persons, is far lower than the proportion of stock owned by natural persons (who likely behave more irrationally).
* The government often intervenes with trading via policies including stock amplitude limitation and setting a ceiling or a floor for the market index.
* Small-­scale stock market is easily controlled by the authority through the national security fund.

## Methodology
### Continuously Compounded Return Regression
Continuously compounded returns regresses on the dividend-­price ratio is represented as:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/continuously_compounded_return.png" alt="alt text" height=50 hspace=100>

b(t, k) is supposed to aggregate the different coefficients derived from regressions of one-­period return on the divided-­price ratio in different periods from time t + 1 to t + k:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/estimates_accumulation.png" alt="alt text" height=30 hspace=100>

R-square increases with time horizon in the following approximately form:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/R_square.png" alt="alt text" height=50 hspace=100>

From above equations, the estimates b, are supposed to be larger in regression of continuously compounded returns for long horizons than for short horizons. This demonstrates the predictable component return comes to be more important for long return horizons. Similarly, the forecast power, 𝑅2, is anticipated in the same story growing with the time horizon.

### Dividend-­Price Ratio Model

This model is derived from the gross return on the portfolio, which is written as:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_gross_return_on_portfolio.png" alt="alt text" height=50 hspace=100>

After rearranging in terms of the key element, dividend-­price ratio, the equation can be reformed to give:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_arrange_gross_return.png" alt="alt text" height=50 hspace=100>

Where, realized gross return on the portfolio can be deduced by log as:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_log_arrange_gross_return.png" alt="alt text" height=150 hspace=100>

This study takes a first order Tayler series expansion centered on the geometric mean of prices and dividends. The equation becomes:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_approximate_gross_return.png" alt="alt text" height=35 hspace=100>

It is not hard to find that it is a forward difference equation in dividend-price ratio.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_the_dividend_model.png" alt="alt text" height=35 hspace=100>

So it can be resolved using forward recursion substitution in the usual way.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_forward_recursion_to_t.png" alt="alt text" height=70 hspace=100>

Likewise, recursion substitution can be resolved with a transversality condition, where the identity is transformed to:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_forward_recursion_to_infinity.png" alt="alt text" height=70 hspace=100>

By taking the expectations of the both sides of the equation, the equation comes to:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/2_forward_recursion_for_expectation.png" alt="alt text" height=70 hspace=100>

If the market is efficient, the equation tells the aggregate of the future one-­period expected dividend growth rates and the future one-period expected discount rates is an optimally predicted value from the dividend-ratio model and should be equal to real dividend yield.

### Vector Autoregressions and Restrictions

Since above equation represents a linear equation based in the future, VAR can be used to forecast the values of expected returns and dividend growth rates in future equilibrium. A VAR lag length of one for two-variable version is taken to have

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_two-version_VAR.png" alt="alt text" height=100 hspace=100>

Then, dividend-price ratio and dividend-adjusted return can be represented by

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_two-version_VAR_component.png" alt="alt text" height=70 hspace=100>

Combining with the above linear equation, the equality of real dividend-price ratio and theoretical dividend-price ratio should hold

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_two-version_VAR_real_theoretical_equation.png" alt="alt text" height=70 hspace=100>

Removing the summation by resolving to infinity:

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_two-version_VAR_sol_inf.png" alt="alt text" height=70 hspace=100>

Furthermore, increased usual statistical test on the model can be expressed as the linear restriction, Wald test, which is shown as

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_two_variable_linear_restriction_wald_test.png" alt="alt text" height=45 hspace=100>

For analysing the relative significance of expectations for future dividends and discount rates in the log dividend-­price ratio the two-version VAR can be expanded to three-version VAR. The following lists related dividend-price ratio with three-version VAR.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_three-version_VAR.png" alt="alt text" height=70 hspace=100>

And it's related linear restriction.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_three_version_var_linear_restriction_wald_test.png" alt="alt text" height=45 hspace=100>

The dividend-price ratio model can be decomposed into three different regressions on dividend-­price ratio variable in time t, which are respectively: the present value of future returns, the present value of future dividend growth rates and future dividend-­ratio discounted at the rate.These regressions help to see forecast power in the dividend-­price ratio for the three regressands in different time horizons.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/3_decomposition_of_dividend_price_ratio_model.png" alt="alt text" height=200 hspace=100>


## Data
### Two reasons of testing the characteristics of stationarity of various series.
1. stationarity of stochastic processes underlies standard theory of inference in regressions.
2. When the dividend-price ratio model with VAR was used to describe the characteristics of the movement of the dividend-­price ratio, the results significantly relied on the stationarity assumption

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/4_stationary_test.png" alt="alt text" height=550 hspace=50>

## Empirical Results

In the experiment continuously compounded return regression on dividend-­price ratio, the evidence provides sufficient argumentation that the long horizon returns in the Taiwan stock market are more predictable via dividend-­price ratio, which shows the same result as Fama and French's study.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/5_continuously_compounded_return.png" alt="alt text" height=200 hspace=50>

The following results found from the Taiwan market in the regressions are related to the findings of Fama and French. It is also evident that the log dividend yields tend to move with future dividend growth from ex post data, in both the direct and VAR methods, which can be reflected by two over three of the dividend-­price ratio in opposite direction.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/5_long-run_regression_coefficients.png" alt="alt text" height=350 hspace=50>

From table 4, if the expected return of these two models are true, the theoretical dividend-­price ratio would place a unit weight on the actual dividend-­price ratio, and a zero weight on adjusted discount rate. 

When k = 1, numbers show that the market seems efficient and can be barely predicted in short horizon
* estimate = 0.970/0.969 <br/>
Theoretical dividend-price ratio places an approximately unit weight on the actual dividend-price ratio with strong significance
* deviation ratio = 1.05/1.049, correlation = 0.924/0.924 <br/>
Real and theoretical dividend-price ratio move almost the same direction with the same variation.
* Wald test = 0.36/0.35 <br/>
Theoretical dividend-price ratio doesn't Granger cause actial dividend-price ratio.

When k = ∞, numbers reveal that the predictablity is more stronger.
* estimate = 0.723/0.716 <br/>
Theoretical dividend-price ratio places about 0.7 weight on the actual dividend-price ratio with strong significance
* deviation ratio = 0.723/0.716, correlation = 0.9997/0.9997 <br/>
Real and theoretical dividend-price ratio move almost the same direction with 60% variablity.
* Wald test = 0.00/0.00 <br/>
Theoretical dividend-price ratio does Granger cause actial dividend-price ratio.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/5_dividend-price-ratio_model_with_VAR.png" alt="alt text" height=900 hspace=50>

The following experiment uses this metric for assessing the validity of the Taiwan stock market. If predictability of real stock returns were completely attributed to a time-­varying expectation of future returns, the excess stock returns were unpredictable, and dividend-price ratio corrected by the effect of dividend forecast should equal to time-­varying expectation of future returns, with a correlation of unity and the same standard deviation.

<img src="https://github.com/zachyu1010/ReturnPredictabilityOfTaiwanStockMarket/blob/master/Images/5_short-term_interest_rate.png" alt="alt text" height=300 hspace=50>

It implies that the expected short-­term interest rate is not sufficient for interpreting movements in the dividend-­price ratio (corrected for the effect of future dividend forecasts), so Taiwan stock market is predictable. With regards to the negative aspects in relation to rationally expected dividend growth rate from VAR, the correlation with log dividend-­price ratio is significantly high and the variance is two-­thirds of standard deviation for the dividend-­price ratio.

## Conclusion
* The return predictability of the stock market increases with horizons. 
* Evidence shows that the log dividend-­price ratio moves in relation with expected future dividend growth, which reveals a movement in opposite directions.
* The short-­term discount rate (measured via constant excess return over debt) were unhelpful in explaining stock-­price movements


