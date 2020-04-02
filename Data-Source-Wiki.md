# Welcome to the COVID-19 Generalized Linear Model Project

Created on: 03/26/2020

## Purpose

This wiki page serves as an index of available resources, including visualization best practices, major and supplementary data sources, and newly-released packages. 

## Tracker Best Practices

- 1Point3Acres [COVID-19 in US and Canada](https://coronavirus.1point3acres.com/en)

- Johns Hopkins CSSE [Coronavirus COVID-19 Global Cases by CSSE](https://www.arcgis.com/apps/opsdashboard/index.html#/bda7594740fd40299423467b48e9ecf6)

- nCov2019 Package [Coronavirus COVID-19 outbreak statistics and forecast](http://www.bcloud.org/e/)

- 91-DIVOC [An interactive visualization of the exponential spread of COVID-19](http://91-divoc.com/pages/covid-visualization/?from=groupmessage&isappinstalled=0)

- coronavirus Package [Coronavirus Dashboard](https://ramikrispin.github.io/coronavirus_dashboard/)

- Bing [新型冠状病毒肺炎追踪](https://bing.com/covid)

- Esri [Time Series Map](https://apl.esri.com/jg/COVID19/index.html?adumkts=social&utm_source=social&aduc=social&adum=external&aduca=social_trends&adusf=twitter&adut=7a413535-21b6-4dba-92d5-00633ba089e3)

## Primarily Data Sources

### The COVID Tracking Project

[The COVID Tracking Project](https://covidtracking.com/)

- Comprehensive
- Updates daily

[US Historical Data](https://covidtracking.com/us-daily/)

[Most Recent by States](https://covidtracking.com/data/)

### Johns Hopkins CSSE

GitHub: [CSSEGISandData/COVID-19](https://github.com/CSSEGISandData/COVID-19)

Tracker: [Coronavirus COVID-19 Global Cases by CSSE](https://www.arcgis.com/apps/opsdashboard/index.html#/bda7594740fd40299423467b48e9ecf6)

[Tracker Background](https://systems.jhu.edu/research/public-health/ncov/)

Publication: [An interactive web-based dashboard to track COVID-19 in real time, The Lancet](https://www.thelancet.com/journals/laninf/article/PIIS1473-3099(20)30120-1/fulltext)

[JHU CSSE](https://systems.jhu.edu/)

### Wikipedia - US States

[List of US States](https://en.wikipedia.org/wiki/List_of_states_and_territories_of_the_United_States_by_population)

### Wikipedia - US Counties

[List of US Counties](https://en.wikipedia.org/wiki/List_of_United_States_counties_and_county_equivalents)

## Supplementary Data Sources

### USA Facts

[Coronavirus in the United States: Mapping the COVID-19 outbreak](https://usafacts.org/visualizations/coronavirus-covid-19-spread-map/)

### Covid-19 Drive-Thru Location Tracking

Author: [@Ning_Catsnail](https://twitter.com/Ning_Catsnail)

Stable Spreadsheet: [Covid-19 Drive Thru Location Tracking](https://docs.google.com/spreadsheets/d/1svnaZ2UG_ryFr8jjqVx7ZVZksBue4EQUJ4dolMDJx70/edit#gid=0)

- Update to date: 03/16/2020

Manual Data Entrance: [WIP COVID-19 Testing Locations](https://docs.google.com/spreadsheets/d/1cnvNjWRxqE_WHSekbM9mC9OtSSx5Jws4Ngot3N-NE5s/edit#gid=0)

### nCov2019 Package

1. [Wuhan-2019-nCov](https://github.com/canghailan/Wuhan-2019-nCoV)
    - City level data in China
    - Country level data worldwide
    - Bilingual: Chinese and English
2. [National Health Commission of P.R.C](http://www.nhc.gov.cn/xcs/yqtb/list_gzbd.shtml)
    - Official data source
    - Language: Chinese only
3. [DXY - DingXiangYuan - 丁香园](https://ncov.dxy.cn/ncovh5/view/pneumonia)
    - A popular tracker in China
    - Updates daily
4. [toutiao - 今日头条](https://i.snssdk.com/ugc/hotboard_fe/hot_list/template/hot_list/forum_tab.html)
    - Collects worldwide data source starting from 03/15/2020

### Tencent

[Tencent SARS-COV-2 website](https://news.qq.com/zt2020/page/feiyan.htm)

- Real-time updates
- Data source:
  - [Tencent News](https://new.qq.com/ch/antip/)

## Policy Sources

- [National Governors Association](https://www.nga.org/coronavirus/#states) 
  - Tracked federal and states policy updates based on time series
  - spreadsheet available for download

- [KFF, State Data and Policy Actions to Address Coronavirus](https://www.kff.org/health-costs/issue-brief/state-data-and-policy-actions-to-address-coronavirus/#sources)
  - Summary on state testing data, healthcare capacity and policy actions
  - CSV available for download

- [The Trace, How Coronavirus Shutdowns Are Affecting Gun Stores in Each State](https://www.thetrace.org/2020/03/coronavirus-gun-store-closures-state-map/)
  - Gun store shut down policies by state

## Census / Demographic Sources

- [Census Bureau](https://www.census.gov/data/tables/time-series/demo/popest/2010s-counties-detail.html) 
  - County Resident Population Estimates by Age, Sex, Race, and Hispanic Origin
  - Latest year available: 2018
  - spreadsheet available for download

- [Census Bureau - USA Counties](https://www.census.gov/library/publications/2011/compendia/usa-counties-2011.html#LND) 
  - County land areas (for computing population density)
  - Latest year available: 2010
  - spreadsheet available for download

- [United States Department of Agriculture - Economic Research Service](https://www.ers.usda.gov/data-products/county-level-data-sets/download-data/)
  - Educational attainment
  - Unemployment and median household income
  - Poverty estimates
  - Population estimates (total population, birth and death, international and domestic migrants)
  - Latest year available: 2018
  - spreadsheet available for download

- [The Institute for Health Metrics and Evaluation (IHME)](http://www.healthdata.org/us-county-profiles) 
  - US County Profiles:
    - Mortality rates for select causes, life expectancy, and prevalence of select risk factors
  - Latest year available: 2014
  - PDF document for each county

- [Area Health Resources Files (AHRF)](https://data.hrsa.gov/topics/health-workforce/ahrf) 
  - Health professions, health facilities, utilization, expenditures
  - Latest year available: 2017
  - SAS/ASCII dataset available for download

- [County Health Rankings](https://drive.google.com/drive/folders/1xZDBQJFxCApj7UhAkjtrmrHnOwtgRvye?usp=sharing)
  - Primary care physicians
  - The data come from Area Health Resources Files (AHRF), but might be easier to read because the AHRF dataset is large and complex
  - Need to download the data for each state respectively

## Packages

### nCov2019

GitHub: [GuangchuangYu/nCov2019](https://github.com/GuangchuangYu/nCov2019)

Tracker: [Coronavirus COVID-19 outbreak statistics and forecast](http://www.bcloud.org/e/)

Preprint: [Open-source analytics tools for studying the COVID-19 coronavirus outbreak](https://www.medrxiv.org/content/10.1101/2020.02.25.20027433v2)

Tutorial: [nCov2019 for studying COVID-19 coronavirus outbreak](https://guangchuangyu.github.io/nCov2019/)

To call in [R](https://www.r-project.org/):

```r
# Stable Version
require(nCov2019)
dat <- load_nCov2019()

# Div Version
remotes::install_github("GuangchuangYu/nCov2019")
```

### coronavirus

GitHub: [RamiKrispin/coronavirus](https://github.com/RamiKrispin/coronavirus)

Tracker: [Coronavirus Dashboard](https://ramikrispin.github.io/coronavirus_dashboard/)

To call in [R](https://www.r-project.org/):

```r
# Stable Version
install.packages("coronavirus)
library(coronavirus)
data("coronavirus")

# Div Version
devtools::install_github("RamiKrispin/coronavirus")
```
