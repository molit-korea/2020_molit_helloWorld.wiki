# COVID19와 서울시 대중교통 사이의 연관성 파악 후 문제점 도출 및 해결방안 제시
# < 대체 교통수단 공공앱 '비상구' 제안을 중심으로 >


***

## 주제

COVID19와 서울시 대중교통 사이의 연관성 파악 후 문제점 도출 및 해결방안 제시

## 기획 의도

분석 결과 서울시 대중교통 이용과 코로나 확진은 직접적인 상관관계가 없었음에도, 대중교통 이용 시 코로나에 걸릴 확률이 높아진다는 대중의 인식은 만연했습니다. 이로 인해 대중교통 이용률은 실질적으로 감소하였습니다.(3월 기준 전년 대비 약 39% 감소). 저희는 대중교통에 대한 부정적인 인식이 대중교통 혼잡도로부터 비롯한다는 사실을 발견했습니다. 이에 대중교통 혼잡도를 줄여 국민의 안전한 이동을 돕는 애플리케이션 제작을 제안합니다.

## 목차

* 0. 모듈 import
* 1. COVID19와 서울시 대중교통의 상관관계 파악
  * 서울시 구별 확진자 수와 구별 대중교통의 상관관계 분석
    * 서울시 구별 확진자 수와 구별 대중교통 이용 인원수의 상관관계 분석
    * 서울시 구별 확진자 수와 구별 버스 정류장 수의 상관관계 분석
    * 서울시 구별 확진자 수와 구별 지하철 역 수의 상관관계 분석
  * 서울시 구별 확진자 수와 구별 시외버스터미널 수의 연관성 분석
    * 서울시 구별 확진자 수 단계구분도로 표시
    * 서울시 구별 시외버스터미널 위치 단계구분도에 표시
* 2. COVID19가 서울시 대중교통 이용량에 미친 영향 분석
  * 2019/2020년 1~6월 유동인구수 비교
    * 2019/2020 1~3월 유동인구수 비교(KT)
    * 2019/2020 4~6월 유동인구수 비교(SKT)
  * 2019/2020년 1~6월 대중교통 이용인구수 비교
* 3. COVID19가 대중교통 이용량 감소의 원인 파악 및 문제점 도출
  * 코로나 집단감염 case 일자에 따른 대중교통 이용량 변화 분석
    * 집단감염 case 내림차순 확인
    * 신천지 교회 집단감염 전후 대중교통 이용량 변화 분석
    * 이태원 클럽 집단감염 전후 대중교통 이용량 변화 분석
  * 대중교통 기피 원인 분석
    * '코로나 대중교통' 키워드로 네이버 뉴스 웹 크롤링
    * 최다 빈출 단어 워드클라우드 분석
    * 서울교통공사 지하철(1~8호선) 혼잡도 분석
* 4. 제언 - 대체 교통수단 공공앱 '비상구' 제안
  * 앱 기능 소개
  * 일부 기능 분석 및 시각화
    * 지하철 역 인근 따릉이 정류장 정보
    * 성별, 연령대별 맞춤 주행거리 안내

## 결과 및 제언

1. COVID19와 서울시 대중교통의 직접적인 상관관계는 없는 것으로 파악되었습니다. 이러한 결과는 대중교통 이용인원수, 대중교통 인프라 수준, 시외버스터미널 수 등 모든 변수에서 동일하게 도출되었습니다.
2. 그럼에도 불구하고 전년 대비 서울시 대중교통 이용인구수는 서울시 유동인구수에 비해 큰 폭으로 감소하였습니다.
3. 집단 감염 case 일자 전후로 대중교통 이용량을 비교하여, 실제로 COVID19가 대중교통 이용량 감소에 영향을 미친다는 사실을 확인하였습니다.
4. 이러한 대중교통 기피 현상의 원인 파악을 위해 네이버 기사를 크롤링해 워드클라우드로 분석한 결과, '바이러스, 감염, 승객, 확산, 마스크, 사람' 등의 키워드가 나왔습니다. 즉, 기피 원인은 밀폐된 공간에 승객들이 밀집해 있는 사실에서 오는 불안감이었습니다.
5. 실제로 서울교통공사 지하철의 혼잡도를 분석한 결과, 모든 호선에서 100% 이상의 혼잡도가 나타났습니다.
6. 이러한 혼잡도 문제를 해결하고, 국민들의 안전한 이동을 도모하기 위해 대체 교통수단 공공앱 '비상구'를 제안합니다. 해당 앱은 대중교통 실시간 혼잡도 안내, 혼잡한 지역의 대체 교통수단 제시, 개인 맞춤형 경로 제공 등의 기능을 갖추고 있습니다.

## 한계
1. 코로나 확진자가 대중교통을 이용했다는 데이터(이동경로) 및 대중교통 직접 감염 사례를 찾지 못하여 코로나 확진자와 대중교통 간의 직접적인 상관관계를 파악하지 못하였습니다.
2. 지하철 데이터에 비해 버스 데이터가 상대적으로 적어, 대중교통 중에서도 지하철에 편중된 분석이 이루어졌습니다. 향후 추가적인 데이터를 확보할 수 있다면, 해당 부분 보완이 가능해 보입니다.
3. 지하철이나 다른 앱에서 제공하는 '혼잡도' 데이터는 지하철 내 설치된 무게 센서로 계산되기 때문에, 실시간으로 접근할 수 없어 계산된 테이블을 사용하였습니다.
4. '비상구' 앱은 따릉이를 포함해 전동킥보드, 전기자전거 등 대중교통을 대체할 수 있는 퍼스널 모빌리티의 정보를 담게 되는데, '따릉이' 관련 데이터밖에 확보하지 못해 제언 관련 분석이 미흡합니다.

## 사용 데이터
* 한국교통안전공단 교통카드 데이터
  * DM_TMBY_USESTF_SMY.dat
  * DD_AREA.dat
  * DM_ROUTE_T.dat
  * DM_STTN_T.dat
* DS4C COVID-19 감염 사례 데이터
  * PatientInfo.csv
  * Case.csv
* KT 행정동별 유동인구 데이터
  * fpopl2019.csv
  * fpopl2020.csv
* SKT DataHub 서울시 유동인구 데이터
  * Floating_Population_2004.csv https://www.bigdatahub.co.kr/product/view.do?pid=1002255
  * Floating_Population_2005.csv https://www.bigdatahub.co.kr/product/view.do?pid=1002256
  * Floating_Population_2006.csv https://www.bigdatahub.co.kr/product/view.do?pid=1002257
  * FLT_SEOUL_04MONTH.csv https://www.bigdatahub.co.kr/product/view.do?pid=1002299
  * FLT_SEOUL_05MONTH.csv https://www.bigdatahub.co.kr/product/view.do?pid=1002302
  * FLT_SEOUL_06MONTH.csv https://www.bigdatahub.co.kr/product/view.do?pid=1002308
* 서울시 열린데이터광장 따릉이 및 기타 데이터
  * 공공자전거 이용정보(일별)_2020.06.csv https://data.seoul.go.kr/dataList/OA-15249/F/1/datasetView.do
  * 서울특별시 공공자전거 대여소 정보(19.12.9)xlsx https://data.seoul.go.kr/dataList/OA-13252/F/1/datasetView.do
  * 서울시 지하철역 정보 검색(익명).csv https://data.seoul.go.kr/dataList/OA-121/S/1/datasetView.do
  * 서울교통공사 2019년 일별 역별 시간대별 승하차인원(1_8호선) https://data.seoul.go.kr/dataList/OA- 
    12921/F/1/datasetView.do


***

### 코드 분석

***

## 0. 모듈 Import

<pre>
<code>
# 모듈 설치
import pandas as pd
import numpy as np
import seaborn as sns
import json
import googlemaps
import folium
import requests
from urllib.parse import urlparse
from bs4 import BeautifulSoup
import warnings
warnings.simplefilter("ignore")
import konlpy
konlpy.__version__
from konlpy.corpus import kolaw
from konlpy.tag import *
from nltk import Text
from wordcloud import WordCloud
import matplotlib.pyplot as plt
%matplotlib inline
</code>
</pre>


## 1. COVID19와 서울시 대중교통의 상관관계 파악

### 서울시 구별 확진자 수와 구별 대중교통의 상관관계 분석

<pre>
<code>
# 구별 확진자 수 파악
# 데이터 불러오기 (PatientInfo)
covid = pd.read_csv('../data/PatientInfo.csv',encoding = 'utf-8')
# 서울시만 추출
covid_seoul = covid.loc[covid['province']=='서울',:]
# 구별 확진자수 세기
covid_seoul = covid_seoul.groupby('city').count()
# 필요한 열만 추출
covid_seoul = covid_seoul[['patient_id']]
</code>
</pre>

<pre>
<code>
#구별 대중교통 이용량 확인
#데이터 불러오기
#교통카드 빅데이터 중 시간별 이용인원
gu_st_total = pd.read_csv('../data/DM_TMBY_USESTF_SMY.dat',
                  sep='|',
                  encoding='utf-8',
                  header=None)
# 열 이름 설정
gu_st_total.columns = ['Operation_Date','SiDo_Code','SiGunGu_Code','Time','Number_of_users']
# ['시도코드'] 열 - 물결로 나타나 있는 값 > 문자열 0으로 바꾸기
gu_st_total.loc[(gu_st_total['SiDo_Code'] == '~'), 'SiDo_Code'] = '0'
# ['시군구코드'] 열 - 물결로 나타나 있는 값 > 문자열 0으로 바꾸기
gu_st_total.loc[(gu_st_total['SiGunGu_Code'] == '~'), 'SiGunGu_Code'] = '0'
# ['시간대'] 열 -  물결로 나타나 있는 값 > 문자열 0으로 바꾸기
gu_st_total.loc[(gu_st_total['Time'] == '~'), 'Time'] = '0'
# 나중에 계산 편하게 하기 위해 object를 int로 바꿔놓기
gu_st_total.dtypes
gu_st_total['SiDo_Code'] = pd.to_numeric(gu_st_total['SiDo_Code'])
gu_st_total['SiGunGu_Code'] = pd.to_numeric(gu_st_total['SiGunGu_Code'])
gu_st_total['Time'] = pd.to_numeric(gu_st_total['Time'])
# 서울시 데이터만 사용할것이므로 시도코드 11만 출력
# new data frame name : gu_st_seoul
gu_st_seoul = gu_st_total[gu_st_total['SiDo_Code'] == 11]
# 이후에 사용하기 위해 지금까지의 데이터 저장 
gu_st_seoul_m = gu_st_seoul
gu_st_seoul_d = gu_st_seoul
gu_st_seoul_y = gu_st_seoul
# 필요없는 열 제외
gu_st_seoul = gu_st_seoul[['SiGunGu_Code','Number_of_users']]
#구별 이용량 확인
gu_st_seoul_pivot = gu_st_seoul.pivot_table(index='SiGunGu_Code', aggfunc=sum)
# 시군구코드에 맞춰서 행이름을 바꾸기 위해 
# 지역 코드 확인하여 서울특별시만 추출
# DD_AREA.dat 파일 로드
# df명 area
area = pd.read_csv('../data/DD_AREA.dat',
                  sep='|',
                  encoding='utf-8',
                  header=None)
# 열 이름 설정
area.columns = ['Classification','SiDo_Code','SiGunGu_Code','Area_Code','SiDo_Name','SiGunGu_Name','EupMyeonDong_Name']
# 서울특별시만 뽑아서 시군구명 확인
area_seoul = area[area['SiDo_Name'] == '서울특별시']
# 시군구명을 행이름으로 바꿈
gu_st_seoul_pivot.index = area_seoul['SiGunGu_Name'].unique()
# 구별로 특정되지 않은 서울특별시 행 삭제
gu_st_seoul_pivot = gu_st_seoul_pivot.drop('서울특별시')
# 합병 위해 동일한 인덱스 이름 설정
gu_st_seoul_pivot.index.name = 'city'
# 구별 확진자수와 구별 대중교통 이용인원수 사이의 상관관계 파악을 위해 데이터 병합
gu_covid = pd.merge(covid_seoul,gu_st_seoul_pivot,on= 'city')
</code>
</pre>

<pre>
<code>
# 구별 확진자 수와 구별 대중교통 인프라(정류장 수) 상관관계 파악
# 정류장 수 파악 위한 데이터 불러오기
data = pd.read_csv('../data/DM_STTN_T.dat',
                  sep='|',
                  encoding='utf-8',
                  header=None)
# 불필요한 열 삭제
for col in data.columns:
    if col==1 or col==2 or col==4 or col==6 or col==9:
        del data[col]
# 열 이름 변경
data.columns=['Operation_Date','Transportation','Station','SiDo_Code','SiGunGu_Code','Number_of_Routes']
# 데이터 중간 저장 (data_1)
data_1 = data
# 서울시 구별 정류장 수 파악을 위하여
# 서울 이외 지역을 삭제하고자 함
# 시군구 코드를 시군구 이름으로 치환해 시군구를 파악
# 시군구 이름별 코드를 알기 위해 DD_AREA.dat. 파일 재활용
# 불필요한 열 삭제
for col in area:
    if col==0 or col==3 or col==6:
        del area[col]
# 중복된 행 삭제
area_1 = area.drop_duplicates('SiGunGu_Name',keep='first')
# index 값을 '시도명'으로 치환
area_1.set_index('SiDo_Name', inplace=True)
# index가 '서울특별시'인 행만 추출
area_1 = area_1.loc['서울특별시']
# 시도코드 11이 서울특별시이므로
# data_1 데이터프레임에서 '시도코드' 값이 11인 행만 추출
data_1.set_index('SiDo_Code', inplace=True)
data_1 = data_1.loc[11]
# '정류장' 열 기준 중복 행 삭제
data_seoul = data_1.drop_duplicates('Station',keep='first')
# 운행일자, 노선수 열 삭제
del data_seoul['Operation_Date']
del data_seoul['Number_of_Routes']
# 1을 값으로 하는 열 추가
data_seoul['count']=1
# '시군구코드' 기준으로 피벗테이블 생성
data_pivot = data_seoul.pivot_table(index='SiGunGu_Code', columns='Transportation', aggfunc=sum)
#시군구명으로 인덱스 변경
data_pivot.index = area_1['SiGunGu_Name']
#서울특별시행 삭제 
data_pivot = data_pivot.drop('서울특별시')
#데이터 병합을 위해 인덱스명 통일
data_pivot.index.name = 'city'
</code>
</pre>

<pre>
<code>
# 데이터 합병
gu_covid = pd.merge(gu_covid,data_pivot,on= 'city')
# 열이름 변경
gu_covid.columns = ['Confirmed','Using_Public_Transfortation','Bus_Stations','Subway_Stations']
# 그래프 그릴 데이터프레임 확인
gu_covid.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105319780-b15ba880-5c08-11eb-89be-feed31d57f12.png)


### > 서울시 구별 확진자 수와 구별 대중교통 이용 인원수의 상관관계 분석

<pre>
<code>
sns.set_style('darkgrid')
sns.lmplot(x='Confirmed',y='Using_Public_Transfortation',data=gu_covid,height=7)
plt.figure(figsize=(20,10))
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105319870-cf290d80-5c08-11eb-80d9-8d15448ff33c.png)

<pre>
<code>
#상관계수 파악
print(gu_covid['Confirmed'].corr(gu_covid['Using_Public_Transfortation']))
#상관관계 거의 없음
</code>
</pre>

0.28644224517260247


### > 서울시 구별 확진자 수와 구별 버스 정류장 수의 상관관계 분석

<pre>
<code>
sns.set_style('darkgrid')
sns.lmplot(x='Confirmed',y='Bus_Stations',data=gu_covid,height=7)
plt.figure(figsize=(20,10))
plt.show()
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105319988-f8499e00-5c08-11eb-99dc-3dd71ee93ded.png)

<pre>
<code>
#상관계수 파악
print(gu_covid['Confirmed'].corr(gu_covid['Bus_Stations']))
#상관관계 거의 없음
</code>
</pre>

0.42474336622489467

### > 서울시 구별 확진자 수와 구별 지하철 역 수의 상관관계 분석


<pre>
<code>
# 구별 확진자 수와 구별 지하철 역 수 상관관계 파악
sns.set_style('darkgrid')
sns.lmplot(x='Confirmed',y='Subway_Stations',data=gu_covid,height=7)
plt.figure(figsize=(20,10))
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105320090-1b744d80-5c09-11eb-9e63-052c814f3b81.png)



<pre>
<code>
#상관계수 파악
print(gu_covid['Confirmed'].corr(gu_covid['Subway_Stations']))
#상관관계 거의 없음
</code>
</pre>

0.04322248250702745


서울시 구별 확진자 수와 구별 대중교통의 상관관계를 분석한 결과, 두 변수 사이에는 상관관계가 없는 것을 확인하였습니다. 이에 추가로 서울시 구별 확진자 수와 구별 시외버스터미널 수의 연관성을 분석해보았습니다. 시외버스터미널이 있는 경우 시내 유입인구가 많을 것이라는 가설을 세우고, 단계구분도를 활용하여 두 변수 간 연관성을 파악하였습니다.

### 서울시 구별 확진자 수와 구별 시외버스터미널 수의 상관관계 분석

### > 서울시 구별 확진자 수 단계구분도로 표시


<pre>
<code>
covid_info=pd.read_csv('../data/PatientInfo.csv',encoding='utf-8')
covid_info.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105320224-43fc4780-5c09-11eb-977b-f460b3fbfada.png)

<pre>
<code>
# 서울시 구별 코로나 확진자 수를 월별로 정렬
# '서울' 지역만 추출
covid_info_seoul = covid_info[covid_info["province"] == '서울']
covid_info_seoul.head() 
# 특정 날짜 추출
covid_info_seoul['confirmed_month'] = [eachDate.split('-')[1] for eachDate in covid_info_seoul['confirmed_date']]
covid_info_seoul.head(10)
#서울 구별 월별 코로나 확진자수 count
covid_info_seoul.groupby([covid_info_seoul['city'],covid_info_seoul['confirmed_month']]).count()
# 코로나 확진자 수 구별 / 월별 count
covid_info_seoul = covid_info_seoul.groupby([covid_info_seoul['city'],covid_info_seoul['confirmed_month']]).count().iloc[:,0:1]
# 
covid_info_seoul = covid_info_seoul.pivot_table('patient_id',index=['city'],columns=['confirmed_month'])
# 결측치 제거
covid_info_seoul = covid_info_seoul.fillna(0)
# 정수형 변환
covid_info_seoul = covid_info_seoul.astype(int)
# 월별 확진자수 합계 열 추가
covid_info_seoul.loc[:,'sum'] = covid_info_seoul.sum(axis=1)
covid_info_seoul
# 합계열 오름차순 정렬
covid_info_seoul.sort_values(by='sum')
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105320340-64c49d00-5c09-11eb-9bde-50af21ef8092.png)


<pre>
<code>
#서울시 구별 확진자 분포 시각화
gmaps_key = ''
gmaps = googlemaps.Client(key=gmaps_key)

# 서울시 구별 경계선을 그리기 위한 json 파일
geo_path = '../data/02. skorea_municipalities_geo_simple.json'
# 한글 지명 때문에 utf-8로 인코딩 해서 사용
geo_str = json.load(open(geo_path, encoding='utf-8'))
# geo_str

# choropleth() 함수 대신 Choropleth() 함수 사용 [최신 버전]
map = folium.Map(location=[37.5652, 126.982],
                zoom_start = 11)

folium.Choropleth(geo_data = geo_str,
               data = covid_info_seoul['sum'],
               columns = [covid_info_seoul.index,
                          covid_info_seoul['sum']],
               fill_color='PuRd',
               key_on='feature.id').add_to(map)
map
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105320446-81f96b80-5c09-11eb-8ee8-6deb1539fc79.png)

### > 서울시 구별 시외버스터미널 위치 단계구분도에 표시

<pre>
<code>
# 서울시 시외버스터미널 리스트 생성
bus_terminal = ['강남역정류소',
                '양재역정류소',
                '수유시외버스정류소',
                '김포공항정류소',
                '동서울종합터미널',
                '노원역정류소',
                '수락산정류소',
                '서울고속버스터미널',
                '서울남부터미널',
                '센트럴시티터미널',
                '가락시장역정류소',
                '잠실역시외버스정류소',
                '장지역시외버스정류소',
                '상봉시외버스터미널']
bus_terminal
# 서울시 시외버스터미널 위치 추출해서 데이터프레임 생성
bus_address = []
bus_lat = []
bus_lng = []
bus_name2 = []

for name in bus_terminal :
    try : 
        tmp = gmaps.geocode(name, language='ko')
        bus_address.append(tmp[0].get('formatted_address'))
        tmp_loc = tmp[0].get('geometry')
        bus_lat.append(tmp_loc['location']['lat'])
        bus_lng.append(tmp_loc['location']['lng'])
        bus_name2.append(name)
    except :
        a = [] 

bus_terminal_address = pd.DataFrame({'Name' : bus_name2,
                       'Latitude' : bus_lat,
                       'Longitude' : bus_lng,
                       'Address' : bus_address})
bus_terminal_address
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105320559-a6edde80-5c09-11eb-9eb1-e4f10c068820.png)


<pre>
<code>
# 서울시 구별 코로나 확진자 분포와 서울 시외버스 터미널 위치 시각화
bus_terminal_map = folium.Map(location=[37.5652, 126.982],
                zoom_start = 11)

folium.Choropleth(geo_data = geo_str,
               data = covid_info_seoul['sum'],
               columns = [covid_info_seoul.index, covid_info_seoul['sum']],
               fill_color='PuRd',
               key_on='feature.id').add_to(bus_terminal_map)

for n in bus_terminal_address.index : 
    folium.Marker([bus_terminal_address['Latitude'][n], bus_terminal_address['Longitude'][n]],
                 popup = bus_terminal_address['Name'][n],
                 icon = folium.Icon(color = 'red')).add_to(bus_terminal_map)

bus_terminal_map
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105320652-c7b63400-5c09-11eb-8755-84de22fcdae3.png)


위 결과를 통해 서울시 구별 확진자 수와 구별 시외버스터미널 수 역시 낮은 연관성을 가진 것을 확인하였습니다.

이로 인해 결론적으로, 서울시 구별 확진자 수와 서울시 대중교통 인프라 및 이용량은 직접적인 상관관계가 없다는 결과가 도출되었습니다. 또한 인터넷으로 뉴스를 확인해본 결과, 서울시 대중교통 내에서 감염이 이루어진 사례는 없다는 사실도 확인하였습니다. 따라서 COVID19와 대중교통 사이의 직접적인 상관관계를 분석하는 것은 불가능하다고 판단하였습니다. 다만, 그럼에도 불구하고 COVID19가 서울시 대중교통 이용량에 영향을 미쳤을 가능성을 염두에 두고 해당 사항을 분석해보았습니다.

## 2. COVID19가 서울시 대중교통 이용량에 미친 영향 분석

### 2019/2020년 1~6월 유동인구수 비교

코로나 발생 이후 대중교통 이용량이 감소했는지 알아보기 위해

첫째, 전년도와의 유동인구를 분석하여 절대적인 인구 수치를 확인하였습니다.
둘째, 전년도와의 대중교통 이용량을 월별로 비교해보았습니다.


<pre>
<code>
# 유동인구 데이터 전처리
# 가지고 있는 유동인구 자료 확인
# kt : 2019년 1 ~ 3월 , 2020년 1 ~ 3월 유동인구(전국)
# skt : 2019년 3 ~ 12월 , 2020년 1 ~ 6월 유동인구(서울)
# 통신사별로 점유율이나 집계 방식에 차이가 있을테니 같은 기간, 같은 통신사 자료로 비교
# 2019년 1 ~ 3월과 2020년 1 ~ 3월 비교는 KT
# 2019년 4 ~ 6월과 2020년 4 ~ 6월 비교는 SKT
</code>
</pre>

<pre>
<code>
# KT 1 ~ 3월 비교
#서울특별시 2019년 1월 유동인구 구하기(kt)
# KT 유동인구 자료 행정동 코드 확인 
# 파일 불러오기
adstrd = pd.read_csv('../data/adstrd_master.csv',encoding = 'utf-8')
# adstrd_code가 11740700이하이면 서울 특별시
adstrd.loc[adstrd['adstrd_code'] <= 11740700, :]
# 데이터 불러오기
pop_19_kt = pd.read_csv('../data/fpopl_2019.csv')
# 필요한 열만 추출
pop_19_kt = pop_19_kt[['base_ymd','adstrd_code','popltn_cascnt']]
# 열 이름 변경 
pop_19_kt.columns = ['Date','Dong_code','2019_floating_population']
# 전국 유동인구에서 서울특별시로 특정하기
seoul_pop_19_kt = pop_19_kt.loc[pop_19_kt['Dong_code'] <= 11740700, :]
# 월별로 보기 위해 연월 열 추가
seoul_pop_19_kt['Date'] = seoul_pop_19_kt['Date'].astype(str)
seoul_pop_19_kt['Month'] = [month[4:6] for month in seoul_pop_19_kt['Date']]
# 월 별 합 구하기
seoul_pop_19_kt = seoul_pop_19_kt.groupby('Month')[['2019_floating_population']].sum()
# 20년 자료도 동일하게 처리
pop_20_kt = pd.read_csv('../data/fpopl_2020.csv')
pop_20_kt = pop_20_kt[['base_ymd','adstrd_code','popltn_cascnt']]
pop_20_kt.columns = ['Date','Dong_code','2020_floating_population']
seoul_pop_20_kt = pop_20_kt.loc[pop_20_kt['Dong_code'] <= 11740700, :]
seoul_pop_20_kt['Date'] = seoul_pop_20_kt['Date'].astype(str)
seoul_pop_20_kt['Month'] = [month[4:6] for month in seoul_pop_20_kt['Date']]
seoul_pop_20_kt = seoul_pop_20_kt.groupby('Month')[['2020_floating_population']].sum()
</code>
</pre>

<pre>
<code>
# SKT 4 ~ 6월 비교
#서울특별시 2019년 4월 유동인구 수 구하기 (skt)
#데이터 불러오기
pop_1904_skt = pd.read_csv('../data/FLT_SEOUL_04MONTH.csv',encoding = 'utf-8')
#서울특별시 2019년 4월 유동인구 수 
pop_1904_skt  = pop_1904_skt [['일자','유동인구수']]
pop_1904_skt.columns = ['Date','2019_floating_population']
pop_1904_skt['Month'] = ['04' for i in pop_1904_skt['Date']]
pop_1904_skt = pop_1904_skt.groupby('Month')[['2019_floating_population']].sum()
#같은 방식으로 나머지 연월 처리
pop_1905_skt = pd.read_csv('../data/FLT_SEOUL_05MONTH.csv',encoding = 'utf-8')
pop_1905_skt  = pop_1905_skt [['일자','유동인구수']]
pop_1905_skt.columns = ['Date','2019_floating_population']
pop_1905_skt['Month'] = ['05' for i in pop_1905_skt['Date']]
pop_1905_skt = pop_1905_skt.groupby('Month')[['2019_floating_population']].sum()
pop_1906_skt = pd.read_csv('../data/FLT_SEOUL_06MONTH.csv',encoding = 'utf-8')
pop_1906_skt  = pop_1906_skt [['일자','유동인구수']]
pop_1906_skt.columns = ['Date','2019_floating_population']
pop_1906_skt['Month'] = ['06' for i in pop_1906_skt['Date']]
pop_1906_skt = pop_1906_skt.groupby('Month')[['2019_floating_population']].sum()
pop_2004_skt = pd.read_csv('../data/Floating_Population_2004.csv',encoding = 'utf-8')
pop_2004_skt  = pop_2004_skt [['일자','유동인구수']]
pop_2004_skt.columns = ['Date','2020_floating_population']
pop_2004_skt['Month'] = ['04' for i in pop_2004_skt['Date']]
pop_2004_skt = pop_2004_skt.groupby('Month')[['2020_floating_population']].sum()
pop_2005_skt = pd.read_csv('../data/Floating_Population_2005.csv',encoding = 'utf-8')
pop_2005_skt  = pop_2005_skt [['일자','유동인구수']]
pop_2005_skt.columns = ['Date','2020_floating_population']
pop_2005_skt['Month'] = ['05' for i in pop_2005_skt['Date']]
pop_2005_skt = pop_2005_skt.groupby('Month')[['2020_floating_population']].sum()
pop_2006_skt = pd.read_csv('../data/Floating_Population_2006.csv',encoding = 'utf-8')
pop_2006_skt  = pop_2006_skt [['일자','유동인구수']]
pop_2006_skt.columns = ['Date','2020_floating_population']
pop_2006_skt['Month'] = ['06' for i in pop_2006_skt['Date']]
pop_2006_skt = pop_2006_skt.groupby('Month')[['2020_floating_population']].sum()
#하나의 데이터 프레임으로 합치기
seoul_pop_skt_19 = pd.concat([pop_1904_skt,pop_1905_skt,pop_1906_skt])
seoul_pop_skt_20 = pd.concat([pop_2004_skt,pop_2005_skt,pop_2006_skt])
</code>
</pre>

### > 2019/2020 1~3월 유동인구수 비교(KT)

<pre>
<code>
#서울시 1~3월 월별 유동인구수 비교 그래프 그리기 
plt.figure(figsize=(10,5))
plt.grid()
plt.plot(seoul_pop_19_kt['2019_floating_population'], label = '2019', linestyle='dashdot',marker='o')
plt.plot(seoul_pop_20_kt['2020_floating_population'], label = '2020', linestyle='dashdot',marker='o')
plt.legend(loc=1)
plt.xlabel('Month')
plt.ylabel('floating_population')
plt.title('2019/2020 Floating Population in Seoul from January to March(KT)')
plt.grid()
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105320832-04822b00-5c0a-11eb-8163-7a5fef4fc9f6.png)

### > 2019/2020 4~6월 유동인구수 비교(SKT)

<pre>
<code>
#서울시 4~6월 월별 유동인구수 비교 그래프 그리기 
plt.figure(figsize=(10,5))
plt.grid()
plt.plot(seoul_pop_skt_19['2019_floating_population'], label = '2019', linestyle='dashdot',marker='o')
plt.plot(seoul_pop_skt_20['2020_floating_population'], label = '2020', linestyle='dashdot',marker='o')
plt.legend(loc=1)
plt.xlabel('Month')
plt.ylabel('floating_population')
plt.title('2019/2020 Floating Population in Seoul from April to Jun(SKT)')
plt.grid()
plt.show()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105320965-2c718e80-5c0a-11eb-912c-056f9e80c1a4.png)

분석 결과, 2020년 서울특별시의 유동 인구수는 전년도보다 많이 감소하지 않았음을 알 수 있습니다. 오히려 1월, 2월, 6월은 2019년도보다 높은 유동 인구수를 기록했습니다.

### 2019/2020년 1~6월 대중교통 이용인구수 비교


<pre>
<code>
#앞의 두 그래프를 2019/2020 서울시 대중교통 이용인원수 그래프와 비교
#앞에서 정리한 데이터로 전처리
#행에 구별, 열에 월별로 정렬 예정
#월별로 구분하기 위해 '연월' 열 추가
gu_st_seoul_m['Operation_Date'] = gu_st_seoul_m['Operation_Date'].astype(str)
gu_st_seoul_m['YYYYMM'] = [month[0:6] for month in gu_st_seoul_m['Operation_Date']]
#필요없는 열 제외
gu_st_seoul_m = gu_st_seoul_m[['SiGunGu_Code','Number_of_users','YYYYMM']]
#월별, 구별 이용량 확인
gu_st_seoul_pivot = gu_st_seoul_m.pivot_table(index='SiGunGu_Code', columns='YYYYMM', aggfunc=sum)
gu_st_seoul_pivot.index = area_seoul['SiGunGu_Name'].unique()
#대중교통이용량이 그냥 서울특별시로만 되어있는 행이 있어서 그 행은 서울특별시 전체의 합으로 바꿈
gu_st_seoul_pivot.loc['서울특별시',:] = gu_st_seoul_pivot.sum()
#서울특별시 총 이용량 테이블
seoul_trans = gu_st_seoul_pivot.loc[gu_st_seoul_pivot.index=='서울특별시',:]
#연도별로 분리하고 unstack한 걸 데이터프레임으로 저장
seoul_trans.columns = ['201901','201902','201903','201904','201905','202001','202002','202003','202004','202005']
seoul_trans_19 = seoul_trans[['201901','201902','201903','201904','201905']]
seoul_trans_20 = seoul_trans[['202001','202002','202003','202004','202005']]
seoul_trans_19 = pd.DataFrame(seoul_trans_19.unstack())
seoul_trans_19.columns = ['2019_floating_population']
seoul_trans_19.index = ['01','02','03','04','05']
seoul_trans_19.index.name = 'Month'
seoul_trans_20 = pd.DataFrame(seoul_trans_20.unstack())
seoul_trans_20.columns = ['2020_floating_population']
seoul_trans_20.index = ['01','02','03','04','05']
seoul_trans_20.index.name = 'Month'
gu_st_seoul_pivot.head()
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105321073-575be280-5c0a-11eb-94d5-9c7d2d515c93.png)



<pre>
<code>
#대중교통 이용량 추이(한 달 단위) 그래프 그리기
plt.figure(figsize=(15,8))
plt.grid()
plt.plot(seoul_trans_19['2019_floating_population'], label = '2019', linestyle='dashdot',marker='o')
plt.plot(seoul_trans_20['2020_floating_population'], label = '2020', linestyle='dashdot',marker='o')
plt.legend(loc=1)
plt.xlabel('Month')
plt.ylabel('Number_of_users')
plt.title('2019/2020 Number of people using transportation in Seoul')
plt.grid()
plt.show()
</code>
</pre>


![](https://user-images.githubusercontent.com/38639197/105321175-7b1f2880-5c0a-11eb-8275-7d51a015bc5b.png)

위 그래프를 보면, 유동 인구수와는 다르게 대중교통 이용 인원수는 확연한 감소 폭을 보입니다. 대중교통 이용량과 코로나 확진자 수 사이에 직접적인 상관관계는 알 수 없지만, 코로나가 발생한 이후 대중교통 이용량이 감소한 것은 명백한 사실입니다. 그 원인이 무엇인지 분석해보았습니다.

## 3. COVID19가 대중교통 이용량 감소의 원인 파악 및 문제점 도출

### 코로나 집단감염 case 일자에 따른 대중교통 이용량 변화 분석

### > 집단감염 case 내림차순 확인

먼저 코로나 감염이 일어난 case를 내림차순으로 정렬하여 확진자 수가 가장 많이 나온 case를 확인하였습니다.

<pre>
<code>
#코로나 확진자가 다수 발생한 케이스 확인
#데이터 불러오기
##코로나 확진자 데이터 중 Case
case = pd.read_csv('../data/Case.csv',encoding = 'utf-8')
#확진자 수로 내림차순 정렬해서 상위 10개 추출해서 그래프 그리기
case.sort_values(by='confirmed',ascending = False).head(10)
plt.figure(figsize=(20,10))
plt.bar(case.sort_values(by='confirmed',ascending = False).head(10)['infection_case'],case.sort_values(by='confirmed',ascending = False).head(10)['confirmed'])
plt.legend(loc=1)
plt.xlabel('Case')
plt.ylabel('Confirmed')
plt.title('Number of confirmed people by case')
plt.grid()
plt.show()
</code>
</pre>

<pre>
<code>
No handles with labels found to put in legend.
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105321333-a9046d00-5c0a-11eb-8c65-b16c375015fd.png)

contact with patient와 etc, 그리고 overseas inflow를 제외하면 대구의 신천지 교회, 제2 미주병원, 서울의 이태원 클럽 케이스가 가장 확진자 수가 많았음을 알 수 있습니다. 이 중에서 가장 많은 확진자가 나온 신천지 교회 case를 분석해보았습니다. 신천지 교회 관련 확진자가 처음으로 나온 날짜를 확인하고 그 날짜 전후로 대중교통 이용량이 어떻게 변화하는지 파악했습니다.

### > 신천지 교회 집단감염 전후 대중교통 이용량 변화 분석

<pre>
<code>
#신천지 교회 관련 첫 확진자 날짜 파악
#위에서 불러온 patientinfo 데이터 활용
covid.loc[covid['infection_case']=='Shincheonji Church',:].sort_values(by='confirmed_date').head(1)['confirmed_date']
</code>
</pre>

#신천지 교회 관련 첫 확진자 날짜 파악
#위에서 불러온 patientinfo 데이터 활용
covid.loc[covid['infection_case']=='Shincheonji Church',:].sort_values(by='confirmed_date').head(1)['confirmed_date']

<pre>
<code>
#대구 신천지 관련 첫 확진자가 나온 2월 서울시 대중교통이용량 확인
#위에서 쓴 교통카드 데이터 활용
gu_st_seoul_d
#필요없는열 삭제
gu_st_seoul_d  = gu_st_seoul_d[['Operation_Date','Number_of_users']]
#같은 선상에서 비교하기 위해 월일 열 추가
gu_st_seoul_d['Operation_Date'] = gu_st_seoul_d['Operation_Date'].astype(str)
gu_st_seoul_d['MMDD'] = [month[4:] for month in gu_st_seoul_d['Operation_Date']]
# 월일를 인덱스로 
gu_st_seoul_d = gu_st_seoul_d.set_index('MMDD')
#2020년 분리
gu_st_seoul_d['Year'] = [month[0:4] for month in gu_st_seoul_d['Operation_Date']]
gu_st_seoul_d_20 = gu_st_seoul_d.loc[gu_st_seoul_d['Year'] == '2020',:]
#일별합산으로 그룹짓기
gu_st_seoul_20 = gu_st_seoul_d_20.pivot_table('Number_of_users','MMDD', aggfunc=sum)
#월별로 보기 위해 월열 추가
gu_st_seoul_20['Month'] = [month[:2] for month in gu_st_seoul_20.index]
</code>
</pre>

<pre>
<code>
#2020년 2월 대중교통 이용량 그래프 그리기
#그래프 그리기
plt.figure(figsize=(20,10))
plt.plot(gu_st_seoul_20.loc[gu_st_seoul_20['Month']=='02',:]['Number_of_users'], label = '2020년')
plt.grid()
plt.legend(loc=1)
plt.xlabel('MMDD')
plt.ylabel('Number_of_users')
plt.title('2019/2020 Number of people using transportation in Seoul(February)')
plt.grid()
plt.show()
# gu_st_seoul_20 = gu_st_seoul_20.index.astype(int)
# plt.axvspan(218, 228, facecolor='gray')
</code>
</pre>

![](https://user-images.githubusercontent.com/38639197/105321473-d7824800-5c0a-11eb-8d3f-baebe277a0f3.png)

실제로 신천지 교회 관련 첫 번째 확진자가 나온 2월 18일 이후로 서울시 대중교통 이용량은 급격한 감소 폭을 보입니다. 같은 도시의 이슈가 아님에도 불구하고, 코로나에 대한 공포가 대중교통 이용량 감소로 이어진다는 사실을 추론할 수 있습니다. 다른 집단 감염 사례에서도 같은 모습이 보이는지 알아보기 위하여 이태원 클럽 관련 첫 번째 확진자가 나온 날짜 전후의 용산구 대중교통 이용량을 비교해보았습니다.

### > 이태원 클럽 집단감염 전후 대중교통 이용량 변화 분석


<pre>
<code>
# 이태원 클럽 관련 첫 확진자 날짜 파악
# 위에서 불러온 patientinfo 데이터 활용
covid.loc[covid['infection_case']=='Itaewon Clubs',:].sort_values(by='confirmed_date').head(1)['confirmed_date']
</code>
</pre>

2894    2020-05-06
Name: confirmed_date, dtype: object
<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>

<pre>
<code>

</code>
</pre>