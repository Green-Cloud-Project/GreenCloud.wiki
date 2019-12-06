# Base URL
* http://greencloud.iptime.org:1218/
> BASE URL 뒤에 원하는 리소스를 붙혀 사용합니다.

# Postman에서 실행 가능한 api 링크 
* https://documenter.getpostman.com/view/1188599/SVfMSqJu?version=latest#2dee1797-6e9a-42c2-a283-febe8677487d

# 대여소 API
<div class="highlight"><pre class="codehilite"><code>GET /findRentalOffice -&gt; 대여소 목록을 반환합니다.</div>

* Request Header 구조
<div class="highlight"><pre class="codehilite"><code>GET /products
Content-Type: application/json
</code></pre></div>

* Response Body 예시
<div class="highlight"><pre class="codehilite"><code>
[
  {
    "office_id": "1",
    "office_name": "글래스타워",
    "office_location": "강남역 11번 출구 ",
    "lat": "37.4990611",
    "lon": "127.027777",
    "umbrella_count": "10"
  },
  {
    "office_id": "2",
    "office_name": "더바인",
    "office_location": "서초역 4번 출구",
    "lat": "37.4910180",
    "lon": "127.006799",
    "umbrella_count": "11"
  }
]
</code></pre></div>

* Response Body 설명 

<table class="table">
        <thead><tr>
<th>Column</th>
<th>Type</th>
<th>Description</th>
</tr>
</thead>
        <tbody><tr>
<td>office_id</td>
<td>Integer</td>
<td>대여소 코드</td>
</tr>
<tr>
<td>office_name</td>
<td>String</td>
<td>대여소 이름</td>
</tr>
<tr>
<td>office_location</td>
<td>String</td>
<td>대여소 위치</td>
</tr>
<tr>
<td>lat</td>
<td>String</td>
<td>대여소 위치 위도</td>
</tr>
<tr>
<td>lon</td>
<td>String</td>
<td>대여소 위치 경도</td>
</tr>
<tr>
<td>umbrella_count</td>
<td>Integer</td>
<td>대여 가능한 우산 갯수</td>
</tr>
</tbody>
</table>

# 즐겨찾기 API
<div class="highlight"><pre class="codehilite"><code>GET /listFavority -&gt; 즐겨찾기 목록을 반환합니다.</div>

* Request Header 구조
<div class="highlight"><pre class="codehilite"><code>GET /listFavority
Content-Type: application/json
token: "User token"
</code></pre></div>

* Response Body 예시
<div class="highlight"><pre class="codehilite"><code>
{
    "result": 0,
    "errorCode": 0,
    "errorMessage": null,
    "model": [
        {
            "office_id": "2",
            "office_name": "더바인",
            "office_location": "서초역 4번 출구",
            "lat": "37.4910180",
            "lon": "127.006799",
            "umbrella_count": "11"
        },
        {
            "office_id": "3",
            "office_name": "BGF빌딩",
            "office_location": "선릉역 10번 출구",
            "lat": "37.5052801",
            "lon": "127.049777",
            "umbrella_count": "10"
        }
    ]
}
</code></pre></div>

# 즐겨찾기 추가/삭제 API
<div class="highlight"><pre class="codehilite"><code>POST /addFavority -&gt; 즐겨찾기 추가합니다.</div>
<div class="highlight"><pre class="codehilite"><code>POST /deleteFavority -&gt; 즐겨찾기 삭제합니다.</div>

* Request Header 구조
<div class="highlight"><pre class="codehilite"><code>
Content-Type: application/json
token: "User token"
</code></pre></div>

* Request Body(formdata) 구조
<div class="highlight"><pre class="codehilite"><code>
office_id: "value"
</code></pre></div>

* Response Body 예시
<div class="highlight"><pre class="codehilite"><code>
  성공의 경우
{
    "result": 0,
    "errorCode": 0,
    "errorMessage": null,
    "model": null
}

   실패의 경우
{
    "result": -1,
    "errorCode": 0,
    "errorMessage": "즐겨찾기 추가/삭제 실패: java.lang.NullPointerException",
    "model": null
}
</code></pre></div>

# Social 계정 회원가입 API
<div class="highlight"><pre class="codehilite"><code>POST /join -&gt; 회원가입을 요청합니다.</div>

* Request Header 구조
<div class="highlight"><pre class="codehilite"><code>
Content-Type: application/json
</code></pre></div>

* Request Body(formdata) 구조
<div class="highlight"><pre class="codehilite"><code>
platform: (FB,KAKAO,NAVER,GOOGLE) 중 하나 
token: "access token"
</code></pre></div>
