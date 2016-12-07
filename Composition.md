# Composition

## API Reference

### dailyWaterNeed(double weight)
Returns the estimated daily water need (in Liters) based on weight (in kilograms)

### class Index(double weight, double height)

#### bai(double hipCircumference)
The **body adiposity index (BAI)** is a method of measuring the amount of body fat in humans.  The BAI uses the the size of the hips and the height of the participant to estimate body fat.  BAI is approximately equal to the percentage of body fat for adult men and women of differing ethnicities.

"A Better Index of Body Adiposity". Obesity - A Research Journal. Retrieved 7 March 2011.

#### bmi()
According to the [CDC](https://www.cdc.gov/healthyweight/assessing/bmi/):
> Body Mass Index (BMI) is a person's weight in kilograms divided by the square of height in meters. A high BMI can be an indicator of high body fatness. BMI can be used to screen for weight categories that may lead to health problems but it is not diagnostic of the body fatness or health of an individual.

Used by the WHO as the standard for recording obesity statistics since the early 1980s, BMI is suitable for recognizing trends within sedentary or overweight individuals because there is a smaller margin of error.

Commonly accepted BMI ranges are:
- underweight: under 18.5 kg/m2
- normal weight: 18.5 to 25
- overweight: 25 to 30
- obese: over 30

#### bmi_prime(double upper_limit=25.9)
**BMI Prime** is the ratio of actual BMI to upper limit optimal BMI, which is the actual BMI expressed as a proportion of upper limit optimal. The ratio of actual body weight to body weight for upper limit optimal BMI is equal to BMI Prime.  BMI Prime is a dimensionless number meaning that it does not have units.

Individuals with BMI Prime less than 0.74 are underweight; those with between 0.74 and 1.00 have optimal weight; and those at 1.00 or greater are overweight. BMI Prime is useful clinically because it shows by what ratio a person deviates from the maximum optimal BMI.

Gadzik, James (2006). "'How much should I weigh?' Quetelet's equation, upper weight limits, and BMI prime". Connecticut Medicine. 70 (2): 81–88. PMID 16768059

#### bsi(double waist_circumference)
**Body Shape Index (BSI)** is a metric for assessing the health implications of a given human body based on height, mass and waist circumference. Including waist circumference is believed to make the BSI a better indicator of the health risks from excess weight than the standard Body Mass Index.

Also called the [aBSI](https://en.wikipedia.org/wiki/Body_Shape_Index)

"Doctors expose BMI shortcomings". London Evening Standard. Evening Standard Limited. 2006-01-18. Retrieved 2013-09-12.

Krakauer, Nir Y.; Jesse C. Krakauer (2012-07-18). "A New Body Shape Index Predicts Mortality Hazard Independently of Body Mass Index". PLOS ONE. 7: e39504. doi:10.1371/journal.pone.0039504. Retrieved 2013-09-12.

#### corpulence()
The **Corpulence measure** or **Ponderal Index**  is a measure of leanness (corpulence) of a person.  Like BMI, the corpulence measure is based on mass and height of an individual.  Also called **Rohrer's Index**.

The Corpulence index is known to have a number of benefits over Body Mass Index (BMI):
- yields valid results even for very short and very tall persons
- shown to have a lower false positive rate in athletes
- shown to have higher sensitivity, specificity, positive predictive value, and negative predictive value than BMI

Foods and Nutrition Encyclopedia, Audrey H. Ensminger, Marion Eugene Ensminger. p. 1645

Babar, Sultan (March 2015). "Evaluating the Performance of 4 Indices in Determining Adiposity". Clinical Journal of Sports Medicine. Lippincott Williams & Wilkins). 25 (2): 183

#### sbsi(double bsa, double vertical_trunk_circumference, waist_circumference)
The **Surface-based Body Shape Index (SBSI)** outperforms BMI,  waist to height ratio (WHtR), waist-to-hip ratio (WHR) and Body Shape Index (BSI) at mortality hazard prediction.  SBSI has a generally linear relationship with age and increases with mortality.

"A New Potential Replacement for Body Mass Index | RealClearScience". www.realclearscience.com. Retrieved 2015-12-31.

Rahman, Syed Ashiqur; Adjeroh, Donald (2015). "PLOS ONE: Surface-Based Body Shape Index and Its Relationship with All-Cause Mortality". PLoS ONE. 10 (12): e0144639. Bibcode:2015PLoSO..1044639R. doi:[10.1371/journal.pone.0144639](http://dx.doi.org/10.1371/journal.pone.0144639). PMID 26709925.

#### WHR(double waistCircumference, double hipCircumference)
The **waist-to-hip ratio(WHR)** has been used as an indicator or measure of health, and the risk of developing serious health conditions. WHR correlates with fertility (with different optimal values for males and females).

According to the World Health Organization(WHO), abdominal obesity is defined as a waist–hip ratio above 0.90 for males and above 0.85 for females, or a body mass index (BMI) above 30.0.[5] The National Institute of Diabetes, Digestive and Kidney Diseases (NIDDK) states that women with waist–hip ratios of more than 0.8, and men with more than 1.0, are at increased health risk because of their fat distribution.

WHR has been found to be a more efficient predictor of mortality in older people (75+ years of age) than waist circumference or BMI.

"Waist Circumference and Waist-Hip Ratio, Report of a WHO Expert Consultation" [PDF](http://apps.who.int/iris/bitstream/10665/44583/1/9789241501491_eng.pdf). World Health Organization. 8–11 December 2008. Retrieved March 21, 2012.

#### WHtR(double waistCircumference)
 The **waist-to-height ratio (WHtR)** is a measure of the distribution of body fat. Higher values of WHtR indicate higher risk of obesity-related cardiovascular diseases; it is correlated with abdominal obesity.

 A 2010 study that followed 11,000 subjects for up to eight years concluded that WHtR is a much better measure of the risk of heart attack, stroke or death than the more widely used body mass index.

CM Lee, Huxley RR, Wildman RP, Woodward M (July 2008). "Indices of abdominal obesity are better discriminators of cardiovascular risk factors than BMI: a meta-analysis'". Journal of Clinical Epidemiology. 61 (7): 646–653. doi:10.1016/j.jclinepi.2007.08.012. PMID 18359190.

Schneider; et al. (2010). "The predictive value of different measures of obesity for incident cardiovascular events and mortality.". The Journal of Clinical Endocrinology & Metabolism. 95 (4): 1777–1785. doi:10.1210/jc.2009-1584. PMID 20130075.

### Mass(int gender, double age, double weight, double height)

#### ffmChild(double resistance, double reactance)

Tested white boys and girls 8-15 years of age,
Lohman, T.G., 1992. Advanced in body composition assessment. Current issues in exercise science series. Monograph no. 3 Champaign, IL: Human Kinetics.

#### ffmAdolescent(double resistance, double reactance)
Tested white boys and girls 10-19 years of age

Houtkooper, L.B, Goinng, S.G., Lohman, T.G, Roche, A.F., and VanLoan, M. 1992. Bioelectrical impedance estimation of fat-free body mass in children and youth: A cross-validation study. *Journal of Applied Physiology* 72: 366-373.

#### ffmAdultLean(double resistance, double reactance)
Tested American Indian, black, Hispanic and white men and women, 17-62 years of age
For body fat percentages less than 20% in males, 30% in females.  Age group

Segal, K.R., Van Loan, M., Fitzgerald, P.I., Hodgdon, J.A., and Van Itallie, T.B. 1988. Lean body mass estimation by bioelectrical impedance analysis: A four-site cross-validation study. *American Journal of Clinical Nutrition* 47: 7-14.

#### ffmAdultObese(double resistance, double reactance)
Tested American Indian, black, Hispanic and white men and women, 17-62 years of age
For body fat percentages greater than 20% in males, 30% in females

Segal, K.R., Van Loan, M., Fitzgerald, P.I., Hodgdon, J.A., and Van Itallie, T.B. 1988. Lean body mass estimation by bioelectrical impedance analysis: A four-site cross-validation study. *American Journal of Clinical Nutrition* 47: 7-14.

#### ffmAdultAthlete(double resistance, double reactance)
Tested female athletes 18-27 years of age
Tested male athletes from 19-40 years of age

Female
Fornetti, W.C., Pivarnik, J.M.,  Foley, J.M., and Fiechtner, J.J. 1999. Reliability and validity of composition measures in female athletes. *Journal of Applied Physiology* 87:1114-1234.

Male
Oppliger, R.A., Nielsen, D.H., and Vance, C.G. 1991. Wrestlers' minimal weight: Anthropometry, bioimpedance, and hydrostatic weighing compared. *Medicine & Science in Sports and Exercise* 23: 247-253/

### Density(int gender, double age)

### SurfaceArea(int gender, double age, double weight, double height)
Renal clearance is usually divided by the BSA i.e. per 1.73 m² to gain an appreciation of the true glomerular filtration rate (GFR);
The cardiac index is a measure of cardiac output divided by the BSA, giving a better approximation of the effective cardiac output;
Chemotherapy is often dosed according to the patient's BSA.
Glucocorticoid dosing is also expressed in terms of BSA for calculating maintenance doses or to compare high dose use with maintenance requirement.

#### boyd()

Boyd E. The growth of the surface area of the human body. Minneapolis: University of Minnesota Press, 1935. (From: http://www.ispub.com/journals/IJA/Vol2N2/bsa.htm)

#### costeff()
The **Costeff formula** is a weight-based formula proposed in 1966, was recently validated for use in pediatrics.

Costeff H, "A simple empirical formula for calculating approximate surface area in children.," Arch Dis Child, vol. 41, no. 220, pp. 681–683, Dec. 1966.

#### dubois()
**DuBois and DuBois's formula** has been shown to be equally as effective in estimating body fat in obese and non-obese patients

DuBois D, DuBois EF. A formula to estimate the approximate surface area if height and weight be known. Arch Int Med 1916 17:863-71.

#### fujimoto()

Fujimoto S, Watanabe T, Sakamoto A, Yukawa K, Morimoto K. Studies on the physical surface area of Japanese. 18. Calculation formulae in three stages over all ages. Nippon Eiseigaku Zasshi 1968;5:443–50.

#### gehangeorge()

Gehan EA, George SL. Estimation of human body surface area from height and weight. Cancer Chemother Rep 1970 54:225-35.

#### haycock()

Haycock GB, Schwartz GJ, Wisotsky DH. Geometric method for measuring body surface area: A height weight formula validated in infants, children and adults. The Journal of Pediatrics 1978 (93):1:62-66.

#### mosteller()
along with **Boyd**, considered to be more accurate formula for body surface area than other formulas.  Maintained the most clinically acceptable and fairly constant degree of bias as children's age increases.

Mosteller RD. Simplified Calculation of Body Surface Area. N Engl J Med. 1987 Oct 22;317(17):1098. (letter)

#### schlick()

Schlich, E; Schumm, M; Schlich, M (2010). "3-D-Body-Scan als anthropometrisches Verfahren zur Bestimmung der spezifischen Körperoberfläche". Ernährungs Umschau. 57: 178–183.

#### shuterAslini()

Shuter, B; Aslani, A (2000). "Body surface area: Du bois and Du bois revisited". European Journal of Applied Physiology. 82 (3): 250–254. doi:10.1007/s004210050679.

#### takahira()

Fujimoto S, Watanabe T, Sakamoto A, Yukawa K, Morimoto K. Studies on the physical surface area of Japanese. 18. Calculation formulae in three stages over all ages. Nippon Eiseigaku Zasshi 1968;5:443–50.

### class Stature(int gender, double age, double height)
height = skeletal height (in meters)

#### universal()
Returns living stature (in meters)
Standard Error of Estimation = .0222 cm

Raxter, Michelle H., Benjamin M. Auerbach, and Christopher B. Ruff. "Revision of the Fully Technique for Estimating Statures." American Journal of Physical Anthropology 130.3 (2006): 374-84. Web.

#### americanWhite()
Returns living stature (in meters)

Trotter, Mildred, and Goldine C. Gleser. "Estimation of Stature from Long Bones of American Whites and Negroes." Am. J. Phys. Anthropol. American Journal of Physical Anthropology 10.4 (1952): 463-514. Web.

Trotter, Mildred, and Goldine C. Gleser. "A Re-evaluation of Estimation of Stature Based on Measurements of Stature Taken during Life and of Long Bones after Death." Am. J. Phys. Anthropol. American Journal of Physical Anthropology 16.1 (1958): 79-123. Web.

#### americanBlack()
Returns living stature (in meters)

Trotter, Mildred, and Goldine C. Gleser. "Estimation of Stature from Long Bones of American Whites and Negroes." Am. J. Phys. Anthropol. American Journal of Physical Anthropology 10.4 (1952): 463-514. Web.

Trotter, Mildred, and Goldine C. Gleser. "A Re-evaluation of Estimation of Stature Based on Measurements of Stature Taken during Life and of Long Bones after Death." Am. J. Phys. Anthropol. American Journal of Physical Anthropology 16.1 (1958): 79-123. Web.

#### strideLength()
Returns stride length in feet
