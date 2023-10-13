1. Get a shapefile for any area in Korea

(1) 국가공간정보포털에서 부산의 행정구역시군구_경계에 대한 shp 파일(LARD_ADM_SECT_SGG_26) 다운로드
![image](https://github.com/go2002hy/hello/assets/143974764/ee1626fc-f183-4c3d-8fc2-c2384c376ad0)

(2) QGIS에 shp 파일(LARD_ADM_SECT_SGG_26)과 OpenStreetMap 불러옴
![image](https://github.com/go2002hy/hello/assets/143974764/92363ec9-cd03-44de-90b2-f58428e84b54)

◦ 행정구역시군구_경계_부산.shp의 좌표계(CRS)는 EPSG:5179 - KGD2002 / Unified CS로 설정
![image](https://github.com/go2002hy/hello/assets/143974764/7e902de9-d2f7-470f-b2e1-6939aad2c530)

◦ 행정구역시군구_경계_부산.shp의 투명도를 조정하여 이미지가 제대로 변환되었는지 지형지물을 통해 확인 가능
![image](https://github.com/go2002hy/hello/assets/143974764/c2b197c1-0cfd-4d06-8d5a-ac34840e3577)

(3) 레이어 패널의 행정구역시군구_경계_부산 레이어를 우클릭하고 속성테이블 열기 선택(단축키 F6)
![image](https://github.com/go2002hy/hello/assets/143974764/a35d119f-3ae4-42c9-9fa2-c27fe6444973)

◦ 속성테이블의 속성폰트가 깨진 경우 레이어에서 우클릭하여 속성창을 열고 소스의 데이터 소스 인코딩을 EUC-KR로 변경
![image](https://github.com/go2002hy/hello/assets/143974764/887f4415-4b31-4cf8-bf49-69c657293d90)

◦ 행정구역시군구_경계_부산 레이어는 5개의 필드(ADM_SECT_C, SGG_NM, SGG_OID, COL_ADM_SE, GID)와 16개의 객체 정보가 있음
![image](https://github.com/go2002hy/hello/assets/143974764/e9880d7b-1188-4da6-8d79-f934047d71ff)

2. Get a spreadsheet (csv or xls) for the area

(1) 부산 공공데이터포털에서 부산시 도시공원 내 놀이시설 현황에 대한 xls 파일(부산광역시_도시공원 내 놀이시설 현황)을 다운로드
![image](https://github.com/go2002hy/hello/assets/143974764/ca9a8023-cbb1-4fa8-a9ea-4d6f1dd6d4f6)

(2) QGIS에 부산광역시_도시공원 내 놀이시설 현황 테이블을 Spreadsheet Layer 플러그인을 이용하여 불러옴
![image](https://github.com/go2002hy/hello/assets/143974764/978fd13e-ccf3-4daa-8ea7-da814ac66cf5)

◦ 부산광역시_도시공원 내 놀이시설 현황 테이블에는 10개의 필드(구군명, 시설명, 지번주소, 위도, 경도 등)와 389개의 객체 정보가 있음
![image](https://github.com/go2002hy/hello/assets/143974764/88835a42-726e-4cdf-9f50-e8bb923cbfa5)

(3) 각 필드를 확인한 결과 정구역시군구_경계_부산 테이블의 SGG_NM과 부산광역시_도시공원 내 놀이시설 현황 테이블의 구군명이 공통된 필드임을 알 수 있음
![image](https://github.com/go2002hy/hello/assets/143974764/8cccd839-3677-48b8-b508-1508af812fcd)

(4) Join 기능을 이용하여 두 테이블을 연결하기 위하여 우선 해당 레이어를 우클릭하고 레이어 속성창을 열고 조인 선택

◦ + 버튼을 클릭하여 벡터 조인 편집 패널을 열고 조인 레이어, 조인 필드, 대상 필드를 선택
![image](https://github.com/go2002hy/hello/assets/143974764/c3e78d91-db3b-481b-8d40-389e04399eca)
- 조인 필드와 대상 필드는 조인할 primary key를 가지고 있는 필드인 구군명과 SGG_NM을 선택

(5) 행정구역시군구_경계_부산 레이어의 속성 테이블을 열어 부산광역시_도시공원 내 놀이시설 현황 필드가 추가됐는지 확인
![image](https://github.com/go2002hy/hello/assets/143974764/2afc0607-308d-4f01-a985-bae7520cba72)

3. Perform georeferencing

(1) 메뉴 > 레이어 > 지오레퍼런서(지리참조자)를 실행하고 패널이 나타나면 래스터 열기를 선택
![image](https://github.com/go2002hy/hello/assets/143974764/1b61439c-5072-475a-a1a2-7207aef166bb)

◦ Utoimage Com에서 부산 관광지도(좌표가 없는 이미지) 불러옴
![image](https://github.com/go2002hy/hello/assets/143974764/513e578f-a5d9-4384-ad9b-846cebc3a998)

(2) 지도에 좌표를 입력하기 위해 포인트 추가하기를 선택하고 도곽 모서리에 대한 지상 기준점(GCP)을 지정
![image](https://github.com/go2002hy/hello/assets/143974764/6d02422e-b1fa-4d84-8813-e989dbee27ca)

◦ GCP에 대응되는 지점을 QGIS 캔버스에서 선택하고 확인을 누르는 과정을 19회 수행
![image](https://github.com/go2002hy/hello/assets/143974764/a4817b6b-15dc-4395-80b1-45db17eca0d4)

(3) 변환설정의 각 파라미터 값을 변환유형은 선형, 리샘플링 방법은 최근린 이웃(Nearest Neighbour)으로 설정
![image](https://github.com/go2002hy/hello/assets/143974764/392f57b3-d29f-4482-bd96-efa9a3263b2d)

(4) 잔여(픽셀) 값이 큰 GCP에 대한 체크박스를 해제하여 평균오차가 작게 나타나도록 조정
![image](https://github.com/go2002hy/hello/assets/143974764/a8821f61-e652-4108-84dc-759719764ad5)

(5) 지오레퍼런싱을 실행하면 지도 경계에 맞춰 이미지가 변환된 것을 확인 가능
![image](https://github.com/go2002hy/hello/assets/143974764/f0e568bd-7ce3-44c2-8687-8d97f2beb99c)
