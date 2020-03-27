# Welcome to the COVID-19 Generalized Linear Model Project

## Data Sources - Wiki

Created on: 03/26/2020

Modified on: 03/26/2020

## Purpose

This wiki page serves as an index of available data sources worldwide. 

## Major Data Sources

### 1Point3Acres

[COVID-19 in US and Canada](https://coronavirus.1point3acres.com/en)

- Trusted data source
- Updates daily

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

### Covid-19 Drive-Thru Location Tracking

Author: [@Ning_Catsnail](https://twitter.com/Ning_Catsnail)

Stable Spreadsheet: [Covid-19 Drive Thru Location Tracking](https://docs.google.com/spreadsheets/d/1svnaZ2UG_ryFr8jjqVx7ZVZksBue4EQUJ4dolMDJx70/edit#gid=0)

    - Update to date: 03/16/2020

Data Entrance: [WIP COVID-19 Testing Locations](https://docs.google.com/spreadsheets/d/1cnvNjWRxqE_WHSekbM9mC9OtSSx5Jws4Ngot3N-NE5s/edit#gid=0)

## Supplementary Data Sources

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

## Packages

### nCov2019

GitHub: [GuangchuangYu/nCov2019](https://github.com/GuangchuangYu/nCov2019)

Tracker: [Coronavirus COVID-19 outbreak statistics and forecast](http://www.bcloud.org/e/)

Preprint: [Open-source analytics tools for studying the COVID-19 coronavirus outbreak](https://www.medrxiv.org/content/10.1101/2020.02.25.20027433v2)

Tutorial: [nCov2019 for studying COVID-19 coronavirus outbreak](https://guangchuangyu.github.io/nCov2019/)

To call in [R](https://www.r-project.org/):

```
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

```
# Stable Version
install.packages("coronavirus)
library(coronavirus)
data("coronavirus")

# Div Version
devtools::install_github("RamiKrispin/coronavirus")
```


