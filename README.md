This is a STATA file recording the code of my undergraduate essay.
Abstract: This study evaluates the impact of China’s “Broadband China” Initiative (2013–2020) on household consumption dynamics using a dynamic difference-in-differences (DID) framework and panel data from the China Household Finance Survey (2011–2019). Results show that broadband expansion increased annual household consumption by approximately 6,000 RMB (9% of baseline mean) and shifted spending toward discretionary categories (e.g., tourism, entertainment). To understand the underlying channels, we conduct a mechanism analysis, which reveals that broadband adoption improved household income through higher wages and business income, while also increasing credit card usage and engagement with online shopping platforms. These mechanisms jointly contribute to broader consumption opportunities and behavioral change. From heterogeneous analysis, we observed that urban households experienced a 7.2% larger consumption increase than rural households, driven by factors such as income growth and digital literacy. Dynamic DID estimates confirm robustness, while pre-trend analyses validate parallel trends. Rural-urban gaps in consumption upgrading highlight the need for complementary policies, such as digital literacy training, rural employment support, and inclusive financial services—to ensure that the gains from digital infrastructure are equitably shared. These findings contribute to the literature on infrastructure and consumption by providing micro-level evidence from a large developing country and offer policy insights for designing inclusive digital transformation strategies. (JEL classifications: O18, O33, L96, D12)



use "/Users/gaojingge/Desktop/regressingdata1", clear
* We have three types of consumption: consumption for entertainment, consumption for daily needs and consumption for future development(such as education).
replace consume_enjoy = consume_build + consume_service + consume_travel
replace consume = consume_base + consume_develop + consume_enjoy
replace consume_t = consume + consume_inte

* process missing variables
foreach var in Demand_for_business Demand_for_car Demand_for_house Demand_for_edu Demand_for_exp Demand_for_credit_card {
    replace `var' = 0 if mi(`var')
}

foreach var in amount_bank_business_loan amount_other_business_loan amount_bank_car_loan amount_other_car_loan amount_bank_house_loan amount_other_house_loan amount_bank_edu_loan amount_other_edu_loan amount_bank_exp_loan amount_other_exp_loan {
    replace `var' = 0 if mi(`var')
}

foreach var in bank_business_loan other_business_loan bank_car_loan other_car_loan bank_house_loan other_house_loan bank_edu_loan other_edu_loan bank_exp_loan other_exp_loan {
    replace `var' = 0 if mi(`var')
}
replace highschool = 0 if highschool == .
replace college =0 if college == .

*Define global variables
replace consume = consume_food + consume_clothes + consume_house + consume_service + consume_trans + consume_travel + consume_culture
global controls "Age Edu Male"
global loans "bank_loan other_loan bank_business_loan bank_car_loan bank_house_loan bank_edu_loan bank_exp_loan other_business_loan other_car_loan other_house_loan other_edu_loan other_exp_loan"
global amounts "amount_loan amount_bank_loan amount_other_loan amount_bank_business_loan amount_other_business_loan amount_bank_car_loan amount_other_car_loan amount_bank_house_loan amount_other_house_loan amount_bank_edu_loan amount_other_edu_loan amount_bank_exp_loan amount_other_exp_loan"
global Demand "Demand_for_loan Demand_for_business Demand_for_car Demand_for_house Demand_for_edu Demand_for_credit_card Demand_for_exp"
global Risk_0 "risk_0 money cur_dep fix_dep"
gen sum_risk = risk_fund + risk_mm + risk_stock
replace sum_risk = 0 if sum_risk == .

rename sum_risk Total_Risk_Investment 
rename risk_stock Stock
rename risk_mm Wealth_Management_Product
rename risk_fund Fund
gen basic = consume_food+consume_clothes+consume_house+consume_trans
replace basic = 0 if basic == .
gen enjoy = consume_travel + consume_service + consume_culture
replace enjoy = 0 if enjoy == .

gen total_consume = basic + enjoy
replace total_consume = 0 if total_consume == .
global Risk_Invest "Total_Risk_Investment Stock Wealth_Management_Product Fund"
global Consume "consume consume_t consume_base consume_enjoy consume_develop consume_food consume_clothes consume_house consume_build consume_trans consume_service consume_travel consume_edu consume_culture consume_inte communicate"
global Consume_detail "basic consume_food consume_clothes consume_house consume_trans enjoy consume_service consume_travel consume_culture communicate"
global Consume_r "consume_r_food consume_r_clothes consume_r_house consume_r_build consume_r_trans consume_r_service consume_r_travel consume_r_edu consume_r_culture consume_r_base consume_r_enjoy consume_r_develop consume_r_inte1 consume_r_commu"
global Consume_amount "total_consume basic consume_food consume_clothes consume_house consume_trans enjoy consume_service consume_travel consume_culture communicate"
global Risk_Pre "risk_1 risk_2 risk_3 risk_4 risk_5 high_risk medium_risk low_risk"
gen dividends = Stock_Dividends + Wealth_Management_Dividends + Fund_Dividends
global Dividends "dividends Stock_Dividends Wealth_Management_Dividends Fund_Dividends"

*Define dummy variables 
foreach consume in $Consume_detail {
	replace `consume' = 0 if `consume' == .
	gen `consume'_D = 0
	replace `consume'_D = 1 if `consume' != 0
	gen `consume'_p = `consume'/ consume
	replace `consume'_p = 0 if `consume'_p == .
}
foreach invest in $Risk_0 {
	replace `invest' = 0 if `invest' == .
	gen `invest'_D = 0
	replace `invest'_D = 1 if `invest' > 0
	gen `invest'_r = `invest'/(risk_0+Total_Risk_Investment)
	replace `invest'_r = 0 if (`invest'_r == . | `invest' > (risk_0 + Total_Risk_Investment))
}
foreach invest in $Risk_Invest {
	replace `invest' = 0 if `invest' == .
	gen `invest'_D = 0
	replace `invest'_D = 1 if `invest' > 0
	gen `invest'_r = `invest'/(risk_0+Total_Risk_Investment)
	replace `invest'_r = 0 if (`invest'_r == . | `invest' > (risk_0 + Total_Risk_Investment))
}
foreach invest in $Risk_Invest {
	gen `invest'_r1 = `invest'/Total_Risk_Investment if Total_Risk_Investment>0
	replace `invest'_r1 = 0 if !(Total_Risk_Investment>0)
}
gen invest = risk_0+Total_Risk_Investment
gen invest_B = 0
replace invest_B = 1 if (risk_0 != 0 | Total_Risk_Investment != 0)
global invest_D "risk_0_D money_D cur_dep_D fix_dep_D Total_Risk_Investment_D Stock_D Wealth_Management_Product_D Fund_D"
global invest_r "risk_0_r money_r cur_dep_r fix_dep_r Total_Risk_Investment_r Stock_r Wealth_Management_Product_r Fund_r"
global invest_r1 "risk_stock_r1 risk_mm_r1 risk_fund_r1"
global Consume_D "consume_food_D consume_clothes_D consume_house_D consume_build_D consume_trans_D consume_service_D consume_travel_D consume_edu_D consume_culture_D consume_inte_D"
global Consume_prop "basic_p consume_food_p consume_clothes_p consume_house_p consume_trans_p enjoy_p consume_service_p consume_travel_p consume_culture_p communicate_p"
global Income "family_income AllWage business_income"
gen Work_if = 0
replace Work_if = 1 if AllWage > 0
keep if (Age > 25 & Age <= 60)
drop if Male == .
keep if hhead == 1


* Generate event-time variables
gen event_time = Year - treatyear
summarize event_time, detail
if r(min) < 0 {
    replace event_time = event_time - r(min)
}
su event_time
gen policy = 0
replace policy = 1 if Year > treatyear

label define event_time_lbl 0 "-5" 1 "-4" 2 "-3" 3 "-2" 4 "-1" 5 "0" 6 "1" 7 "2" 8 "3" 9 "4" 10 "5"
label values event_time event_time_lbl

gen consume_income = total_consume/family_income
replace consume_income = 0 if consume_income == .

*Generate treatment variables
gen ever_treated = !missing(treatyear)
foreach consume in $Consume_prop {
	preserve
	collapse (mean) `consume' , by(Year ever_treated)
	label define treatlbl 0 "Control Group" 1 "Treated Group"
	label values ever_treated treatlbl
	twoway ///
		(line `consume' Year if ever_treated==1, lcolor(blue) lpattern(solid) lwidth(medthick)) ///
		(scatter `consume' Year if ever_treated==1, mcolor(blue) msymbol(circle)) ///
		(line `consume' Year if ever_treated==0, lcolor(red) lpattern(dash) lwidth(medium)) ///
		(scatter `consume' Year if ever_treated==0, mcolor(red) msymbol(circle_hollow)), ///
		legend(order(1 "Treated Line" 2 "Treated Points" 3 "Control Line" 4 "Control Points") pos(6)) ///
		title("Consumption Trend") ///
		xtitle("Year") ytitle("Average `consume'") ///
		graphregion(color(white))
	graph export "/Users/gaojingge/Desktop/毕业论文第三版/自然趋势图/`consume'.jpg", replace width(1200)
	restore
}
foreach consume in $Consume_prop {
	replace `consume'=`consume'*100
}

preserve
collapse (mean) Employed, by(Year ever_treated)
label define treatlbl 0 "Control Group" 1 "Treated Group"
label values ever_treated treatlbl
twoway ///
	(line Employed Year if ever_treated==1, lcolor(blue) lpattern(solid) lwidth(medthick)) ///
	(scatter Employed Year if ever_treated==1, mcolor(blue) msymbol(circle)) ///
	(line Employed Year if ever_treated==0, lcolor(red) lpattern(dash) lwidth(medium)) ///
	(scatter Employed Year if ever_treated==0, mcolor(red) msymbol(circle_hollow)), ///
	legend(order(1 "Treated Line" 2 "Treated Points" 3 "Control Line" 4 "Control Points") pos(6)) ///
	title("Employment Trend") /// 
	xtitle("Year") ytitle("Employed(Yes = 1)") ///
	graphregion(color(white))
graph export "/Users/gaojingge/Desktop/毕业论文第三版/自然趋势图/Employed.jpg", replace width(1200)
restore
	
drop if Year == 2011
keep if rural == 0
logout, save("/Users/gaojingge/Desktop/毕业论文第二版/know_finance.xlsx") excel replace: tabstat know*, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/本研数据清理/新的结果/Income.xlsx") excel replace: tabstat high_risk medium_risk low family_income AllWage Employed know*, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/毕业论文第二版/Consume.xlsx") excel replace: tabstat consume* communicate, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/毕业论文第二版/Individual.xlsx") excel replace: tabstat Age Male Edu highschool college rural credit_card, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/毕业论文第二版/Family_Income.xlsx") excel replace: tabstat business_income family_income, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/毕业论文第二版/Consume_r.xlsx") excel replace: tabstat $Consume_r, s(N mean sd min max) f(%12.3f) col(s)

logout, save("/Users/gaojingge/Desktop/毕业论文第二版/Consume_rural.xlsx") excel replace: tabstat consume* communicate, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/毕业论文第二版/Consume_r_rural.xlsx") excel replace: tabstat $Consume_r, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/本研数据清理/新的结果/Invest_amount.xlsx") excel replace: tabstat invest $Risk_Invest $Risk_0, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/本研数据清理/新的结果/Invest_behavior.xlsx") excel replace: tabstat invest_B $invest_D, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/本研数据清理/新的结果/Invest_prop.xlsx") excel replace: tabstat $invest_r, s(N mean sd min max) f(%12.3f) col(s)
invest_B $invest_D, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/本研数据清理/新的结果/Dividends.xlsx") excel replace: tabstat $Dividends, s(N mean sd min max) f(%12.3f) col(s)

logout, save("/Users/gaojingge/Desktop/毕业论文第三版/Amount.xlsx") excel replace: tabstat $Consume_amount, s(N mean sd min max) f(%12.3f) col(s)
logout, save("/Users/gaojingge/Desktop/毕业论文第三版/Prop.xlsx") excel replace: tabstat $Consume_prop, s(N mean sd min max) f(%12.3f) col(s)

gen high_medium = 0
replace high_medium = 1 if high_risk == 1 | medium_risk == 1
gen risk23 = 0
replace risk23 = 1 if risk_2 == 1 | risk_3 == 1
global Risk_Pre "risk_1 risk_2 risk_3 risk_4 risk_5 high_risk medium_risk low_risk high_medium"
keep if Edu > 4
global Income_employment "family_income business_income AllWage Employed"


*Analyze the mechanisms: (1) Employment-------------------------------------------------------------
keep if rural == 1
keep if Employed == 1
reghdfe consume_income ib5.event_time $controls, absorb(Year HHid) cluster(prefcode)

matrix b = e(b)
matrix V = e(V)
local df = e(df_r)
local t = invttail(`df', 0.05)

preserve
clear
set obs 9 
gen event_time = _n - 4
gen coef = .
gen ub = .
gen lb = .
forvalues i = 1/9 {
	replace coef = b[1, `i'] in `i'
	replace ub = b[1, `i'] + `t' * sqrt(V[`i', `i']) in `i'
	replace lb = b[1, `i'] - `t' * sqrt(V[`i', `i']) in `i'
}

su lb ub, meanonly
local y_min = r(min)
local y_max = r(max)
local base = cond(`y_max' - `y_min' < 1, 0.05, 200)  // 小于1用0.025，否则用200
local y_min_rounded = floor(`y_min' / `base') * `base'
local y_max_rounded = ceil(`y_max' / `base') * `base'
local y_range = `y_max_rounded' - `y_min_rounded'
local y_min_expanded = `y_min_rounded' - 0.8*`y_range'
local y_max_expanded = `y_max_rounded' + 0.8*`y_range'
local y_interval = ceil((`y_max_expanded' - `y_min_expanded') / 5 / `base') * `base'  // 从5个刻度增加到8个
local y_labels = ""
local y_tick = `y_min_expanded'
while `y_tick' <= `y_max_expanded' {
	local y_labels = "`y_labels' `y_tick'"
	local y_tick = `y_tick' + `y_interval'
}
twoway ///
	(rcap lb ub event_time, lcolor(black) lwidth(medium)) ///
	(line coef event_time, lcolor(navy) lpattern(dash) lwidth(medium)) /// 
	(scatter coef event_time, mcolor(black) msymbol(5)) /// 
	, ///
	xline(0, lp(solid) lc(red)) /// 
	yline(0, lp(dash) lc(gs8)) ///  
	ylabel(`y_labels', angle(0)) /// 
	ytitle("Wage Coefficient", size(medium)) /// 
	xtitle("Time to Treatment", size(medium)) /// 
	yscale(range(`y_min_expanded' `y_max_expanded')) /// 
	legend(order(3 "Coef" 1 "Confidence Interval" 2 "Fitted Line") ///
		   position(6) cols(3) size(small) ///
		   region(lcolor(black) lwidth(medium) fcolor(none)))

graph export "/Users/gaojingge/Desktop/毕业论文第三版/Consume_income.jpg", ///
	replace width(2000) height(1500)
//---------------------------------------------------------------------------------

*Analyze the mechanisms: (2) Online shopping-------------------------------------------------------------//Mechanism
keep if computer == 0
foreach consume in $Consume_prop{
    display "Processing loan: `consume' "
    reghdfe `consume' ib5.event_time $controls, absorb(Year HHid) cluster(prefcode)

    matrix b = e(b)
    matrix V = e(V)
    local df = e(df_r)
    local t = invttail(`df', 0.005)

    preserve
    clear
    set obs 9 
    gen event_time = _n - 4 
    gen coef = .
    gen ub = .
    gen lb = .
    forvalues i = 1/9 {
        replace coef = b[1, `i'] in `i'
        replace ub = b[1, `i'] + `t' * sqrt(V[`i', `i']) in `i'
        replace lb = b[1, `i'] - `t' * sqrt(V[`i', `i']) in `i'
    }

    su lb ub, meanonly
    local y_min = r(min)
    local y_max = r(max)
    local base = 0.025 // 
    local y_min_rounded = floor(`y_min' / `base') * `base'
    local y_max_rounded = ceil(`y_max' / `base') * `base'
    local y_range = `y_max_rounded' - `y_min_rounded'
    local y_min_expanded = `y_min_rounded' - 0.5* `y_range'
    local y_max_expanded = `y_max_rounded' + 0.5* `y_range'
    local y_interval = ceil((`y_max_expanded' - `y_min_expanded') / 5 / `base') * `base'
    local y_labels = ""
    forvalues y = `y_min_expanded'(`y_interval')`y_max_expanded' {
        local y_labels = "`y_labels' `y'"
    }
    // 绘制图形
    twoway ///
		(rcap lb ub event_time, lcolor(black) lwidth(medium)) 
		(line coef event_time, lcolor(navy) lpattern(dash) lwidth(medium)) 
		(scatter coef event_time, mcolor(black) msymbol(5)) /// 
		, ///
		xline(0, lp(solid) lc(red)) /// 
		yline(0, lp(dash) lc(gs8)) ///
		ylabel(`y_labels', angle(0)) /// 
		ytitle("`consume'", size(medium)) /// 
		xtitle("Time to Treatment", size(medium)) ///
		yscale(range(`y_min_expanded' `y_max_expanded')) /// 
		legend(order(3 "Coef" 1 "Confidence Interval" 2 "Fitted Line") ///
               position(6) cols(3) size(small) ///
               region(lcolor(black) lwidth(medium) fcolor(none)))

    graph export "/Users/gaojingge/Desktop/毕业论文第三版/消费比例/`consume'.jpg", ///
        replace width(2000) height(1500)
    
    restore
}
eststo clear

*Analyze the mechanisms: (3) Credit card usage-------------------------------------------------------------
keep if rural == 1
reghdfe business_income ib5.event_time $controls, absorb(Year HHid) cluster(prefcode)
matrix b = e(b)
matrix V = e(V)
local df = e(df_r)
local t = invttail(`df', 0.025)
preserve
clear
set obs 9 
gen event_time = _n - 4 
gen coef = .
gen ub = .
gen lb = .
forvalues i = 1/9 {
	replace coef = b[1, `i'] in `i'
	replace ub = b[1, `i'] + `t' * sqrt(V[`i', `i']) in `i'
	replace lb = b[1, `i'] - `t' * sqrt(V[`i', `i']) in `i'
}
su lb ub, meanonly
local y_min = r(min)
local y_max = r(max)
local base = cond(`y_max' - `y_min' < 1, 0.06, 200) 
// 对 y_min 和 y_max
local y_min_rounded = floor(`y_min' / `base') * `base'
local y_max_rounded = ceil(`y_max' / `base') * `base'
local y_range = `y_max_rounded' - `y_min_rounded'
local y_min_expanded = `y_min_rounded' - 0.5 * `y_range'
local y_max_expanded = `y_max_rounded' + 0.5 * `y_range'
local y_interval = ceil((`y_max_expanded' - `y_min_expanded') / 4 / `base') * `base'  
local y_labels = ""
local y_tick = `y_min_expanded'
while `y_tick' <= `y_max_expanded' {
	local y_labels = "`y_labels' `y_tick'"
	local y_tick = `y_tick' + `y_interval'
}
twoway ///
	(rcap lb ub event_time, lcolor(black) lwidth(medium)) 
	(line coef event_time, lcolor(blue) lpattern(dash) lwidth(medium))
	(scatter coef event_time, mcolor(black) msymbol(O)) 
	, ///
	xline(0, lp(dash) lc(gs8)) /// 
	yline(0, lp(solid) lc(red)) /// 
	ylabel(`y_labels', angle(0)) /// 
	ytitle("Business Income", size(medium)) /// 
	xtitle("Event Time", size(medium)) /// 
	yscale(range(`y_min_expanded' `y_max_expanded')) /// 
	legend(off) /// 
	graphregion(color(white)) /// 
graph export "/Users/gaojingge/Desktop/毕业论文第二版/Graph/Mechanism/business_income1.jpg", ///
	replace width(2000) height(1500)
restore


