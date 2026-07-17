import pandas as pd
#import matplotlib.pyplot as plt
#from sklearn.preprocessing import StandardScaler
df=pd.read_excel("data_center_hybrid.xlsx.xlsx")
#print(df.columns)
#print(df.info)
#data=df[["Owner_Company","Country","Surrounding_Water_Stress_Tier"]][df["Surrounding_Water_Stress_Tier"]=="Low"]
#df1=pd.DataFrame(data)
#print(df1)
#print(df[["Country","Facility_Name"]][(df["Country"]=="Canada") & (df["Daily_Electricity_Usage_MWh"]>1000)])
#g=df.groupby("Country")
#print(df[df['Country']=="Canada"])
'''print(df.describe())
print(df.isnull().sum())
print(df.duplicated())'''
#print(df.groupby("Country")["Daily_Electricity_Usage_MWh"].max())
#print(df["Daily_Electricity_Usage_MWh"].dtype)
#print(df.describe())
'''print(df.agg({"Estimated_Capacity_MW":"mean","Daily_Water_Usage_Gallons":"sum"}))
Estimated_Capacity_MW        2.307512e+01
Daily_Water_Usage_Gallons    1.663453e+10
dtype: float64'''
'''g=df[df["Year"]==2025]
df1=pd.DataFrame(g)
print(df1["Daily_Water_Usage_Gallons"].sum()) #3112448011.36'''
#print(df["Facility_Name"][df["Surrounding_Water_Stress_Tier"]=="Low"])
#print(df["Daily_Water_Usage_Gallons"].agg(["mean","sum","max","min"]))
'''scaler=StandardScaler()
df["Scalar_result"]=Scaler.fit_transform(df["Daily_Water_Usage_Gallons"])
print(df["Scalar_result"])'''
'''plt.title("Bar_Diagram")
#df[df["Country"]
#plt.xlable("country")
#plt.ylable("Daily_Water_Usage_Gallons")
plt.bar(df["Country"],df["Daily_Water_Usage_Gallons"])
plt.show()'''
#print(df['Country'].unique())
'''g=df.groupby("Country")["Daily_Water_Usage_Gallons"].sum()
print(g)
plt.figure(figsize=(12,5))
plt.bar(g.index, g.values)
plt.xticks(rotation=45)
plt.show()'''
#print(df.duplicated())
#print(df['Country'].dtype)
#print(df['Country'].isnull().sum())
'''scaler=StandardScaler()
df["StandardColumn"]=scaler.fit_transform(df['Daily_Electricity_Usage_MWh'])
print(df['StandardColumn'])'''
'''df["Country"].astype(str)
print(df["Country"].dtype)'''
#print(df.groupby("Country")["Daily_Water_Usage_Gallons"].sum())
'''print(df["Country"].head())
print(df["Country"].unique()[:10])
print(df.index)
print(df.dtypes)'''
'''g=df.groupby("Country")['Daily_Electricity_Usage_MWh'].sum()
print(g)'''
'''print(df["Country"].map(type).value_counts())
print(df[df["Country"].map(type)!=str])
print(df["Country"].isnull().sum())'''
#print(df[df["Country"].map(type)==int])
#print(df[df["Country"].map(type).__name__=="datetime"])
'''df=df[df["Country"].map(lambda x: isinstance(x,str))]
g=df.groupby("Country")["Daily_Electricity_Usage_MWh"].sum()
print(g)'''
badrows=df[df["Country"].map(type)!=str]
print(badrows.index)
