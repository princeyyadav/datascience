# Assignment 1 Report
*Submitted by*<br>
**Princey Yadav MT18246**

## Climate Change: A topic of Concern
Climate around the world is changing and the change isn't happening for good. It occurs when changes in Earth's climate system result in new weather patterns that last for at least a few decades. Global warming, glaciers melting, sea level rising are all representative of this climate change. Through this analysis, and focusing mainly on India as an ecosystem, we intend to paint a picture that earth's climate has not only changed, rather deteriorated over time. To this end, We will be looking at factors like temperature, rainfall, emission of greenhouse gases (carbon dioxide, methane, nitrous oxide), number of wildfires etc.<br>

## 1. Annual Mean CO2
First let's have a look at the annual mean emission of a greenhouse gas, carbon dioxide, all over the world.<br> 

```python
import pandas as pd
import numpy as np
import plotly.express as px
import plotly.graph_objs as go
import seaborn

co2=pd.read_csv('data/co2-annmean-gl_csv.csv')
print(co2.head())
fig = go.Figure()
fig.add_trace(go.Scatter(x=co2['Year'], y=co2['Mean'],
                    mode='lines+markers'))
fig.update_layout(
    title=go.layout.Title(
        text="Earth Mean CO2 emission per year",
        xref="paper",
        x=0
    ),
    xaxis=go.layout.XAxis(
        title=go.layout.xaxis.Title(
            text="Year",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    ),
    yaxis=go.layout.YAxis(
        title=go.layout.yaxis.Title(
            text="CO2 Emission (in tonnes)",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    )
)
fig.show()
```
![alt text](cooannual.png)
<br>
This graph shows the mean emission of CO2 from year 1980 to 2017.<br>
**_Insight: It is clear that amount of CO2 in the atmosphere has increased over the years._**<br>

## 2. Temperature
Let's look at the Indian picture and see the trend of temperature over the years.

```python
temp = pd.read_csv('data/GlobalLandTemperaturesByCountry.csv')
print(temp.head())

temp['dt'] = pd.to_datetime(temp['dt'])
temp['month'] = temp['dt'].dt.strftime('%B')
print(temp.head())
temp["avgtemp"] = temp.groupby(by=["Country",'month'])['AverageTemperature'].transform(lambda x: x.fillna(x.mean()))
print(temp.head())
temp["uncertainty"] = temp.groupby(by=["Country",'month'])['AverageTemperatureUncertainty'].transform(lambda x: x.fillna(x.mean()))
temp = temp.drop(labels=['AverageTemperature','AverageTemperatureUncertainty'], axis=1)
temp['mintemp'] = temp['avgtemp']-temp['uncertainty']
temp['maxtemp'] = temp['avgtemp']+temp['uncertainty']
print(temp.head())

temp1 = temp.iloc[243695:246308,:].where(temp['month']=='March')
temp1 = temp1.dropna()
temp2 = temp.iloc[243695:246308,:].where(temp['month']=='January')
temp2 = temp2.dropna()
temp3 = temp.iloc[243695:246308,:].where(temp['month']=='June')
temp3 = temp3.dropna()

fig = go.Figure()
fig.add_trace(go.Scatter(x=temp2['dt'], y=temp2['avgtemp'],
                    mode='lines+markers',
                    name = 'January')
             )
fig.add_trace(go.Scatter(x=temp1['dt'], y=temp1['avgtemp'],
                    mode='lines+markers',
                    name = 'March')
             )
fig.add_trace(go.Scatter(x=temp3['dt'], y=temp3['avgtemp'],
                    mode='lines+markers',
                    name = 'June')
             )
fig.update_layout(
    title=go.layout.Title(
        text="Temperature India in different months",
        xref="paper",
        x=0
    ),
    xaxis=go.layout.XAxis(
        title=go.layout.xaxis.Title(
            text="Year",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    ),
    yaxis=go.layout.YAxis(
        title=go.layout.yaxis.Title(
            text="Temperature (Celcius)",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    )
)
fig.show()
```
![alt text](indiaTempDiffMonth.png)
<br>
We plotted the mean temperature in the month of January, March and June from year 1796 to 2013 in India.<br>
**_Insight: The analysis showed, that for every month the temperature has been on a higher side for past decade._**<br>

## 3. Greenhouse Gas Emission 
The emission of two green house gases: Nitrous Oxide and Methane, and the total greenhouse gas emission is plotted against time for the year 1970 to 2012.

```python
ind = pd.read_csv('data/india_data.csv')

fig = go.Figure()
fig.add_trace(go.Scatter(y=ind['Nitrous oxide emissions (thousand metric tons of CO2 equivalent)'], x=ind['Year'],
                    mode='lines+markers',
                    name = 'Nitrous oxide')
             )
fig.add_trace(go.Scatter(x=ind['Year'], y=ind['Methane emissions (kt of CO2 equivalent)'],
                    mode='lines+markers',
                    name = 'Methane')
             )
fig.add_trace(go.Scatter(x=ind['Year'], y=ind['Total greenhouse gas emissions (kt of CO2 equivalent)'],
                    mode='lines+markers',
                    name = 'Total GreenHouse gas')
             )
fig.update_layout(
    title=go.layout.Title(
        text="Gas Emissions in India",
        xref="paper",
        x=0
    ),
    xaxis=go.layout.XAxis(
        title=go.layout.xaxis.Title(
            text="Year",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    ),
    yaxis=go.layout.YAxis(
        title=go.layout.yaxis.Title(
            text="Gas emissions (kt of CO2 equivalent)",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    )
)
fig.show()
```
![alt text](no_ch4_total.png)
<br>
**_Insight: The plot showed that the emission of NO and CH4 has increased over time in India._**
<br>

## 4. CO2 Emission
Here we plot the carbon dioxide emission against time for the year 1970 to 2018.

```python
fig = go.Figure()
fig.add_trace(go.Scatter(y=ind['CO2 emissions from solid fuel consumption (kt)'], x=ind['Year'],
                    mode='lines+markers',
                    name = 'Solid')
             )
fig.add_trace(go.Scatter(x=ind['Year'], y=ind['CO2 emissions from liquid fuel consumption (kt)'],
                    mode='lines+markers',
                    name = 'Liquid')
             )
fig.add_trace(go.Scatter(x=ind['Year'], y=ind['CO2 emissions from gaseous fuel consumption (kt)'],
                    mode='lines+markers',
                    name = 'Gas')
             )
fig.add_trace(go.Scatter(x=ind['Year'], y=ind['CO2 emissions (kt)'],
                    mode='lines+markers',
                    name = 'Total')
             )
fig.update_layout(
    title=go.layout.Title(
        text="CO2 emissions in India from solid, liquid, gas fuel consumption",
        xref="paper",
        x=0
    ),
    xaxis=go.layout.XAxis(
        title=go.layout.xaxis.Title(
            text="Year",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    ),
    yaxis=go.layout.YAxis(
        title=go.layout.yaxis.Title(
            text="Emissions (kt)",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    )
)
fig.show()
```
![alt text](cooindia.png)
<br>
**_Insight: The graph showed that CO2 emission due to solid, liquid and gas fuel consumption has been increasing consistently.Due to which the total CO2 emission has shown an exponential increase._**<br>

## 5. Number of Wildfires
To observe the trend of number of wildfires in India, we used a bargraph. It shows the count of wildfires happened in India
in different years

```python
wdf = pd.read_csv('data/countrywise_data.csv')
fig = px.bar(wdf, x='Year', y='Wildfire')
fig.update_layout(
    title=go.layout.Title(
        text="Number of wildfires in India from year 1960-2018",
        xref="paper",
        x=0
    ),
    xaxis=go.layout.XAxis(
        title=go.layout.xaxis.Title(
            text="Year",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    ),
    yaxis=go.layout.YAxis(
        title=go.layout.yaxis.Title(
            text="Number of wildfires",
            font=dict(family="Courier New, monospace",size=18,color="#7f7f7f")
        )
    )
)
fig.show()
```
![alt text](wildfire.png)
<br>
**_Insight: The graph clearly showed an increase in the number of wildfires with time._**<br>
    
## 6. Rainfall
Now, we show the amount of rainfall in mm over years 1901 to 2015 in the highest rainfall states of India. There names being Arunachal Pradesh, Kerala, Sub himalayan West Bengal & Sikkim, Karnataka, Uttarakhand and Orissa.<br>

```python
rain = pd.read_csv("data/rainfall_time.csv")
print(raint.head())
sik = rain[rain['SUBDIVISION']=='SUB HIMALAYAN WEST BENGAL & SIKKIM']

from plotly.subplots import make_subplots
fig = make_subplots(rows=6, cols=1)
names = ['Arunachal Pradesh', 'Kerala', 'Sikkim', 'Karnataka','Uttarakhand','Orissa']
i=1
for col in ['ARUNACHAL PRADESH','KERALA','SUB HIMALAYAN WEST BENGAL & SIKKIM','COASTAL KARNATAKA','UTTARAKHAND','ORISSA']:
    fig.add_trace(
        go.Scatter(y=rain[rain['SUBDIVISION']==col]['ANNUAL'], x=sik['YEAR'], name=names[i-1], mode='lines+markers'),
        row=i, col=1
    )
    i+=1
fig.update_layout(height=1200, title_text="Rainfall Trend India 1901-2015" )
fig.show()
```
![alt text](rainfally.png)
<br>

Now, let's see the difference in rainfall in decades in these states..<br>

```python
names = ['Arunachal Pradesh', 'Kerala', 'Sikkim', 'Karnataka','Uttarakhand','Orissa']
fig = make_subplots(rows=2, cols=3)

i=1
for col in ['ARUNACHAL PRADESH','KERALA','SUB HIMALAYAN WEST BENGAL & SIKKIM']:
    data= rain[rain['SUBDIVISION']==col].groupby(by='decade').mean()
    data['decade']=data.index
    fig.add_trace(
        go.Scatter(y=data['ANNUAL'], x=data['decade'], name=names[i-1], mode='lines+markers'),
        row=1, col=i
    )
    i+=1

i=1
for col in ['COASTAL KARNATAKA','UTTARAKHAND','ORISSA']:
    data= rain[rain['SUBDIVISION']==col].groupby(by='decade').mean()
    data['decade']=data.index
    fig.add_trace(
        go.Scatter(y=data['ANNUAL'], x=data['decade'], name=names[2*i-1], mode='lines+markers'),
        row=2, col=i
    )
    i+=1   
fig.update_layout(title_text="Rainfall Trend per Decade, India")
fig.show()
```
![alt text](rainfalld.png)
<br>
**_Insight: The graphs show that except Kerala and Sikkim, over a past few decades the amount of rainfall has reduced in all the states._**<br>
    
## 7. Correlation Plot 
Now, let's see how different variables are related to each other using a correlation plot.

```python
cor = pd.DataFrame()
cor['Wildfire'] = wdf['Wildfire']
cor['temp'] = wdf['Temperature']
cor['NO'] = ind['Nitrous oxide emissions (thousand metric tons of CO2 equivalent)']
cor['CO2'] = ind['CO2 emissions (kt)']
cor['CH4'] = ind['Methane emissions (kt of CO2 equivalent)']
cor['Total'] = ind['Total greenhouse gas emissions (kt of CO2 equivalent)']

var = ['Wildfire','Temperature','NO','CO2','CH4','Total GH']
fig = go.Figure(data=go.Heatmap(
        z=cor.corr(),
        x=var,
        y=var,
        colorscale='Viridis'))

fig.update_layout(
    title='Correlation plot between different factors',
    xaxis_nticks=36)

fig.show()
```
![alt text](corplot.png)
**_Insights:<br> 
            As can be seen the green house gases has a positive correlation od 0.9 with the temperature.<br>
            This shows that increasing emission of the green house gases might be causing warming of the atmosphere.<br><br> 
            Wildfire and temperature also has a correlation of 0.6. This means increasing temp is resulting into increased number of wildfire in India._**
<br> 
## Data Sources:
- [Rainfall Dataset](https://www.kaggle.com/rajanand/rainfall-in-india)
- [Temperature Dataset](https://www.kaggle.com/berkeleyearth/climate-change-earth-surface-temperature-data)
- [Global CO2 Emission Dataset](https://datahub.io/core/co2-ppm/r/co2-annmean-gl.csv)
- [Greenhouse Gas Emission Dataset](https://data.worldbank.org/topic/climate-change)
- [CO2 Emission Dataset](https://data.worldbank.org/topic/climate-change)
- [Wildfires Dataset](https://data.worldbank.org/topic/climate-change)
       
## References:<br>
1. https://en.wikipedia.org/wiki/Climate_change<br>
2. https://plot.ly/python/subplots/<br>
3. https://github.com/adam-p/markdown-here/wiki/Markdown-Here-Cheatsheet<br>
4. https://www.tripoto.com/trip/highest-rainfall-places-in-india#targetText=Mawsynram,during%20peak%20monsoons%20in%20India<br>
    