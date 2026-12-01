# [ml4fin] Machine Learning for Finance

Course No. 351699001

Class 2026 Fall, NCCU, Taipei.

Instructor: Richard Dien Giau Bui

[`Introduction`](#introduction)  | [`Lectures`](#lectures) |
[`FAQ`](#faq) | [`License`](#license)


## Introduction

This is a graduate course taught by Richard Dien Giau Bui at the National Chengchi University (NCCU). Here is the course description, taken from the syllabus:

> Introduction to machine learning methods with applications in financial markets, risk management, asset pricing, and empirical finance research. The course emphasizes prediction, model evaluation, economic interpretation, and the reading and replication of influential academic papers.

> The course combines between foundation theories (using one must-read textbook ISLR/ISLP), recent research in finance journals, and the empirical practice (lab). Each topic is covered by a simple empirical lab to show the students the practical examples and how to employ the machine learning models into practice and research. The students must have basic understanding about empirical research and programming skills (either R or Python).



Please read the full description at [Syllabus website](https://newdoc.nccu.edu.tw/teaschm/1151/schmPrv.jsp-yy=115&smt=1&num=351699&gop=00&s=1.html).


## Lectures

### Slides:

1. Class Introduction: [md](00_intro.qmd), [html](https://raw.githack.com/diengiau/ml4fin/main/slides/00_intro.html)
2. Statistical learning: [pdf](https://raw.githack.com/diengiau/ml4fin/main/slides/Ch2_Statistical_Learning.pdf), [python lab](https://colab.research.google.com/github/intro-stat-learning/ISLP_labs/blob/v2.2/Ch02-statlearn-lab.ipynb)
3. Linear regressions: [pdf](https://raw.githack.com/diengiau/ml4fin/main/slides/Ch3_Linear_Regression.pdf), [python lab](https://colab.research.google.com/github/intro-stat-learning/ISLP_labs/blob/v2.2/Ch03-linreg-lab.ipynb)

**Coding Practice 1**: [Beta, IVOL, and Regression Forecast](https://colab.research.google.com/drive/1YLaK1IPQfD-HHDoHxAHCaxU-rjIMNQCz?usp=sharing), [data to use](https://www.dropbox.com/scl/fo/ognybotrh64klyxza7g58/AF3rsKJ096O-A__mf8ihTqw?rlkey=ts36wpz90b194375je5nt5g0g&st=wsfmo7gf&dl=0)


4. Classification: [pdf](https://raw.githack.com/diengiau/ml4fin/main/slides/Ch4_Classification.pdf), [python lab](https://colab.research.google.com/github/intro-stat-learning/ISLP_labs/blob/v2.2/Ch04-classification-lab.ipynb). *Note*: it is easier go through the slide one time, and then read again from slide 71.

5. Model Selection & Regularization: [pdf](https://raw.githack.com/diengiau/ml4fin/main/slides/Ch6_Model_Selection.pdf), [python lab](https://colab.research.google.com/github/intro-stat-learning/ISLP_labs/blob/v2.2.1/Ch06-varselect-lab.ipynb)

**Code Practice 2**: Use firm characteristics to predict the stock returns. This [lab notebook](https://colab.research.google.com/drive/1t6TgwiziyIixHDfh7RKllEVzOgxgHv6f?usp=sharing) will show you how to construct the data.

6. Trees: [pdf](https://raw.githack.com/diengiau/ml4fin/main/slides/Ch8_Tree_Based_Methods.pdf)

[Game 1: Use 3 questions to guess an animal](https://claude.ai/artifact/KXmvSvUhbf45NgiMTjWBCe#slide-ce2bbd3390be), [Interactive Training a Tree model](https://claude.ai/artifact/CDgGDD92Spn3177wiMYL5w)

[Lecture video records](https://www.dropbox.com/scl/fi/1hrjet7ff39f5ukj3kkq2/Trees-models-20261120_093012.mp4?rlkey=ufnrsdhj1g0o7d3ppsialzqlh&st=dhlsvxv2&dl=0)

7. Neural network (NN): [pdf](https://raw.githack.com/diengiau/ml4fin/main/slides/Ch10_Deep_Learning.pdf)
8. Extension: [Text data](text.qmd)

### Recommended textbook:

-   James, Gareth, Daniela Witten, Trevor Hastie, and Robert Tibshirani, 2023. An introduction to statistical learning: with applications in Python. New York: Springer. **\[ISLP\]**
-   James, Gareth, Daniela Witten, Trevor Hastie, and Robert Tibshirani, 2021. An introduction to statistical learning: with applications in R New York: Springer. **\[ISLR\]**

### Journal list (to be updated):

Please see the Group, selected papers, and schedules at [HERE](https://docs.google.com/spreadsheets/d/15btxXiajbYeaKRszoHKDpL2PJjJOveRBV63kjh61TpI/edit?usp=sharing).

**Machine Learning**
1.  Dong, X., Y. Li, D. E. Rapach, and G. Zhou. 2022. Anomalies and the Expected Market Return. The Journal of Finance 77 (1): 639-681.
1.  Gu, S., B. Kelly, and D. Xiu. 2020. Empirical Asset Pricing via Machine Learning. The Review of Financial Studies 33 (5): 2223-2273.
1. Bao, Y., B. Ke, B. Li, Y. J. Yu, and J. Zhang. 2020. Detecting Accounting Fraud in Publicly Traded U.S. Firms Using a Machine Learning Approach. Journal of Accounting Research 58 (1): 199–235.
1. Leippold, M., Wang, Q. and Zhou, W., 2022. Machine learning in the Chinese stock market. *Journal of financial economics*, *145*(2), pp.64-82.
1. Bianchi, D., Büchner, M. and Tamoni, A., 2021. Bond risk premiums with machine learning. *The Review of Financial Studies*, *34*(2), pp.1046-1089.
1. Bell, S., Kakhbod, A., Lettau, M. and Nazemi, A., 2026. Glass box machine learning and corporate bond returns. *Journal of Financial Economics*, *181*, p.104294.
1. Bali, T.G., Beckmeyer, H., Moerke, M. and Weigert, F., 2023. Option return predictability with machine learning and big data. *The Review of Financial Studies*, *36*(9), pp.3548-3602.
1. Avramov, D., Cheng, S. and Metzker, L., 2023. Machine learning vs. economic restrictions: Evidence from stock return predictability. *Management Science*, *69*(5), pp.2587-2619.
1. Chen, X., Cho, Y.H., Dou, Y. and Lev, B., 2022. Predicting future earnings changes using machine learning and detailed financial data. *Journal of Accounting Research*, *60*(2), pp.467-515.
1. Kaniel, R., Lin, Z., Pelger, M. and Van Nieuwerburgh, S., 2023. Machine-learning the skill of mutual fund managers. *Journal of Financial Economics*, *150*(1), pp.94-138.
1. DeMiguel, V., Gil-Bazo, J., Nogales, F.J. and Santos, A.A., 2023. Machine learning and fund characteristics help to select mutual funds with positive alpha. *Journal of Financial Economics*, *150*(3), p.103737.
1. Geertsema, P. and Lu, H., 2023. Relative valuation with machine learning. *Journal of Accounting Research*, *61*(1), pp.329-376.
1. **P1.** Van Binsbergen, J.H., Han, X. and Lopez-Lira, A., 2023. Man versus machine learning: The term structure of earnings expectations and conditional biases. *The Review of financial studies*, *36*(6), pp.2361-2396. + **P2.** Zhang, Y., Zhu, Y. and Linnainmaa, J.T., 2025. Man versus machine learning revisited. *The Review of Financial Studies*, *38*(12), pp.3768-3790.
1. Campbell, J.L., Ham, H., Lu, Z. and Wood, K., 2026. Expectations matter: When (not) to use machine learning earnings forecasts. *Management Science*.

**Text Analysis**
1. Engle, R. F., S. Giglio, B. Kelly, H. Lee, and J. Stroebel. 2020. Hedging Climate Change News. The Review of Financial Studies 33 (3): 1184–1216.
1.  Li, K., F. Mai, R. Shen, and X. Yan. 2020. Measuring Corporate Culture Using Machine Learning. The Review of Financial Studies (hhaa079).
1. Harrison, J. S., G. R. Thurgood, S. Boivie, and M. D. Pfarrer. 2019. Measuring CEO personality: Developing, validating, and testing a linguistic tool. Strategic Management Journal 40 (8): 1316-1330.
1. Buehlmaier, M. M. M., and T. M. Whited. 2018. Are Financial Constraints Priced? Evidence from Textual Analysis. The Review of Financial Studies 31 (7): 2693–2728.
1. Hoberg, G., and C. Lewis. 2017. Do fraudulent firms produce abnormal disclosure? Journal of Corporate Finance 43: 58-85.
1. Li, F. 2008. Annual report readability, current earnings, and earnings persistence. Journal of Accounting and Economics 45 (2). Economic Consequences of Alternative Accounting Standards and Regulation: 221-247.
1. Das, S. R., and M. Y. Chen. 2007. Yahoo! for Amazon: Sentiment Extraction from Small Talk on the Web. Management Science 53 (9): 1375-1388.
1. Florackis, C., Louca, C., Michaely, R. and Weber, M., 2023. Cybersecurity risk. *The Review of Financial Studies*, *36*(1), pp.351-407.
1. Bybee, L., Kelly, B. and Su, Y., 2023. Narrative asset pricing: Interpretable systematic risk factors from news text. *The Review of Financial Studies*, *36*(12), pp.4759-4787.
1. Zeng, S. and Zhou, K., 2026. Textual Analysis by Hedge Funds. Journal of Accounting Research.
1. Guenther, D.A., Peterson, K., Searcy, J. and Williams, B.M., 2023. How useful are tax disclosures in predicting effective tax rates? A machine learning approach. The Accounting Review, 98(5), pp.297-322.

**LLM**
1. Brown, A. B., V. X. Wang, and A. Zhou. 2025. Employee Perceptions of Corporate Culture and Management Forecast Accuracy: Evidence from Glassdoor and ChatGPT. Accounting Horizons: 1-20.
1. Cheng, Q., P. Lin, and Y. Zhao. 2025. Does generative AI facilitate investor Trading? Early evidence from ChatGPT outages. Journal of Accounting and Economics: 101821.
1. Ming, J., H. Malloch, and P. J. Westerholm. 2024. Can ChatGPT Replicate Analyst Recommendations? SSRN Scholarly Paper. Rochester, NY: Social Science Research Network.
1. Lopez-Lira, A. and Tang, Y., 2026. Can chatgpt forecast stock price movements? return predictability and large language models. Journal of Financial Economics, 184, p.104335.
1. Cheng, Q., Lin, P. and Zhao, Y., 2025. Does generative AI facilitate investor trading? Early evidence from ChatGPT outages. *Journal of Accounting and Economics*, p.101821.
1. Bradshaw, M.T., Ma, C., Yost, B.P. and Zou, Y., 2026. Generative AI use by capital market information intermediaries: Evidence from Seeking Alpha. *Journal of Accounting Research*, *64*(3), pp.1233-1286.
1. Blankespoor, E., Dehaan, E. and Li, Q., 2026. Generative AI in financial reporting. *Journal of Accounting Research*, *64*(3), pp.1189-1232.
1. Blankespoor, E., Croom, J. and Grant, S.M., 2026. Generative AI and investor processing of financial information. *Journal of Accounting and Economics*, p.101908.
1. Choi, J.H. and Xie, C.L., 2026. Human+ AI in accounting: Early evidence from the field. *Journal of Accounting Research*, *64*(3), pp.1333-1373.
1. Cao, S.S., Chen, W.X., Ma, G. and Srinivasan, S., 2026. Generative AI in capital markets: Information production, dissemination, and processing. *Journal of Accounting Research*, *64*(3), pp.1427-1450.
1. Shanthikumar, D. and Yoo, I.S., 2026. Beyond Automation: AI and the Human Value of Sell‐Side Analysts. *Journal of Accounting Research*.
1. Sheng, J., Sun, Z., Yang, B. and Zhang, A.L., 2026. Generative AI and asset management. The Review of Financial Studies, p.hhag050.

**Computer Vision**
1. Cao, S., W. Jiang, J. Wang, and B. Yang. 2024. From Man vs. Machine to Man + Machine: The art and AI of stock analyses. Journal of Financial Economics 160: 103910.
1. Christensen, T. E., K. E. Fronk, J. A. Lee, and K. K. Nelson. 2024. Data visualization in 10-K filings. Journal of Accounting and Economics 77 (2): 101631.
1. Jiang, J., B. Kelly, and D. Xiu. 2023. (Re-)Imag(in)ing Price Trends. The Journal of Finance 78 (6): 3193–3249.
1. Peng, L., S. H. Teoh, Y. Wang, and J. Yan. 2022. Face Value: Trait Impressions, Performance Characteristics, and Market Outcomes for Financial Analysts. Journal of Accounting Research 60 (2): 653–705.
1. Obaid, K. and Pukthuanthong, K., 2022. A picture is worth a thousand words: Measuring investor sentiment by combining machine learning and photos from news. Journal of Financial Economics, 144(1), pp.273-297.
1. Fronk, K.E., 2026. The Influence of Data Visualizations on Investor Information Processing: Evidence from Earnings Conference Call Slideshows. *The Accounting Review*, pp.1-31.
1. Xu, D., 2026. Earnings call slide deck. *Management Science*, *72*(7), pp.6146-6179.

**Others**
1. Gofman, M. and Jin, Z., 2024. Artificial intelligence, education, and entrepreneurship. The Journal of Finance, 79(1), pp.631-667.
1. Fedyk, A., Kakhbod, A., Li, P. and Malmendier, U., 2026. Ai and perception biases in investments: An experimental study. *Journal of Financial Economics*, *185*, p.104350.
1. Wang, H., Zhang, Y. and Lu, T., 2026. The power of disagreement: A field experiment to investigate human–algorithm collaboration in loan evaluations. *Management Science*, *72*(1), pp.96-118.




## FAQ

TBA.

## License

The material in this repository is made available under the [MIT license](http://opensource.org/licenses/mit-license.php).

