<html>
<body>
<!--StartFragment--><h1 data-start="107" data-end="129">주문(Order) 도메인 기능 명세서</h1>
<h2 data-start="131" data-end="159">1. 주문 생성 (Order Creation)</h2>
<h3 data-start="161" data-end="177">1.1 일반 주문 생성</h3>
<p data-start="179" data-end="209"><strong data-start="179" data-end="185">기능</strong><br data-start="185" data-end="188">
상품을 직접 선택하여 주문을 생성한다.</p>
<p data-start="211" data-end="219"><strong data-start="211" data-end="219">요구사항</strong></p>
<ul data-start="221" data-end="422">
<li data-start="221" data-end="256">
<p data-start="223" data-end="256">사용자는 상품 ID와 수량을 선택하여 주문을 생성할 수 있다</p>
</li>
<li data-start="257" data-end="296">
<p data-start="259" data-end="296">주문 생성 시 고유한 주문 키(<code data-start="276" data-end="286">orderKey</code>)가 자동 생성된다</p>
</li>
<li data-start="297" data-end="327">
<p data-start="299" data-end="327">주문 생성 시 상품의 재고가 충분한지 검증해야 한다</p>
</li>
<li data-start="328" data-end="374">
<p data-start="330" data-end="374">주문 생성 시 상품 정보(이름, 가격, 썸네일 등)를 <strong data-start="360" data-end="367">스냅샷</strong>으로 저장한다</p>
</li>
<li data-start="375" data-end="398">
<p data-start="377" data-end="398">주문 생성 시 총 금액이 자동 계산된다</p>
</li>
<li data-start="399" data-end="422">
<p data-start="401" data-end="422">주문 초기 상태는 <code data-start="411" data-end="420">CREATED</code>이다</p>
</li>
</ul>
<hr data-start="424" data-end="427">
<h3 data-start="429" data-end="449">1.2 장바구니에서 주문 생성</h3>
<p data-start="451" data-end="484"><strong data-start="451" data-end="457">기능</strong><br data-start="457" data-end="460">
장바구니의 선택된 항목으로 주문을 생성한다.</p>
<p data-start="486" data-end="494"><strong data-start="486" data-end="494">요구사항</strong></p>
<ul data-start="496" data-end="651">
<li data-start="496" data-end="534">
<p data-start="498" data-end="534">사용자는 장바구니의 특정 항목들을 선택하여 주문을 생성할 수 있다</p>
</li>
<li data-start="535" data-end="563">
<p data-start="537" data-end="563">장바구니 항목 ID 목록을 받아 주문을 생성한다</p>
</li>
<li data-start="564" data-end="602">
<p data-start="566" data-end="602">선택된 장바구니 항목의 상품 정보를 기반으로 주문 항목을 생성한다</p>
</li>
<li data-start="603" data-end="651">
<p data-start="605" data-end="634">주문 생성 시 <strong data-start="613" data-end="634">장바구니 항목은 삭제되지 않는다</strong></p>
<ul data-start="637" data-end="651">
<li data-start="637" data-end="651">
<p data-start="639" data-end="651">(결제 완료 후 처리)</p>
</li>
</ul>
</li>
</ul>
<hr data-start="653" data-end="656">
<h2 data-start="658" data-end="687">2. 주문 조회 (Order Retrieval)</h2>
<h3 data-start="689" data-end="705">2.1 주문 목록 조회</h3>
<p data-start="707" data-end="736"><strong data-start="707" data-end="713">기능</strong><br data-start="713" data-end="716">
사용자의 전체 주문 목록을 조회한다.</p>
<p data-start="738" data-end="746"><strong data-start="738" data-end="746">요구사항</strong></p>
<ul data-start="748" data-end="882">
<li data-start="748" data-end="774">
<p data-start="750" data-end="774">사용자는 자신의 주문 목록을 조회할 수 있다</p>
</li>
<li data-start="775" data-end="803">
<p data-start="777" data-end="803">결제 완료된 주문(<code data-start="787" data-end="793">PAID</code> 상태)만 조회된다</p>
</li>
<li data-start="804" data-end="830">
<p data-start="806" data-end="830">최신 주문이 먼저 표시된다 (내림차순 정렬)</p>
</li>
<li data-start="831" data-end="882">
<p data-start="833" data-end="844">주문 기본 정보 반환</p>
<ul data-start="847" data-end="882">
<li data-start="847" data-end="853">
<p data-start="849" data-end="853">주문 키</p>
</li>
<li data-start="856" data-end="863">
<p data-start="858" data-end="863">주문 이름</p>
</li>
<li data-start="866" data-end="872">
<p data-start="868" data-end="872">총 금액</p>
</li>
<li data-start="875" data-end="882">
<p data-start="877" data-end="882">주문 상태</p>
</li>
</ul>
</li>
</ul>
<hr data-start="884" data-end="887">
<h3 data-start="889" data-end="905">2.2 주문 상세 조회</h3>
<p data-start="907" data-end="935"><strong data-start="907" data-end="913">기능</strong><br data-start="913" data-end="916">
특정 주문의 상세 정보를 조회한다.</p>
<p data-start="937" data-end="945"><strong data-start="937" data-end="945">요구사항</strong></p>
<ul data-start="947" data-end="1071">
<li data-start="947" data-end="978">
<p data-start="949" data-end="978">사용자는 주문 키로 주문 상세 정보를 조회할 수 있다</p>
</li>
<li data-start="979" data-end="1024">
<p data-start="981" data-end="995">주문 항목 목록이 포함된다</p>
<ul data-start="998" data-end="1024">
<li data-start="998" data-end="1003">
<p data-start="1000" data-end="1003">상품명</p>
</li>
<li data-start="1006" data-end="1010">
<p data-start="1008" data-end="1010">수량</p>
</li>
<li data-start="1013" data-end="1017">
<p data-start="1015" data-end="1017">단가</p>
</li>
<li data-start="1020" data-end="1024">
<p data-start="1022" data-end="1024">총액</p>
</li>
</ul>
</li>
<li data-start="1025" data-end="1050">
<p data-start="1027" data-end="1050">본인의 주문만 조회 가능하다 (권한 검증)</p>
</li>
<li data-start="1051" data-end="1071">
<p data-start="1053" data-end="1071">결제 완료된 주문만 조회 가능하다</p>
</li>
</ul>
<hr data-start="1073" data-end="1076">
<h3 data-start="1078" data-end="1108">2.3 결제 준비 정보 조회 (Checkout)</h3>
<p data-start="1110" data-end="1140"><strong data-start="1110" data-end="1116">기능</strong><br data-start="1116" data-end="1119">
주문 결제 전 필요한 정보를 조회한다.</p>
<p data-start="1142" data-end="1150"><strong data-start="1142" data-end="1150">요구사항</strong></p>
<ul data-start="1152" data-end="1285">
<li data-start="1152" data-end="1183">
<p data-start="1154" data-end="1183">사용자는 주문 키로 결제 준비 정보를 조회할 수 있다</p>
</li>
<li data-start="1184" data-end="1209">
<p data-start="1186" data-end="1209">주문 정보(항목, 총액)를 조회할 수 있다</p>
</li>
<li data-start="1210" data-end="1234">
<p data-start="1212" data-end="1234">사용 가능한 쿠폰 목록을 조회할 수 있다</p>
</li>
<li data-start="1235" data-end="1257">
<p data-start="1237" data-end="1257">사용 가능한 포인트를 조회할 수 있다</p>
</li>
<li data-start="1258" data-end="1285">
<p data-start="1260" data-end="1285"><code data-start="1260" data-end="1269">CREATED</code> 상태의 주문만 조회 가능하다</p>
</li>
</ul>
<hr data-start="1287" data-end="1290">
<h2 data-start="1292" data-end="1331">3. 주문 상태 관리 (Order State Management)</h2>
<h3 data-start="1333" data-end="1349">3.1 주문 상태 전이</h3>
<p data-start="1351" data-end="1362"><strong data-start="1351" data-end="1362">주문 생명주기</strong></p>
<pre class="overflow-visible! px-0!" data-start="1364" data-end="1397"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CREATED → PAID → </span><span><span class="hljs-built_in">CANCELED</span></span><span>
</span></span></code></div></div></pre>
<p data-start="1399" data-end="1408"><strong data-start="1399" data-end="1408">상태 설명</strong></p>
<ul data-start="1410" data-end="1474">
<li data-start="1410" data-end="1438">
<p data-start="1412" data-end="1438"><code data-start="1412" data-end="1421">CREATED</code>: 주문 생성 완료, 결제 대기</p>
</li>
<li data-start="1439" data-end="1454">
<p data-start="1441" data-end="1454"><code data-start="1441" data-end="1447">PAID</code>: 결제 완료</p>
</li>
<li data-start="1455" data-end="1474">
<p data-start="1457" data-end="1474"><code data-start="1457" data-end="1467">CANCELED</code>: 주문 취소</p>
</li>
</ul>
<p data-start="1476" data-end="1487"><strong data-start="1476" data-end="1487">비즈니스 규칙</strong></p>
<ul data-start="1489" data-end="1550">
<li data-start="1489" data-end="1512">
<p data-start="1491" data-end="1512"><code data-start="1491" data-end="1500">CREATED</code> 상태에서만 결제 가능</p>
</li>
<li data-start="1513" data-end="1533">
<p data-start="1515" data-end="1533"><code data-start="1515" data-end="1521">PAID</code> 상태에서만 취소 가능</p>
</li>
<li data-start="1534" data-end="1550">
<p data-start="1536" data-end="1550">취소된 주문은 복구 불가능</p>
</li>
</ul>
<hr data-start="1552" data-end="1555">
<h3 data-start="1557" data-end="1573">3.2 주문 생성 규칙</h3>
<p data-start="1575" data-end="1583"><strong data-start="1575" data-end="1583">요구사항</strong></p>
<ul data-start="1585" data-end="1703">
<li data-start="1585" data-end="1606">
<p data-start="1587" data-end="1606">주문 생성 시 상품 존재 여부 검증</p>
</li>
<li data-start="1607" data-end="1631">
<p data-start="1609" data-end="1631">주문 항목이 비어 있으면 주문 생성 불가</p>
</li>
<li data-start="1632" data-end="1662">
<p data-start="1634" data-end="1662">주문한 상품 정보와 실제 상품 정보 일치 여부 검증</p>
</li>
<li data-start="1663" data-end="1703">
<p data-start="1665" data-end="1681">주문 이름 자동 생성 규칙</p>
<ul data-start="1684" data-end="1703">
<li data-start="1684" data-end="1703">
<p data-start="1686" data-end="1703"><code data-start="1686" data-end="1703">"첫 번째 상품명 외 N개"</code></p>
</li>
</ul>
</li>
</ul>
<hr data-start="1705" data-end="1708">
<h2 data-start="1710" data-end="1738">4. 주문 항목 관리 (Order Items)</h2>
<h3 data-start="1740" data-end="1756">4.1 주문 항목 저장</h3>
<p data-start="1758" data-end="1766"><strong data-start="1758" data-end="1766">요구사항</strong></p>
<ul data-start="1768" data-end="1907">
<li data-start="1768" data-end="1796">
<p data-start="1770" data-end="1796">주문 생성 시 각 상품의 정보를 스냅샷으로 저장</p>
</li>
<li data-start="1797" data-end="1865">
<p data-start="1799" data-end="1804">저장 정보</p>
<ul data-start="1807" data-end="1865">
<li data-start="1807" data-end="1814">
<p data-start="1809" data-end="1814">상품 ID</p>
</li>
<li data-start="1817" data-end="1822">
<p data-start="1819" data-end="1822">상품명</p>
</li>
<li data-start="1825" data-end="1834">
<p data-start="1827" data-end="1834">썸네일 URL</p>
</li>
<li data-start="1837" data-end="1844">
<p data-start="1839" data-end="1844">짧은 설명</p>
</li>
<li data-start="1847" data-end="1851">
<p data-start="1849" data-end="1851">수량</p>
</li>
<li data-start="1854" data-end="1858">
<p data-start="1856" data-end="1858">단가</p>
</li>
<li data-start="1861" data-end="1865">
<p data-start="1863" data-end="1865">총액</p>
</li>
</ul>
</li>
<li data-start="1866" data-end="1907">
<p data-start="1868" data-end="1907">주문 생성 이후 상품 정보가 변경되어도 주문 항목은 영향을 받지 않는다</p>
</li>
</ul>
<hr data-start="1909" data-end="1912">
<h3 data-start="1914" data-end="1930">4.2 주문 항목 조회</h3>
<p data-start="1932" data-end="1940"><strong data-start="1932" data-end="1940">요구사항</strong></p>
<ul data-start="1942" data-end="1997">
<li data-start="1942" data-end="1972">
<p data-start="1944" data-end="1972">주문 상세 조회 시 주문 항목 목록이 함께 조회된다</p>
</li>
<li data-start="1973" data-end="1997">
<p data-start="1975" data-end="1997">주문 항목은 주문 ID 기준으로 조회된다</p>
</li>
</ul>
<hr data-start="1999" data-end="2002">
<h2 data-start="2004" data-end="2040">5. 주문 키 생성 (Order Key Generation)</h2>
<h3 data-start="2042" data-end="2057">5.1 주문 키 규칙</h3>
<p data-start="2059" data-end="2067"><strong data-start="2059" data-end="2067">요구사항</strong></p>
<ul data-start="2069" data-end="2155">
<li data-start="2069" data-end="2092">
<p data-start="2071" data-end="2092">주문 키는 UUID 기반으로 자동 생성</p>
</li>
<li data-start="2093" data-end="2117">
<p data-start="2095" data-end="2117">Base64 URL-safe 인코딩 사용</p>
</li>
<li data-start="2118" data-end="2134">
<p data-start="2120" data-end="2134">주문 키는 중복되지 않는다</p>
</li>
<li data-start="2135" data-end="2155">
<p data-start="2137" data-end="2155">주문 키는 고유 인덱스로 관리된다</p>
</li>
</ul>
<hr data-start="2157" data-end="2160">
<h2 data-start="2162" data-end="2179">7. 결제 및 후처리 기능</h2>
<h3 data-start="2181" data-end="2194">7.3 쿠폰 적용</h3>
<p data-start="2196" data-end="2221"><strong data-start="2196" data-end="2202">기능</strong><br data-start="2202" data-end="2205">
주문에 쿠폰 할인을 적용한다.</p>
<p data-start="2223" data-end="2231"><strong data-start="2223" data-end="2231">요구사항</strong></p>
<ul data-start="2233" data-end="2366">
<li data-start="2233" data-end="2261">
<p data-start="2235" data-end="2261">사용자가 보유한 쿠폰 중 사용 가능한 쿠폰 조회</p>
</li>
<li data-start="2262" data-end="2287">
<p data-start="2264" data-end="2287">쿠폰은 상품별 또는 카테고리별로 적용 가능</p>
</li>
<li data-start="2288" data-end="2307">
<p data-start="2290" data-end="2307">만료되지 않은 쿠폰만 사용 가능</p>
</li>
<li data-start="2308" data-end="2332">
<p data-start="2310" data-end="2332">쿠폰 사용 시 상태를 <code data-start="2322" data-end="2328">USED</code>로 변경</p>
</li>
<li data-start="2333" data-end="2366">
<p data-start="2335" data-end="2366">주문 취소 시 쿠폰 상태를 <code data-start="2350" data-end="2362">DOWNLOADED</code>로 복원</p>
</li>
</ul>
<hr data-start="2368" data-end="2371">
<h3 data-start="2373" data-end="2392">7.4 포인트 사용 / 적립</h3>
<p data-start="2394" data-end="2426"><strong data-start="2394" data-end="2400">기능</strong><br data-start="2400" data-end="2403">
주문 시 포인트 사용 및 적립을 처리한다.</p>
<p data-start="2428" data-end="2436"><strong data-start="2428" data-end="2436">요구사항</strong></p>
<ul data-start="2438" data-end="2545">
<li data-start="2438" data-end="2454">
<p data-start="2440" data-end="2454">결제 시 포인트 사용 가능</p>
</li>
<li data-start="2455" data-end="2472">
<p data-start="2457" data-end="2472">보유 포인트 초과 사용 불가</p>
</li>
<li data-start="2473" data-end="2492">
<p data-start="2475" data-end="2492">결제 완료 시 포인트 자동 적립</p>
</li>
<li data-start="2493" data-end="2530">
<p data-start="2495" data-end="2502">주문 취소 시</p>
<ul data-start="2505" data-end="2530">
<li data-start="2505" data-end="2516">
<p data-start="2507" data-end="2516">사용 포인트 복원</p>
</li>
<li data-start="2519" data-end="2530">
<p data-start="2521" data-end="2530">적립 포인트 차감</p>
</li>
</ul>
</li>
<li data-start="2531" data-end="2545">
<p data-start="2533" data-end="2545">포인트 변동 이력 기록</p>
</li>
</ul>
<hr data-start="2547" data-end="2550">
<h3 data-start="2552" data-end="2568">7.5 주문 이력 조회</h3>
<p data-start="2570" data-end="2596"><strong data-start="2570" data-end="2576">기능</strong><br data-start="2576" data-end="2579">
주문 상태 및 기간별 이력 조회</p>
<p data-start="2598" data-end="2606"><strong data-start="2598" data-end="2606">요구사항</strong></p>
<ul data-start="2608" data-end="2668">
<li data-start="2608" data-end="2644">
<p data-start="2610" data-end="2620">주문 상태별 필터링</p>
<ul data-start="2623" data-end="2644">
<li data-start="2623" data-end="2627">
<p data-start="2625" data-end="2627">전체</p>
</li>
<li data-start="2630" data-end="2637">
<p data-start="2632" data-end="2637">결제 완료</p>
</li>
<li data-start="2640" data-end="2644">
<p data-start="2642" data-end="2644">취소</p>
</li>
</ul>
</li>
<li data-start="2645" data-end="2656">
<p data-start="2647" data-end="2656">기간별 주문 조회</p>
</li>
<li data-start="2657" data-end="2668">
<p data-start="2659" data-end="2668">페이지네이션 지원</p>
</li>
</ul>
<hr data-start="2670" data-end="2673">
<h3 data-start="2675" data-end="2698">7.6 정산 (Settlement)</h3>
<p data-start="2700" data-end="2718"><strong data-start="2700" data-end="2706">기능</strong><br data-start="2706" data-end="2709">
판매자 정산 처리</p>
<p data-start="2720" data-end="2728"><strong data-start="2720" data-end="2728">요구사항</strong></p>
<ul data-start="2730" data-end="2804">
<li data-start="2730" data-end="2756">
<p data-start="2732" data-end="2756">일별 정산 대상 적재 (결제 완료 / 취소)</p>
</li>
<li data-start="2757" data-end="2776">
<p data-start="2759" data-end="2776">정산 금액 계산 (수수료 차감)</p>
</li>
<li data-start="2777" data-end="2790">
<p data-start="2779" data-end="2790">정산 금액 송금 처리</p>
</li>
<li data-start="2791" data-end="2804">
<p data-start="2793" data-end="2804">정산 내역 조회 가능</p>
</li>
</ul>
<p data-start="2806" data-end="2817"><strong data-start="2806" data-end="2817">배치 프로세스</strong></p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
시간 | 작업
-- | --
오전 1시 | 정산 대상 적재
오전 4시 | 정산 금액 계산
오전 9시 | 정산 송금

</div></div>
<hr data-start="2904" data-end="2907">
<h3 data-start="2909" data-end="2926">7.7 트랜잭션 히스토리</h3>
<p data-start="2928" data-end="2950"><strong data-start="2928" data-end="2934">기능</strong><br data-start="2934" data-end="2937">
결제 및 취소 이력 기록</p>
<p data-start="2952" data-end="2960"><strong data-start="2952" data-end="2960">요구사항</strong></p>
<ul data-start="2962" data-end="3023">
<li data-start="2962" data-end="2980">
<p data-start="2964" data-end="2980">결제 성공 / 실패 이력 기록</p>
</li>
<li data-start="2981" data-end="2994">
<p data-start="2983" data-end="2994">주문 취소 이력 기록</p>
</li>
<li data-start="2995" data-end="3007">
<p data-start="2997" data-end="3007">외부 결제 키 저장</p>
</li>
<li data-start="3008" data-end="3023">
<p data-start="3010" data-end="3023">트랜잭션 발생 일시 기록</p>
</li>
</ul>
<hr data-start="3025" data-end="3028">
<h2 data-start="3030" data-end="3051">8. 예외 처리 및 비즈니스 규칙</h2>
<h3 data-start="3053" data-end="3069">8.1 주문 관련 예외</h3>
<h3 data-start="3071" data-end="3089">8.2 비즈니스 규칙 검증</h3>
<ul data-start="3091" data-end="3183">
<li data-start="3091" data-end="3112">
<p data-start="3093" data-end="3112">생성 상태가 아닌 주문은 결제 불가</p>
</li>
<li data-start="3113" data-end="3137">
<p data-start="3115" data-end="3137">결제 완료 상태가 아닌 주문은 취소 불가</p>
</li>
<li data-start="3138" data-end="3158">
<p data-start="3140" data-end="3158">본인의 주문만 조회 / 수정 가능</p>
</li>
<li data-start="3159" data-end="3183">
<p data-start="3161" data-end="3183">주문 항목이 비어 있으면 주문 생성 불가</p>
</li>
</ul>
<hr data-start="3185" data-end="3188">
<h2 data-start="3190" data-end="3204">10. 보안 및 권한</h2>
<h3 data-start="3206" data-end="3222">10.1 인증 / 인가</h3>
<p data-start="3224" data-end="3232"><strong data-start="3224" data-end="3232">요구사항</strong></p>
<ul data-start="3234" data-end="3323">
<li data-start="3234" data-end="3261">
<p data-start="3236" data-end="3261">모든 주문 API는 인증된 사용자만 접근 가능</p>
</li>
<li data-start="3262" data-end="3287">
<p data-start="3264" data-end="3287">사용자는 본인의 주문만 조회 / 수정 가능</p>
</li>
<li data-start="3288" data-end="3323">
<p data-start="3290" data-end="3323">Gateway에서 사용자 인증 처리 후 <code data-start="3312" data-end="3320">userId</code> 전달</p>
</li>
</ul>
<hr data-start="3325" data-end="3328">
<h3 data-start="3330" data-end="3345">10.2 데이터 검증</h3>
<p data-start="3347" data-end="3355"><strong data-start="3347" data-end="3355">요구사항</strong></p>
<ul data-start="3357" data-end="3433">
<li data-start="3357" data-end="3390">
<p data-start="3359" data-end="3373">주문 생성 시 입력값 검증</p>
<ul data-start="3376" data-end="3390">
<li data-start="3376" data-end="3383">
<p data-start="3378" data-end="3383">상품 ID</p>
</li>
<li data-start="3386" data-end="3390">
<p data-start="3388" data-end="3390">수량</p>
</li>
</ul>
</li>
<li data-start="3391" data-end="3401">
<p data-start="3393" data-end="3401">수량은 1 이상</p>
</li>
<li data-start="3402" data-end="3414">
<p data-start="3404" data-end="3414">주문 키 형식 검증</p>
</li>
<li data-start="3415" data-end="3433">
<p data-start="3417" data-end="3433">총액 계산 검증 (조작 방지)</p>
</li>
</ul>
<hr data-start="3435" data-end="3438">
<h2 data-start="3440" data-end="3454">개발 단계별 우선순위</h2>
<h3 data-start="3456" data-end="3478">Phase 1 (현재 개발 완료)</h3>
<ul data-start="3480" data-end="3561">
<li data-start="3480" data-end="3494">
<p data-start="3482" data-end="3494">✅ 일반 주문 생성</p>
</li>
<li data-start="3495" data-end="3513">
<p data-start="3497" data-end="3513">✅ 장바구니에서 주문 생성</p>
</li>
<li data-start="3514" data-end="3528">
<p data-start="3516" data-end="3528">✅ 주문 목록 조회</p>
</li>
<li data-start="3529" data-end="3543">
<p data-start="3531" data-end="3543">✅ 주문 상세 조회</p>
</li>
<li data-start="3544" data-end="3561">
<p data-start="3546" data-end="3561">✅ 결제 준비 정보 조회</p>
</li>
</ul>
<hr data-start="3563" data-end="3566">
<h3 data-start="3568" data-end="3587">Phase 2 (다음 개발)</h3>
<ul data-start="3589" data-end="3618">
<li data-start="3589" data-end="3596">
<p data-start="3591" data-end="3596">결제 연동</p>
</li>
<li data-start="3597" data-end="3604">
<p data-start="3599" data-end="3604">쿠폰 적용</p>
</li>
<li data-start="3605" data-end="3618">
<p data-start="3607" data-end="3618">포인트 사용 / 적립</p>
</li>
</ul>
<hr data-start="3620" data-end="3623">
<h3 data-start="3625" data-end="3644">Phase 3 (향후 개발)</h3>
<ul data-start="3646" data-end="3674">
<li data-start="3646" data-end="3653">
<p data-start="3648" data-end="3653">주문 취소</p>
</li>
<li data-start="3654" data-end="3662">
<p data-start="3656" data-end="3662">정산 시스템</p>
</li>
<li data-start="3663" data-end="3674">
<p data-start="3665" data-end="3674">트랜잭션 히스토리</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>